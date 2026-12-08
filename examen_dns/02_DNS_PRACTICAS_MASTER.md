# 🛠️ Prácticas de DNS explicadas paso a paso (`dnslab-main`)

> **Cómo leer este documento:** aquí tienes **todo lo que se hace en las prácticas de clase** explicado desde cero, como si hubieras estado haciéndolas tú mismo.
> Primero verás el contexto del laboratorio y qué objetivo tiene cada fase. Después, práctica por práctica, verás **qué pide el enunciado**, **cómo se resuelve paso a paso** (explicando por qué se escribe cada cosa) y **qué resultado debe salir y por qué**.
> Teoría base: [01_DNS_TEORIA_0_A_100.md](./01_DNS_TEORIA_0_A_100.md).

---

## Índice

1. [Contexto general: el laboratorio y qué se hace en cada práctica](#1-contexto-general-el-laboratorio-y-qué-se-hace-en-cada-práctica)
2. [Práctica Fase 1 (base inicial)](#2-práctica-fase-1-base-inicial)
3. [Práctica Fase 2 — DNS Primari i Secundari (Ra1. Activitat 1)](#3-práctica-fase-2--dns-primari-i-secundari-ra1-activitat-1)
4. [Práctica Fase 3 — Delegació de Subdomini, ACLs i Registres (Ra1. Activitat 2)](#4-práctica-fase-3--delegació-de-subdomini-acls-i-registres-ra1-activitat-2)
5. [Guía de examen: los 10 fallos clásicos en configuraciones de BIND9](#5-guía-de-examen-los-10-fallos-clásicos-en-configuraciones-de-bind9)
6. [Tabla rápida de diagnóstico (síntoma → causa → solución)](#6-tabla-rápida-de-diagnóstico)

---

## 1. Contexto general: el laboratorio y qué se hace en cada práctica

### 1.1 Cómo funciona el laboratorio (`dnslab-main`)
En clase no se instalan 5 máquinas virtuales enteras (pesarían demasiado). En su lugar se usa **Containerlab** sobre **Docker** dentro de tu máquina Isard: con un solo comando (`./lab.sh deploy 2` o `./lab.sh deploy 3`), se levantan varios **contenedores** ligeros conectados a una misma red virtual:
- Cada servidor DNS (`dns1`, `dns2`, `dns3`, `dns4`) es un contenedor que ejecuta **BIND9**.
- El cliente **`cl01`** es otro contenedor con herramientas de red (entre ellas **`dig`**) desde donde hacemos todas las pruebas. Su archivo `/etc/resolv.conf` apunta por defecto a **`dns1` (`10.25.50.11`)**.

Los contenedores reciben nombres del estilo `clab-bind9-fase2-dns1` o `clab-bind9-fase3-dns3`. Para lanzar un comando dentro de uno de ellos sin entrar en él, se usa:
```bash
docker exec clab-bind9-fase3-dns3 <comando>
```

### 1.2 Dónde se editan los archivos (detalle muy importante)
Los archivos de configuración de cada servidor viven en tu máquina **host** (por ejemplo, `~/dnslab-main/fase3-delegation/configs/dns3/`). Containerlab los comparte dentro del contenedor en `/etc/bind/` en modo **solo lectura (`:ro`)**.
- **Para editar un archivo:** siempre lo editas en el **host** con `nano`.
- **Para validar o recargar BIND9:** lanzas `named-checkconf`, `named-checkzone` o `rndc` **dentro del contenedor** usando la ruta interna (`/etc/bind/zones/...`).
- **Por qué los secundarios guardan sus copias en `/var/cache/bind/`:** porque `/etc/bind/` es de solo lectura, así que los servidores secundarios necesitan una carpeta donde BIND sí tenga permiso de escritura para guardar la fotocopia de la zona que descargan del primario.

### 1.3 Las dos redes de cada contenedor
Cada máquina del laboratorio tiene **dos tarjetas de red** (esto es clave para entender el Ejercicio 2 de la Fase 3):
1. **Red del laboratorio (`10.25.50.0/24`):** es la red "real" de la empresa. Aquí están `dns1` (`.11`), `dns2` (`.12`), `dns3` (`.21`), `dns4` (`.22`) y `cl01` (`.101`).
2. **Red de gestión de Docker/Containerlab (`172.20.20.0/24`):** una red paralela que crea Docker automáticamente. En la práctica la usaremos para simular a un "cliente de fuera de nuestra red" y comprobar que las reglas de seguridad (ACLs) bloquean la recursión externa.

### 1.4 Resumen rápido: qué se hace en cada práctica

| Práctica | Escenario | Qué aprendes y qué se hace |
| :--- | :--- | :--- |
| **Fase 1** *(Laboratori inicial)* | 1 servidor (`dns1`) + cliente (`cl01`) | Entender desde cero un servidor BIND9 **primario autoritativo**: sus 6 ficheros (`named.conf`, `options`, `local`, `logging`, zona directa `db.demobind.test` e inversa `db.10.25.50`), validar sintaxis, leer logs y resolver consultas con `dig` y `nslookup`. |
| **Fase 2** *(Activitat 1)* | 2 servidores (`dns1` primario + `dns2` secundario) + `cl01` | Aprender a tener **redundancia**: modificar registros en `dns1` y ver cómo se copian solos a `dns2` (Serial + `NOTIFY` + `AXFR`), y crear una **zona nueva desde cero** (`bohao.test`) con su zona directa, inversa y replicación en `dns2`. |
| **Fase 3** *(Activitat 2)* | 4 servidores (`dns1`/`dns2` padre + `dns3`/`dns4` subdominio) + `cl01` | **1)** Delegar un subdominio (`magatzem.demobind.test`) a `dns3`/`dns4` y añadirle equipos sin tocar `dns1`.<br>**2)** Asegurar los 4 servidores con **ACLs** (recursión solo local en `dns1`/`dns2`, cero recursión en `dns3`/`dns4`, cero transferencias desde secundarios).<br>**3)** Añadir registros avanzados: `AAAA` (IPv6), `CNAME`, `TXT` y `SRV` (viendo la `ADDITIONAL SECTION`). |

---

## 2. Práctica Fase 1 — Servidor Primari BIND9 (`demobind.test`)

### 2.1 Explicación profunda de la práctica
En la Fase 1 montamos el **servidor DNS más básico posible**: un único servidor autoritativo primario (**`dns1`**) que gestiona el dominio de pruebas `demobind.test` (y su zona inversa `50.25.10.in-addr.arpa`), conectado a un cliente (**`cl01`**) mediante un puente virtual de Capa 2 llamado **`br-dns`** en la red `10.25.50.0/24`.

```mermaid
flowchart LR
    cl01["cl01 (10.25.50.101) — Cliente (dig / nslookup)"] -->|"Capa 2: br-dns (10.25.50.0/24)"| dns1["dns1 (10.25.50.11) — BIND9 Primario (master)"]
```

- **Contenedores:** `clab-bind9-fase1-dns1` (`10.25.50.11`) y `clab-bind9-fase1-cl01` (`10.25.50.101`).
- **Configuración del cliente (`cl01`):** su `/etc/resolv.conf` tiene `nameserver 10.25.50.11` y `search demobind.test`.
- **Qué tiene de especial la Fase 1 respecto a Fases 2 y 3:**
  - Solo hay **un servidor** (sin redundancia: si cae `dns1`, cae todo).
  - Todavía **no hay seguridad estricta**: `allow-recursion` está en `{ any; }`, no hay `forwarders`, y **no hay `allow-transfer` restringido** (si haces `dig demobind.test AXFR` en Fase 1, te deja copiar toda la zona entera). Precisamente en Fases 2 y 3 se corrige esto.

---

### 2.2 Qué archivos hay que crear y qué se pone en cada uno
Todos los archivos viven en el host en `~/dnslab-main/fase1-primary/configs/dns1/` y se montan dentro del contenedor `dns1` en `/etc/bind/`. En total son **6 ficheros**:

#### 1. `/etc/bind/named.conf` — El índice principal
Solo enlaza a los otros tres archivos de configuración:
```c
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.logging";
```

#### 2. `/etc/bind/named.conf.options` — Opciones globales del servidor
Define dónde guarda caché, en qué interfaces escucha y quién puede consultar:
```c
options {
    directory "/var/cache/bind";
    listen-on { any; };
    allow-query { any; };
    allow-recursion { any; };
    recursion yes;
    dnssec-validation no;
};
```
*(Sin `forwarders`, y `dnssec-validation no;` porque `.test` es un dominio de laboratorio sin firma DNSSEC.)*

#### 3. `/etc/bind/named.conf.local` — Declaración de las 2 zonas (directa e inversa)
Le dice a BIND9 que `dns1` es `master` (primario) de `demobind.test` y de la inversa `50.25.10.in-addr.arpa`:
```c
zone "demobind.test" {
    type master;
    file "/etc/bind/zones/db.demobind.test";
    allow-query { any; };
};

zone "50.25.10.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.10.25.50";
    allow-query { any; };
};
```

#### 4. `/etc/bind/named.conf.logging` — Registro de logs
Configura dos archivos de log dentro del contenedor (`/var/log/bind/query.log` para todas las consultas y `/var/log/bind/error.log` para avisos/errores):
```c
logging {
    channel query_log {
        file "/var/log/bind/query.log" versions 3 size 20m;
        severity info;
    };
    channel error_log {
        file "/var/log/bind/error.log" versions 3 size 20m;
        severity warning;
    };
    category queries { query_log; };
    category default { error_log; };
};
```

#### 5. `/etc/bind/zones/db.demobind.test` — Zona directa (Nombres → IPs)
Contiene el `SOA` (Serial `2026052801` y correo `hostmaster@demobind.test`), el `NS`, el `MX` y los 4 hosts (`dns1`, `mail`, `www`, `cl01`):
```dns
$TTL 86400
@   IN  SOA dns1.demobind.test. hostmaster.demobind.test. (
        2026052801  ; serial
        3600        ; refresh
        900         ; retry
        604800      ; expire
        86400 )     ; negative TTL

@       IN  NS      dns1.demobind.test.
@       IN  MX  10  mail.demobind.test.

dns1    IN  A       10.25.50.11
mail    IN  A       10.25.50.50
www     IN  A       10.25.50.80
cl01    IN  A       10.25.50.101
```

#### 6. `/etc/bind/zones/db.10.25.50` — Zona inversa (IPs → Nombres)
Mismo `SOA` y `NS`, más los 4 registros `PTR` usando solo el último octeto de cada IP (y el nombre destino acabado en punto final):
```dns
$TTL 86400
@   IN  SOA dns1.demobind.test. hostmaster.demobind.test. (
        2026052801 3600 900 604800 86400 )
@   IN  NS  dns1.demobind.test.

11  IN  PTR dns1.demobind.test.
50  IN  PTR mail.demobind.test.
80  IN  PTR www.demobind.test.
101 IN  PTR cl01.demobind.test.
```

---

### 2.3 Simulación paso a paso: despliegue, validación y actividades de Moodle

#### Paso 1 — Desplegar y validar la configuración
```bash
cd ~/dnslab-main
./lab.sh deploy 1

# Comprobar que la configuración y las dos zonas no tienen errores de sintaxis
docker exec clab-bind9-fase1-dns1 named-checkconf /etc/bind/named.conf
docker exec clab-bind9-fase1-dns1 named-checkzone demobind.test /etc/bind/zones/db.demobind.test
docker exec clab-bind9-fase1-dns1 named-checkzone 50.25.10.in-addr.arpa /etc/bind/zones/db.10.25.50
docker exec clab-bind9-fase1-dns1 rndc zonestatus demobind.test
```
- `named-checkconf` no imprime nada (silencio = correcto).
- Ambos `named-checkzone` devuelven `loaded serial 2026052801` y **`OK`**.
- Para vigilar las consultas en directo o errores: `./lab.sh logs dns1` (`query.log`) y `./lab.sh errors dns1` (`error.log`).

#### Paso 2 — Qué pide el enunciado (las 4 actividades) y sus respuestas explicadas
Entramos en el cliente (`./lab.sh shell cl01`) y ejecutamos las 4 pruebas:

1. **Actividad 1 — Resolució Directa:**
   - *Pide:* ejecutar `dig www.demobind.test` y `dig mail.demobind.test`. ¿Qué IP devuelve cada uno y qué significa el flag `aa`?
   - *Resultado y explicación:*
     - `www.demobind.test` → **`10.25.50.80`** (`status: NOERROR`, `flags: qr aa rd ra`, `SERVER: 10.25.50.11#53`). Además, en `AUTHORITY SECTION` sale `dns1.demobind.test.` y en `ADDITIONAL SECTION` su IP `10.25.50.11`.
     - `mail.demobind.test` → **`10.25.50.50`**.
     - **Flag `aa` (*Authoritative Answer*):** confirma que la respuesta viene directamente de un servidor **autoritativo** (dueño oficial de la zona `demobind.test`), no de una caché de terceros.

2. **Actividad 2 — Resolució Inversa:**
   - *Pide:* ejecutar `dig -x 10.25.50.80`. ¿Qué FQDN devuelve y por qué `10.25.50.0/24` se escribe `50.25.10.in-addr.arpa`?
   - *Resultado y explicación:*
     - Devuelve `80.50.25.10.in-addr.arpa. 86400 IN PTR www.demobind.test.` → el FQDN es **`www.demobind.test.`**.
     - **Por qué va invertido:** porque el árbol DNS va de lo más concreto (izquierda) a lo más general (derecha), justo al revés que una dirección IP. Invertir los octetos de red permite delegar redes jerárquicamente bajo el dominio especial `in-addr.arpa`.

3. **Actividad 3 — Registres Específics (`NS`, `SOA` y `MX`):**
   - *Pide:* ejecutar `dig demobind.test NS` y `dig demobind.test SOA` (indicar servidor autoritativo, Serial y email de contacto).
   - *Resultado y explicación:*
     - `dig demobind.test NS` → **`dns1.demobind.test.`** (es el único servidor autoritativo en Fase 1).
     - `dig demobind.test SOA` → `dns1.demobind.test. hostmaster.demobind.test. 2026052801 3600 900 604800 86400`.
       - **Serial:** **`2026052801`**.
       - **Correo del administrador:** **`hostmaster@demobind.test`** (el primer punto sustituye a la `@`).
     - *(Extra)* `dig demobind.test MX` → devuelve `10 mail.demobind.test.` y en `ADDITIONAL SECTION` su IP `10.25.50.50`.
     - *(Extra)* `dig demobind.test AXFR` → en Fase 1 **funciona y muestra toda la zona entera**, porque todavía no se ha puesto `allow-transfer`.

4. **Actividad 4 — `nslookup` interactivo:**
   - *Pide:* entrar en `nslookup`, introducir un nombre inexistente (o un carácter inválido) para ver qué error devuelve, y explicar cómo cambiar el tipo de consulta a `MX`.
   - *Resultado y explicación:*
     - Al consultar un nombre que no existe (como `nomexisteix.demobind.test`) devuelve **`NXDOMAIN`** (`server can't find ...: NXDOMAIN`), que significa que el nombre de dominio no existe en la zona.
     - Para cambiar el tipo de registro dentro de `nslookup` interactivo se usa **`set type=MX`** (y luego escribes `demobind.test`, devolviendo `mail exchanger = 10 mail.demobind.test.`). Para fijar el servidor manualmente se usa `server 10.25.50.11`.

---

## 3. Práctica Fase 2 — DNS Primari i Secundari (Ra1. Activitat 1)

### 3.1 Explicación profunda de la práctica
En esta fase desplegamos el entorno con `./lab.sh deploy 2`. Ahora tenemos **dos servidores DNS** trabajando en pareja:
- **`dns1` (`10.25.50.11`) — Primario (`master`):** tiene los ficheros de zona originales en `/etc/bind/zones/`. Es el **único** servidor donde editamos registros.
- **`dns2` (`10.25.50.12`) — Secundario (`slave`):** no tiene ficheros escritos a mano; descarga automáticamente una copia desde `dns1` y la guarda en `/var/cache/bind/`. Si `dns1` cae, `dns2` sigue respondiendo exactamente igual y **también es autoritativo** (flag `aa`).

```mermaid
flowchart LR
    cl01["cl01 (10.25.50.101) — Cliente"] -->|dig @10.25.50.11| dns1["dns1 (10.25.50.11) — Primario"]
    cl01 -->|dig @10.25.50.12| dns2["dns2 (10.25.50.12) — Secundario"]
    dns1 -->|"NOTIFY + transferencia AXFR/IXFR"| dns2
```

**La idea central de toda la Fase 2:** cada vez que cambias algo en `dns1`, debes **subir el número `Serial`** del registro `SOA` y ejecutar `rndc reload`. Al hacerlo, `dns1` manda un aviso **`NOTIFY`** a `dns2`; `dns2` comprueba el `Serial`, ve que es mayor que el suyo, y descarga los cambios por TCP 53.

*(En el enunciado se pide cambiar el hostname de la máquina Isard con `sudo hostnamectl set-hostname bohao` para que aparezca el nombre del alumno en todas las capturas; aquí usaremos `bohao` donde el enunciado pone `NOM`.)*

---

### 3.2 Ejercicio 1: Simulació d'un Canvi de Zona (`demobind.test`)

#### Qué pide el enunciado
Modificar la zona ya existente `demobind.test` en el servidor primario (`dns1`) para:
1. Añadir un nuevo registro `A`: `test IN A 10.25.50.99`.
2. Añadir un alias (`CNAME`): `web-bohao` apuntando a `www.demobind.test.`.
3. Incrementar el `Serial` (por ejemplo, a `2026052803`).
4. Recargar la zona en `dns1` con `rndc reload demobind.test`.
5. Comprobar desde `cl01` que el **secundario (`dns2`)** ya conoce el nuevo host (`dig @10.25.50.12 test.demobind.test`).

#### Cómo se desarrolla paso a paso (explicado)

**Paso 1 — Editar el fichero de zona en `dns1` (desde el host):**
Abrimos `~/dnslab-main/fase2-secondary/configs/dns1/zones/db.demobind.test` y hacemos dos cosas:
- En el bloque `SOA`, subimos el primer número (el `Serial`) de `2026052802` a **`2026052803`**. Si no lo subiéramos, `dns1` sí tendría los cambios pero `dns2` los ignoraría.
- Al final del archivo añadimos los dos registros:
  ```dns
  test        IN  A       10.25.50.99
  web-bohao   IN  CNAME   www.demobind.test.
  ```
  *¿Por qué `web-bohao` va sin punto y `www.demobind.test.` sí lleva punto?* Porque `web-bohao` es un nombre corto dentro de `demobind.test` (BIND le pegará `.demobind.test.` detrás). En cambio, `www.demobind.test.` ya es un nombre completo: si olvidáramos el punto final, BIND entendería `www.demobind.test.demobind.test.` y el alias estaría roto.

**Paso 2 — Recargar la zona en `dns1`:**
```bash
docker exec clab-bind9-fase2-dns1 rndc reload demobind.test
```
Usamos **`rndc reload <zona>`** porque hemos editado un fichero de zona que ya existía. Esto hace que `dns1` lea el archivo nuevo en memoria y envíe un mensaje `NOTIFY` a `dns2`.

#### Resultados esperados y explicación
Desde `cl01` lanzamos:
```bash
docker exec clab-bind9-fase2-cl01 dig @10.25.50.12 test.demobind.test
docker exec clab-bind9-fase2-cl01 dig @10.25.50.12 web-bohao.demobind.test
```
- **Qué debe salir:**
  - Para `test.demobind.test`: `status: NOERROR`, flag **`aa`**, y en `ANSWER SECTION` la IP **`10.25.50.99`**.
  - Para `web-bohao.demobind.test`: en `ANSWER SECTION` salen dos líneas: primero el `CNAME` (`web-bohao.demobind.test. -> www.demobind.test.`) y justo debajo el registro `A` de `www.demobind.test.`.
- **Por qué ocurre esto:** aunque **nunca tocamos `dns2`**, al subir el `Serial` y recargar `dns1`, se disparó la transferencia de zona (`NOTIFY` → `AXFR`/`IXFR`). Y sale el flag **`aa`** porque `dns2`, aunque es secundario, es **autoritativo** de `demobind.test`.

---

### 3.3 Ejercicio 2: Nova Zona amb Primari i Secundari (`bohao.test`)

#### Qué pide el enunciado
Crear una **zona nueva desde cero** llamada `bohao.test` usando los mismos servidores (`dns1` como primario y `dns2` como secundario):
- En `dns1`: declarar `bohao.test` como `master`, permitir transferencias **solo a `dns2`** (`10.25.50.12`) y activar `notify` hacia `dns2`.
- En `dns2`: declarar `bohao.test` como `slave` con `dns1` (`10.25.50.11`) como `master`.
- Crear el fichero de zona directa `db.bohao.test` con:
  - Serial `2026111201`.
  - 2 `NS`: `dns5.bohao.test.` y `dns6.bohao.test.`.
  - 1 `MX`: apuntando a `mail-bohao.bohao.test.`.
  - 4 registros `A`: `dns5` (`.111`), `dns6` (`.112`), `mail-bohao` (`.150`) y `www-bohao` (`.180`).
  - 1 alias `CNAME`: `bohao IN CNAME www-bohao.bohao.test.`.
- En la **zona inversa** (`50.25.10.in-addr.arpa`): añadir los 4 registros `PTR` para `.111`, `.112`, `.150` y `.180`, e incrementar su `Serial`.
- Aplicar los cambios con `rndc reconfig` (en `dns1` y `dns2`) y `rndc reload` (para la zona inversa en `dns1`).
- Hacer 4 pruebas desde `cl01` (directa en ambos servidores, `NS`/`MX`, `CNAME` + inversa, y un cambio de IP de `.180` a `.181` comprobando que se propaga a `dns2`).

#### Cómo se desarrolla paso a paso (explicado)

**Paso 1 — Declarar la zona nueva en `dns1` (`named.conf.local`):**
En `~/dnslab-main/fase2-secondary/configs/dns1/named.conf.local` añadimos:
```c
zone "bohao.test" {
    type master;
    file "/etc/bind/zones/db.bohao.test";
    allow-transfer { 10.25.50.12; };
    notify yes;
    also-notify { 10.25.50.12; };
};
```
- `allow-transfer { 10.25.50.12; };` → solo `dns2` tiene permiso para copiarse esta zona.
- **¿Por qué hace falta `also-notify { 10.25.50.12; };`?** Porque por defecto BIND manda los avisos `NOTIFY` a los servidores escritos en los registros `NS` de la zona. En este ejercicio los `NS` son `dns5` (`.111`) y `dns6` (`.112`), que son IPs **ficticias** que no existen en el laboratorio. Sin `also-notify`, `dns1` intentaría avisar a `.111`/`.112` y **`dns2` (`.12`) no recibiría el aviso inmediato** cuando hagamos cambios.

**Paso 2 — Crear el fichero de zona directa `db.bohao.test` en `dns1`:**
En `~/dnslab-main/fase2-secondary/configs/dns1/zones/db.bohao.test`:
```dns
$TTL 86400
@   IN  SOA     dns5.bohao.test. admin.bohao.test. (
                2026111201 ; Serial
                3600       ; Refresh
                1800       ; Retry
                604800     ; Expire
                86400 )    ; Negative TTL

@           IN  NS      dns5.bohao.test.
@           IN  NS      dns6.bohao.test.
@           IN  MX  10  mail-bohao.bohao.test.

dns5        IN  A       10.25.50.111
dns6        IN  A       10.25.50.112
mail-bohao  IN  A       10.25.50.150
www-bohao   IN  A       10.25.50.180

bohao       IN  CNAME   www-bohao.bohao.test.
```
- Validamos con `docker exec clab-bind9-fase2-dns1 named-checkzone bohao.test /etc/bind/zones/db.bohao.test` → debe responder **`OK`**.
- Fíjate: `dns5` y `dns6` aparecen como `NS` y **tienen sus registros `A` debajo** (si faltara alguno, `named-checkzone` daría error). El `MX` lleva prioridad `10`. Y `bohao` es un `CNAME` (para `bohao.bohao.test`, no para `@`) con punto final en el destino.

**Paso 3 — Actualizar la zona inversa `50.25.10.in-addr.arpa` en `dns1`:**
En `~/dnslab-main/fase2-secondary/configs/dns1/zones/db.10.25.50`, subimos el `Serial` del `SOA` de esta zona y añadimos al final los 4 `PTR` (usando solo el último octeto y poniendo punto final en el nombre):
```dns
111 IN  PTR dns5.bohao.test.
112 IN  PTR dns6.bohao.test.
150 IN  PTR mail-bohao.bohao.test.
180 IN  PTR www-bohao.bohao.test.
```
Validamos con `named-checkzone 50.25.10.in-addr.arpa /etc/bind/zones/db.10.25.50`.

**Paso 4 — Declarar la zona como secundaria en `dns2` (`named.conf.local`):**
En `~/dnslab-main/fase2-secondary/configs/dns2/named.conf.local`:
```c
zone "bohao.test" {
    type slave;
    file "/var/cache/bind/db.bohao.test";
    masters { 10.25.50.11; };
};
```
Validamos ambos servidores con `named-checkconf` (si no imprime nada, está perfecto).

**Paso 5 — Aplicar los cambios con `rndc`:**
```bash
docker exec clab-bind9-fase2-dns1 rndc reconfig
docker exec clab-bind9-fase2-dns1 rndc reload 50.25.10.in-addr.arpa
docker exec clab-bind9-fase2-dns2 rndc reconfig
```
- **¿Por qué `rndc reconfig` y no `rndc reload bohao.test`?** Porque `bohao.test` es una **zona nueva** que BIND todavía no conocía; `rndc reconfig` le hace leer `named.conf.local` y cargar las zonas nuevas. En cambio, la inversa (`50.25.10.in-addr.arpa`) ya existía y solo hemos editado su archivo `db.10.25.50`, así que para ella hace falta `rndc reload`.

#### Resultados esperados y explicación
Como los hosts de `bohao.test` son ficticios y queremos probar cada servidor por separado, hacemos las consultas desde `cl01` indicando `@IP`:

1. **Prueba 1 — Directa en primario y secundario:**
   `dig @10.25.50.11 www-bohao.bohao.test` y `dig @10.25.50.12 www-bohao.bohao.test`
   - **Resultado:** ambos devuelven `10.25.50.180` con `status: NOERROR` y flag **`aa`**. Que `dns2` (`.12`) responda con `aa` demuestra que la transferencia inicial de la zona nueva ha funcionado y que el secundario es autoritativo.
2. **Prueba 2 — `NS` y `MX` en `dns2`:**
   `dig @10.25.50.12 bohao.test NS` → devuelve `dns5.bohao.test.` y `dns6.bohao.test.`.
   `dig @10.25.50.12 bohao.test MX` → devuelve `10 mail-bohao.bohao.test.`.
3. **Prueba 3 — Alias `CNAME` y resolución inversa (`PTR`) en `dns2`:**
   - `dig @10.25.50.12 bohao.bohao.test` → devuelve primero `bohao.bohao.test. CNAME www-bohao.bohao.test.` y debajo `www-bohao.bohao.test. A 10.25.50.180`.
   - `dig @10.25.50.12 -x 10.25.50.180` → pregunta internamente por `180.50.25.10.in-addr.arpa PTR` y devuelve `www-bohao.bohao.test.`. Esto demuestra que la zona inversa también se replicó correctamente a `dns2` al subir su Serial.
4. **Prueba 4 — Cambio dinámico y propagación:**
   Editamos `db.bohao.test` en `dns1`, cambiamos `www-bohao` de `.180` a **`10.25.50.181`**, subimos el Serial a **`2026111202`** y lanzamos `rndc reload bohao.test` en `dns1`.
   - Al consultar `dig @10.25.50.12 www-bohao.bohao.test` y `dig @10.25.50.12 bohao.bohao.test`, **ambos devuelven `10.25.50.181`**.
   - **Por qué cambia también el alias `bohao` sin haberlo tocado:** porque un `CNAME` apunta al **nombre** (`www-bohao.bohao.test.`), no a la IP. Al cambiar la IP de `www-bohao`, todos los alias que apuntan a él heredan la nueva IP automáticamente.

---

## 4. Práctica Fase 3 — Delegació de Subdomini, ACLs i Registres (Ra1. Activitat 2)

### 4.1 Explicación profunda de la práctica
Desplegamos con `./lab.sh deploy 3`. Ahora el laboratorio simula una empresa dividida en dos departamentos con **4 servidores DNS**:
- **Zona padre `demobind.test`:** gestionada por **`dns1` (`.11`, primario)** y **`dns2` (`.12`, secundario)**. Además, estos dos actúan como **servidores recursivos** para los clientes de la red `10.25.50.0/24` (`cl01`).
- **Subdominio delegado `magatzem.demobind.test`:** gestionado de forma independiente por **`dns3` (`.21`, primario)** y **`dns4` (`.22`, secundario)**. Estos dos son **solo autoritativos** (solo responden sobre `magatzem`, no buscan webs de Internet).

```mermaid
flowchart LR
    cl01["cl01 (10.25.50.101)"] -->|DNS por defecto| dns1
    subgraph Padre["Zona padre: demobind.test"]
        dns1["dns1 (.11) Primario + Recursivo"] -->|AXFR| dns2["dns2 (.12) Secundario + Recursivo"]
    end
    subgraph Hija["Subdominio: magatzem.demobind.test"]
        dns3["dns3 (.21) Primario (Solo autoritativo)"] -->|AXFR| dns4["dns4 (.22) Secundario (Solo autoritativo)"]
    end
    dns1 -->|"Delegación NS"| dns3
```

En la zona padre (`db.demobind.test` en `dns1`), la delegación ya viene preparada con los registros `NS` (`magatzem IN NS dns3.demobind.test.` y `dns4`) y los `A` de `dns3` y `dns4`.

---

### 4.2 Ejercicio 1: Simulació d'un Canvi al Subdomini

#### Qué pide el enunciado
1. Editar `db.magatzem.demobind.test` **solo en `dns3`**: añadir `estanteria IN A 10.25.50.62` y subir el `Serial` (a `2026052802`).
2. Recargar la zona en `dns3`: `docker exec clab-bind9-fase3-dns3 rndc reload magatzem.demobind.test`.
3. Desde `cl01`, ejecutar dos consultas y explicar las respuestas:
   - `dig estanteria.magatzem.demobind.test`
   - `dig @10.25.50.22 estanteria.magatzem.demobind.test`

#### Cómo se desarrolla paso a paso (explicado)
Solo tocamos `~/dnslab-main/fase3-delegation/configs/dns3/zones/db.magatzem.demobind.test`. Subimos el Serial en el SOA a `2026052802`, añadimos `estanteria IN A 10.25.50.62`, validamos con `named-checkzone` y recargamos con `rndc reload magatzem.demobind.test` en `dns3`. **No tocamos ni `dns1` ni `dns4`.**

#### Resultados y respuestas a las preguntas del enunciado
1. **`dig estanteria.magatzem.demobind.test` (sin `@IP`):**
   - **¿Quién ha respondido y qué IP devuelve?** Responde **`dns1` (`10.25.50.11`)**, porque es el DNS por defecto configurado en `/etc/resolv.conf` de `cl01`, y devuelve **`10.25.50.62`**.
   - **¿Cómo lo sabe `dns1` si no lo tocamos?** Porque `dns1` tiene la delegación (`NS`) de `magatzem` apuntando a `dns3`/`dns4`. Hace una consulta recursiva a `dns3`, obtiene `10.25.50.62` y se la entrega a `cl01`. Fíjate en los flags: **NO sale `aa`** (porque `dns1` no es autoritativo de la zona hija), pero sí sale `ra`.
2. **`dig @10.25.50.22 estanteria.magatzem.demobind.test` (directo a `dns4`):**
   - **¿Por qué `dns4` conoce el host nuevo si solo editamos `dns3`?** Porque `dns4` es el **secundario (`slave`)** de `magatzem.demobind.test`. Al subir el `Serial` y recargar `dns3`, este mandó un `NOTIFY` a `dns4`, que vio un `Serial` superior y copió la zona automáticamente (`AXFR`/`IXFR`). Aquí **sí sale el flag `aa`** porque `dns4` es autoritativo del subdominio.

---

### 4.3 Ejercicio 2: ACLs (Llistes de Control d'Accés)

#### Qué pide el enunciado
Asegurar los 4 servidores usando **ACLs** para cumplir 3 reglas:
1. `dns1` y `dns2` solo hacen **recursión** para la red local (`10.25.50.0/24` y `127.0.0.1`).
2. `dns3` y `dns4` **no hacen recursión** para nadie.
3. **Nadie** puede copiar zonas (`AXFR`) desde los secundarios (`dns2` y `dns4`). *(Y desde `dns1` solo puede copiar `dns2`; desde `dns3` solo puede copiar `dns4`.)*
4. Hacer una batería de pruebas desde `cl01` (tanto por la red `10.25.50.x` como por la red de gestión `172.20.20.x`) y justificar cada resultado.

#### Cómo se desarrolla paso a paso (explicado)
Editamos `named.conf.options` (y comprobamos `named.conf.local`) en los 4 servidores. Recuerda la regla clave: **lo que va dentro de `zone { }` manda sobre `options { }`**.

- **`dns1` (`10.25.50.11`) — Primario de padre + Recursivo local:**
  En `named.conf.options` definimos las dos ACLs **arriba del todo** (antes de `options`):
  ```c
  acl "xarxa-local" { 10.25.50.0/24; 127.0.0.1; };
  acl "secundaris"  { 10.25.50.12; };

  options {
      directory "/var/cache/bind";
      listen-on { any; };
      allow-query { any; };
      allow-recursion { xarxa-local; };
      recursion yes;
      allow-transfer { none; };
      dnssec-validation no;
  };
  ```
  Y en `dns1/named.conf.local`, dentro de `zone "demobind.test"` y `zone "50.25.10.in-addr.arpa"`, ponemos `allow-transfer { secundaris; };` (así solo `dns2` puede copiar de `dns1`).

- **`dns2` (`10.25.50.12`) — Secundario de padre + Recursivo local:**
  Igual que `dns1` (`allow-recursion { xarxa-local; }; allow-transfer { none; };`), pero **sin** excepción en sus zonas, así nadie puede hacer `AXFR` desde `dns2`.

- **`dns3` (`10.25.50.21`) — Primario de subdominio (solo autoritativo):**
  En `named.conf.options`: `acl "secundaris" { 10.25.50.22; };` y en `options`: `recursion no; allow-recursion { none; }; allow-transfer { none; }; allow-query { any; };`.
  En `dns3/named.conf.local`, dentro de `zone "magatzem.demobind.test"`: `allow-transfer { secundaris; };` (solo `dns4` puede copiar).

- **`dns4` (`10.25.50.22`) — Secundario de subdominio (solo autoritativo):**
  En `named.conf.options`: `allow-query { any; }; recursion no; allow-recursion { none; }; allow-transfer { none; };`.

Validamos los 4 servidores con `named-checkconf` y aplicamos con `rndc reconfig`.

#### Resultados esperados y justificación de cada prueba

| Prueba | Resultado esperado | Explicación exacta (lo que pide el profesor) |
| :--- | :--- | :--- |
| **1a)** `dig @10.25.50.12 demobind.test AXFR`<br>`dig @10.25.50.22 magatzem.demobind.test AXFR` | **`; Transfer failed.`** | Tanto `dns2` como `dns4` tienen `allow-transfer { none; };`, impidiendo que nadie descargue la zona completa desde los secundarios. |
| **1b)** `dig @10.25.50.21 www.google.com` | **`status: REFUSED`**, sin flag `ra` | `dns3` es solo autoritativo (`recursion no; allow-recursion { none; };`). Al pedirle un dominio externo que no es suyo, rechaza la consulta. |
| **1c)** `dig rodes.magatzem.demobind.test` | **Funciona** (`10.25.50.60`) | La consulta sale de `cl01` (`10.25.50.101`) hacia `dns1`. Como `10.25.50.101` sí está dentro de `xarxa-local`, `dns1` le hace la recursión hacia `dns3` y devuelve la IP. |
| **2)** `docker inspect ... clab-bind9-fase3-dns1` (y `dns2`) | Muestra IPs **`172.20.20.x`** | Sirve para averiguar las IPs de la red de gestión de Docker y simular consultas desde **fuera** de `10.25.50.0/24`. |
| **3a)** `dig @172.20.20.x(dns1) www.google.com`<br>`dig @172.20.20.x(dns2) www.google.com` | **`status: REFUSED`**, sin flag `ra` | Al preguntar a la IP `172.20.20.x`, el paquete sale por la interfaz de gestión de `cl01` (`172.20.20.y`). Como esa red **no está** en `xarxa-local`, `dns1` y `dns2` bloquean la recursión para no actuar como resolutores abiertos. |
| **3b)** `dig @172.20.20.x(dns1) www.demobind.test` | **Sí responde** (con flag `aa`) | Aunque la petición llegue desde fuera (`172.20.20.y`), `www.demobind.test` pertenece a una **zona propia** de `dns1` y tenemos `allow-query { any; };`. Responder por tus propias zonas **no necesita recursión**. |

