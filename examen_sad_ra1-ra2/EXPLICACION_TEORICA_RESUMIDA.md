# Explicación Teórica Resumida — MP0378 SAD (RA1 y RA2)

> **Para repasar rápido antes del examen:** Toda la teoría esencial de las 4 prácticas evaluables (**RA1-A1, RA1-A3, RA2-A1, RA2-A2**) explicada al grano.

---

## Mapa Mental en 30 Segundos

| Bloque | Práctica | Qué protege | Idea clave |
| :--- | :--- | :--- | :--- |
| **RA1** | **A1: Hardening d'Accés** | La puerta de entrada (usuarios y claves) | Contraseñas fuertes + bloqueo tras fallos + auditoría de login |
| **RA1** | **A3: Criptografia Aplicada** | Los datos (en disco y por red) | Hash (integridad) + Simétrico/Asimétrico + Discos cifrados + HTTPS/TLS |
| **RA2** | **A1: Hardening Windows Server** | El servidor Windows completo (25 reglas CIS) | Mínimo privilegio, frenar movimiento lateral/Mimikatz, firewall y quitar servicios |
| **RA2** | **A2: Hardening Linux Server** | El servidor Linux completo (25 reglas CIS) | SSH blindado, UFW, kernel `sysctl`, permisos/`umask`, `auditd` y Lynis |

---

# RA1 — Tractament Segur de la Informació

## 1. Hardening d'Accés (`RA1-A1`)

### Los 4 pasos de cualquier acceso
1. **Identificación:** Dices quién eres (usuario).
2. **Autenticación:** Demuestras que eres tú (contraseña).
3. **Autorización:** Qué tienes permitido hacer dentro (usuario normal vs Admin).
4. **Auditoria:** Registro en logs de quién entró, cuándo y si falló.

### Qué frena cada regla de contraseña y bloqueo
* **Longitud (`10`) + Complejidad (`4` classes):** Multiplica combinaciones y frena ataques de diccionario y fuerza bruta.
* **Edad máxima (`90 días`):** Si alguien robó una clave, deja de servir a los 3 meses.
* **Historial (`3` últimas) + Edad mínima (`2 días`):** El historial impide repetir claves recientes; **la edad mínima evita que el usuario cambie la clave 3 veces seguidas en 1 minuto para burlar el historial** y volver a su clave de siempre.
* **Bloqueo (`3` fallos -> `30 min` bloqueado -> `15 min` reinicio contador):** Frena bots de fuerza bruta por SSH o RDP. En Linux por SSH sigue devolviendo `Permission denied` para no revelar si el usuario existe o está bloqueado.

### Cómo funciona en Windows vs Linux
* **Windows (`secpol.msc` + `gpupdate /force`):** Todo se configura gráficamente en *Directiva de contrasenyes*, *Directiva de bloqueig* y *Directiva d'auditoria* (*Logon Events* Success/Failure). Logs en `eventvwr.msc`:
  * **Event ID `4625`:** Fallo de inicio de sesión (previo al bloqueig).
  * **Event ID `4740`:** Cuenta bloqueada.
* **Linux (PAM — cadena de módulos en `/etc/pam.d/`):**
  * `/etc/login.defs`: `PASS_MAX_DAYS 90` y `PASS_MIN_DAYS 2` (solo usuarios nuevos; para existentes se usa `chage`).
  * `/etc/security/pwquality.conf`: longitud (`minlen = 10`) y 4 clases (`minclass = 4`).
  * `/etc/pam.d/common-password`: `pam_pwhistory.so remember=3 use_authtok` (`use_authtok` reutiliza la clave ya introducida en `pwquality` para no pedirla dos veces).
  * `/etc/security/faillock.conf` + `/etc/pam.d/common-auth`: `faillock.conf` solo guarda los números (`deny = 3`, `unlock_time = 1800`, `fail_interval = 900`), pero **debe activarse en `common-auth`** con `preauth` (comprueba si ya está bloqueado antes de pedir clave), `authfail` (suma fallo) y `authsucc` (resetea contador).
  * Auditoría: `systemd-journald` / `journalctl`, `/var/log/auth.log` y comando `faillock`.

---

## 2. Criptografia Aplicada (`RA1-A3`)

