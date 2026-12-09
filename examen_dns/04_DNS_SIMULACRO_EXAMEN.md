# 📝 Simulacro de Examen DNS (40 preguntas tipo test)

> **Instrucciones:** lee primero toda la configuración de los **4 servidores DNS** del enunciado (es un escenario tipo Práctica 3, con partes bien configuradas y **varios errores realistas escondidos**). Responde a cada pregunta y abre su desplegable para comprobar la respuesta al momento.

---

## 📋 ENUNCIADO: Infraestructura DNS de `empresa.test`

Una empresa tiene 2 redes conectadas:
- **Red interna (`xarxa-interna`):** `10.40.20.0/24`
  - `dns1`: `10.40.20.11` (Primario de `empresa.test` e inversa `20.40.10.in-addr.arpa`, con recursión para red interna)
  - `dns2`: `10.40.20.12` (Secundario de `empresa.test` e inversa, con recursión para red interna)
  - `dns3`: `10.40.20.21` (Primario del subdominio delegado `vendes.empresa.test`, solo autoritativo)
  - `dns4`: `10.40.20.22` (Secundario de `vendes.empresa.test`, solo autoritativo)
  - `pc01`: `10.40.20.100` (Cliente interno; su `/etc/resolv.conf` tiene `nameserver 10.40.20.11` y `search empresa.test`)
- **Red externa / de gestión:** `172.30.10.0/24`
  - `pc-externo`: `172.30.10.50` (Dispositivo fuera de `xarxa-interna`; tiene acceso IP hasta los 4 servidores DNS)

A continuación se muestran los ficheros de configuración actuales:

### 1. Configuración de `dns1` (`10.40.20.11`)

**`/etc/bind/named.conf.options`**
```c
acl "xarxa-interna" {
    10.40.20.0/24;
    127.0.0.1;
};

acl "secundaris" {
    10.40.20.12;
};

options {
    directory "/var/cache/bind";
    listen-on { any; };
    allow-query { any; };
    recursion yes;
    allow-recursion { xarxa-interna; };
    allow-transfer { none; };
    forwarders { 8.8.8.8; };
    dnssec-validation no;
};
```

**`/etc/bind/named.conf.local`**
```c
zone "empresa.test" {
    type master;
    file "/etc/bind/zones/db.empresa.test";
    allow-transfer { secundaris; };
    notify yes;
    also-notify { 10.40.20.12; };
};

zone "20.40.10.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.10.40.20";
    allow-transfer { secundaris; };
};
```

**`/etc/bind/zones/db.empresa.test`**
```dns
$TTL 3600
@   IN  SOA dns1.empresa.test. admin.empresa.test. (
        2026120901  ; Serial
        7200        ; Refresh
        1800        ; Retry
        1209600     ; Expire
        300 )       ; Negative TTL

@       IN  NS      dns1.empresa.test.
@       IN  NS      dns2.empresa.test.
@       IN  MX  10  correu1.empresa.test.
@       IN  MX  20  correu2.empresa.test.

dns1    IN  A       10.40.20.11
dns2    IN  A       10.40.20.12
correu1 IN  A       10.40.20.30
correu2 IN  A       10.40.20.31
www     IN  A       10.40.20.80

; Delegación del subdominio vendes.empresa.test
vendes              IN  NS  dns3.vendes.empresa.test.
vendes              IN  NS  dns4.vendes.empresa.test.
dns3.vendes         IN  A   10.40.20.21
dns4.vendes         IN  A   10.40.20.22
```

**`/etc/bind/zones/db.10.40.20`**
```dns
$TTL 3600
@   IN  SOA dns1.empresa.test. admin.empresa.test. (
        2026120901 7200 1800 1209600 300 )
@   IN  NS  dns1.empresa.test.
@   IN  NS  dns2.empresa.test.

11  IN  PTR dns1.empresa.test.
12  IN  PTR dns2.empresa.test.
80  IN  PTR www.empresa.test
```

---

### 2. Configuración de `dns2` (`10.40.20.12`)

**`/etc/bind/named.conf.options`**
```c
acl "xarxa-interna" {
    10.40.20.0/24;
    127.0.0.1;
};

options {
    directory "/var/cache/bind";
    listen-on { any; };
    allow-query { any; };
    recursion yes;
    allow-recursion { xarxa-interna; };
    allow-transfer { none; };
    dnssec-validation no;
};
```