---

### 4.4 Ejercicio 3: Registres Addicionals (`AAAA`, `CNAME`, `TXT`, `SRV`)

#### Qué pide el enunciado
En la zona `magatzem.demobind.test` (en `dns3`), añadir 5 registros nuevos (usando `bohao` como `NOM`), validar con `named-checkzone`, subir el `Serial` y recargar:
1. Una dirección IPv6 (`AAAA`) para `rodes`.
2. Un alias `botiga-bohao` apuntando a `rodes`.
3. Un alias `intranet-bohao` apuntando a `www.demobind.test` (que está en la **zona padre**).
4. Un registro `TXT` llamado `info-bohao` con tu nombre.
5. Un registro `SRV` para el servicio web (`_http._tcp`, puerto `80`) de `rodes`.

Luego comprobar todos los registros consultando a **`dns4` (`10.25.50.22`)** y responder dos preguntas teóricas.

#### Cómo se desarrolla paso a paso (explicado)
Editamos `~/dnslab-main/fase3-delegation/configs/dns3/zones/db.magatzem.demobind.test`, subimos el `Serial` (de `2026052802` a `2026052803`) y añadimos al final:
```dns
rodes           IN  AAAA    2001:db8::60
botiga-bohao    IN  CNAME   rodes.magatzem.demobind.test.
intranet-bohao  IN  CNAME   www.demobind.test.
info-bohao      IN  TXT     "Bo Hao Zhang"
_http._tcp      IN  SRV     10 0 80 rodes.magatzem.demobind.test.
```
- `rodes` ya tenía un registro `A`, y **sí puede** tener también un `AAAA` (no es un `CNAME`).
- Todos los destinos de `CNAME` y `SRV` acaban en **punto final**.
- El `SRV` tiene `10` (prioridad), `0` (peso), `80` (puerto) y `rodes.magatzem.demobind.test.` (destino con registro `A`/`AAAA`).
- Validamos con `named-checkzone magatzem.demobind.test /etc/bind/zones/db.magatzem.demobind.test` → **`OK`**, y recargamos con `rndc reload magatzem.demobind.test`.

