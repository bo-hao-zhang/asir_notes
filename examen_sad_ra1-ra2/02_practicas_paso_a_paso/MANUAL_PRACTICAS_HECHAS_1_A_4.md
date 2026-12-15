# Manual de las 4 Prácticas Realizadas — MP0378 SAD (RA1 y RA2)

> **Propósito:** Tener en un solo documento qué pide cada una de las **4 prácticas**, qué se hace exactamente y **cómo la resolviste paso a paso** (tanto los clics en Windows como los comandos en Linux), para entenderlas y repasarlas para el examen sin tener que volver a hacerlas.

---

## Índice de Prácticas

1. **Práctica 1 (`RA1-A1`):** Hardening d'Accés (Windows Server + Ubuntu Server)
2. **Práctica 2 (`RA1-A3`):** Criptografia Aplicada (Hash, GPG, VeraCrypt, BitLocker, LUKS, Apache HTTPS/TLS)
3. **Práctica 3 (`RA2-A1`):** Hardening de Servidors Windows (25 reglas CIS en Windows Server 2025)
4. **Práctica 4 (`RA2-A2`):** Hardening de Servidors Linux (25 reglas CIS Level 1 en Ubuntu Server + Lynis)

---
---

# PRÁCTICA 1 — `RA1-A1`: Hardening d'Accés

## 1. Qué se hace en esta práctica (explicación rápida)
Endureces la **puerta de entrada** de dos servidores (Windows Server y Linux Server) para evitar que alguien entre con contraseñas fáciles o lanzando scripts de fuerza bruta, y activas el registro de accesos para saber quién intentó entrar y cuándo se bloqueó.

---

## 2. Parte A — Windows Server (Ejercicio 1)

### Qué pide el enunciado
1. **Política de contraseñas:** historial de **3** contraseñas, edad máxima **90 días**, edad mínima **2 días**, longitud mínima **10 caracteres** y **complejidad activada**.
2. **Política de bloqueo:** bloquear tras **3 intentos** no válidos, duración de **30 minutos** y reinicio del contador a los **15 minutos**.
3. **Auditoría:** activar auditoría de **Logon Events** (*Success* y *Failure*).
4. **Pruebas:** capturar configuración en `secpol.msc`, error al crear usuario con contraseña débil, pantalla de bloqueo *"Compte referenciat bloquejat"* y evento del Visor de Eventos previo al bloqueo.

### Cómo lo hiciste (clics exactos y verificación)
1. **Abrir políticas locales (`secpol.msc`):**
   * Pulsaste `Win + R` -> escribiste `secpol.msc` -> Enter.
   * Fuiste a **Account Policies > Password Policy** y configuraste con doble clic:
     * *Enforce password history:* `3 passwords remembered`
     * *Maximum password age:* `90 days`
     * *Minimum password age:* `2 days`
     * *Minimum password length:* `10 characters`
     * *Password must meet complexity requirements:* `Enabled`
   * Fuiste a **Account Policies > Account Lockout Policy** y configuraste:
     * *Account lockout threshold:* `3 invalid logon attempts`
     * *Account lockout duration:* `30 minutes`
     * *Reset account lockout counter after:* `15 minutes`
     * *(En tu captura también quedó `Allow Administrator account lockout: Enabled`)*.
   * Fuiste a **Local Policies > Audit Policy** -> doble clic en **Audit logon events** -> marcaste **Success** y **Failure**.
   * Aplicaste las directivas al instante en terminal con `gpupdate /force`.
2. **Prueba de contraseña débil (`compmgmt.msc`):**
   * Abriste `compmgmt.msc` -> **Local Users and Groups > Users** -> clic derecho **New User**.
   * Intentaste crear el usuario `bohao` (*Bo Hao Zhang*) con contraseña débil -> Windows mostró la ventana de error: *"The password does not meet the password policy requirements. Check the minimum password length, password complexity and password history requirements."*
3. **Prueba de bloqueo de cuenta:**
   * Creaste el usuario `bohao` con contraseña válida, cerraste sesión e intentaste iniciar sesión fallando 3 veces la contraseña -> en pantalla salió el mensaje: *"The referenced account is currently locked out and may not be logged on to."*