**`/etc/bind/named.conf.local`**
```c
zone "empresa.test" {
    type slave;
    file "/var/cache/bind/db.empresa.test";
    masters { 10.40.20.11; };
};

zone "20.40.10.in-addr.arpa" {
    type slave;
    file "/etc/bind/zones/db.10.40.20";
    masters { 10.40.20.12 };
};
```

---

### 3. Configuración de `dns3` (`10.40.20.21`)

**`/etc/bind/named.conf.options`**
```c
options {
    directory "/var/cache/bind";
    listen-on { any; };
    allow-query { any; };
    recursion no;
    allow-recursion { none; };
    allow-transfer { none; };
    dnssec-validation no;
};

acl "secundaris" {
    10.40.20.22;
};
```

**`/etc/bind/named.conf.local`**
```c
zone "vendes.empresa.test" {
    type master;
    file "/etc/bind/zones/db.vendes.empresa.test";
    allow-transfer { secundaris; };
    notify yes;
    also-notify { 10.40.20.22; };
};
```

**`/etc/bind/zones/db.vendes.empresa.test`**
```dns
$TTL 86400
@   IN  SOA dns3.vendes.empresa.test. soporte.vendes.empresa.test. (
        2026120901  ; Serial
        3600        ; Refresh
        900         ; Retry
        604800      ; Expire
        600 )       ; Negative TTL

@           IN  NS      dns3.vendes.empresa.test.
@           IN  NS      dns4.vendes.empresa.test.

dns3        IN  A       10.40.20.21
dns4        IN  A       10.40.20.22
botiga      IN  A       10.40.20.60
botiga      IN  AAAA    2001:db8:20::60
promo       IN  CNAME   botiga.vendes.empresa.test
portal      IN  CNAME   www.empresa.test.
info        IN  TXT     "Departamento de Ventas"
_https._tcp IN  SRV     5 10 443 botiga.vendes.empresa.test.
```

---

### 4. Configuración de `dns4` (`10.40.20.22`)

**`/etc/bind/named.conf.options`**
```c
options {
    directory "/var/cache/bind";
    listen-on { any; };
    allow-query { any; };
    recursion no;
    allow-recursion { none; };
    allow-transfer { none; };
    dnssec-validation no;
};
```

**`/etc/bind/named.conf.local`**
```c
zone "vendes.empresa.test" {
    type slave;
    file "/var/cache/bind/db.vendes.empresa.test";
    masters { 10.40.20.21; };
};
```

---

## 🧠 PREGUNTAS TIPO TEST (40)

### Bloque A — Interpretación literal de la configuración (1–10)

**1. En el `SOA` de `db.empresa.test`, ¿cuál es el correo electrónico del administrador?**
- a) `dns1@empresa.test`
- b) `admin@empresa.test`
- c) `admin.empresa@test`
- d) `hostmaster@empresa.test`

<details><summary>Ver respuesta</summary>**b)** En `admin.empresa.test.`, el primer punto sustituye a `@` → `admin@empresa.test`.</details>

---

**2. En el `SOA` de `db.empresa.test`, ¿qué indica el valor `7200`?**
- a) El tiempo máximo que el secundario sigue respondiendo si el primario cae
- b) Cada cuántos segundos el secundario reintenta si falla una consulta al primario
- c) Cada cuántos segundos el secundario pregunta al primario si ha cambiado el `Serial`
- d) El tiempo que se guarda en caché una respuesta `NXDOMAIN`

<details><summary>Ver respuesta</summary>**c)** El 2º número del SOA es **Refresh** (`7200` s = 2 h): cada cuánto comprueba el secundario el Serial.</details>

---

**3. En `db.empresa.test`, ¿qué significa el último número del `SOA` (`300`)?**
- a) Que las respuestas normales duran 300 segundos en caché
- b) Que los errores de "nombre no existe" (`NXDOMAIN`) se cachean durante 300 segundos
- c) Que el secundario espera 300 segundos antes de hacer `AXFR`
- d) Que la zona expira a los 300 segundos

<details><summary>Ver respuesta</summary>**b)** El último campo es **Negative TTL** (`300` s): cuánto tiempo se cachean respuestas negativas (`NXDOMAIN`).</details>

---

**4. En `db.empresa.test`, ¿qué pasa si `dns2` pierde la conexión con `dns1` durante 15 días seguidos (más de `1209600` segundos)?**
- a) `dns2` se convierte en primario automáticamente
- b) `dns2` sigue respondiendo para siempre con los últimos datos que tenía
- c) `dns2` deja de servir la zona y responde `SERVFAIL`
- d) `dns2` borra `named.conf.local`

