# 📘 DNS de 0 a 100 — Teoría explicada paso a paso (SXI · RA1)

> **Cómo leer este documento:** está pensado para alguien que empieza **desde cero absoluto**. Cada palabra técnica nueva se explica primero con un ejemplo normal antes de usarla.
> Cada bloque termina con un **🧪 Mini-test** para comprobar que lo has entendido. Lo que lleva **⚠️ TRAMPA** es lo que suele caer en el examen tipo test.
> Los términos en catalán (tal como salen en los enunciados de clase) van entre paréntesis.
> Cuando termines este archivo, pasa a [02_DNS_PRACTICAS_MASTER.md](./02_DNS_PRACTICAS_MASTER.md).

---

## Índice

0. [6 palabras básicas que debes saber antes de empezar](#0-6-palabras-básicas-que-debes-saber-antes-de-empezar)
1. [Qué es el DNS y por qué existe](#1-qué-es-el-dns-y-por-qué-existe)
2. [Cómo se forma un nombre de dominio y la regla del punto final](#2-cómo-se-forma-un-nombre-de-dominio-y-la-regla-del-punto-final)
3. [Quién participa cuando buscas una web](#3-quién-participa-cuando-buscas-una-web)
4. [Cómo busca el DNS una dirección (recursiva, iterativa, caché y TTL)](#4-cómo-busca-el-dns-una-dirección)
5. [Dominio vs zona y qué es la delegación (`delegació`)](#5-dominio-vs-zona-y-qué-es-la-delegación-delegació)
6. [Servidor primario y secundario (`primari i secundari`)](#6-servidor-primario-y-secundario-primari-i-secundari)
7. [Los tipos de registros (A, AAAA, CNAME, MX, NS, PTR, TXT, SRV, SOA)](#7-los-tipos-de-registros)
8. [La resolución inversa (`zona inversa`)](#8-la-resolución-inversa-zona-inversa)
9. [Cómo se configura BIND9 (archivos y sintaxis)](#9-cómo-se-configura-bind9)
10. [Seguridad: ACLs, recursión y transferencias](#10-seguridad-acls-recursión-y-transferencias)
11. [Los comandos que usarás (`dig`, `rndc`, `named-checkconf`, `named-checkzone`)](#11-los-comandos-que-usarás)
12. [Cómo leer una respuesta de `dig` (`flags` y `status`)](#12-cómo-leer-una-respuesta-de-dig)
13. [Chuleta final de 1 página](#13-chuleta-final)

---

## 0. 6 palabras básicas que debes saber antes de empezar

Antes de hablar de DNS, asegúrate de tener claras estas 6 palabras porque van a salir en todo el temario:

1. **Dirección IP:** es el número único que identifica a un ordenador o servidor en la red, como un número de teléfono (por ejemplo `10.25.50.11` o `192.168.1.1`). Los ordenadores solo saben comunicarse usando IPs, no nombres.
2. **Cliente:** es el ordenador o dispositivo que pide algo (por ejemplo, tu portátil o la máquina `cl01` del laboratorio cuando abre una web).
3. **Servidor:** es otro ordenador (o programa) que está encendido escuchando peticiones y respondiendo (por ejemplo, un servidor web guarda páginas; un servidor DNS guarda nombres e IPs).
4. **BIND9:** es el **programa** que instalamos en Linux para que un ordenador funcione como servidor DNS. Igual que en DHCP usabas *Kea*, en DNS usamos *BIND9*. Internamente, el proceso que corre en Linux se llama **`named`**.
5. **`ping`:** es un comando de terminal para comprobar si llegas a otro ordenador (`ping www.google.com`). Envía un "hola, ¿estás ahí?" y espera respuesta. Para saber a qué IP enviarlo, usa la configuración normal del sistema operativo.
6. **`dig`:** es un comando de terminal hecho **solo para preguntar al servidor DNS** (`dig www.google.com`). A diferencia de `ping`, `dig` no intenta conectarse a la web ni mira archivos locales del PC: simplemente le pregunta al DNS *"¿qué sabes de este nombre?"* y te muestra la respuesta técnica completa.

---

## 1. Qué es el DNS y por qué existe

### La idea principal
Los humanos recordamos **nombres** (`www.xtec.cat`, `google.com`), pero las redes de ordenadores solo entienden **números IP** (`213.176.x.x`).

El **DNS (Domain Name System)** es la **agenda de contactos de Internet**: tú le das un nombre y él te devuelve la dirección IP que le corresponde, igual que en tu móvil tocas "Mamá" y el móvil llama al `600 123 456`.

### ¿Cómo se hacía antes del DNS? El archivo `hosts`
Al principio de Internet, cuando había pocos ordenadores, cada máquina tenía un archivo de texto local llamado **`hosts`**:
- En Linux está en `/etc/hosts`.
- En Windows está en `C:\Windows\System32\drivers\etc\hosts`.

Dentro simplemente había una lista escrita a mano, línea por línea:
```text
127.0.0.1   localhost
10.0.0.5    servidor.empresa.local
```
**¿Por qué dejó de funcionar?** Porque si una empresa añadía un ordenador nuevo o cambiaba una IP, había que ir ordenador por ordenador editando el archivo `hosts` a mano. Con millones de webs en Internet, eso es imposible.

### La solución: una base de datos distribuida y jerárquica
Para arreglar ese problema se creó el DNS con dos características clave:
- **Es distribuida:** ningún servidor del mundo tiene todas las direcciones de Internet. Cada servidor guarda solo "su trozo" (por ejemplo, Google guarda los nombres de `google.com`, tu instituto guarda los de su red).
- **Es jerárquica:** está organizada como un árbol, de arriba abajo. Si un servidor no sabe una dirección, sabe a quién de nivel superior o inferior preguntar.

### Datos técnicos que preguntan en test
| Pregunta | Respuesta |
| :--- | :--- |
| ¿Qué puerto usa el DNS? | El puerto **53** |
| ¿Cuándo usa **UDP 53**? | Para las **consultas normales** (preguntar una IP), porque es muy rápido |
| ¿Cuándo usa **TCP 53**? | Para **transferencias de zona** (cuando un servidor DNS copia toda la lista a otro) y cuando una respuesta es muy grande y no cabe en un paquete UDP |
| ¿Qué puerto usa `rndc` (el mando a distancia de BIND9)? | El puerto **TCP 953** |
| ¿Cómo se llama el programa servidor y su proceso? | El programa es **BIND9** y el demonio (proceso) en Linux se llama **`named`** |

> ⚠️ **TRAMPA:** *"El DNS solo usa UDP"* → **FALSO**. Usa UDP para consultas normales, pero usa **TCP** para copiar zonas completas entre servidores (transferencias de zona) y para respuestas grandes (que vienen marcadas con el aviso `tc` de *truncated*).

<details><summary>🧪 Mini-test 1</summary>

1. ¿Qué puerto usa DNS? → **53** (UDP y TCP).
2. ¿Qué protocolo usa una transferencia de zona entre servidores? → **TCP**.
3. ¿Cómo se llama el proceso (demonio) de BIND9? → **`named`**.
4. ¿Por qué el archivo `/etc/hosts` no sirve para Internet? → Porque habría que actualizarlo a mano en cada ordenador del mundo; el DNS es distribuido y jerárquico.
</details>

---

## 2. Cómo se forma un nombre de dominio y la regla del punto final

### El árbol de nombres
Imagina el DNS como un árbol invertido (con la raíz arriba) o como una dirección postal. Cada parte separada por un punto es un nivel más concreto.

```mermaid
flowchart TD
    R[". (raíz / root)"] --> CAT[".cat"]
    R --> COM[".com"]
    R --> TEST[".test"]
    CAT --> XTEC["xtec.cat"]
    COM --> GOOGLE["google.com"]
    TEST --> DEMO["demobind.test"]
    DEMO --> WWW["www.demobind.test"]
    DEMO --> MAG["magatzem.demobind.test (subdominio)"]
    MAG --> RODES["rodes.magatzem.demobind.test (host)"]
```

### Cómo se lee un nombre (siempre de derecha a izquierda)
Toma como ejemplo `pc01.aules.institut.cat.`:

| Parte | Qué es | Equivalente en una dirección postal |
| :--- | :--- | :--- |
| `.` (el punto del final) | **Raíz (`arrel` / `root`)**: el origen de todo | El planeta |
| `cat` | **TLD** (*Top Level Domain*, dominio de primer nivel) | El país |
| `institut` | **Dominio** principal | La ciudad |
| `aules` | **Subdominio**: una división o departamento dentro del dominio | El barrio |
| `pc01` | **Host**: el nombre de la máquina concreta | El número de portal |

**Tipos de TLD (la última palabra de la derecha):**
- **Genéricos:** indican el tipo de web u organización (`.com`, `.org`, `.net`, `.edu`, `.info`). También `.cat` (lengua y cultura catalanas).
- **Territoriales:** indican un país (`.es`, `.fr`, `.de`, `.uk`, `.jp`). Curiosidad: `.tv` es de Tuvalu y `.io` del Océano Índico, pero hoy se usan como genéricos.
- **`.test`:** es un dominio **reservado oficialmente para hacer pruebas** (por eso en clase usamos `demobind.test`). Nunca existirá en el Internet real.

### ¿Qué es un FQDN y qué es un subdominio?
- **Subdominio:** es simplemente una rama dentro de un dominio. Si tu empresa tiene `demobind.test` y crea un apartado para el almacén llamado `magatzem.demobind.test`, ese `magatzem` es un subdominio.
- **FQDN (*Fully Qualified Domain Name*):** significa **"nombre completo sin ninguna duda"**. Es el camino entero desde el equipo hasta la raíz, **terminado con un punto al final**:
  - `www.demobind.test.` ← Esto es un **FQDN** (absoluto).
  - `www` ← Esto es un **nombre relativo** (incompleto: `www`... ¿de qué empresa?).

Es como decir *"Marc"* (nombre relativo: en clase puede haber tres) frente a decir *"Marc Puig, 2º ASIX, Institut TIC de Barcelona"* (FQDN: no hay duda de quién es).

En un ordenador cliente (como tu PC), si escribes `ping servidor` sin dominio, el sistema intenta completarlo añadiendo el dominio que tenga configurado en su archivo `/etc/resolv.conf` (en una línea llamada `search`, por ejemplo `search empresa.local`, convirtiéndolo en `servidor.empresa.local`).

### 🔴 LA REGLA DEL PUNTO FINAL (el error nº 1 del examen)
En el servidor DNS, los nombres e IPs de un dominio se guardan en un archivo de texto llamado **fichero de zona** (por ejemplo, el archivo de la zona `demobind.test`).

Dentro de ese archivo, BIND9 aplica esta regla automática:
- **Si escribes un nombre SIN punto al final** (ejemplo: `www`), BIND9 da por hecho que estás escribiendo un nombre corto y **le pega el nombre de la zona detrás** automáticamente. Así, `www` se convierte en `www.demobind.test.`. Esto es cómodo para no repetir el dominio en cada línea.
- **Si escribes un nombre CON punto al final** (ejemplo: `www.demobind.test.`), ese punto final le dice a BIND9: *"Ya está completo, NO le añadas nada detrás"*.

**¿Dónde está la trampa mortal?**
Si quieres escribir el nombre completo `www.demobind.test` dentro del archivo de `demobind.test` y **te olvidas el punto del final**, BIND9 cree que es un nombre corto y le vuelve a pegar `.demobind.test.` detrás:

| Lo que escribes en el fichero de `demobind.test` | Lo que BIND9 entiende de verdad | ¿Bien o mal? |
| :--- | :--- | :--- |
| `www` | `www.demobind.test.` | ✅ Bien (atajo corto) |
| `www.demobind.test.` | `www.demobind.test.` | ✅ Bien (nombre completo con punto) |
| `www.demobind.test` **(sin punto final)** | `www.demobind.test.demobind.test.` | ❌ **ROTO** (nombre duplicado) |

> ⚠️ **TRAMPA nº 1 del examen:** cuando en un fichero de zona apuntas un nombre hacia otro nombre completo (por ejemplo un alias o un servidor de correo, que veremos en el bloque 7) y **falta el punto final**, el comando de comprobación `named-checkzone` **NO da error** porque la sintaxis está bien escrita, pero el dominio se duplica y la consulta falla.

<details><summary>🧪 Mini-test 2</summary>

1. En `mail.google.com`, ¿cuál es el TLD y cuál es el host? → TLD: `com`. Host: `mail`.
2. ¿Qué es un FQDN? → El nombre completo de un equipo desde su host hasta la raíz, terminado en punto (`www.demobind.test.`).
3. En el archivo de la zona `bohao.test`, escribes `www.bohao.test` sin punto al final. ¿Qué interpreta BIND9? → `www.bohao.test.bohao.test.` (duplicado y roto).
4. ¿Por qué el laboratorio usa `.test`? → Porque es un TLD reservado para pruebas que nunca chocará con Internet real.
</details>

---

## 3. Quién participa cuando buscas una web

Cuando tú escribes `www.xtec.cat` en el navegador (o lanzas `ping`), intervienen **3 piezas**, igual que en un restaurante:

| Pieza técnica | Qué hace en realidad | Analogía del restaurante |
| :--- | :--- | :--- |
| **1. La aplicación** (navegador, `ping`, cliente de correo) | Necesita la IP para poder conectarse | El **cliente** sentado en la mesa |
| **2. El resolver** (un mini-programa dentro de tu Windows o Linux) | Es el intermediario que busca la IP para la aplicación | El **camarero** |
| **3. El servidor DNS** (por ejemplo, BIND9) | Tiene las listas de nombres e IPs y responde preguntas | La **cocina** |

El cliente sentado en la mesa nunca entra a la cocina: le pide al camarero. De la misma forma, el navegador no sabe hablar DNS directamente: se lo pide al **resolver** del sistema operativo.

### ¿En qué orden busca el resolver de tu ordenador?
Cuando una aplicación le pide una IP al resolver, este sigue siempre **3 pasos en orden** (si lo encuentra en el paso 1, ya no va al 2):

1. **Mira el archivo local `hosts`** (`/etc/hosts` en Linux). Si el nombre está apuntado ahí a mano, usa esa IP y termina.
2. **Mira su caché local** (una pequeña memoria temporal en tu PC con las últimas webs que visitaste hace pocos minutos). En Windows puedes verla con `ipconfig /displaydns` y borrarla con `ipconfig /flushdns`.
3. **Pregunta al servidor DNS** que tenga configurado. En Linux, la IP de ese servidor DNS está escrita en el archivo **`/etc/resolv.conf`**, en la línea `nameserver`:
   ```text
   nameserver 10.25.50.11
   search demobind.test
   ```
   *(Esto significa: "si no lo sabes, pregúntale al servidor `10.25.50.11`". En tu laboratorio, `cl01` tiene puesto aquí a `dns1`.)*

### La gran diferencia entre `ping` y `dig`
- **`ping www.ejemplo.test`** pasa por el **resolver** del sistema: si el nombre está en `/etc/hosts`, `ping` lo encuentra aunque el servidor DNS esté apagado.
- **`dig www.ejemplo.test`** es una herramienta de pruebas DNS: **se salta `/etc/hosts` y la caché del PC** y pregunta directamente al servidor DNS de `/etc/resolv.conf` (o al que tú le indiques con `@IP`, como `dig @8.8.8.8 www.xtec.cat`).

> ⚠️ **TRAMPA:** si en un examen te dicen *"un nombre está escrito en `/etc/hosts` pero no en el servidor DNS; `ping` funciona pero `dig` dice `NXDOMAIN` (no existe)"*, es **completamente normal** porque `dig` ignora `/etc/hosts`.

<details><summary>🧪 Mini-test 3</summary>

1. ¿Qué archivo le dice a un Linux a qué servidor DNS debe preguntar? → `/etc/resolv.conf` (línea `nameserver`).
2. ¿Cuál es el orden de búsqueda del resolver? → 1º `/etc/hosts`, 2º caché local, 3º servidor DNS.
3. Un nombre solo existe en `/etc/hosts`. ¿Qué pasa si haces `ping` y qué pasa si haces `dig`? → `ping` funciona; `dig` dice que no existe (`NXDOMAIN`).
</details>

---

## 4. Cómo busca el DNS una dirección

### Consulta recursiva vs consulta iterativa
Hay dos maneras de hacer una pregunta en DNS:

- **Consulta recursiva ("tráeme la respuesta final"):** es la que hace **tu ordenador → a su servidor DNS**. Tú le dices: *"Quiero la IP de `www.xtec.cat`. Si no la sabes, búscala tú por Internet y no vuelvas hasta tener el número final"*.
- **Consulta iterativa ("dime lo que sepas o a quién preguntar"):** es la que hace **tu servidor DNS → a los servidores de Internet** cuando no sabe la respuesta. Nadie le hace el trabajo gratis; cada servidor le responde: *"Yo no tengo esa IP, pero ve a preguntar a este otro"*.

### Ejemplo paso a paso: resolver `www.xtec.cat` desde cero
Imagina que nadie ha buscado `www.xtec.cat` todavía hoy (la memoria está vacía):

```mermaid
flowchart LR
    PC["Tu PC (resolver)"] -->|"1. Recursiva: ¿IP de www.xtec.cat?"| REC["Tu DNS (recursivo)"]
    REC -->|"2. Iterativa"| ROOT["Servidor Raíz (.)"]
    ROOT -->|"3. No la sé, pregunta al de .cat"| REC
    REC -->|"4. Iterativa"| TLD["Servidor del TLD .cat"]
    TLD -->|"5. No la sé, pregunta al de xtec.cat"| REC
    REC -->|"6. Iterativa"| AUTH["Servidor de xtec.cat"]
    AUTH -->|"7. Es 213.176.x.x (oficial)"| REC
    REC -->|"8. Toma la IP (y la guardo en caché)"| PC
```

1. Tu PC envía una consulta **recursiva** a su DNS (`Tu DNS`).
2. `Tu DNS` no la sabe, así que hace una pregunta **iterativa** a un **servidor raíz (`.`)**. La raíz le da una **referencia** (*referral*): *"Los de `.cat` están en tal IP"*.
3. `Tu DNS` pregunta al servidor de `.cat`, que le responde: *"El dominio `xtec.cat` lo lleva tal servidor"*.
4. `Tu DNS` pregunta al servidor de `xtec.cat`, que es el dueño de esa web y le da la IP final.
5. `Tu DNS` te devuelve la IP a ti y **la guarda en su memoria** para la próxima vez.

### La caché y el TTL (la fecha de caducidad)
Guardar las respuestas en memoria se llama **caché**. Gracias a ella, si dentro de 10 segundos vuelves a preguntar por `www.xtec.cat`, tu DNS ya no viaja por todo Internet: responde al instante (`0 msec`).

¿Cuánto tiempo se guarda en caché? Lo que diga un número llamado **TTL (*Time To Live*)**, medido en segundos. Es como la **fecha de caducidad de un yogur**:
- Si el TTL es `300` (5 minutos), la primera vez tarda un poco; la segunda vez verás que el TTL ha bajado a `287` segundos porque está contando hacia atrás desde la caché. Cuando llega a `0`, caduca y tiene que volver a preguntar al servidor dueño.
- **Caso práctico de examen (migrar un servidor):** si vas a cambiar la IP de tu web de `1.1.1.1` a `2.2.2.2` y tienes un TTL de `86400` (24 horas), los usuarios seguirían viendo la IP antigua hasta un día entero. Por eso, **al menos 24 horas antes del cambio debes bajar el TTL** (por ejemplo a `300` segundos), el día del cambio cambias la IP, y cuando todo funcione bien vuelves a subir el TTL a `86400`.

### La caché negativa
Si preguntas por un nombre que **no existe** (respuesta `NXDOMAIN`), el servidor recursivo también se guarda en memoria *"esto no existe"* durante un tiempo (el último número del bloque SOA, lo veremos luego) para no saturar Internet preguntando por errores.
- **Problema típico:** preguntas por `hola.demobind.test` antes de crearlo → te dice `NXDOMAIN`. Luego lo creas, pero tu DNS recursivo sigue diciendo `NXDOMAIN` porque lo tiene en caché negativa.
- **Solución:** vaciar la caché del servidor recursivo con el comando **`rndc flush`**.

### Tipos de servidores DNS según lo que hacen
| Tipo de servidor | Qué hace | ¿Tiene sello oficial (`aa`)? | Ejemplo en el laboratorio |
| :--- | :--- | :--- | :--- |
| **Autoritativo (`autoritatiu`)** | Es el dueño oficial de una zona (tiene el archivo con los datos). Hay dos subtipos: **Primario** (editable) y **Secundario** (copia de solo lectura) | **Sí** (tanto el primario como el secundario responden con el flag **`aa`**) | `dns1` y `dns2` (de `demobind.test`); `dns3` y `dns4` (de `magatzem`) |
| **Recursivo (`recursiu`)** | Busca nombres de **otros** dominios por Internet para sus clientes y los guarda en caché | **No** (responde con el flag **`ra`**, sin `aa` si viene de fuera o de caché) | `dns1` y `dns2` (para los clientes de `10.25.50.0/24`) |
| **Solo caché (*caching-only*)** | Es un recursivo sin dominios propios: solo resuelve cosas de Internet y las cachea | No | — |
| **Reenviador (*forwarder*)** | En vez de ir hasta la raíz `.`, le pasa todas las preguntas externas a otro DNS (como `8.8.8.8`) | No | (se configura con `forwarders { 8.8.8.8; };`) |

> ⚠️ **TRAMPA:** un mismo servidor puede ser **autoritativo** para sus propios dominios y **recursivo** para sus empleados a la vez (como `dns1` y `dns2`). En cambio, `dns3` y `dns4` en la fase 3 son **solo autoritativos** (tienen la recursión apagada). Además, recuerda que **el servidor secundario también es autoritativo** (no es un servidor de caché).

<details><summary>🧪 Mini-test 4</summary>

1. ¿Qué tipo de consulta hace tu PC a su servidor DNS? → **Recursiva** (pide la respuesta final).
2. ¿Qué tipo de consulta hace tu DNS hacia la raíz y los TLD? → **Iterativa** (le van dando referencias).
3. ¿Qué es el TTL? → Los segundos que una respuesta puede quedarse guardada en la caché antes de caducar.
4. ¿Un servidor secundario responde con el flag `aa` (autoritativo)? → **Sí**.
5. Si creas un registro nuevo pero el recursivo sigue diciendo que no existe (`NXDOMAIN`), ¿qué está pasando y cómo se arregla? → Caché negativa; se arregla con `rndc flush`.
</details>

---

## 5. Dominio vs zona y qué es la delegación (`delegació`)

Aunque suenan parecido, **dominio** y **zona** no son exactamente lo mismo:
- **Dominio:** es todo el nombre y todas las ramas que cuelgan debajo de él (por ejemplo, todo `demobind.test`, incluyendo sus subdominios).
- **Zona:** es el trozo concreto de ese dominio que **administra un servidor** (un fichero de configuración).

### ¿Qué es delegar?
Imagina una empresa grande (`demobind.test`) cuya sede central gestionan `dns1` y `dns2`. Un día abren un almacén enorme (`magatzem.demobind.test`) y deciden que el equipo del almacén gestione sus propios ordenadores en otros dos servidores (`dns3` y `dns4`).

La sede central **delega** el subdominio `magatzem` a `dns3` y `dns4`:

```mermaid
flowchart LR
    subgraph P["Zona padre: demobind.test (en dns1 y dns2)"]
        W["www, dns1, dns2, dns3, dns4 ..."]
        D["Nota de delegación: magatzem -> preguntar a dns3 y dns4"]
    end
    subgraph H["Zona hija: magatzem.demobind.test (en dns3 y dns4)"]
        X["rodes, prestatgeries, estanteria ..."]
    end
    D -->|"cuando alguien pide algo de magatzem"| H
```

### ¿Cómo se configura una delegación en BIND9?
En el archivo de la **zona padre** (`db.demobind.test` en `dns1`), se añaden dos cosas:
1. Los registros **`NS`** (*Name Server*) que dicen qué servidores mandan en el subdominio:
   ```dns
   magatzem    IN  NS  dns3.demobind.test.
   magatzem    IN  NS  dns4.demobind.test.
   ```
2. Las direcciones IP (registros **`A`**) de esos servidores:
   ```dns
   dns3        IN  A   10.25.50.21
   dns4        IN  A   10.25.50.22
   ```
   *(A estas IPs puestas en el padre se les llama **glue records** o "registros de pegamento" cuando el nombre del servidor está dentro del propio subdominio delegado, como `ns1.magatzem.demobind.test`, porque si no estuvieran en el padre nadie podría encontrar su IP sin entrar primero al subdominio.)*

### Qué pasa en la práctica gracias a la delegación
- Si quieres añadir un ordenador nuevo al almacén (`estanteria.magatzem.demobind.test`), **solo editas `dns3`**. No tienes que tocar nada en `dns1`.
- Cuando un cliente pregunta a `dns1` por `estanteria.magatzem.demobind.test`, `dns1` ve la nota de delegación, va a preguntar a `dns3`, y le devuelve la IP al cliente.
- Como `dns1` no es el dueño de la zona hija (solo ha hecho de recadero), su respuesta **no lleva el flag `aa`**.
- **Delegación coja (*lame delegation*):** ocurre cuando el padre delega un subdominio hacia un servidor que en realidad no tiene configurada esa zona (por ejemplo, por poner mal la IP). Resultado: errores o `SERVFAIL`.

<details><summary>🧪 Mini-test 5</summary>

1. ¿En qué zona se escribe la delegación (`magatzem IN NS ...`)? → En la **zona padre** (`dns1`).
2. Si añado un equipo nuevo en `dns3` (zona delegada), ¿tengo que tocar `dns1`? → **No**, `dns1` lo encuentra solo siguiendo la delegación.
3. Cuando `dns1` responde un nombre del subdominio `magatzem`, ¿lleva el flag `aa`? → **No**, porque `dns1` no es autoritativo de esa zona hija.
</details>

---

## 6. Servidor primario y secundario (`primari i secundari`)

Si toda tu empresa depende de un único servidor DNS (`dns1`) y ese servidor se apaga o se rompe, nadie podrá resolver nombres. Por eso cada zona suele tener dos servidores:
- **Primario (`primari` / `master`):** tiene el archivo **original**. Es el único donde tú editas y añades nombres (lectura y escritura).
- **Secundario (`secundari` / `slave`):** tiene una **fotocopia** exacta que descarga automáticamente del primario (solo lectura). En Linux/BIND9, el secundario guarda esa copia en la carpeta `/var/cache/bind/` porque allí sí tiene permiso para escribir archivos.

**¿Qué pasa en cada situación?**
- Si `dns1` se cae → `dns2` sigue respondiendo porque tiene la copia (**redundancia**).
- Si hay muchos clientes → se reparten las consultas entre `dns1` y `dns2`.
- Si editas el archivo a mano en `dns2` → **error**: cuando se vuelva a sincronizar con `dns1`, tus cambios se borrarán y se sobrescribirán.

### El registro SOA (*Start Of Authority*)
Todo fichero de zona empieza con un bloque llamado **SOA**, que es como la **portada o DNI de la zona**:

```dns
$TTL 86400
@   IN  SOA  dns1.demobind.test. admin.demobind.test. (
        2026052803  ; Serial (número de versión)
        3600        ; Refresh (1 hora)
        1800        ; Retry (30 minutos)
        604800      ; Expire (1 semana)
        86400 )     ; Minimum / Negative TTL (1 día)
```

Qué significa cada campo:
1. **`@`**: es un atajo que significa "el nombre de esta zona" (por ejemplo `demobind.test.`).
2. **`dns1.demobind.test.`**: el nombre del servidor **primario**.
3. **`admin.demobind.test.`**: el **correo electrónico** del administrador (`admin@demobind.test`). Como la `@` ya significa otra cosa en BIND, el primer punto sustituye a la arroba.
4. **Serial:** el **número de versión** de la zona. Se suele escribir con la fecha y dos dígitos de cambio al final: `AAAAMMDDNN` (por ejemplo `2026052803` = año 2026, mes 05, día 28, cambio 03).
5. **Refresh:** cada cuántos segundos el secundario pregunta al primario *"¿ha cambiado el Serial?"*.
6. **Retry:** si el primario no contestaba, cada cuánto vuelve a intentarlo.
7. **Expire:** si el secundario lleva todo este tiempo sin poder contactar con el primario, considera que los datos están caducados y **deja de responder la zona** (devuelve `SERVFAIL`).
8. **Minimum / Negative TTL:** cuánto tiempo se guarda en caché una respuesta negativa (`NXDOMAIN`).

### 🔴 El Serial y cómo se copian las zonas (`NOTIFY`, `AXFR`, `IXFR`)
**Regla de oro:** el servidor secundario **solo copia la zona si el Serial del primario es MAYOR que el suyo**.

```mermaid
flowchart LR
    A["1. Editas la zona en dns1 y SUBES el Serial"] --> B["2. Ejecutas rndc reload en dns1"]
    B --> C["3. dns1 envía un aviso NOTIFY a dns2"]
    C --> D["4. dns2 mira el Serial de dns1"]
    D -->|"Es mayor"| E["5. dns2 descarga la zona por TCP 53 (AXFR / IXFR)"]
    D -->|"Es igual o menor"| F["No hace nada"]
```

- **¿Qué es `NOTIFY`?** Es un aviso inmediato que envía el primario al secundario cuando recargas la zona para que copie los cambios al momento (sin esperar a que pase el tiempo de `Refresh`). Por defecto, el primario envía `NOTIFY` a los servidores que aparecen en los registros `NS` de la zona **más** los que tú añadas en `also-notify { 10.25.50.12; };`.
  *(En la práctica de fase 2, como los `NS` de `bohao.test` son `dns5` y `dns6` con IPs inventadas, si no pones `also-notify { 10.25.50.12; };`, `dns2` no recibe el aviso al instante).*
- **¿Qué es `AXFR` e `IXFR`?** Son los dos modos de copiar la zona por TCP 53:
  - **`AXFR`:** transferencia **completa** (copia toda la zona entera).
  - **`IXFR`:** transferencia **incremental** (copia solo las líneas que han cambiado).

> ⚠️ **TRAMPA:** *"Si edito `dns1`, recargo con `rndc reload`, pero se me olvida subir el Serial, ¿qué pasa?"* → **`dns1` sí responde el dato nuevo**, pero **`dns2` no se entera** y sigue respondiendo el dato antiguo. Tendrás dos servidores diciendo cosas distintas.

<details><summary>🧪 Mini-test 6</summary>

1. ¿Qué campo del SOA decide si el secundario descarga los cambios? → El **Serial**.
2. Editas `dns1`, recargas, pero no subes el Serial. ¿Qué responde `dns1` y qué responde `dns2`? → `dns1` responde lo nuevo; `dns2` responde lo viejo.
3. ¿Qué diferencia hay entre `AXFR` e `IXFR`? → `AXFR` copia la zona completa; `IXFR` solo los cambios.
4. ¿Qué significa `admin.demobind.test.` en el SOA? → El correo `admin@demobind.test`.
5. ¿Qué pasa si el secundario no contacta con el primario durante el tiempo de `Expire`? → Deja de servir la zona (`SERVFAIL`).
</details>

---

## 7. Los tipos de registros

Imagina que el fichero de zona de tu servidor DNS es una **hoja de Excel** donde cada fila apunta un dato de tu empresa (la IP de la web, quién recibe los correos, qué alias existen, etc.). A cada fila se le llama **registro de recurso** (*Resource Record*, RR).

Todas las filas tienen la misma estructura de columnas:
```text
nombre      TTL     clase   TIPO    valor
www         86400   IN      A       10.25.50.80
```
- **`nombre`**: a quién se refiere la fila (`www`, `@` si es el dominio entero, etc.).
- **`TTL`**: cuántos segundos se puede guardar en caché. *(Si arriba del archivo pusiste `$TTL 86400`, no hace falta escribirlo en cada línea.)*
- **`clase`**: casi siempre **`IN`** (*Internet*).
- **`TIPO`**: qué clase de información guarda esa fila (es lo que vamos a ver ahora).
- **`valor`**: el dato en sí (la IP, otro nombre, un texto, etc.).

### Los 9 tipos explicados uno a uno (sin prisas)

#### 1. `A` y `AAAA` — Las direcciones IP de tus máquinas
Son los más fáciles: traducen un nombre a una dirección IP.
- **`A`** guarda una **IPv4** (las de 4 números normales):
  ```dns
  rodes   IN  A       10.25.50.60
  ```
- **`AAAA`** guarda una **IPv6** (las largas con letras y dos puntos):
  ```dns
  rodes   IN  AAAA    2001:db8::60
  ```
*(Un mismo nombre, como `rodes`, **sí puede** tener un `A` y un `AAAA` a la vez, porque uno da su IPv4 y el otro su IPv6.)*

#### 2. `CNAME` — Un alias (un apodo)
Sirve para que **un nombre apunte a otro nombre**, como un apodo o una redirección. Por ejemplo, quieres que `botiga-bohao.magatzem.demobind.test` lleve al mismo sitio que `rodes.magatzem.demobind.test`:
```dns
botiga-bohao    IN  CNAME   rodes.magatzem.demobind.test.
```
La ventaja es enorme: si mañana cambias la IP de `rodes`, `botiga-bohao` se actualiza solo porque apunta al **nombre** `rodes`, no a la IP fija.

> ⚠️ **3 reglas de oro del `CNAME` que caen en el examen:**
> 1. **Pon siempre el punto final** en el destino (`rodes.magatzem.demobind.test.`). Si no lo pones, BIND duplica el dominio.
> 2. **Un nombre con `CNAME` es exclusivo (no puede tener nada más):** si `botiga-bohao` es un `CNAME`, **no** puedes ponerle también un `A`, un `TXT` ni ningún otro registro. Si lo haces, `named-checkzone` dará error (*CNAME and other data*) y la zona **no cargará**.
> 3. **Nunca pongas un `CNAME` en `@`** (el dominio raíz, como `bohao.test`), porque `@` ya tiene obligatoriamente el `SOA` y los `NS`.

#### 3. `MX` — ¿A qué servidor envío los correos?
Cuando mandas un email a `pere@empresa.cat`, tu servidor de correo no lo envía a la web (`www.empresa.cat`), sino al servidor de correo de la empresa. El registro **`MX`** (*Mail Exchanger*) indica qué máquina recibe el correo de ese dominio:
```dns
@   IN  MX  10  mail.demobind.test.
@   IN  MX  20  mail2.demobind.test.
```
- El número (`10`, `20`) es la **prioridad**: **cuanto más pequeño el número, más preferido**. Primero se intenta entregar en `mail` (10); si está apagado, se intenta en `mail2` (20). Tener varios `MX` da **redundancia**.
- El destino (`mail.demobind.test.`) debe tener su propio registro `A` (no puede apuntar a un `CNAME`) y terminar en punto.

#### 4. `NS` — ¿Qué servidores DNS mandan aquí?
El **`NS`** (*Name Server*) indica qué servidores DNS son los encargados oficiales de la zona:
```dns
@   IN  NS  dns1.demobind.test.
@   IN  NS  dns2.demobind.test.
```
- Se ponen **como mínimo 2** (primario y secundario) por si uno falla.
- También se usa en la zona padre para **delegar** un subdominio (`magatzem IN NS dns3.demobind.test.`).
- Igual que el `MX`, el destino debe tener registro `A` y no apuntar a un `CNAME`.

#### 5. `SOA` — La portada oficial de la zona
Ya lo vimos en el bloque 6: es el primer registro del archivo. Solo hay **uno** por zona y guarda quién es el primario, el correo del admin, el **Serial** (versión) y los tiempos de sincronización.

#### 6. `PTR` — De IP a nombre (la inversa)
Es el contrario del `A`: si tienes la IP `10.25.50.180` y quieres saber qué nombre tiene, la zona inversa usa **`PTR`** (*Pointer*):
```dns
180 IN  PTR www-bohao.bohao.test.
```
*(Lo vemos en detalle justo en el bloque 8.)*

#### 7. `TXT` — Notas de texto libre
Sirve para guardar cualquier texto entre comillas asociado a un nombre:
```dns
info-bohao  IN  TXT "Bo Hao Zhang"
```
En la vida real se usa muchísimo para verificar que eres dueño de un dominio (Google, Microsoft) o para reglas anti-spam del correo (SPF, DKIM).

#### 8. `SRV` — Localizar un servicio y su puerto concreto
Un registro `A` solo te da la IP de una máquina, pero no te dice en qué **puerto** escucha un servicio (por ejemplo, web en el puerto `80` o SSH en el `22`). El **`SRV`** (*Service*) da la ficha completa en 4 datos seguidos: **`prioridad  peso  puerto  servidor.`**
```dns
_http._tcp  IN  SRV 10 0 80 rodes.magatzem.demobind.test.
```
Se lee así: *"El servicio HTTP sobre TCP tiene prioridad `10`, peso `0`, está en el puerto `80` del servidor `rodes.magatzem.demobind.test.`"*
- **Detalle clave del examen:** cuando haces `dig` a un `SRV`, la sección `ANSWER` te devuelve el nombre del servidor y el puerto `80`, pero **no la IP**. Por eso, BIND añade automáticamente abajo, en la sección **`;; ADDITIONAL SECTION:`**, los registros `A` y `AAAA` de `rodes` para ahorrarte tener que hacer una segunda consulta.

---

### Resumen rápido en tabla (para repasar antes del examen)

| Tipo | Para qué sirve | Ejemplo | Regla de oro |
| :--- | :--- | :--- | :--- |
| **`A`** | Nombre → IPv4 | `rodes IN A 10.25.50.60` | — |
| **`AAAA`** | Nombre → IPv6 | `rodes IN AAAA 2001:db8::60` | Puede convivir con `A` |
| **`CNAME`** | Alias (nombre → otro nombre) | `botiga IN CNAME rodes.magatzem.demobind.test.` | **Solo** (sin otros registros), nunca en `@`, con `.` |
| **`MX`** | Servidor de correo | `@ IN MX 10 mail.demobind.test.` | **Menor** número = más prioridad |
| **`NS`** | Servidores DNS de la zona / delegación | `@ IN NS dns1.demobind.test.` | Mínimo 2, deben tener `A` |
| **`SOA`** | Portada de la zona (Serial, tiempos) | `@ IN SOA dns1... admin... (...)` | Uno por zona, siempre primero |
| **`PTR`** | IP → Nombre (zona inversa) | `180 IN PTR www-bohao.bohao.test.` | Con `.` al final |
| **`TXT`** | Texto libre (SPF, verificaciones) | `info IN TXT "Bo Hao Zhang"` | Entre **comillas** |
| **`SRV`** | Servicio + puerto (`prio peso puerto host`) | `_http._tcp IN SRV 10 0 80 rodes...` | Da IPs extra en `ADDITIONAL SECTION` |

### 3 atajos de escritura en los ficheros de zona
- **`@`**: equivale al nombre completo de la zona actual (`demobind.test.`).
- **`;`**: todo lo que va detrás de `;` es un **comentario** (ojo: en `named.conf` los comentarios son `//` o `#`, no `;`).
- **Espacio al principio de la línea (trampa):** si una línea empieza por espacio o tabulador, **hereda el nombre de la línea de arriba**.
  ```dns
  www-bohao   IN  A   10.25.50.180
              IN  MX  10 mail-bohao.bohao.test.   ; ❌ ERROR: esto asigna el MX a "www-bohao", no a "@"
  ```

<details><summary>🧪 Mini-test 7</summary>

1. ¿Qué registro guarda una IPv6? → **`AAAA`**.
2. Tienes `MX 10 mail1` y `MX 20 mail2`. ¿Cuál se usa primero? → **`mail1`** (el número menor tiene más prioridad).
3. ¿Puede `rodes` tener un registro `A` y un `CNAME` a la vez? → **No**.
4. En `_http._tcp IN SRV 10 0 80 rodes.magatzem.demobind.test.`, ¿qué es el `80`? → El **puerto**. ¿Y el `10`? → La prioridad.
5. ¿Qué carácter inicia un comentario en un fichero de zona? → `;`
</details>

---

## 8. La resolución inversa (`zona inversa`)

Hasta ahora hemos visto la **resolución directa**: sabes el nombre (`www.demobind.test`) y quieres la IP (`10.25.50.80`).
La **resolución inversa** es justo al revés, como el identificador de llamadas del móvil: **tienes la IP y quieres saber qué nombre hay detrás**. Se consulta con:
```bash
dig -x 10.25.50.180
```

### ¿Cómo se nombra una zona inversa?
En una IP (`10.25.50.180`), la parte más general está a la **izquierda** (`10`), pero en el DNS lo más general está a la **derecha** (`.cat`). Por eso, para crear la zona inversa hay que darle la vuelta a los números de la red y añadir **`.in-addr.arpa`** (para IPv6 sería `.ip6.arpa`):

| Red | Nombre de la zona inversa |
| :--- | :--- |
| `10.25.50.0/24` | **`50.25.10.in-addr.arpa`** |
| `192.168.1.0/24` | `1.168.192.in-addr.arpa` |
| `172.16.0.0/16` | `16.172.in-addr.arpa` |

### ¿Qué hay dentro del fichero de zona inversa?
Tiene su propio `SOA` (con su propio Serial que debes subir si añades líneas), sus `NS`, y registros **`PTR`** usando solo el último número de la IP:
```dns
$TTL 86400
@   IN  SOA dns1.demobind.test. admin.demobind.test. (
        2026111201 3600 1800 604800 86400 )
@   IN  NS  dns1.demobind.test.

111 IN  PTR dns5.bohao.test.
180 IN  PTR www-bohao.bohao.test.
```
Fíjate en dos detalles: `180` va sin punto (para que BIND lo complete como `180.50.25.10.in-addr.arpa.`), pero el destino `www-bohao.bohao.test.` **sí lleva punto final** para que no se duplique.

<details><summary>🧪 Mini-test 8</summary>

1. ¿Cuál es la zona inversa de `192.168.20.0/24`? → **`20.168.192.in-addr.arpa`**.
2. ¿Qué comando hace una consulta inversa de `10.25.50.180`? → **`dig -x 10.25.50.180`**.
3. ¿Qué tipo de registro se usa en la zona inversa? → **`PTR`**.
</details>

---

## 9. Cómo se configura BIND9

En Debian/Ubuntu (y en los contenedores del laboratorio), BIND9 no guarda todo en un único archivo gigante, sino que lo divide en varios ficheros dentro de `/etc/bind/` para tenerlo ordenado. Piensa en ello como un **archivador con 5 carpetas**:

#### 1. `/etc/bind/named.conf` — El índice del archivador
Es el archivo principal que lee BIND9 al arrancar. **Tú normalmente no lo tocas**; lo único que hace es llamar (`include`) a los otros tres archivos de configuración:
```c
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.default-zones";
```

#### 2. `/etc/bind/named.conf.options` — Las normas generales del servidor
Aquí pones las **reglas globales** que afectan a todo el servidor DNS: en qué IPs escucha, si permite recursión o no, quién puede copiar zonas, y las listas de acceso (`acl`).
```c
acl "xarxa-local" { 10.25.50.0/24; 127.0.0.1; };

options {
    directory "/var/cache/bind";      // carpeta de trabajo donde BIND puede escribir
    listen-on { any; };               // escucha peticiones en todas sus tarjetas de red
    allow-query { any; };             // quién puede preguntar por sus zonas
    allow-recursion { xarxa-local; }; // solo busca dominios externos para mi red
    allow-transfer { none; };         // nadie puede copiar zonas (salvo excepción en zone)
    dnssec-validation no;             // en el lab se desactiva porque .test es ficticio
};
```

#### 3. `/etc/bind/named.conf.local` — La lista de TUS dominios (zonas)
Aquí le dices a BIND9: *"Oye, tú eres el responsable de estos dominios"*, indicando si eres **primario** o **secundario** y dónde está el archivo con los datos.

**Ejemplo en el servidor PRIMARIO (`dns1` o `dns3`):**
```c
zone "bohao.test" {
    type master;                              // (en BIND moderno también vale "primary")
    file "/etc/bind/zones/db.bohao.test";     // dónde está el fichero que editas tú
    allow-transfer { 10.25.50.12; };          // excepción: solo dns2 puede copiar esta zona
    notify yes;                               // avisar si cambia
    also-notify { 10.25.50.12; };             // IP extra a la que avisar (dns2)
};
```

**Ejemplo en el servidor SECUNDARIO (`dns2` o `dns4`):**
```c
zone "bohao.test" {
    type slave;                               // (en BIND moderno también vale "secondary")
    file "/var/cache/bind/db.bohao.test";     // dónde guardará BIND su copia
    masters { 10.25.50.11; };                 // (o "primaries") IP del primario al que copiar
};
```

#### 4. `/etc/bind/named.conf.default-zones` — Los dominios "de fábrica"
Trae configuradas cosas básicas que todo servidor DNS necesita de serie (como `localhost`, `127.in-addr.arpa` o la lista de servidores raíz `.`). **No se toca** en las prácticas.
```c
zone "localhost" {
    type master;
    file "/etc/bind/db.local";
};
```

#### 5. `/etc/bind/zones/db.xxx` — La libreta con los registros de cada dominio
Mientras `named.conf.local` solo dice *qué dominios existen*, los ficheros `db.xxx` (por ejemplo `db.bohao.test`) contienen **los nombres e IPs de verdad** (`SOA`, `NS`, `A`, `CNAME`, `MX`...). **Solo los creas y editas en el servidor primario**:
```dns
$TTL 86400
@   IN  SOA  dns5.bohao.test. admin.bohao.test. ( 2026111201 3600 1800 604800 86400 )
@   IN  NS   dns5.bohao.test.
www IN  A    10.25.50.180
```

#### 6. `/var/cache/bind/` — La carpeta de las "fotocopias" del secundario
En el servidor **secundario**, BIND9 descarga las zonas desde el primario y las guarda aquí. No necesitas crear ningún archivo dentro a mano: **BIND9 los crea y actualiza solo**. (Se usa esta carpeta porque BIND tiene permiso para escribir aquí, mientras que `/etc/bind/` suele ser solo lectura).

### Errores de sintaxis que caen en el examen
1. **Todo termina en punto y coma `;`:** cada línea, cada IP dentro de `{ 10.25.50.12; }`, y el cierre de cada bloque `};`. Si ves `{ 10.25.50.12 }` sin `;` después de la IP, está **mal**.
2. En `masters { ... };` va la **IP** del primario, no su nombre.
3. Los nombres de zona y rutas de fichero van **entre comillas** (`"bohao.test"`).
4. Una zona declarada **dos veces** da error.
5. Las listas `acl` se definen **antes** de usarlas dentro de `options` o `zone`.

<details><summary>🧪 Mini-test 9</summary>

1. ¿En qué archivo se declaran las zonas propias? → **`named.conf.local`**.
2. ¿Qué está mal en `masters { 10.25.50.11 };`? → Falta el **punto y coma** detrás de la IP (`10.25.50.11;`).
3. ¿Por qué el secundario guarda su copia en `/var/cache/bind/` en vez de `/etc/bind/zones/`? → Porque BIND necesita permiso de **escritura** para guardar la copia (en el lab `/etc/bind/` es solo lectura).
</details>

---

## 10. Seguridad: ACLs, recursión y transferencias

Una **ACL (*Access Control List*)** es una lista con nombre donde guardas una o varias IPs o redes para no tener que escribirlas diez veces:
```c
acl "xarxa-local" {
    10.25.50.0/24;
    127.0.0.1;
};

acl "secundaris" {
    10.25.50.12;
};
```
BIND ya trae 4 ACLs predefinidas que no hace falta declarar: **`any`** (todo el mundo), **`none`** (nadie), **`localhost`** (las IPs del propio servidor) y **`localnets`** (las redes a las que está conectado).

### Las 3 directivas de seguridad (¡de memoria!)

| Directiva | Qué controla | Cómo debe estar |
| :--- | :--- | :--- |
| **`allow-query`** | Quién puede preguntar por **mis zonas propias** | **`any`** (todo el mundo debe poder consultar nuestra web) |
| **`allow-recursion`** | Para quién **busco dominios de fuera** (como `www.google.com`) | Solo mi red (**`xarxa-local`**) en `dns1`/`dns2`; y **`none`** (junto con `recursion no;`) en servidores solo autoritativos (`dns3`/`dns4`) |
| **`allow-transfer`** | Quién puede descargarse **toda la zona entera** (`AXFR`) | **`none`** en `options` (bloqueado para todos, también en secundarios), y abierto **solo al secundario** dentro de la `zone` del primario |

**Regla de precedencia:** lo que pongas dentro de un bloque **`zone { ... }`** **manda sobre** lo que pusiste en **`options { ... }`**.

### ¿Por qué se bloquean la recursión y las transferencias?
- **Resolutor abierto (`resolutor obert`):** si un servidor hace recursión para todo Internet (`allow-recursion { any; };`), los atacantes lo usan para **ataques DDoS de amplificación** (envían una consulta pequeña falsificando la IP de la víctima y tu servidor le manda una respuesta gigante a esa víctima).
- **Transferencias abiertas:** por defecto BIND permite a cualquiera hacer `AXFR` (incluso desde un secundario). Si no pones `allow-transfer { none; };`, cualquiera puede bajarse la lista completa de todos los servidores y equipos internos de tu empresa.

### Qué ve el cliente cuando algo está bloqueado
- Si pides `www.google.com` a un servidor que no te deja hacer recursión → devuelve **`status: REFUSED`** y **sin el flag `ra`**.
- Si pides una zona suya propia (con `allow-query { any; };`) aunque vengas desde otra red (como la de gestión `172.20.20.x`) → **sí responde** (con `aa`), porque responder una zona propia no necesita recursión.
- Si pides un `AXFR` y no tienes permiso → devuelve **`; Transfer failed.`**.

> ⚠️ **TRAMPA:** *"Si desactivo la recursión en `dns3`, nadie podrá consultar los nombres de `magatzem.demobind.test`"* → **FALSO**. Desactivar la recursión solo impide buscar dominios **de fuera** (`google.com`); sus propias zonas siguen respondiendo si `allow-query` es `any`.

<details><summary>🧪 Mini-test 10</summary>

1. ¿Qué directiva controla quién puede copiar una zona entera (`AXFR`)? → **`allow-transfer`**.
2. ¿Qué es un resolutor abierto y por qué es peligroso? → Un servidor que hace recursión para todo el mundo; se usa en ataques DDoS de amplificación.
3. Si `options` tiene `allow-transfer { none; };` pero la `zone` tiene `allow-transfer { secundaris; };`, ¿quién gana? → La **`zone`** (el secundario sí puede transferir).
4. `dns3` tiene `recursion no;`. Haces `dig @10.25.50.21 www.google.com`. ¿Qué devuelve? → **`REFUSED`**, sin flag `ra`.
</details>

---

## 11. Los comandos que usarás

### 1. Para validar errores ANTES de aplicar nada
- **`named-checkconf`**: revisa `named.conf`, `named.conf.options` y `named.conf.local`. Si todo está bien, **no imprime nada** (silencio = perfecto).
- **`named-checkzone <zona> <fichero>`**: revisa la sintaxis de un fichero de zona. Si está bien, imprime `loaded serial ...` y **`OK`**.

### 2. Para aplicar cambios sin reiniciar BIND9
- **`rndc reload <zona>`**: úsalo cuando hayas editado registros dentro de un **fichero de zona que ya existía** (después de subir el Serial).
- **`rndc reconfig`**: úsalo cuando hayas tocado **`named.conf.local` o `named.conf.options`** (por ejemplo, añadir una **zona nueva** o cambiar una ACL). *Ojo: `rndc reconfig` no recarga ficheros de zonas ya existentes; para eso es `rndc reload`.*
- **`rndc flush`**: vacía la **caché** de un servidor recursivo (útil para limpiar caché negativa).
- **`rndc retransfer <zona>`**: fuerza al **secundario** a pedir ya la copia al primario.

> ⚠️ **TRAMPA:** añades una zona **nueva** (`bohao.test`) en `named.conf.local` y ejecutas `rndc reload bohao.test` → falla porque BIND aún no sabe que existe esa zona. Tienes que hacer **`rndc reconfig`** primero (en el primario y en el secundario).

### 3. Para hacer consultas (`dig`)
- `dig www.demobind.test` → pregunta al DNS por defecto de `/etc/resolv.conf`.
- `dig @10.25.50.12 www.demobind.test` → pregunta a un servidor concreto (`@IP`).
- `dig demobind.test NS` / `MX` / `SOA` / `TXT` / `SRV` / `AAAA` → pide un tipo de registro concreto. (`dig zona SOA` sirve para ver el **Serial** de cada servidor y compararlos).
- `dig -x 10.25.50.180` → consulta inversa (`PTR`).
- `dig @10.25.50.12 demobind.test AXFR` → intenta copiar la zona entera.
- `dig +short ...` → muestra solo el dato final (la IP).
- `dig +trace www.xtec.cat` → sigue paso a paso la ruta desde la raíz `.` hasta el servidor final.

<details><summary>🧪 Mini-test 11</summary>

1. Has añadido una zona nueva en `named.conf.local`. ¿Qué comando lanzas? → **`rndc reconfig`**.
2. Has añadido un registro `A` en una zona existente y subido el Serial. ¿Qué comando lanzas? → **`rndc reload <zona>`**.
3. `named-checkconf` no muestra nada por pantalla. ¿Qué significa? → Que la configuración está **correcta**.
</details>

---

## 12. Cómo leer una respuesta de `dig`

Una respuesta típica de `dig` tiene esta pinta:
```text
; <<>> DiG 9.18 <<>> @10.25.50.12 www-bohao.bohao.test
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4242
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; QUESTION SECTION:
;www-bohao.bohao.test.          IN      A

;; ANSWER SECTION:
www-bohao.bohao.test.   86400   IN      A       10.25.50.180

;; Query time: 1 msec
;; SERVER: 10.25.50.12#53(10.25.50.12) (UDP)
```

### Qué debes mirar siempre (en 4 puntos)
1. **`;; SERVER:`** (abajo): te dice qué IP ha respondido realmente.
2. **Las secciones:**
   - `QUESTION`: lo que has preguntado.
   - `ANSWER`: la respuesta.
   - `AUTHORITY`: los servidores `NS` de la zona (o el `SOA` si la respuesta es negativa).
   - `ADDITIONAL`: información extra útil que añade BIND (por ejemplo, las IPs del servidor destino de un `SRV`).
3. **Los `flags:`** (etiquetas de estado):
   - **`qr`**: es una respuesta (*Query Response*).
   - **`aa`**: *Authoritative Answer* — te ha respondido el dueño oficial de la zona (**primario o secundario**). Si no sale `aa`, la respuesta viene de caché o de otro servidor vía recursión.
   - **`rd`**: *Recursion Desired* — el cliente (`dig`) ha pedido recursión.
   - **`ra`**: *Recursion Available* — el servidor **acepta** hacer recursión para ti. Si no sale `ra` (y sale `WARNING: recursion requested but not available`), es que ese servidor tiene la recursión bloqueada para ti.
4. **El `status:`** (el resultado):

| `status` | Traducción sencilla | Por qué ocurre |
| :--- | :--- | :--- |
| **`NOERROR`** | Todo bien | Ha encontrado el registro. *(Si pone `NOERROR` pero `ANSWER: 0`, el nombre sí existe, pero no tiene ese tipo de registro, por ejemplo pedir `MX` de un host que solo tiene `A`.)* |
| **`NXDOMAIN`** | **No existe** | Errata en el nombre, no lo has creado, faltaba el punto final en un destino, o está en caché negativa |
| **`REFUSED`** | **No quiero** (permiso denegado) | Una ACL (`allow-recursion` o `allow-query`) no permite tu IP, o tiene `recursion no;` |
| **`SERVFAIL`** | **No puedo** (estoy roto) | Error en el fichero de zona que impidió cargarla, secundario que aún no ha podido copiar la zona del primario, o delegación hacia un servidor roto |

<details><summary>🧪 Mini-test 12</summary>

1. Preguntas al secundario `dns2` por un host de su zona. ¿Sale el flag `aa`? → **Sí**.
2. `status: REFUSED` sin flag `ra` al consultar `www.google.com` → El servidor **no** te deja hacer recursión.
3. El fichero de zona tiene un error y BIND no pudo cargarlo. ¿Qué `status` devuelve? → **`SERVFAIL`**.
4. ¿Dónde miras qué servidor respondió exactamente? → En la línea **`;; SERVER:`**.
</details>

---

## 13. Chuleta final

```text
DNS = agenda nombres <-> IPs. Puerto 53: UDP consultas, TCP transferencias (AXFR/IXFR). BIND9 -> "named".
Árbol (derecha a izq): raíz (.) -> TLD (.cat, .com, .test) -> dominio -> subdominio -> host. FQDN acaba en ".".
Regla del punto final: en fichero de zona, SIN punto se añade la zona detrás. Nombre completo SIN punto = DUPLICADO (ERROR).

Resolver (camarero): 1) /etc/hosts  2) caché local  3) DNS en /etc/resolv.conf.
ping usa el resolver (lee /etc/hosts). dig ignora /etc/hosts y pregunta directo al DNS.

Autoritativo (aa): primario (original, editable) y secundario (copia, solo lectura en /var/cache/bind/, también da aa).
Recursivo (ra): busca dominios ajenos (cliente->DNS = recursiva [rd]; DNS->raíz/TLD = iterativa [referencias]).
Caché dura el TTL (bajar TTL >= 24h antes de migrar IP). Caché negativa se borra con "rndc flush".

Zona = trozo que gestiona un servidor. Delegación = NS del subdominio en la zona PADRE (+ A/glue).
Añadir host en subdominio: solo en dns3 (primario hija). dns1 lo resuelve por delegación (sin aa).

SOA: MNAME, RNAME (admin.dom. = admin@dom), SERIAL (AAAAMMDDNN), Refresh, Retry, Expire (SERVFAIL), Minimum.
SERIAL: el secundario SOLO copia si el Serial SUBE. Sin subir: primario nuevo / secundario viejo.
NOTIFY a NS de la zona + also-notify. AXFR completa | IXFR incremental.

Registros: A (IPv4) | AAAA (IPv6) | CNAME (alias: solo, no en @, destino con ".") | MX (menor número = más prioridad)
NS (servidores) | PTR (inversa, con ".") | TXT ("comillas") | SRV (_serv._proto prio peso puerto destino. -> da ADDITIONAL).
Inversa 10.25.50.0/24 -> 50.25.10.in-addr.arpa ; "180 IN PTR www.dom." ; dig -x IP.

named.conf.options (acl + options) | named.conf.local (zonas). Todo acaba en ";", incluso cada IP y "};".
Primario: type master; file; allow-transfer {sec;}; also-notify {sec;};
Secundario: type slave; file "/var/cache/bind/..."; masters { IP-primario; };
allow-query (mis zonas) | allow-recursion (dominios ajenos, evitar resolutor abierto) | allow-transfer (AXFR). zone > options.

named-checkconf (silencio = OK) | named-checkzone ZONA FICHERO (OK).
rndc reload ZONA (cambié fichero de zona) | rndc reconfig (zona nueva / named.conf) | rndc flush (caché).
Flags dig: qr respuesta | aa autoritativo | rd pido recursión | ra acepto recursión.
Status: NOERROR | NXDOMAIN no existe | REFUSED no quiero (ACL) | SERVFAIL estoy roto.
```

➡️ Ahora pasa a [02_DNS_PRACTICAS_MASTER.md](./02_DNS_PRACTICAS_MASTER.md).