4. **Auditoría en el Visor de Eventos (`eventvwr.msc`):**
   * Entraste como Administrador, abriste `eventvwr.msc` -> **Windows Logs > Security** y localizaste:
     * **Event ID `4625`** (*Audit Failure*, `An account failed to log on`): el fallo previo al bloqueo.
     * **Event ID `4740`** (*Audit Success*, `A user account was locked out`): la confirmación del bloqueo de la cuenta.

---

## 3. Parte B — Linux Server (Ejercicio 2)

### Qué pide el enunciado
1. **Edad de contraseñas:** máx **90 días**, mín **2 días**.
2. **Longitud y complejidad:** instalar módulo de calidad, mínimo **10 caracteres** y **4 classes** de caracteres.
3. **Historial:** configurar `pam_pwhistory.so` para recordar **3** contraseñas.
4. **Bloqueo (`pam_faillock`):** **3 intentos**, **30 min (`1800 s`)** de bloqueo, **15 min (`900 s`)** de reinicio del contador.
5. **Auditoría:** verificar `systemd-journald` / `rsyslog` usando `journalctl` y `faillock`, más pruebas de clave débil y bloqueo por SSH.

### Cómo lo hiciste (comandos y ficheros exactos)
1. **Envejecimiento en `/etc/login.defs`:** editaste el fichero dejando `PASS_MAX_DAYS 90` y `PASS_MIN_DAYS 2`.
2. **Calidad y complejidad (`libpam-pwquality`):** instalaste `libpam-pwquality` y editaste `/etc/security/pwquality.conf` poniendo:
   ```ini
   minlen = 10
   minclass = 4
   ```
3. **Historial (`pam_pwhistory`):** en `/etc/pam.d/common-password`, justo encima de `pam_unix.so`, añadiste:
   ```text
   password requisite pam_pwhistory.so remember=3 use_authtok
   ```
4. **Bloqueo (`pam_faillock`):**
   * En `/etc/security/faillock.conf` configuraste:
     ```ini
     deny=3
     unlock_time=1800
     fail_interval=900
     ```
   * En `/etc/pam.d/common-auth` rodeaste `pam_unix.so` con `preauth`, `authfail` y `authsucc` (y en `common-account` `account required pam_faillock.so`).
5. **Comandos de verificación que ejecutaste en tus capturas:**
   ```bash
   # Mostrar toda la configuración aplicada
   grep -E '^PASS_MAX_DAYS|^PASS_MIN_DAYS' /etc/login.defs
   grep -E '^minlen|^minclass' /etc/security/pwquality.conf
   grep 'pam_pwhistory' /etc/pam.d/common-password
   grep -E '^deny|^unlock_time|^fail_interval' /etc/security/faillock.conf

   # Prueba de contraseña débil -> devolvió "CONTRASENYA DOLENTA: La contrasenya conté menys de 4 classes de caràcters"
   sudo adduser bohao

   # Prueba de bloqueo por SSH fallando 3+ veces -> devolvió "Permission denied (publickey,password)"
   ssh bohao@localhost

   # Comprobar contador de fallos y bloqueo activo (Valid: V)
   faillock --user bohao

   # Ver registro en systemd-journald (líneas de authentication failure y account temporarily locked)
   journalctl -n 25 _COMM=sshd
   ```

---
---

# PRÁCTICA 2 — `RA1-A3`: Criptografia Aplicada

## 1. Qué se hace en esta práctica (explicación rápida)
Aplicas criptografía en los tres escenarios reales de un sistema: comprobar que un archivo no se ha alterado (**hash**), cifrar archivos sueltos y discos enteros contra robo físico (**GPG, VeraCrypt, BitLocker y LUKS**), y cifrar el tráfico de una web interna con **Apache HTTPS + TLS 1.2/1.3**.

---

## 2. Ejercicio 1 — Parte 1: Integridad y Confidencialidad de ficheros (Linux)

### Qué pide el enunciado
* **Tasca 1 (Hashing):** crear `dades_critiques.txt`, guardar su `SHA-256` en `hash_original.txt`, modificar mínimamente el fichero, recalcular y documentar qué pasa.
* **Tasca 2 (Cifrado simétrico):** cifrar `dades_critiques.txt` con `gpg -c`, comprobar con `cat` que es ilegible, borrar el original, limpiar caché con `gpgconf --kill gpg-agent` y descifrar para recuperarlo.