<details><summary>Ver respuesta</summary>**c)** Si pasa el tiempo de **Expire** (`1209600` s = 14 días) sin contactar con el primario, deja de servir la zona (`SERVFAIL`).</details>

---

**5. En `db.empresa.test`, ¿qué servidor recibirá primero los correos enviados a `juan@empresa.test`?**
- a) `correu2.empresa.test.` porque tiene el número mayor (`20`)
- b) `correu1.empresa.test.` porque tiene el número menor (`10`)
- c) Los dos exactamente al 50% siempre
- d) `dns1.empresa.test.` porque es el `SOA`

<details><summary>Ver respuesta</summary>**b)** En `MX`, **menor número = mayor prioridad** (`10` antes que `20`).</details>

---

**6. En `db.vendes.empresa.test`, ¿cuál es la función de `_https._tcp IN SRV 5 10 443 botiga.vendes.empresa.test.`?**
- a) Crear un alias hacia `botiga` en el puerto 80
- b) Indicar que el servicio HTTPS sobre TCP corre en el puerto `443` de `botiga`, con prioridad `5` y peso `10`
- c) Indicar que el servicio HTTPS tiene puerto `10`, prioridad `443` y peso `5`
- d) Asignar una dirección IPv6 al servicio web

<details><summary>Ver respuesta</summary>**b)** Formato `SRV`: `prioridad (5)  peso (10)  puerto (443)  servidor (botiga...)`.</details>

---

**7. ¿Para qué sirven las líneas `dns3.vendes IN A 10.40.20.21` y `dns4.vendes IN A 10.40.20.22` dentro de `db.empresa.test` (la zona padre)?**
- a) Para que `dns1` sea primario de `vendes.empresa.test`
- b) Son *glue records* necesarios para romper el bucle, ya que los nombres `dns3` y `dns4` están dentro del subdominio delegado
- c) Para hacer balanceo de carga web en el subdominio
- d) No sirven para nada y sobran

<details><summary>Ver respuesta</summary>**b)** Como `dns3.vendes.empresa.test.` está *dentro* del subdominio `vendes`, sin sus `A` en el padre nadie sabría su IP antes de entrar (*glue records*).</details>

---

**8. En `dns1/named.conf.options`, ¿qué hace la línea `forwarders { 8.8.8.8; };`?**
- a) Hace que `dns1` copie sus zonas hacia `8.8.8.8`
- b) Cuando `dns1` tenga que resolver un dominio externo que no conoce, se lo reenvía a `8.8.8.8` en lugar de ir desde los servidores raíz
- c) Permite a `8.8.8.8` hacer transferencias `AXFR` de `empresa.test`
- d) Bloquea todas las consultas hacia Internet

<details><summary>Ver respuesta</summary>**b)** `forwarders` reenvía consultas externas que el servidor no conoce a otro DNS (aquí `8.8.8.8`) en vez de ir a la raíz `.`.</details>

---

**9. En `pc01`, si un usuario ejecuta `ping www` (sin escribir `.empresa.test`), ¿por qué funciona?**
- a) Porque BIND9 adivina cualquier palabra suelta
- b) Porque `/etc/resolv.conf` tiene `search empresa.test` y el resolver completa `www` a `www.empresa.test`
- c) Porque `ping` siempre añade `.test` al final
- d) No funciona nunca sin el FQDN completo

<details><summary>Ver respuesta</summary>**b)** La directiva `search empresa.test` en `/etc/resolv.conf` añade el sufijo automáticamente a nombres cortos.</details>

---

**10. En `dns1`, `options` tiene `allow-transfer { none; };`, pero `zone "empresa.test"` tiene `allow-transfer { secundaris; };`. ¿Puede `dns2` (`10.40.20.12`) copiar la zona `empresa.test`?**
- a) No, porque `options` siempre manda sobre `zone`
- b) Sí, porque una directiva dentro de `zone` prevalece sobre la de `options`
- c) Solo si `dns2` usa `IXFR`, nunca `AXFR`
- d) No, porque `secundaris` no está en `xarxa-interna`

<details><summary>Ver respuesta</summary>**b)** Las directivas dentro de `zone { }` **siempre prevalecen** sobre las de `options { }`.</details>

---