### Los 3 pilares criptográficos
| Técnica | ¿Reversible? | Qué garantiza | Ejemplo en la práctica |
| :--- | :--- | :--- | :--- |
| **Hash (`SHA-256`)** | **NO** | **Integridad** | `sha256sum` / `Get-FileHash`. **Efecto avalancha:** cambiar 1 bit (un espacio) cambia todo el hash. No cifra secretos. |
| **Cifrado Simétrico** | Sí (misma clave) | **Confidencialidad** (muy rápido) | `gpg -c`, `openssl enc`, `AES`, `VeraCrypt`, `BitLocker`, `LUKS`. Problema: compartir la clave de forma segura. |
| **Cifrado Asimétrico** | Sí (Pública + Privada) | **Autenticidad** + intercambio de clave | `RSA 2048` en certificados web (`HTTPS/TLS`). Lento; negocia la clave de sesión inicial y luego pasa a simétrico (cifrado híbrido). |

*(Nota GPG: `gpgconf --kill gpg-agent` limpia la caché para forzar que vuelva a pedir la contraseña al descifrar con `gpg -d`).*

### Datos en reposo (si roban el disco o arrancan con Live USB)
* **VeraCrypt:** Crea un archivo contenedor portable (`caixa_forta.hc`, `AES` + `SHA-512` + entropía con el ratón) que se monta como unidad virtual (`V:`).
* **BitLocker (Windows Pro/Enterprise):** Cifra volúmenes/discos (en la práctica un VHD `B:` NTFS). La **Recovery Key** se guarda **siempre fuera** del volumen cifrado. El *Modo compatible* (`AES-CBC`) sirve para unidades extraíbles en Windows antiguos.
* **LUKS (`cryptsetup` en Linux):**
  1. Se formatea el contenedor cifrado en el dispositivo de bloques (`cryptsetup luksFormat` con `AES-XTS` 256 bits sobre `/dev/loopX`).
  2. Se abre creando un dispositivo virtual descifrado al vuelo (`cryptsetup open` -> `/dev/mapper/volum_xifrat`).
  3. **El sistema de archivos `ext4` (`mkfs.ext4`) se crea sobre `/dev/mapper/...`, NUNCA sobre `/dev/loopX`** (si lo hicieras sobre `loopX` destruirías la cabecera LUKS).
  4. Al cerrarlo (`cryptsetup close`), leer `/dev/loopX` con `dd` solo muestra la cabecera `LUKS` y ruido binario ilegible. Para automatizar el montaje al arranque se usa un *keyfile* (`luksAddKey`) + `/etc/crypttab`.

### Datos en tránsito: PKI, Certificados y Hardening TLS
* **PKI y Certificado:** El servidor guarda en secreto su **clave privada (`.key`, `chmod 600`)**. Con OpenSSL genera un **CSR** (solicitud) o un **certificado autofirmado (`.crt`)** con su clave pública y su identidad (`CN` / `SAN`).
* **Trampa de examen:** Con un certificado autofirmado el navegador saca aviso rojo porque ninguna **CA** de confianza lo avala (no verifica identidad), **pero el tráfico SÍ viaja cifrado igual**.
* **Hardening TLS en Apache:** Módulos `ssl` y `rewrite` para redirigir HTTP (`80`) a HTTPS (`443` con `301`). Se bloquean protocolos rotos (`SSLv2/3`, `TLS 1.0`, `TLS 1.1`) dejando solo **`TLS 1.2` y `TLS 1.3`** (`SSLProtocol -all +TLSv1.2 +TLSv1.3`) y suites fuertes (`HIGH:!aNULL:!MD5:!3DES`). Se verifica con `curl -I` y `openssl s_client`.

---

# RA2 — Seguretat Activa i Hardening de Servidors

* **CIS Benchmark Level 1:** Estándar internacional con reglas esenciales de bastionado que reducen la **superficie de ataque** sin romper el funcionamiento normal del servidor.
* **Dos ataques clave que frena RA2:** **Movimiento lateral** (saltar de un PC comprometido a servidores por red interna) y **Escalada de privilegios** (pasar de usuario básico a `SYSTEM` / `root`).

---

## 3. Hardening de Servidors Windows (`RA2-A1` — 25 reglas CIS en Windows Server 2025)

### Bloque 1: User Rights Assignment (Mínimo privilegio)
* **Acceso por red / logon local:** Solo `Administrators` y `Authenticated Users` por red (sin `Everyone`); solo `Administrators` en consola local.
* **RDP:** Limitado a `Administrators` y grupo específico (`Admins_Remots`).
* **Deny access from network (`Guests`, `Local account`):** Frena el **movimiento lateral** usando cuentas locales clonadas entre equipos.
* **Debug programs (solo `Administrators`):** Frena herramientas como **Mimikatz** que leen credenciales en la memoria RAM (`lsass.exe`).

