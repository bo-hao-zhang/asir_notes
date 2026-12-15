# Practica 4 (RA2-A2) — LINUX SERVER: Hardening (25 Reglas CIS + Lynis)

> **Como usar este archivo:** Es 100% autocontenido para estudiar las **25 reglas CIS Level 1 de Linux Server** desde cero. Esta ordenado **exactamente en la secuencia segura** para configurar todo sin dejarte nunca fuera del servidor por SSH.

---

## 1. Contexto de Linux Server RA2 (desde cero)

### Que problema de seguridad resuelve
Cuando despliegas un servidor Linux nuevo (Ubuntu/Debian), trae servicios de red innecesarios, el cortafuegos apagado, SSH permisivo (permite entrar como `root` y sin limite de grupo) y casi sin auditoria de lo que hacen los usuarios con `sudo`.

En esta practica aplicas **25 controles del CIS Benchmark Level 1** repartidos en 5 bloques:
1. **SSH:** blindar la puerta de administracion remota (sin `root`, solo grupo VIP `sshusers`, cifrados fuertes).
2. **Cortafuegos (`UFW`) y servicios de red:** cerrar todos los puertos entrantes salvo los necesarios, proteger `loopback` y apagar protocolos/servicios inutiles (`avahi-daemon`, `dccp`).
3. **Kernel (`sysctl`):** activar protecciones de red dentro del propio nucleo de Linux contra ataques de red (`IP spoofing`, `SYN Flood`, `MitM`, `Smurf`).
4. **Permisos y `umask`:** proteger `/etc/passwd` y `/etc/group`, poner el bit sticky (`+t`) en carpetas publicas y usar `umask 027` para que ningun archivo nuevo nazca visible para "otros".
5. **Auditoria (`auditd`), actualizaciones y Lynis:** vigilar quien usa `sudo`, proteger logs, activar parches automaticos y medir la seguridad con **Lynis** antes y despues de proteger el arranque (`GRUB`).

### Mini-glosario basico (Linux RA2)
* **`sshd_config.d/00-hardening.conf`:** Carpeta modular de configuracion SSH. **Regla vital: en OpenSSH gana el PRIMER archivo por orden alfabetico**, por eso el nuestro empieza por `00-`.
* **`UFW` (Uncomplicated Firewall):** Cortafuegos de Ubuntu/Debian. **Regla vital: abrir SSH ANTES de encender UFW.**
* **`sysctl` y `/etc/sysctl.d/99-hardening.conf`:** Configura parametros internos del kernel (nucleo de Linux). **Regla vital: en `sysctl.d/` gana el ULTIMO archivo por orden alfabetico**, por eso el nuestro empieza por `99-` (o `zz-`).
* **Sticky bit (`+t`):** Permiso especial en carpetas donde todos escriben (como `/tmp`): cualquiera crea archivos ahi, pero **solo el dueno de un archivo (o `root`) puede borrarlo**.
* **`umask 027`:** Mascara de permisos por defecto. Resta permisos al crear archivos/carpetas nuevos para que "otros" (`others`) tengan `0` acceso (`750` carpetas, `640` archivos).
* **`auditd`:** Servicio de auditoria del kernel que graba en disco cada vez que alguien toca `/etc/sudoers` o ejecuta `sudo`/`su`.
* **`Lynis` (`lynis audit system`):** Herramienta de auditoria que escanea todo tu Linux y te da una nota (**Hardening Index**, de 0 a 100) junto a avisos (*Warnings*) y mejoras (*Suggestions*).

---

## 2. Enunciado literal oficial (`SAD-RA2-A2 Hardening de servidors Linux`)

> *Transcripcion literal de las tareas y entregables del PDF oficial:*

Apliqueu i documenteu **25 regles del CIS Benchmark Level 1** distribuïdes en els **5 blocs** següents:

1. **Bastionat del servei SSH (7 regles):**
   * `1.1.` Permisos estrictes sobre `/etc/ssh/sshd_config` (`600`, `root:root`).
   * `1.2.` Deshabilitació de l'inici de sessió directe com a `root` (`PermitRootLogin no`).
   * `1.3.` Límit d'intents d'autenticació per connexió (`MaxAuthTries 4`).
   * `1.4.` Desactivació del reenviament gràfic X11 (`X11Forwarding no`).
   * `1.5.` Tancament automàtic de sessions inactives (`ClientAliveInterval 300` i `ClientAliveCountMax 0`).
   * `1.6.` Restricció d'accés remot mitjançant grup autoritzat (`AllowGroups sshusers`).
   * `1.7.` Ús exclusiu de xifrats forts a SSH (`Ciphers` sense algorismes dèbils com `CBC` o `3DES`).