### Cómo lo hiciste (comandos exactos)
```bash
cd ~/practica3

# Tasca 1: Integridad (SHA-256)
echo "Contrasenya de root: supersecreta123" > dades_critiques.txt
sha256sum dades_critiques.txt > hash_original.txt
cat hash_original.txt
echo "Contrasenya de root: supersecreta123 " > dades_critiques.txt   # Espacio añadido al final
sha256sum dades_critiques.txt                                        # Cambió por completo (efecto avalancha)
sha256sum -c hash_original.txt                                       # Devolvió: dades_critiques.txt: FAILED

# Tasca 2: Confidencialidad (GPG simétrico)
gpg -c dades_critiques.txt                                           # Cifrado AES256.CFB con contraseña
cat dades_critiques.txt.gpg                                          # Ruido binario ilegible
rm dades_critiques.txt                                               # Borrar versión en texto plano
gpgconf --kill gpg-agent                                             # Vaciar caché de contraseña
gpg -d dades_critiques.txt.gpg > dades_critiques.txt                 # Pide clave y recupera el fichero
cat dades_critiques.txt
```

---

## 3. Ejercicio 1 — Parte 2: Protección de datos en reposo (Windows y Linux)

### Tasca 3 — VeraCrypt (Windows Server 2025)
* **Qué pide el enunciado:** crear un volumen en fichero `caixa_forta.hc` en el Escritorio de **500 MB**, algoritmo **AES** y hash **SHA-512**, contraseña >= 12 caracteres y entropía con el ratón; montarlo, crear archivos de texto dentro y desmontarlo.
* **Cómo lo hiciste:**
  1. Instalaste VeraCrypt vía `winget` en PowerShell.
  2. Abriste VeraCrypt -> **Create Volume** -> *Create an encrypted file container* -> *Standard VeraCrypt volume*.
  3. Ruta: `C:\Users\Administrator\Desktop\caixa_forta.hc`.
  4. *Encryption Options:* `AES` + `SHA512-PBKDF2`. Tamaño: `500 MB`. Contraseña > 12 caracteres + mover ratón para llenar la barra de entropía -> *Format*.
  5. En la pantalla principal seleccionaste una letra libre, pulsaste **Mount**, creaste dentro `fitxer_prova1.txt` y `fitxer_prova2.txt`, y pulsaste **Dismount** verificando en el Explorador que la unidad virtual desaparecía y solo quedaba `C:`.

### Tasca 4 — BitLocker sobre VHD (Windows Server 2025)
* **Qué pide el enunciado:** crear un disco virtual VHD de **2 GB** en Documentos (`NTFS`, letra **`B:`**), activar BitLocker con contraseña, guardar la **Recovery Key** fuera de `B:` (captura ocultando la mitad), cifrar solo espacio utilizado en **Modo compatible**, expulsar el VHD y comprobar al remontar que pide contraseña.
* **Cómo lo hiciste:**
  1. Abriste `diskmgmt.msc` -> menú **Action > Create VHD** (2 GB) -> clic derecho **Initialize Disk** -> clic derecho **New Simple Volume** -> NTFS, letra `B:`.
  2. En el Explorador de archivos, clic derecho sobre `B:` -> **Turn on BitLocker** -> elegiste desbloquear con contraseña -> guardaste la Recovery Key de 48 dígitos en un `.txt` en el Escritorio (fuera de `B:`) -> seleccionaste *Encrypt used disk space only* y *Compatible mode* (`AES-CBC 128`).
  3. Expulsaste el disco y volviste a hacer doble clic sobre el `.vhd` -> la unidad `B:` apareció con el candado y mostró la ventana *"BitLocker (B:) Enter password to unlock this drive"*.