### Bloque 2: Security Options
* **Cuentas y login:** `Guest` deshabilitado, renombrar `Administrator` (ej. `Admin_Sec`), ocultar último usuario (`Do not display last signed-in`), banner legal de acceso autorizado.
* **Red SMB y autenticación:**
  * **Firma SMB obligatoria** en cliente y servidor (`Digitally sign communications always`): frena ataques *SMB Relay / MitM*.
  * **No enumeración anónima de SAM/recursos:** Impide listar usuarios sin autenticarse.
  * **Solo `NTLMv2` (rechazar `LM` y `NTLM`):** Elimina hashes débiles fáciles de romper.
  * **UAC en Secure Desktop:** Aísla el aviso de elevación para que un malware no pueda capturar teclas ni pulsar "Sí".

### Bloque 3: Advanced Audit Policy
Permite elegir subcategorías exactas (`Credential Validation`, `User Account Management`, `Logon`, `Process Creation`, `Audit Policy Change` para detectar si alguien intenta apagar los logs).
* **Event ID `4625`:** Fallo de login (`Account Name`, IP origen, `Logon Type`: `2` local, `3` red, `10` RDP, y código de error como `0xC000006A` clave errónea).
* **Event ID `4688`:** Creación de proceso; combinado con la regla 24 guarda la **línea de comandos exacta (`Process Command Line`)**.

### Bloque 4: Plantillas, Firewall y Serveis
* **Autoplay/Autorun desactivado:** Evita ejecución automática desde USB/ISO.
* **`Always install with elevated privileges = Disabled`:** Crítico; si estuviera activo, cualquier usuario podría ejecutar un `.msi` como `SYSTEM` (escalada trivial).
* **SMBv1 deshabilitado:** Protocolo obsoleto explotado por ransomware como **WannaCry / EternalBlue**.
* **Windows Firewall (`wf.msc`):** Activo en los **3 perfiles** (*Domain*, *Private*, *Public*) con *Block inbound* por defecto (corta incluso ICMPv4 ping salvo regla explícita para RDP).
* **Serveis (`services.msc`):** Desactivar **`Print Spooler`** (por la vulnerabilidad crítica **PrintNightmare**) más servicios innecesarios en servidor (ej. `Printer Extensions and Notifications`, `Remote Registry`, `Windows Audio`).

---

## 4. Hardening de Servidors Linux (`RA2-A2` — 25 reglas CIS Level 1)

### Bloque 1: Bastionat SSH (`/etc/ssh/sshd_config` y `sshd_config.d/`)
* Permisos `600 root:root` en `/etc/ssh/sshd_config`.
* `PermitRootLogin no`: Obliga a entrar con usuario nominativo y usar `sudo` (trazabilidad).
* `MaxAuthTries 4` (límite de intentos), `X11Forwarding no` (sin túnel gráfico), `AllowGroups sshusers` (lista blanca VIP).
* `ClientAliveInterval 300` + `ClientAliveCountMax 0`: Cierra sesiones tras 5 minutos de inactividad.
* `Ciphers` fuertes: Elimina algoritmos débiles (`CBC`, `3DES`). Se valida con `sshd -t` / `sshd -T`.

### Bloque 2: Cortafuegos (UFW) y Servicios de Red
* **UFW:** Política `deny incoming` + `allow outgoing`, **abriendo SSH antes de activar UFW** para no auto-bloquearte.
* **Loopback (`127.0.0.0/8` y `::1`):** Permitir tráfico interno en `lo` y bloquear tráfico falsificado hacia `127.0.0.0/8` que entre por tarjetas externas.
* **Deshabilitar `avahi-daemon`:** Evita anuncios mDNS/ZeroConf innecesarios en red local.
* **Bloquear `dccp` (`/etc/modprobe.d/`):** Pone en lista negra un protocolo obsoleto para que el kernel no cargue su módulo.