#### Resultados esperados y respuestas a las preguntas del enunciado
Consultamos cada registro a **`dns4` (`10.25.50.22`)** para comprobar además que se ha replicado desde `dns3`:
- `dig @10.25.50.22 rodes.magatzem.demobind.test AAAA` → devuelve `2001:db8::60`.
- `dig @10.25.50.22 botiga-bohao.magatzem.demobind.test` → devuelve el `CNAME` hacia `rodes` **+** la IP `10.25.50.60` (porque `rodes` está en la misma zona de `dns4`).
- `dig @10.25.50.22 intranet-bohao.magatzem.demobind.test` → devuelve **solo el `CNAME`** (`www.demobind.test.`), **sin IP**. ¿Por qué? Porque `www.demobind.test` está en la zona padre (que `dns4` no tiene) y `dns4` tiene la recursión desactivada, así que no puede ir a preguntar a `dns1`.
- `dig @10.25.50.22 info-bohao.magatzem.demobind.test TXT` → devuelve `"Bo Hao Zhang"`.
- `dig @10.25.50.22 _http._tcp.magatzem.demobind.test SRV` → devuelve `10 0 80 rodes.magatzem.demobind.test.` en `ANSWER SECTION` y las IPs `A` y `AAAA` de `rodes` en `ADDITIONAL SECTION`.