### Tasca 5 — LUKS en Ubuntu Server
* **Qué pide el enunciado:** disco virtual de **2 GB** (`/dev/loopX`), inicializar con LUKS (`AES-XTS` 256 bits), abrir en `/dev/mapper/volum_xifrat`, formatear `ext4`, montar en `/mnt`, desmontar y cerrar, y verificar lectura cruda con `dd`.
* **Cómo lo hiciste (comandos exactos):**
  ```bash
  cd ~/practica3_sad
  dd if=/dev/zero of=disc_virtual.img bs=1M count=2048 status=progress
  LOOP=$(sudo losetup -fP --show disc_virtual.img)           # Asignó /dev/loop0
  sudo cryptsetup luksFormat -c aes-xts-plain64 -s 256 "$LOOP"
  sudo cryptsetup luksDump "$LOOP" | head -n 25               # Verificó LUKS2 + argon2id + 256 bits
  sudo cryptsetup open "$LOOP" volum_xifrat
  sudo mkfs.ext4 /dev/mapper/volum_xifrat                     # Formateado el mapper, no loop0
  sudo mount /dev/mapper/volum_xifrat /mnt
  sudo bash -c 'echo "Dades confidencials dins del volum LUKS" > /mnt/prova.txt'
  cat /mnt/prova.txt
  sudo umount /mnt
  sudo cryptsetup close volum_xifrat
  sudo dd if="$LOOP" bs=512 count=10                          # Mostró cabecera LUKS2 + soroll binario ilegible
  ```

---

## 4. Ejercicio 2 — Apache HTTPS + PKI + Hardening TLS (Ubuntu `192.168.121.170`)

### Qué pide el enunciado
1. Instalar **Apache** con una página web de prueba.
2. Generar clave privada y certificado con **OpenSSL** (CA interna o certificado autofirmado).
3. Configurar Apache para usar el certificado y forzar **redirección de HTTP (80) a HTTPS (443)**.
4. Hacer **hardening TLS** permitiendo únicamente **TLS 1.2 y TLS 1.3**.
5. Capturar la web cargando con `https://` y la ventana *"Detalls del certificat"* del navegador.

### Cómo lo hiciste (comandos exactos)
```bash
# 1. Instalación
sudo apt update && sudo apt install -y apache2 openssl

# 2. Clave privada RSA 2048 + Certificado X.509 autofirmado con SAN para la IP del server
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/apache-selfsigned.key \
  -out /etc/ssl/certs/apache-selfsigned.crt \
  -subj "/C=ES/ST=Catalunya/L=Barcelona/O=ITICBCN/OU=ASIX2B/CN=192.168.121.170" \
  -addext "subjectAltName=IP:192.168.121.170,IP:127.0.0.1,DNS:localhost"
sudo chmod 600 /etc/ssl/private/apache-selfsigned.key

# 3. Activar módulos y redirección HTTP 80 -> HTTPS 443 (301) en 000-default.conf
sudo a2enmod ssl rewrite
# En /etc/apache2/sites-available/000-default.conf: Redirect permanent / https://192.168.121.170/

# 4. Configurar certificado y Hardening TLS en default-ssl.conf + ssl.conf
# En default-ssl.conf:
#   SSLProtocol -all +TLSv1.2 +TLSv1.3
#   SSLCipherSuite HIGH:!aNULL:!MD5:!3DES
#   SSLHonorCipherOrder on
sudo a2ensite default-ssl.conf
sudo sed -i 's/^\s*SSLProtocol.*/\tSSLProtocol -all +TLSv1.2 +TLSv1.3/' /etc/apache2/mods-available/ssl.conf
sudo systemctl restart apache2

# 5. Verificación por terminal y navegador
curl -I http://192.168.121.170                                                 # Devolvió 301 Moved Permanently -> https://
echo | openssl s_client -connect 192.168.121.170:443 -tls1_1 2>&1 | grep -E "Protocol|error|alert"  # Falló (bloqueado)
echo | openssl s_client -connect 192.168.121.170:443 -tls1_2 2>&1 | grep -E "Protocol|Cipher"       # Conectó con TLSv1.2
echo | openssl s_client -connect 192.168.121.170:443 -tls1_3 2>&1 | grep -E "Protocol|Cipher"       # Conectó con TLSv1.3
```
En Firefox de Ubuntu Desktop abriste `https://192.168.121.170`, aceptaste el riesgo del certificado autofirmado y abriste *Detalls del certificat* mostrando `ITICBCN`, `ASIX2B`, `CN=192.168.121.170` y `RSA 2048`.

---
---