2. **Tallafocs i serveis de xarxa (5 regles):**
   * `2.1.` Instal·lació i activació del tallafocs **UFW**.
   * `2.2.` Política per defecte de denegació de trànsit entrant (`deny incoming`), garantint l'accés previ al port SSH.
   * `2.3.` Protecció del trànsit intern de la interfície `loopback` (`127.0.0.0/8`). *(CIS 4.1.x)*
   * `2.4.` Deshabilitació de serveis innecessaris de descobriment de xarxa (`avahi-daemon`).
   * `2.5.` Bloqueig de protocols de xarxa obsolets al nucli (`dccp` a `/etc/modprobe.d/`).

3. **Paràmetres del nucli / `sysctl` (5 regles):**
   * `3.1.` Desactivació del reenviament de paquets IP (`net.ipv4.ip_forward = 0`).
   * `3.2.` Rebuig de redireccions ICMP (`accept_redirects = 0` en IPv4 `all/default` i IPv6 `all/default`).
   * `3.3.` Bloqueig de peticions ICMP broadcast (`icmp_echo_ignore_broadcasts = 1`).
   * `3.4.` Activació del filtratge de ruta inversa contra IP spoofing (`rp_filter = 1`).
   * `3.5.` Activació de TCP SYN Cookies contra atacs SYN Flood (`tcp_syncookies = 1`).

4. **Permisos de fitxers crítics i entorn (4 regles):**
   * `4.1.` Assegurar permisos i propietari de `/etc/passwd` (`644`, `root:root`).
   * `4.2.` Assegurar permisos i propietari de `/etc/group` (`644`, `root:root`).
   * `4.3.` Assegurar el bit sticky a tots els directoris amb permís d'escriptura global (`chmod +t`).
   * `4.4.` Configurar una `umask` restrictiva per defecte (`027`) als perfils d'usuari.

5. **Auditoria, registres i actualitzacions (4 regles):**
   * `5.1.` Instal·lació i activació del servei d'auditoria del nucli (`auditd`).
   * `5.2.` Creació de regles d'auditoria per vigilar l'ús d'ordres privilegiades i escalada de privilegis (`/etc/sudoers` i `/var/log/sudo.log`, `sudo`/`su`).
   * `5.3.` Restricció de permisos de lectura/escriptura als fitxers de registre dins de `/var/log`.
   * `5.4.` Activació d'actualitzacions de seguretat automàtiques (`unattended-upgrades`).

### Lliurables
1. Reinicieu el servidor (`sudo reboot`) per verificar que tots els canvis són persistents.
2. Comproveu l'accés remot via SSH amb el vostre usuari autoritzat (i verifiqueu que l'accés com a `root` o amb un usuari fora del grup `sshusers` queda bloquejat).
3. Instal·leu **Lynis** (`sudo apt install lynis`), executeu `sudo lynis audit system` i registreu el *Hardening Index* inicial i els avisos (*Warnings*) detectats *(opcionalment exportant a HTML amb `aha` y veient-ho amb `w3m`)*.
4. Aplica la regla: **"Protegir els permisos de la configuració de GRUB (CIS 1.4.2)"** (`Ensure access to bootloader config is configured`) i torna a executar `sudo lynis audit system` comparant puntuació i avisos.

---

## 3. Explicacion y solucion paso a paso (Linux Server)

### Paso 0: Comprobacion rapida antes de empezar

Este paso **no configura nada**; es solo un chequeo de 10 segundos para saber que hay en la maquina virtual del examen y evitar 3 errores tontos que rompen los bloques siguientes:

```bash
cat /etc/os-release | grep -E "^(NAME|VERSION)="
sudo --version | head -n 2
ls -la /etc/ssh/sshd_config.d/
ls -la /etc/sysctl.d/
```