**Las dos preguntas teóricas del Ejercicio 3:**
1. **¿Cómo resuelve `cl01` el nombre `intranet-bohao.magatzem.demobind.test` (sin `@IP`, usando `dns1`)?**
   - Paso 1: `cl01` envía la consulta recursiva a su DNS por defecto (`dns1`).
   - Paso 2: `dns1` ve que `magatzem.demobind.test` está delegado y consulta a `dns3`.
   - Paso 3: `dns3` devuelve el `CNAME` indicando que apunta a `www.demobind.test.`.
   - Paso 4: `dns1` mira en **su propia zona padre** (`demobind.test`), encuentra el registro `A` de `www.demobind.test` y devuelve a `cl01` la respuesta completa (`CNAME` + IP).
2. **¿Qué es `;; ADDITIONAL SECTION:` en la consulta del registro `SRV`?**
   - Son registros complementarios que BIND añade automáticamente a la respuesta para ahorrarle al cliente una segunda consulta DNS. Como la `ANSWER SECTION` del `SRV` solo devuelve el nombre del servidor (`rodes.magatzem.demobind.test.`) y el puerto (`80`), BIND adjunta las direcciones IP (`A` y `AAAA`) de `rodes` en `ADDITIONAL SECTION` para que el cliente pueda conectarse directamente.