# PRÁCTICA 3 — `RA2-A1`: Hardening de Servidors Windows

## 1. Qué se hace en esta práctica (explicación rápida)
Aplicas **25 reglas críticas del CIS Benchmark** sobre **Windows Server 2025** para cerrar ataques típicos de servidor: movimiento lateral entre equipos, robo de credenciales en memoria (Mimikatz), protocolos inseguros (LM/NTLM, SMBv1), escalada por instaladores `.msi`, servicio vulnerable `Print Spooler` y falta de auditoría de procesos.

---

## 2. Qué pide el enunciado y cómo lo hiciste (por los 4 bloques)

Todas las directivas de los Bloques 1, 2, 3 y 4 (salvo SMBv1 y Servicios) se aplicaron en **Local Group Policy Editor (`gpedit.msc`)** bajo `Computer Configuration > Windows Settings` / `Administrative Templates`.

### Tasca 1: Bloc 1 — Assignació de drets d'usuari (*User Rights Assignment*)
*Ruta en `gpedit.msc`:* `Security Settings > Local Policies > User Rights Assignment`.
1. **Preparación previa:** Creaste el grupo local `Admins_Remots` (`WIN-8IL0HDJQJ2P\Admins_Remots`) y añadiste tu usuario.
2. **Clics y valores configurados:**
   * `Access this computer from the network`: `Authenticated Users, Administrators`
   * `Allow log on locally`: `Administrators`
   * `Allow log on through Remote Desktop Services`: `WIN-8IL0HDJQJ2P\Admins_Remots, Administrators`
   * `Deny access to this computer from the network`: `Local account, Guests`
   * `Deny log on as a batch job`: `Guests`
   * `Deny log on as a service`: `Guests`
   * `Debug programs`: `Administrators`

### Tasca 2: Bloc 2 — Opcions de seguretat (*Security Options*)
*Ruta en `gpedit.msc`:* `Security Settings > Local Policies > Security Options`.
* `Accounts: Guest account status`: `Disabled`
* `Accounts: Rename administrator account`: `Admin_Sec` *(en tu captura también figuraba `Administrator account status: Disabled`)*
* `Interactive logon: Do not display last signed-in`: `Enabled`
* `Interactive logon: Message text` y `Message title for users attempting to log on`: *"Sistema privat d'us exclusiu per a personal autoritzat. Tota activitat queda..."*
* `Microsoft network client: Digitally sign communications (always)`: `Enabled`
* `Microsoft network server: Digitally sign communications (always)`: `Enabled`
* `Network access: Do not allow anonymous enumeration of SAM accounts and shares`: `Enabled`
* `Network security: LAN Manager authentication level`: `Send NTLMv2 response only. Refuse LM & NTLM`
* `User Account Control: Behavior of the elevation prompt for administrators in Admin Approval Mode`: `Prompt for credentials on the secure desktop`

### Tasca 3: Bloc 3 — Auditoria Avançada (*Advanced Audit Policy*)
*Ruta en `gpedit.msc`:* `Security Settings > Advanced Audit Policy Configuration > System Audit Policies - Local Group Policy Object`.
* `Account Logon > Audit Credential Validation`: `Success and Failure`
* `Account Management > Audit User Account Management`: `Success and Failure`
* `Logon/Logoff > Audit Logon`: `Success and Failure`
* `Detailed Tracking > Audit Process Creation`: `Success`
* `Policy Change > Audit Audit Policy Change`: `Success`

### Tasca 4: Bloc 4 — Plantilles Administratives, Tallafocs i Serveis
1. **Plantillas Administrativas (`gpedit.msc`):**
   * `Windows Components > AutoPlay Policies > Turn off Autoplay`: `Enabled` (`All drives`).
   * `Windows Components > Windows Installer > Always install with elevated privileges`: `Disabled`.
   * `System > Audit Process Creation > Include command line in process creation events`: `Enabled`.
2. **SMBv1 en PowerShell como Administrador:**
   ```powershell
   Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
   Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol   # Devolvió False
   ```