| Comando | Que miras en pantalla | Que haces en el examen |
| :--- | :--- | :--- |
| `cat /etc/os-release...` | Si es Ubuntu 22/24/26 o Debian | Solo para saber la version que te ha tocado |
| `sudo --version` | Si pone `Sudo version` (normal) o **`sudo-rs`** (Ubuntu 26.04+) | Si pone `sudo-rs`, en el **Bloque 5** NO pongas `Defaults logfile=...` porque rompe `sudo` (el `if` del script ya lo salta solo) |
| `ls -la /etc/ssh/sshd_config.d/` | Que archivos `.conf` ya existen (ej. `50-cloud-init.conf`) | En OpenSSH gana el **primer** archivo por nombre. Si ves alguno que empiece por `00-`, pon el tuyo como `00-a-hardening.conf` para ganar tu |
| `ls -la /etc/sysctl.d/` | Que archivos `.conf` ya existen (ej. `99-sysctl.conf`) | En `sysctl` gana el **ultimo** archivo por nombre. Si ya ves un `99-...`, pon el tuyo como `zz-hardening.conf` en el **Bloque 3** |

#### Ejemplo rapido para decidir con `sudo --version` en 1 segundo:

**Caso A (lo normal en Ubuntu 26.04+) -> NO pongas `99-sudo-log`:**
```text
sudo-rs 0.2.x
```
*(Si ves **`sudo-rs`**, saltate el paso de `Defaults logfile=...` en el Bloque 5 y lanza directo las reglas de `auditd`).*

**Caso B (excepcion: Debian / Ubuntu 22-24 clasico) -> SI pon `99-sudo-log`:**
```text
Sudo version 1.9.15p5
Sudoers policy plugin version 1.9.15p5
```
*(Si ves **`Sudo version`**, en el Bloque 5 puedes descomentar las 3 lineas de `/etc/sudoers.d/99-sudo-log` antes de cargar `auditd`).*

---

### Bloque 1: Bastionat del servei SSH (7 reglas)

#### Por que cada regla (en orden seguro)
* **Primero creas el grupo `sshusers` y metes tu usuario (`$USER`)**, y luego creas `usuari_bloquejat` fuera del grupo. Si pusieras `AllowGroups sshusers` antes de existir el grupo o sin meterte dentro, al reiniciar SSH te cerrarias la puerta tu mismo.
* **`00-hardening.conf`:** OpenSSH aplica el primer valor que lee al cargar `sshd_config.d/*.conf`. Al llamarlo `00-`, tus reglas mandan sobre cualquier otro archivo como `50-cloud-init.conf`.
* **`sshd -t`:** comprueba que no hay errores de sintaxis antes de reiniciar SSH.

```bash
# 1. Crear grupo VIP, meter tu usuario y crear usuario de prueba fuera del grupo
sudo groupadd sshusers
sudo usermod -aG sshusers "$USER"
sudo adduser --disabled-password --gecos "" usuari_bloquejat
echo "usuari_bloquejat:Proba1234!" | sudo chpasswd

# 2. Regla 1.1: Permisos estrictos sobre /etc/ssh/sshd_config
sudo chown root:root /etc/ssh/sshd_config
sudo chmod 600 /etc/ssh/sshd_config

# 3. Reglas 1.2 a 1.7 en 00-hardening.conf
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null << 'EOF'
PermitRootLogin no
MaxAuthTries 4
X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 0
AllowGroups sshusers
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
EOF

# 4. Validar sintaxis, comprobar configuracion activa y reiniciar SSH
sudo sshd -t
sudo sshd -T | grep -E "permitrootlogin|maxauthtries|x11forwarding|clientalive|allowgroups|ciphers"
sudo systemctl restart ssh
```

---

### Bloque 2: Cortafuegos UFW, Loopback, `avahi-daemon` y `dccp` (5 reglas)

#### Por que cada regla
* **`ufw allow OpenSSH` ANTES de `enable`:** si activas `deny incoming` sin permitir SSH primero, el cortafuegos corta tu sesion remota al instante.
* **Reglas de `loopback` (`lo`):** permiten que el propio servidor hable consigo mismo por `lo`, pero bloquean cualquier paquete de fuera que intente hacerse pasar por `127.0.0.0/8` o `::1`.
* **`avahi-daemon`:** servicio que anuncia tu servidor por mDNS/ZeroConf en la red local (inutil en servidores, fuga informacion). Con `mask` impides que ningun otro servicio lo arranque.
* **`dccp`:** protocolo de transporte obsoleto que nadie usa; ponerlo en lista negra (`/etc/modprobe.d/`) evita que un atacante cargue su modulo del kernel.