---

## 5. Guía de examen: los 10 fallos clásicos en configuraciones de BIND9

Como tu examen es tipo test y te pondrán configuraciones realistas (unas bien y otras con trampa), revisa siempre esta lista de **10 puntos** cuando leas un archivo de BIND:

1. **Punto final olvidado en destinos completos:**
   - ❌ `bohao IN CNAME www-bohao.bohao.test` → BIND añade `.bohao.test.` detrás y rompe la resolución (y `named-checkzone` **no** avisa).
   - ❌ `180 IN PTR www-bohao.bohao.test` → igual, le pega `.50.25.10.in-addr.arpa.`.
2. **Serial sin subir (o con 11 dígitos):**
   - Editas `dns1` y recargas sin subir el `Serial` → `dns1` devuelve el dato nuevo, pero **`dns2` sigue con el viejo**.
   - Si el Serial tiene 11 dígitos (`20260528031`) supera el límite de 32 bits y falla. Formato correcto: 10 dígitos (`AAAAMMDDNN`).
3. **Punto y coma `;` olvidado en `named.conf`:**
   - ❌ `masters { 10.25.50.11 };` → falta `;` justo detrás de la IP (`{ 10.25.50.11; };`).
   - También es error usar una `acl` en `options` antes de haberla definido arriba.