### Bloque B — Red, ACLs, `ping` vs `dig` y cliente externo vs interno (11–20)

**11. Desde `pc-externo` (`172.30.10.50`, fuera de `xarxa-interna`), ejecutan `ping www.empresa.test`. Suponiendo que `pc-externo` usa `dns1` (`10.40.20.11`) como DNS, ¿resuelve la IP?**
- a) No, porque `dns1` tiene `allow-recursion` solo para `10.40.20.0/24`
- b) Sí, porque `www.empresa.test` es una zona propia de `dns1` y tiene `allow-query { any; };` (no necesita recursión)
- c) No, porque `ping` no usa DNS
- d) Sí, pero solo si `pc-externo` activa el flag `aa`

<details><summary>Ver respuesta</summary>**b)** Responder por una zona **propia** (`empresa.test`) no usa recursión; depende de `allow-query { any; };`.</details>

---

**12. Desde `pc-externo` (`172.30.10.50`), ejecutan `dig @10.40.20.11 www.google.com`. ¿Qué responde `dns1`?**
- a) Resuelve `www.google.com` usando el forwarder `8.8.8.8`
- b) `status: REFUSED` y sin el flag `ra`, porque `172.30.10.50` está fuera de `xarxa-interna` y la recursión está denegada
- c) `status: NXDOMAIN`
- d) `status: SERVFAIL`

<details><summary>Ver respuesta</summary>**b)** `www.google.com` es externo y requiere recursión. Como `172.30.10.50` no está en `xarxa-interna`, devuelve `REFUSED` sin `ra`.</details>

---

**13. Desde `pc-externo` (`172.30.10.50`), ejecutan `dig @10.40.20.21 botiga.vendes.empresa.test` (directo a `dns3`, que tiene `recursion no;`). ¿Qué ocurre?**
- a) Falla con `REFUSED` porque `dns3` tiene `recursion no;`
- b) Responde `10.40.20.60` con `status: NOERROR` y flag `aa` (sin `ra`), porque es autoritativo de esa zona y `allow-query` es `any`
- c) Responde sin flag `aa`
- d) Devuelve `; Transfer failed.`

<details><summary>Ver respuesta</summary>**b)** Igual que en la 11: es autoritativo de `vendes.empresa.test` y `allow-query` es `any`, así que responde con `aa` (sin `ra`, porque tiene `recursion no;`).</details>

---

**14. Desde `pc-externo` (`172.30.10.50`), intentan hacer `ping botiga.vendes.empresa.test` teniendo configurado `dns3` (`10.40.20.21`) como único DNS. ¿Le resuelve el nombre a IP (suponiendo que `botiga` responde a ICMP)?**
- a) Sí, porque `dns3` es autoritativo de `vendes.empresa.test` y `allow-query { any; };` permite consultar sus propias zonas sin necesidad de recursión
- b) No, porque `ping` siempre exige que el servidor DNS tenga `recursion yes;`
- c) No, porque `dns3` está en `10.40.20.21` y solo responde a `10.40.20.0/24`
- d) No, porque `ping` ignora los servidores autoritativos

<details><summary>Ver respuesta</summary>**a)** Aunque `dns3` tenga `recursion no;`, `botiga.vendes.empresa.test` está en **su propia zona**, así que responde con su IP y el `ping` sí resuelve el nombre.</details>

---

**15. Desde `pc01` (`10.40.20.100`), ejecutan `dig @10.40.20.21 portal.vendes.empresa.test` (directo a `dns3`, sabiendo que `portal` es un `CNAME` hacia `www.empresa.test.`). ¿Qué devuelve `dns3`?**
- a) El `CNAME` + la IP `10.40.20.80`
- b) Solo el `CNAME` (`www.empresa.test.`) sin la IP, porque `dns3` no tiene la zona padre y tiene `recursion no;`
- c) `status: REFUSED`
- d) `status: NXDOMAIN`

<details><summary>Ver respuesta</summary>**b)** `dns3` no conoce `empresa.test` ni puede ir a preguntárselo a `dns1` porque tiene `recursion no;`. Devuelve solo el `CNAME`.</details>

---

**16. Ahora `pc01` (`10.40.20.100`) ejecuta `dig portal.vendes.empresa.test` (sin `@IP`, usando su DNS por defecto `dns1`). ¿Qué devuelve `dns1`?**
- a) Solo el `CNAME`, igual que `dns3`
- b) `status: REFUSED`
- c) El `CNAME` hacia `www.empresa.test.` **y** el registro `A` (`10.40.20.80`), porque `dns1` sigue la delegación a `dns3` y luego resuelve `www.empresa.test` en su propia zona padre
- d) `status: SERVFAIL`