```bash
sudo apt update && sudo apt install -y ufw

# SIEMPRE abrir OpenSSH antes de bloquear entradas / activar!
sudo ufw allow OpenSSH
# NOTA: Si en esta misma VM tienes Apache HTTPS (Practica 2), abre tambien 80 y 443:
# sudo ufw allow 80/tcp
# sudo ufw allow 443/tcp

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on lo
sudo ufw allow out on lo
sudo ufw deny in from 127.0.0.0/8
sudo ufw deny in from ::1
sudo ufw --force enable
sudo ufw status verbose

# 2.4 Deshabilitar y enmascarar avahi-daemon
sudo systemctl stop avahi-daemon.service avahi-daemon.socket 2>/dev/null || true
sudo systemctl disable avahi-daemon.service avahi-daemon.socket 2>/dev/null || true
sudo systemctl mask avahi-daemon.service avahi-daemon.socket 2>/dev/null || true

# 2.5 Bloquear modulo dccp en el kernel
sudo tee /etc/modprobe.d/dccp.conf > /dev/null << 'EOF'
install dccp /bin/true
blacklist dccp
EOF
sudo rmmod dccp 2>/dev/null || true
modprobe -n -v dccp
```

---

### Bloque 3: Parametros del Kernel / `sysctl` (5 reglas)

#### Que ataque frena cada parametro
| Parametro | Valor | Que ataque frena |
| :--- | :---: | :--- |
| `net.ipv4.ip_forward` | `0` | Evita que el servidor haga de router reenviando paquetes entre redes |
| `accept_redirects` (IPv4/IPv6) | `0` | Rechaza redirecciones ICMP falsas (**Man-in-the-Middle**) |
| `icmp_echo_ignore_broadcasts` | `1` | Ignora pings broadcast (**ataques de amplificacion Smurf**) |
| `rp_filter` | `1` | Filtra por ruta inversa si un paquete viene con IP falsa (**IP Spoofing**) |
| `tcp_syncookies` | `1` | Evita saturacion de conexiones TCP a medias (**SYN Flood / DoS**) |

```bash
sudo tee /etc/sysctl.d/99-hardening.conf > /dev/null << 'EOF'
net.ipv4.ip_forward = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.tcp_syncookies = 1
EOF

sudo sysctl --system
sudo sysctl net.ipv4.ip_forward net.ipv4.conf.all.accept_redirects net.ipv4.conf.default.accept_redirects net.ipv6.conf.all.accept_redirects net.ipv6.conf.default.accept_redirects net.ipv4.icmp_echo_ignore_broadcasts net.ipv4.conf.all.rp_filter net.ipv4.conf.default.rp_filter net.ipv4.tcp_syncookies
```
*(IMPORTANTE: mira la salida del comando `sysctl`. Si `rp_filter` sigue saliendo `2` en vez de `1`, es porque hay otro archivo posterior en `/etc/sysctl.d/`. Renombra el tuyo a `/etc/sysctl.d/zz-hardening.conf` y vuelve a lanzar `sudo sysctl --system`).*

---

### Bloque 4: Permisos criticos, Sticky Bit y `umask 027` (4 reglas)

#### Por que cada regla
* `/etc/passwd` y `/etc/group` en **`644 root:root`**: todos los programas necesitan leer nombres de usuario y UIDs, pero solo `root` puede editarlos (las contrasenas cifradas viven aparte en `/etc/shadow`).
* **Sticky Bit (`+t`)**: evita que en carpetas donde todo el mundo escribe (como `/tmp`) un usuario borre o renombre los archivos temporales de otro usuario.
* **`umask 027`**: quita todo permiso (`7` = rwx) a "otros" y deja solo lectura/ejecucion al grupo cuando creas archivos o carpetas nuevas (`750` directorios, `640` archivos).

```bash
# 4.1 y 4.2 Permisos en passwd y group
sudo chown root:root /etc/passwd /etc/group
sudo chmod 644 /etc/passwd /etc/group

# 4.3 Aplicar bit sticky a cualquier carpeta world-writable que no lo tenga
sudo df --local -P | awk '{if (NR!=1) print $6}' | xargs -I '{}' find '{}' -xdev -type d \( -perm -0002 -a ! -perm -1000 \) -exec chmod a+t {} + 2>/dev/null
ls -ld /tmp /var/tmp   # Deben acabar en "t": drwxrwxrwt

# 4.4 Configurar umask 027 en login.defs y perfiles de shell
sudo sed -i 's/^UMASK.*/UMASK\t\t027/' /etc/login.defs
echo "umask 027" | sudo tee /etc/profile.d/99-umask.sh > /dev/null
sudo chmod 644 /etc/profile.d/99-umask.sh
grep -q "umask 027" /etc/bash.bashrc || echo "umask 027" | sudo tee -a /etc/bash.bashrc > /dev/null
```