4. **Secundario mal configurado (`masters` o ruta `/etc/bind`):**
   - Si `masters` apunta a la IP del propio secundario (`.12`) en vez del primario (`.11`), nunca transfiere → `SERVFAIL`.
   - Si el `file` del secundario apunta a `/etc/bind/zones/...` (solo lectura) en vez de `/var/cache/bind/...`, no puede guardar la copia.
   - Si editas registros en el secundario (`dns2` o `dns4`), el cambio se pierde al sincronizar: **solo se edita en el primario**.
5. **`allow-transfer` bloqueando al secundario o abierto a todos:**
   - Si en la zona del primario pones `allow-transfer { none; };`, el secundario no podrá copiar.
   - Si en `dns2` o `dns4` pones `allow-transfer { any; };`, cualquiera puede hacer `AXFR` y robar la zona.
6. **Resolutor abierto en `dns3`/`dns4` o `dns1`/`dns2`:**
   - Si ves `recursion yes;` con `allow-recursion { any; };`, es un **resolutor abierto** (riesgo de ataque DDoS de amplificación).
   - En `dns3`/`dns4` debe estar `recursion no; allow-recursion { none; };`.
7. **Reglas del `CNAME`, `MX`, `NS` y `SRV`:**
   - ❌ Un mismo nombre con `A` y `CNAME` a la vez (*CNAME and other data* → la zona no carga → `SERVFAIL`).
   - ❌ Un `CNAME` en `@` (ya tiene `SOA` y `NS`).
   - ❌ Un `MX` sin número de prioridad (`@ IN MX mail.dom.`).
   - ❌ Un `NS` dentro de la zona sin registro `A`, o un `SRV`/`MX` apuntando a un `CNAME`.