3. **Windows Firewall (`wf.msc`):** Activado en los 3 perfiles (*Domain*, *Private*, *Public*) bloqueando tráfico entrante por defecto.
4. **Control de Servicios (`services.msc`):** Detuviste y pusiste en `Disabled` **3 servicios** (los justificaste en tu PDF):
   * **Print Spooler:** evita vulnerabilidades críticas de ejecución remota y escalada de privilegios (*PrintNightmare*).
   * **Printer Extensions and Notifications:** queda sin función al desactivar el Print Spooler y reduce superficie de ataque.
   * **Remote Registry:** evita consultas o modificaciones remotas no autorizadas del Registro de Windows.

### Pruebas finales en `eventvwr.msc`
En **Windows Logs > Security** generaste y capturaste los eventos tras provocar un inicio de sesión fallido y lanzar comandos:
* **Event ID `4625`:** fallo de inicio de sesión (`Logon`).
* **Event ID `4688`:** creación de proceso (`Process Creation`) registrando la línea de comandos gracias a las reglas 19 y 24.

---
---

# PRÁCTICA 4 — `RA2-A2`: Hardening de Servidors Linux

## 1. Qué se hace en esta práctica (explicación rápida)
Aplicas **25 controles del CIS Benchmark Level 1** sobre **Ubuntu 26.04 LTS** (`isard@isardvdi`) cubriendo acceso remoto SSH, firewall UFW, parámetros de red del kernel, permisos de ficheros y `umask`, auditoría del kernel (`auditd`) y actualizaciones automáticas, y pasas la auditoría **Lynis** antes y después de proteger GRUB.

---

## 2. Qué pide el enunciado y cómo lo hiciste (los 5 bloques + pruebas)

### Bloc 1: Bastionat del servei SSH (7 reglas)
* **Qué pide:** permisos `600 root:root` en `/etc/ssh/sshd_config`, deshabilitar login `root`, límite `MaxAuthTries 4`, quitar `X11Forwarding`, cerrar sesiones inactivas (`ClientAliveInterval 300` / `ClientAliveCountMax 0`), permitir solo grupo `sshusers` y quitar cifrados débiles (`CBC`, `3DES`).
* **Cómo lo hiciste:**
  * Creaste el grupo `sshusers` (con `isard` dentro) y el usuario de prueba `usuari_bloquejat` (fuera del grupo).
  * Pusiste las directivas en `/etc/ssh/sshd_config.d/00-hardening.conf`:
    ```text
    PermitRootLogin no
    MaxAuthTries 4
    X11Forwarding no
    ClientAliveInterval 300
    ClientAliveCountMax 0
    AllowGroups sshusers
    Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
    ```
  * Ejecutaste `sudo sshd -t`, verificaste con `sudo sshd -T | grep -E "permitrootlogin|maxauthtries|x11forwarding|clientalive|allowgroups|ciphers"`, reiniciaste `ssh`, y aseguraste `/etc/ssh/sshd_config`:
    ```bash
    sudo chown root:root /etc/ssh/sshd_config
    sudo chmod 600 /etc/ssh/sshd_config
    ls -l /etc/ssh/sshd_config   # -rw------- 1 root root
    ```

### Bloc 2: Tallafocs i serveis de xarxa (5 reglas)
* **Qué pide:** instalar y activar `UFW` con `deny incoming` (permitiendo SSH antes), proteger `loopback` (`127.0.0.0/8`), deshabilitar `avahi-daemon` y bloquear `dccp` en `/etc/modprobe.d/`.
* **Cómo lo hiciste:**
  * Configuraste UFW (`ufw status verbose` mostró `22/tcp (OpenSSH) ALLOW IN`, `Anywhere on lo ALLOW IN`, `DENY IN 127.0.0.0/8` y `::1`, `ALLOW OUT Anywhere on lo`, política por defecto `deny (entrada), allow (salida)`).
  * Ejecutaste para `avahi-daemon` (quedó `Loaded: masked`):
    ```bash
    sudo systemctl stop avahi-daemon.service avahi-daemon.socket 2>/dev/null || true
    sudo systemctl disable avahi-daemon.service avahi-daemon.socket 2>/dev/null || true
    sudo systemctl mask avahi-daemon.service avahi-daemon.socket 2>/dev/null || true
    ```
  * Bloqueaste `dccp` en `/etc/modprobe.d/dccp.conf` (`install dccp /bin/true` y `blacklist dccp`), ejecutaste `sudo rmmod dccp` y verificaste con `modprobe -n -v dccp`.