<details><summary>Ver respuesta</summary>**c)** `dns1` sigue la delegación a `dns3` (obtiene el `CNAME` a `www.empresa.test.`) y luego resuelve `www.empresa.test` en su propia zona padre (`10.40.20.80`).</details>

---

**17. En `pc01`, alguien añade `10.40.20.99 prueba.empresa.test` en `/etc/hosts` (sin tocar `dns1`). ¿Qué pasará al ejecutar `ping prueba.empresa.test` y `dig prueba.empresa.test`?**
- a) Ambos devuelven `10.40.20.99`
- b) Ambos dan error porque no está en `dns1`
- c) `ping` resuelve a `10.40.20.99` (lee `/etc/hosts`), pero `dig` devuelve `NXDOMAIN` (ignora `/etc/hosts`)
- d) `dig` devuelve `10.40.20.99` y `ping` falla

<details><summary>Ver respuesta</summary>**c)** `ping` usa el resolver del sistema (mira `/etc/hosts` primero); `dig` ignora `/etc/hosts` y consulta solo al DNS.</details>

---

**18. Desde `pc01` (`10.40.20.100`), ejecutan `dig @10.40.20.12 empresa.test AXFR`. ¿Qué salida se obtiene?**
- a) Toda la lista de registros de `empresa.test`
- b) `; Transfer failed.`, porque `dns2` tiene `allow-transfer { none; };`
- c) `status: NXDOMAIN`
- d) `10.40.20.11`

<details><summary>Ver respuesta</summary>**b)** `dns2` tiene `allow-transfer { none; };`, por lo que rechaza transferencias `AXFR` desde cualquier cliente (`; Transfer failed.`).</details>

---

**19. Si `dns1` tuviera `allow-recursion { any; };` en lugar de `xarxa-interna`, ¿qué riesgo de seguridad tendría?**
- a) Que cualquiera podría borrar registros del fichero `db.empresa.test`
- b) Se convertiría en un **resolutor abierto**, explotable en ataques DDoS de amplificación DNS
- c) Que `dns2` no podría transferir la zona
- d) Ninguno, es la configuración recomendada en producción

<details><summary>Ver respuesta</summary>**b)** Un servidor que hace recursión para todo Internet es un **resolutor abierto**, usado para ataques DDoS de amplificación.</details>

---

**20. Si `pc01` ejecuta `dig @10.40.20.11 botiga.vendes.empresa.test` (preguntando a `dns1` por un host del subdominio delegado), ¿saldrá el flag `aa` en la respuesta?**
- a) Sí, porque `dns1` es el jefe del dominio `empresa.test`
- b) No, porque `dns1` no es autoritativo de la zona hija `vendes.empresa.test`; solo ha consultado a `dns3`/`dns4`
- c) Sí, siempre que el TTL sea mayor que 0
- d) No, porque `dns1` tiene `recursion yes;`

<details><summary>Ver respuesta</summary>**b)** `dns1` no es autoritativo del subdominio delegado `vendes.empresa.test`: responde por recursión, sin flag `aa`.</details>

---

### Bloque C — Caza de errores escondidos en la configuración (21–30)

**21. Mira la configuración de `dns3/named.conf.options`. ¿Qué error grave tiene?**
- a) Falta `forwarders`
- b) La `acl "secundaris"` está declarada **después** de `options` (y además `named.conf.local` intenta usarla); las ACL deben declararse **antes** de usarse
- c) `recursion no;` no puede ir junto a `allow-query { any; };`
- d) `directory "/var/cache/bind";` está prohibido en un primario

<details><summary>Ver respuesta</summary>**b)** En `dns3/named.conf.options`, `acl "secundaris"` está al final del archivo, pero se usa antes en `named.conf.local` (además, debe declararse arriba de `options`).</details>

---

**22. Mira `dns2/named.conf.local` en la zona `"20.40.10.in-addr.arpa"`. ¿Cuántos errores tiene ese bloque?**
```c
zone "20.40.10.in-addr.arpa" {
    type slave;
    file "/etc/bind/zones/db.10.40.20";
    masters { 10.40.20.12 };
};
```
- a) Ninguno, está perfecto
- b) Uno: solo falta el punto y coma tras `10.40.20.12`
- c) Tres: `file` apunta a `/etc/bind/zones/` (en lugar de `/var/cache/bind/`), `masters` apunta a `10.40.20.12` (sí mismo en vez de `.11`), y falta `;` tras `10.40.20.12`
- d) Dos: el nombre de la zona inversa debe ser `10.40.20.in-addr.arpa` y falta `also-notify`