8. **Zona inversa sin invertir:**
   - ❌ `zone "10.25.50.in-addr.arpa"` → incorrecto. Debe ser **`50.25.10.in-addr.arpa`**.
9. **Delegación rota o incompleta:**
   - Si faltan los registros `magatzem IN NS dns3...` en la zona padre, `dns1` responde `NXDOMAIN` con `aa`.
   - Si el `A` de `dns3` apunta a una IP equivocada (por ejemplo `.12`), es una **delegación coja (*lame*)** → `SERVFAIL`.
10. **Comando `rndc` equivocado o indentación trampa:**
    - Para una **zona nueva** añadida a `named.conf.local` se usa **`rndc reconfig`** (si haces `rndc reload bohao.test` falla porque aún no la conoce). Para cambios en un fichero de zona existente se usa **`rndc reload <zona>`**.
    - Si una línea de un fichero de zona empieza por espacio, **hereda el nombre de la línea anterior** (por ejemplo, un `MX` indentado debajo de `www` queda asignado a `www`, no a `@`).

---

## 6. Tabla rápida de diagnóstico

| Síntoma que ves en `dig` o en el lab | Causa más probable | Cómo se arregla / qué compruebas |
| :--- | :--- | :--- |
| Primario da el dato nuevo, secundario el viejo | `Serial` sin subir o `allow-transfer` mal | Subir `Serial` + `rndc reload ZONA`; comparar `dig @IP ZONA SOA` en ambos |
| Secundario devuelve **`SERVFAIL`** en zona nueva | Transferencia fallida (`masters` mal, `allow-transfer` mal o zona rota en primario) | Revisar `masters`, `allow-transfer` y `named-checkzone` en primario |
| Primario devuelve **`SERVFAIL`** en su propia zona | Error de sintaxis en el fichero de zona (no cargó) | Ejecutar `named-checkzone`, corregir y `rndc reload ZONA` |
| **`NXDOMAIN`** en algo que acabas de crear | Errata, falta punto final, no recargado, falta delegación o caché negativa | `named-checkzone`, `rndc reload`, o `rndc flush` en el recursivo |
| `CNAME` sale en `ANSWER` pero **sin IP** debajo | Falta punto final en destino, o consultas a un servidor sin recursión sobre otra zona | Poner punto final, o consultar vía un servidor recursivo (`dns1`) |
| **`REFUSED`** sin flag `ra` al pedir `google.com` | Tu IP no está en `allow-recursion` o tiene `recursion no;` | Esperado en `dns3`/`dns4` y desde la red de gestión `172.20.20.x` |
| **`; Transfer failed.`** al hacer `AXFR` | Tu IP no está en `allow-transfer` | Esperado desde `cl01` y en `dns2`/`dns4` |
| `ping nombre` funciona pero `dig nombre` da `NXDOMAIN` | El nombre solo está en `/etc/hosts` (`dig` ignora `/etc/hosts`) | Crear el registro en la zona del servidor primario |