---

### Bloque 5: Auditoria `auditd`, `/var/log` y `unattended-upgrades` (4 reglas)

#### Por que cada regla
* **`auditd`:** registra a nivel de kernel quien abre o modifica `/etc/sudoers`, `/var/log/sudo.log` o ejecuta `sudo`/`su` (escalada de privilegios).
* **Permisos `g-wx,o-rwx` en `/var/log`:** impide que usuarios normales lean logs sensibles o intenten borrar sus rastros.
* **`unattended-upgrades`:** descarga e instala parches de seguridad automaticamente sin intervencion manual.

```bash
# 5.1 Instalar y arrancar auditd
sudo apt install -y auditd audispd-plugins
sudo systemctl enable --now auditd

# 5.2 Log de sudo (POR DEFECTO NO SE PONE en Ubuntu 26.04+ porque usa sudo-rs!)
# En tu practica real de clase (Ubuntu 26.04) se tuvo que quitar porque sudo-rs daba error:
# "unknown setting: 'logfile'". Por defecto dejalo SIN poner.
# SOLO si en el Paso 0 viste que sudo --version NO dice "sudo-rs" (Debian 13 / Ubuntu 22-24),
# puedes quitar el "#" de las 3 lineas siguientes:
#   echo 'Defaults logfile="/var/log/sudo.log"' | sudo tee /etc/sudoers.d/99-sudo-log > /dev/null
#   sudo chmod 440 /etc/sudoers.d/99-sudo-log
#   sudo visudo -c
# (Si alguna vez lo pones y da error al usar sudo, borralo al instante con: sudo rm -f /etc/sudoers.d/99-sudo-log)

# Reglas auditd para vigilar sudoers, sudo.log y ejecucion de sudo/su
sudo tee /etc/audit/rules.d/99-hardening.rules > /dev/null << 'EOF'
-w /etc/sudoers -p wa -k scope
-w /etc/sudoers.d/ -p wa -k scope
-w /var/log/sudo.log -p wa -k sudo_log_file
-a always,exit -F path=/usr/bin/sudo -F perm=x -F auid>=1000 -F auid!=unset -k privileged
-a always,exit -F path=/usr/bin/su -F perm=x -F auid>=1000 -F auid!=unset -k privileged
EOF
sudo augenrules --load
sudo auditctl -l

# 5.3 Restringir permisos en /var/log
sudo find /var/log -type f -exec chmod g-wx,o-rwx "{}" +

# 5.4 Activar actualizaciones automaticas de seguridad
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -f noninteractive unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades
```

---

### Pruebas finales y Lliurables (Reiniciar, SSH, Lynis y GRUB)

1. **Lliurable 1 (Reinicio y persistencia):**
   ```bash
   sudo reboot
   ```
   Al volver a entrar:
   ```bash
   sudo ufw status
   sudo systemctl is-active auditd ssh
   ```

2. **Lliurable 2 (Pruebas SSH):**
   ```bash
   ssh "$USER"@127.0.0.1          # Debe ENTRAR (esta en sshusers)
   ssh root@127.0.0.1             # Debe DENEGAR (PermitRootLogin no)
   ssh usuari_bloquejat@127.0.0.1 # Debe DENEGAR (fuera de sshusers)
   ```

3. **Lliurable 3 (Auditoria inicial con Lynis):**
   ```bash
   sudo apt install -y lynis aha w3m
   sudo lynis audit system | sudo tee /tmp/lynis_inicial.txt
   # Si te piden verlo/exportarlo en HTML:
   sudo lynis audit system | aha --black --title "Auditoria Lynis - $(hostname)" > /tmp/sortida-lynis.html
   w3m /tmp/sortida-lynis.html
   ```
   Anota el **Hardening Index** (por ejemplo `68`) y los *Warnings* / *Suggestions*.