### Bloc 3: Paràmetres del nucli / `sysctl` (5 reglas)
* **Qué pide:** `ip_forward = 0`, `accept_redirects = 0` (IPv4 e IPv6 `all/default`), `icmp_echo_ignore_broadcasts = 1`, `rp_filter = 1` y `tcp_syncookies = 1`.
* **Cómo lo hiciste:** Creaste el archivo en `/etc/sysctl.d/` con esos parámetros y recargaste con `sudo sysctl --system` (sobrescribiendo valores previos como `rp_filter = 2` hasta quedar todo a `0` y `1`).

### Bloc 4: Permisos de fitxers crítics i entorn (4 reglas)
* **Qué pide:** `/etc/passwd` y `/etc/group` en `644 root:root`, bit sticky (`chmod +t`) en directorios `world-writable` y `umask 027`.
* **Cómo lo hiciste:**
  ```bash
  sudo chown root:root /etc/passwd /etc/group
  sudo chmod 644 /etc/passwd /etc/group
  sudo df --local -P | awk '{if (NR!=1) print $6}' | xargs -I '{}' find '{}' -xdev -type d \( -perm -0002 -a ! -perm -1000 \) -exec chmod a+t {} + 2>/dev/null
  ls -ld /tmp /var/tmp    # Ambos drwxrwxrwt

  sudo sed -i 's/^UMASK.*/UMASK\t\t027/' /etc/login.defs
  echo "umask 027" | sudo tee /etc/profile.d/99-umask.sh > /dev/null
  sudo chmod 644 /etc/profile.d/99-umask.sh
  grep -q "umask 027" /etc/bash.bashrc || echo "umask 027" | sudo tee -a /etc/bash.bashrc > /dev/null
  ```

### Bloc 5: Auditoria, registres i actualitzacions (4 reglas)
* **Qué pide:** activar `auditd`, vigilar `/etc/sudoers`, `/var/log/sudo.log` y comandos privilegiados, restringir permisos en `/var/log`, y activar `unattended-upgrades`.
* **Cómo lo hiciste:**
  * Activaste `auditd` y cargaste reglas (`sudo augenrules --load` + `sudo auditctl -l`) para `-w /etc/sudoers -p wa -k scope`, `-w /etc/sudoers.d/ -p wa -k scope`, `-w /var/log/sudo.log -p wa -k sudo_log_file`, y ejecución de `/usr/bin/sudo` y `/usr/bin/su`.
  * Eliminaste `/etc/sudoers.d/99-sudo-log` (`sudo rm -f`) porque Ubuntu 26.04 usa `sudo-rs` y arrojaba `unknown setting: 'logfile'` para `Defaults logfile="/var/log/sudo.log"`.
  * Restringiste permisos en logs: `sudo find /var/log -type f -exec chmod g-wx,o-rwx "{}" +`.
  * Activaste actualizaciones automáticas comprobando `/etc/apt/apt.conf.d/20auto-upgrades` (`Update-Package-Lists "1"` y `Unattended-Upgrade "1"`).

### Pruebas finales de funcionamiento y Lynis
1. **Reinicio y persistencia:** Ejecutaste `sudo reboot` y comprobaste `sudo ufw status` y `sudo systemctl is-active auditd ssh`.
2. **Pruebas SSH:**
   * `ssh $USER@127.0.0.1` (`isard`) -> **Entró correctamente**.
   * `ssh root@127.0.0.1` -> **Bloqueado** (`Permission denied`).
   * `ssh usuari_bloquejat@127.0.0.1` -> **Bloqueado** (`Permission denied`).
3. **Lynis inicial:** Ejecutaste `sudo lynis audit system` -> obtuvo **Hardening index: 68** (`265 tests`).
4. **Regla extra GRUB (`CIS 1.4.2`) y Lynis final:** Aplicaste `root:root` y `og-rwx` sobre `/boot/grub/grub.cfg` y volviste a pasar `sudo lynis audit system` -> el **Hardening index se mantuvo en 68 (265 tests)** porque las sugerencias restantes de Lynis (antimalware, IDS o contraseña de GRUB) quedan fuera de las 25 reglas de la práctica.