<details><summary>Ver respuesta</summary>**c)** Tres fallos: ruta `/etc/bind/zones/` (solo lectura en el lab, debe ser `/var/cache/bind/`), `masters` apunta a sí mismo (`.12` en vez de `.11`) y falta `;` tras `10.40.20.12`.</details>

---

**23. Mira `db.10.40.20` (zona inversa en `dns1`). ¿Qué problema hay en la última línea (`80 IN PTR www.empresa.test`)?**
- a) Falta el punto final: BIND lo interpretará como `www.empresa.test.20.40.10.in-addr.arpa.`
- b) El `80` debería escribirse como `10.40.20.80`
- c) Debería ser `IN A` en lugar de `IN PTR`
- d) El `Serial` es demasiado pequeño

<details><summary>Ver respuesta</summary>**a)** Falta el punto final en `www.empresa.test.`. Sin él, BIND añade el origen de la zona inversa detrás.</details>

---

**24. Si ejecutas `named-checkzone 20.40.10.in-addr.arpa /etc/bind/zones/db.10.40.20` con ese error del punto final en `www.empresa.test`, ¿qué dirá el comando?**
- a) Error fatal: syntax error near `www.empresa.test`
- b) Dirá **`OK`**, porque sintácticamente es válido aunque lógicamente esté mal
- c) Error: `CNAME and other data`
- d) Error: `NS has no address records`

<details><summary>Ver respuesta</summary>**b)** `named-checkzone` solo revisa sintaxis; un nombre completo sin punto final es sintácticamente válido aunque apunte a un nombre erróneo.</details>

---

**25. Mira `db.vendes.empresa.test` en `dns3`: `promo IN CNAME botiga.vendes.empresa.test`. ¿Qué pasará cuando `pc01` consulte `dig promo.vendes.empresa.test`?**
- a) Resolverá a `10.40.20.60` sin problemas
- b) Devolverá un `CNAME` apuntando a `botiga.vendes.empresa.test.vendes.empresa.test.`, que no existe (`NXDOMAIN` para el destino)
- c) `dns3` se negará a arrancar
- d) Devolverá la IP `10.40.20.21`

<details><summary>Ver respuesta</summary>**b)** Falta el punto final en `botiga.vendes.empresa.test`: BIND le pega `.vendes.empresa.test.` detrás y duplica el subdominio.</details>

---

**26. En `db.vendes.empresa.test`, si un alumno añadiera además la línea `botiga IN CNAME tienda.vendes.empresa.test.` debajo de `botiga IN A 10.40.20.60`, ¿qué ocurriría al validar con `named-checkzone`?**
- a) Funciona como balanceo de carga
- b) Error **CNAME and other data** (un nombre con `CNAME` no puede tener otros registros como `A` o `AAAA`) y la zona **no cargará** (`SERVFAIL`)
- c) Solo ignorará el `CNAME` y usará el `A`
- d) Lo aceptará si el `Serial` sube en 1

<details><summary>Ver respuesta</summary>**b)** Un nombre con `CNAME` no puede convivir con ningún otro registro (`A`, `AAAA`, `TXT`...). `named-checkzone` da error y la zona no carga.</details>

---

**27. En `db.vendes.empresa.test`, si alguien cambiara `botiga IN A 10.40.20.60` a `10.40.20.65`, ejecutara `rndc reload vendes.empresa.test` en `dns3`, pero **olvidara subir el Serial** (`2026120901`), ¿qué responderían `dns3` y `dns4`?**
- a) Ambos responderían `10.40.20.65`
- b) Ambos seguirían respondiendo `10.40.20.60`
- c) `dns3` respondería `10.40.20.65`, pero `dns4` seguiría respondiendo `10.40.20.60`
- d) `dns4` respondería `10.40.20.65` y `dns3` `10.40.20.60`

<details><summary>Ver respuesta</summary>**c)** Si no sube el `Serial`, tras `rndc reload` el primario (`dns3`) sí sirve el dato nuevo, pero `dns4` no detecta cambio y conserva el viejo.</details>