4. **Lliurable 4 (`CIS 1.4.2` permisos de GRUB y nuevo Lynis):**
   ```bash
   sudo chown root:root /boot/grub/grub.cfg
   sudo chmod og-rwx /boot/grub/grub.cfg
   ls -l /boot/grub/grub.cfg   # Debe quedar: -rw------- 1 root root
   sudo lynis audit system
   ```
   * **Nota de examen:** `CIS 1.4.2` protege el archivo `/boot/grub/grub.cfg` para que usuarios locales no lo lean ni lo editen, pero no pone contrasena al menu de arranque (`CIS 1.4.1`). Por eso es normal que el *Hardening Index* de Lynis **se quede igual** (porque siguen pendientes mejoras como contrasena de GRUB, antimalware o IDS).
   * **Opcional — Solo si el examen pide ADEMAS `CIS 1.4.1` (poner contrasena al menu de arranque GRUB):**
     *(En la practica normal no hizo falta; sirve para que nadie pueda editar el arranque al encender el PC).*

     **Paso 1:** Genera el hash de la contrasena:
     ```bash
     grub-mkpasswd-pbkdf2
     ```
     Te pedira escribir la contrasena dos veces y soltara una linea larga que empieza por `grub.pbkdf2.sha512.10000...`. **Copia toda esa cadena `grub.pbkdf2.sha512...`**.

     **Paso 2:** Abre el archivo de configuracion de GRUB:
     ```bash
     sudo nano /etc/grub.d/40_custom
     ```
     Baja al final del archivo y pega estas **2 lineas** (sustituyendo `PEGA_EL_HASH_AQUI` por lo que copiaste en el Paso 1):
     ```text
     set superusers="root"
     password_pbkdf2 root PEGA_EL_HASH_AQUI
     ```
     Guarda y sal (`Ctrl + O`, `Enter`, `Ctrl + X`).

     **Paso 3:** Aplica el cambio a GRUB:
     ```bash
     sudo update-grub
     ```

---

## 4. Adaptacion rapida para el examen y errores tipicos (Linux RA2)

### Si el examen cambia datos
| Si el enunciado pide... | Donde se cambia |
| :--- | :--- |
| Otro grupo o puerto SSH (ej. grupo `admins`, puerto `2222`) | Cambia `sshusers` y anade `Port 2222` en `00-hardening.conf`; en UFW haz `sudo ufw allow 2222/tcp` antes de `ufw enable` |
| Otro valor de `MaxAuthTries` o `ClientAliveInterval` | En `/etc/ssh/sshd_config.d/00-hardening.conf`, valida con `sudo sshd -t` y reinicia `ssh` |
| Permitir otro servicio en UFW (ej. web `80/443`) | `sudo ufw allow 80/tcp` y `sudo ufw allow 443/tcp` |
| Otra `umask` (ej. `022` o `077`) | Cambia `027` en `/etc/login.defs`, `/etc/profile.d/99-umask.sh` y `/etc/bash.bashrc` |

### 5 errores tipicos que debes evitar en Linux RA2
1. **Activar `ufw enable` sin haber ejecutado `ufw allow OpenSSH` antes:** pierdes SSH al instante (se arregla entrando por consola VNC de IsardVDI).
2. **Poner `AllowGroups sshusers` antes de meter a tu usuario en `sshusers`:** no podras volver a conectarte por SSH.
3. **Nombrar mal los archivos de `sshd_config.d` o `sysctl.d`:** en SSH gana el primero (`00-hardening.conf`), pero en `sysctl` gana el ultimo (`99-hardening.conf` o `zz-hardening.conf`). Comprueba siempre con `sudo sshd -T` y `sudo sysctl ...`.
4. **NO poner `Defaults logfile="/var/log/sudo.log"` por defecto (Ubuntu 26.04+ / `sudo-rs`):** en tu practica real de IsardVDI (Ubuntu 26.04) NO se pudo poner porque `sudo-rs` no lo soporta y da error `unknown setting: 'logfile'`. Por defecto **saltate este archivo** (solo se pondria en `sudo` clasico como Debian 13 / Ubuntu 22-24). Si llegaras a crearlo y rompe `sudo`, borralo con `sudo rm -f /etc/sudoers.d/99-sudo-log`.
5. **Olvidar `sudo reboot` al final:** si no reinicias, no demuestras que las reglas de firewall, servicios, `sysctl` y `auditd` sobreviven a un reinicio.