### Bloque 3: Parámetros del Kernel (`sysctl`)
| Parámetro | Valor | Qué ataque frena |
| :--- | :--- | :--- |
| `net.ipv4.ip_forward` | `0` | Evita que el servidor haga de **router** reenviando tráfico entre redes. |
| `accept_redirects` (IPv4/IPv6) | `0` | Rechaza redirecciones ICMP falsas (**Man-in-the-Middle**). |
| `icmp_echo_ignore_broadcasts` | `1` | Ignora pings broadcast (**ataques de amplificación Smurf**). |
| `rp_filter` | `1` | Filtra por ruta inversa si un paquete trae IP falsa (**IP Spoofing**). |
| `tcp_syncookies` | `1` | Evita saturación de conexiones TCP a medias (**SYN Flood / DoS**). |

*(En `/etc/sysctl.d/`, los ficheros se aplican en orden alfabético y el último sobrescribe al anterior; por eso `99-hardening.conf` fija `rp_filter = 1` estricto).*

### Bloque 4: Permisos Críticos y Entorno
* `/etc/passwd` y `/etc/group` en `644 root:root` (todos leen nombres/UIDs; solo `root` edita; los hashes viven en `/etc/shadow`).
* **Sticky Bit (`chmod +t`)** en carpetas `777` como `/tmp`: todos crean archivos, pero **solo el dueño del archivo (o `root`) puede borrarlo**.
* **`umask 027`:** Todo archivo o carpeta nueva nace sin permisos para "otros" (`750` directorios, `640` archivos).

### Bloque 5: Auditoría, Actualizaciones y Lynis
* **`auditd`:** Auditoría a nivel de kernel vigilando `/etc/sudoers`, `/var/log/sudo.log` y ejecución de `sudo`/`su`. *(Nota real de laboratorio: en Debian/Ubuntu con `sudo` clásico se usa `Defaults logfile="/var/log/sudo.log"`; en Ubuntu 26.04 con `sudo-rs` esa directiva no está soportada).*
* **Permisos en `/var/log` (`g-wx,o-rwx`):** Evita que usuarios normales lean logs sensibles o borren rastros.
* **`unattended-upgrades`:** Parches de seguridad automáticos.
* **Lynis (`lynis audit system`) y regla GRUB (`CIS 1.4.2`):**
  * Lynis calcula un **Hardening Index** (0-100) y lista *Warnings* y *Suggestions*.
  * **CIS 1.4.2** restringe permisos de `/boot/grub/grub.cfg` (`root:root`, `og-rwx`) para que usuarios locales no lean/alteren la config del arranque; pero **no** sustituye a la **contraseña de GRUB (CIS 1.4.1)** frente a acceso físico (`init=/bin/bash`).
  * Por eso, tras aplicar CIS 1.4.2, el *Hardening Index* de Lynis puede **mantenerse igual** (como en tu entrega: **68 sobre 265 tests**) porque las mejoras pendientes que sigue marcando Lynis (contraseña de GRUB, antimalware e IDS) quedan fuera de las 25 reglas de la práctica.

---

## Chuleta Exprés: 8 Trampas Típicas de Examen

1. **¿Por qué edad mínima de 2 días si hay historial de 3?** Para impedir cambiar la clave 3 veces seguidas en 1 minuto y volver a la original.
2. **¿Para qué sirve `use_authtok` en `pam_pwhistory`?** Para reutilizar la contraseña que ya validó `pam_pwquality` sin pedirla dos veces.
3. **¿Un hash (`SHA-256`) cifra datos?** No, es irreversible; solo sirve para verificar **integridad**.
4. **¿Un certificado autofirmado cifra el tráfico?** Sí (da confidencialidad TLS); el aviso del navegador es solo porque falta una **CA** de confianza que avale la identidad.
5. **En LUKS, ¿qué se formatea con `mkfs.ext4`?** `/dev/mapper/volum_xifrat`, nunca el `/dev/loopX` directo.
6. **¿Qué Event IDs vigilan fallos de login, bloqueos y comandos ejecutados en Windows?** `4625` (fallo), `4740` (bloqueo) y `4688` (creación de proceso + línea de comandos).
7. **¿Por qué se desactiva `Always install with elevated privileges`?** Porque si está activo, cualquier usuario estándar puede escalar a `SYSTEM` usando un `.msi`.
8. **¿Aplicar permisos `root:root` / `og-rwx` en `grub.cfg` (`CIS 1.4.2`) sube siempre el índice de Lynis?** No necesariamente; protege el fichero frente a usuarios locales, pero Lynis sigue descontando por falta de contraseña de GRUB (`CIS 1.4.1`), antimalware o IDS.