---

**28. ¿Por qué `dns1` sí puede tener en `db.empresa.test` `dns3.vendes IN A 10.40.20.21` además de `vendes IN NS dns3.vendes.empresa.test.` sin chocar con la regla de exclusividad del `CNAME`?**
- a) Porque ni `NS` ni `A` son `CNAME`; el único registro exclusivo que no puede convivir con otros es el `CNAME`
- b) Porque en la zona padre no aplican las reglas de BIND
- c) Porque `dns3.vendes` lleva punto final
- d) Es un error y `named-checkzone` fallará

<details><summary>Ver respuesta</summary>**a)** La regla de exclusividad solo afecta al `CNAME`. Los registros `A`, `AAAA`, `NS`, `MX`, `TXT` pueden convivir perfectamente según el caso.</details>

---

**29. Si en `db.empresa.test` alguien escribiera:**
```dns
www     IN  A   10.40.20.80
        IN  TXT "web principal"
```
**¿A qué nombre queda asociado el registro `TXT`?**
- a) Al dominio raíz `@` (`empresa.test.`)
- b) A `www.empresa.test.`, porque una línea que empieza por espacio hereda el nombre de la línea anterior
- c) A ningún nombre (error de sintaxis)
- d) A `dns1.empresa.test.`

<details><summary>Ver respuesta</summary>**b)** Una línea indentada (empezando por espacio/tabulador) en un fichero de zona hereda el nombre de la línea inmediatamente superior (`www`).</details>

---

**30. Si un alumno edita `db.vendes.empresa.test` directamente dentro de `dns4` para añadir `caja IN A 10.40.20.70`, ¿qué pasará?**
- a) Se sincronizará automáticamente hacia `dns3`
- b) Es incorrecto: `dns4` es secundario (solo lectura) y el cambio se perderá o sobrescribirá en la siguiente transferencia desde `dns3`
- c) Funcionará en `dns4` para siempre
- d) `dns1` lo copiará al instante

<details><summary>Ver respuesta</summary>**b)** Nunca se edita un servidor secundario (`dns4`); sus copias se sobrescriben al sincronizar con el primario (`dns3`).</details>

---

### Bloque D — Comandos, salidas de `dig` y diagnóstico (31–40)

**31. Añades una zona nueva `"rrhh.empresa.test"` en `dns1/named.conf.local` y en `dns2/named.conf.local`. ¿Qué comando debes ejecutar en ambos servidores para que la carguen?**
- a) `rndc reload rrhh.empresa.test`
- b) `rndc reconfig`
- c) `rndc flush`
- d) `named-checkzone`

<details><summary>Ver respuesta</summary>**b)** Para zonas **nuevas** (o cambios en `named.conf`) se usa `rndc reconfig`. `rndc reload <zona>` falla si la zona aún no estaba cargada.</details>

---

**32. ¿Qué comando comprueba si `named.conf.options` y `named.conf.local` tienen algún error de sintaxis (como un `;` olvidado)?**
- a) `named-checkzone`
- b) `named-checkconf` (si no devuelve nada, está correcto)
- c) `rndc status`
- d) `dig +trace`

<details><summary>Ver respuesta</summary>**b)** `named-checkconf` revisa todos los `named.conf*`; si no imprime nada, no hay errores de sintaxis.</details>

---

**33. ¿Qué devuelve `dig @10.40.20.22 _https._tcp.vendes.empresa.test SRV` en su `ADDITIONAL SECTION`?**
- a) El registro `SOA` de `vendes.empresa.test`
- b) Los registros `A` y `AAAA` de `botiga.vendes.empresa.test.` (`10.40.20.60` y `2001:db8:20::60`) para ahorrar una segunda consulta al cliente
- c) El registro `MX` de `empresa.test`
- d) Nada, `ADDITIONAL SECTION` siempre va vacía en consultas `SRV`

<details><summary>Ver respuesta</summary>**b)** BIND añade automáticamente las IPs (`A` y `AAAA`) del servidor destino del `SRV` en `ADDITIONAL SECTION` para evitar otra consulta.</details>

---

**34. Si `pc01` consulta `dig @10.40.20.11 nuevo.vendes.empresa.test` ANTES de que exista ese registro (obteniendo `NXDOMAIN`), luego el admin crea `nuevo` en `dns3` y recarga `dns3`, pero `pc01` sigue viendo `NXDOMAIN` durante unos minutos. ¿Por qué y cómo se arregla al instante?**
- a) Por la caché negativa en `dns1` (dura lo que marca el último valor del `SOA` de `vendes`: `600` s); se arregla con `rndc flush` en `dns1`
- b) Porque `dns3` necesita reiniciarse por completo
- c) Porque `dig` cachea respuestas en `/etc/hosts`
- d) Porque falta un registro `PTR`

<details><summary>Ver respuesta</summary>**a)** Es **caché negativa** (guardada durante el `Negative TTL` del SOA, `600` s). Se limpia al instante con `rndc flush` en `dns1`.</details>

---

**35. ¿Qué significa ver `status: SERVFAIL` al consultar `dig @10.40.20.22 botiga.vendes.empresa.test`?**
- a) Que `botiga` no existe en la zona
- b) Que `dns4` tiene la recursión desactivada
- c) Que `dns4` ha fallado al intentar servir la zona (por ejemplo, nunca pudo transferirla desde `dns3` por un error de `acl` o `Expire`)
- d) Que la consulta ha sido un éxito

<details><summary>Ver respuesta</summary>**c)** `SERVFAIL` significa fallo interno del servidor al intentar servir la zona (zona sin cargar, transferencia fallida o expirada).</details>

---

**36. ¿Cómo compruebas rápidamente desde `cl01`/`pc01` si `dns1` y `dns2` tienen exactamente el mismo número de `Serial` para `empresa.test`?**
- a) `dig @10.40.20.11 empresa.test SOA +short` y `dig @10.40.20.12 empresa.test SOA +short`
- b) `ping 10.40.20.11` y `ping 10.40.20.12`
- c) `dig empresa.test MX`
- d) `rndc flush`

<details><summary>Ver respuesta</summary>**a)** El `Serial` está dentro del registro `SOA`, así que `dig @IP zona SOA +short` permite comparar ambos al momento.</details>

---

**37. En `dig @10.40.20.12 www.empresa.test`, aparecen `flags: qr aa rd ra`. ¿Qué significa `aa`?**
- a) Que la respuesta viene de caché
- b) Que `dns2` es un servidor **autoritativo** de `empresa.test` (aunque sea secundario)
- c) Que la petición fue rechazada por una ACL
- d) Que se usó TCP en lugar de UDP

<details><summary>Ver respuesta</summary>**b)** `aa` (*Authoritative Answer*) indica que el servidor es dueño oficial de esa zona; tanto primarios como secundarios responden con `aa`.</details>

---

**38. ¿Por qué en `dns1` (`db.10.40.20`) la línea `11 IN PTR dns1.empresa.test.` tiene solo `11` a la izquierda?**
- a) Porque el nombre de la zona es `20.40.10.in-addr.arpa`, así que BIND completa `11` como `11.20.40.10.in-addr.arpa.`
- b) Porque es un código de prioridad como el `MX`
- c) Porque `11` es el puerto de `dns1`
- d) Porque falta el punto detrás de `11`

<details><summary>Ver respuesta</summary>**a)** En `20.40.10.in-addr.arpa`, escribir `11` sin punto equivale a `11.20.40.10.in-addr.arpa.`.</details>

---

**39. ¿Qué comando usarías desde `pc01` para hacer una consulta inversa de `10.40.20.11` hacia `dns1`?**
- a) `dig @10.40.20.11 10.40.20.11 PTR`
- b) `dig @10.40.20.11 -x 10.40.20.11`
- c) `dig @10.40.20.11 10.40.20.11 -reverse`
- d) `nslookup -axfr 10.40.20.11`

<details><summary>Ver respuesta</summary>**b)** `dig -x <IP>` construye automáticamente la consulta `PTR` inversa.</details>

---

**40. Si en `dns1` quieres cambiar la IP de `www.empresa.test` de `.80` a `.90` sin que los usuarios vean la IP vieja durante horas, ¿qué haces con el `$TTL`?**
- a) Subirlo a `604800` justo antes del cambio
- b) Bajarlo (por ejemplo a `300`) al menos 24 horas antes del cambio, hacer el cambio cuando caduque el TTL antiguo, y luego volver a subirlo
- c) Borrar el `$TTL` del archivo
- d) Cambiar el `Expire` del `SOA` a `0`

<details><summary>Ver respuesta</summary>**b)** Se baja el `TTL` al menos 24 h antes para que las cachés de Internet caduquen rápido el día del cambio, y luego se vuelve a subir.</details>
