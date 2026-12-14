# Manual Maestro de Estrategia para el Examen Práctico — MP0378 SAD (RA1 y RA2)

> **Escenario del examen:** Dos máquinas virtuales en IsardVDI (**Windows Server** y **Linux Server**), enunciado práctico en vivo, acceso permitido a Internet y a este repositorio (**sin IA**).  
> **Objetivo de este manual:** Ir directo de "me piden X" a "comprobar A, ejecutar B y verificar C" sin perder tiempo ni auto-bloquearte fuera de las máquinas.

---

## Estrategia General de Combate (Diagrama y Reglas de Oro)

```mermaid
flowchart LR
    F0["FASE 0: Reconocimiento<br/>(NO tocar nada aun)<br/>Ver distro, usuario, AD vs Workgroup,<br/>discos, puertos y archivos previos"] --> F1["FASE 1: Leer TODO el enunciado<br/>Anotar numeros exactos<br/>(dias, intentos, puertos, nombres)"]
    F1 --> F2["FASE 2: Aplicar cambios por orden seguro<br/>1. Usuarios/Grupos VIP<br/>2. Politicas internas/SSH/Kernel<br/>3. Firewall (abrir acceso antes)<br/>4. Auditoria y servicios"]
    F2 --> F3["FASE 3: Pruebas destructivas al FINAL<br/>Fallos de login, bloqueos, reboot,<br/>Lynis, dd, curl, openssl s_client"]
    F3 --> F4["FASE 4: Evidencias / Entregable<br/>Comprobar persistencia tras reboot<br/>y revisar checklist"]
```

### 5 Reglas de Supervivencia antes de tocar un solo comando
1. **No te cortes la rama en la que estás sentado:**
   * En **Linux:** Crea el usuario/grupo (`sshusers`) y métete dentro **antes** de poner `AllowGroups`. Abre `ufw allow OpenSSH` **antes** de `ufw enable`. Ejecuta `sudo sshd -t` **antes** de reiniciar `ssh`.
   * En **Windows:** Crea `Admins_Remots` y métete dentro **antes** de restringir RDP. Si renombras `Administrator` (`Admin_Sec`), **no lo deshabilites** salvo que tengas otra cuenta dentro de `Administrators` verificada. Si activas el Firewall por RDP, asegúrate de tener regla entrante para el puerto `3389` antes de bloquear entradas.
   * *Plan B si la lías:* En IsardVDI siempre puedes entrar por la **consola VNC del navegador** aunque se caiga SSH o RDP.
2. **Lee los números del enunciado, no asumas los de clase:** En la práctica pedían 10 caracteres, 90 días, 3 intentos; en el examen pueden pedir **12 caracteres, 60 días, 5 intentos, puerto 2222 o volumen de 1 GB**. Adapta cada número al enunciado.
3. **Primero comprueba qué hay ya configurado:** A veces la VM de examen ya trae reglas previas (por ejemplo, otro fichero en `/etc/sysctl.d/` o `/etc/ssh/sshd_config.d/` que sobrescribe tu valor, o una GPO de dominio en lugar de local).
4. **Deja las pruebas de fallo/bloqueo para el final:** Primero configura todo, haz `reboot` / `gpupdate /force`, y al final provoca los fallos de login o bloqueos para sacar los logs limpios.
5. **Si te atascas en una sintaxis concreta:** Ve al final de este documento, a la sección de **Webs Oficiales de Referencia** (extraídas de los PDFs de la asignatura).

---

# FASE 0: Checklist Inicial Obligatoria (Ejecutar nada más abrir cada VM)

## Check 0A — Antes de tocar nada en LINUX

Copia y pega este bloque de reconocimiento en la terminal de Linux para saber exactamente qué máquina te ha tocado:

```bash
echo "=== OS y Kernel ==="
cat /etc/os-release | grep -E "^(NAME|VERSION)="
uname -r

echo "=== Usuario actual y sudo ==="
whoami
id
sudo --version | head -n 2
sudo -l

echo "=== Red y puertos abiertos ==="
ip -4 a | grep inet
ss -tulpn

echo "=== Discos y loop devices ==="
lsblk
losetup -a

echo "=== Configs previas que pueden pisar lo tuyo ==="
ls -la /etc/ssh/sshd_config.d/
ls -la /etc/sysctl.d/
sudo ufw status
```

**Qué debes mirar en esa salida (decisiones críticas):**
* **¿Qué distro es?** Si es **Ubuntu 26.04+** y `sudo --version` dice **`sudo-rs`**, recuerda que `Defaults logfile="/var/log/sudo.log"` en `/etc/sudoers.d/` da error (`unknown setting: 'logfile'`); en `sudo` clásico (Debian 13 / Ubuntu 22-24) sí funciona.
* **¿Hay ficheros en `/etc/ssh/sshd_config.d/` o `/etc/sysctl.d/`?** En Linux los ficheros con número más alto (`99-...`) o orden alfabético posterior mandan (en `sshd_config.d/`, ojo: **en OpenSSH gana el PRIMER valor encontrado**, por eso el nuestro debe llamarse `00-hardening.conf`; en `sysctl.d/`, **gana el ÚLTIMO fichero**, por eso el nuestro debe llamarse `99-hardening.conf` o `zz-hardening.conf`!).
* **¿Qué `/dev/loopX` están libres?** En Ubuntu con `snap`, `loop0..loopN` están ocupados; usa siempre `losetup -fP --show` en lugar de escribir `/dev/loop0` a mano.

---

## Check 0B — Antes de tocar nada en WINDOWS SERVER

Abre **PowerShell como Administrador** y pega esto:

```powershell
# 1. ¿Es Workgroup (local) o Active Directory (Dominio)?
(Get-CimInstance Win32_ComputerSystem).PartOfDomain
(Get-CimInstance Win32_ComputerSystem).Domain
(Get-CimInstance Win32_ComputerSystem).DomainRole
# DomainRole: 2 o 3 = Servidor normal / miembro; 4 o 5 = Domain Controller (AD)

# 2. Usuario actual y administradores existentes
whoami
Get-LocalUser | Select-Object Name, Enabled
Get-LocalGroupMember -Group "Administrators" -ErrorAction SilentlyContinue

# 3. IP y discos disponibles (por si piden VHD / BitLocker)
Get-NetIPAddress -AddressFamily IPv4 | Select-Object InterfaceAlias, IPAddress
Get-Volume | Select-Object DriveLetter, FileSystemLabel, FileSystem, SizeRemaining

# 4. Estado actual de SMBv1 y Firewall
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

**Qué debes mirar en esa salida (decisiones críticas):**
* **¿`PartOfDomain` es `False` (Workgroup) o `True` (Dominio / DC)?**
  * Si es **Workgroup** (`False`): usa **`secpol.msc`** / **`gpedit.msc`** y **`lusrmgr.msc`** (`compmgmt.msc`).
  * Si es **Domain Controller** (`True`, `DomainRole` 4 o 5): usa **`gpmc.msc`** (*Default Domain Policy* o *Default Domain Controllers Policy*, dentro de `Computer Configuration > Policies > Windows Settings...`) y **`dsa.msc`** para usuarios y grupos (porque `lusrmgr.msc` no funciona en un DC).
* **¿Qué cuentas admin existen?** Nunca deshabilites el último administrador activo. Anota el nombre exacto de tu usuario admin antes de renombrar `Administrator`.

---

# PARTE 1: LINUX SERVER — Guía "Si me pide ESTO -> Haz ESTO"

## Bloque L1: Políticas de Contraseñas (`RA1-A1`)

### Si pide: "Caducidad máxima X días y edad mínima Y días"
1. Edita `/etc/login.defs` (afecta a usuarios **nuevos**):
   ```bash
   sudo nano /etc/login.defs
   ```
   Ajusta (ejemplo `90` y `2`):
   ```text
   PASS_MAX_DAYS   90
   PASS_MIN_DAYS   2
   PASS_WARN_AGE   7
   ```
2. **Si pide aplicarlo también a un usuario que YA existe:**
   ```bash
   sudo chage -M 90 -m 2 NOMBRE_USUARIO
   sudo chage -l NOMBRE_USUARIO
   ```

### Si pide: "Longitud mínima X caracteres y complejidad (4 clases / créditos)"
1. Instala el módulo si no está:
   ```bash
   sudo apt update && sudo apt install -y libpam-pwquality
   ```
2. Edita `/etc/security/pwquality.conf`:
   ```bash
   sudo nano /etc/security/pwquality.conf
   ```
   * **Si pide "4 clases" (mayúsculas, minúsculas, números y símbolos):**
     ```ini
     minlen = 10
     minclass = 4
     enforce_for_root
     ```
   * **Si el enunciado habla específicamente de "créditos" (ej. mínimo 1 de cada tipo):**
     ```ini
     minlen = 10
     dcredit = -1
     ucredit = -1
     lcredit = -1
     ocredit = -1
     enforce_for_root
     ```
     *(Recuerda: en `pwquality`, los números negativos `-1` significan "al menos 1 carácter de ese tipo obligatorio": `d`=dígito, `u`=mayúscula, `l`=minúscula, `o`=símbolo).*
3. Comprueba que `pam_pwquality.so` está activo en `/etc/pam.d/common-password`:
   ```bash
   grep pam_pwquality /etc/pam.d/common-password
   ```

### Si pide: "Recordar las últimas N contraseñas (Historial)"
Edita `/etc/pam.d/common-password`:
```bash
sudo nano /etc/pam.d/common-password
```
Justo **ENCIMA** de la línea de `pam_unix.so`, añade (ejemplo `remember=3`):
```text
password        requisite                       pam_pwhistory.so remember=3 use_authtok
```
*(No olvides `use_authtok` al final; hace que reutilice la contraseña ya pedida por `pwquality` sin pedirla dos veces).*

### Cómo verificar L1 en vivo
```bash
grep -E '^(PASS_MAX_DAYS|PASS_MIN_DAYS)' /etc/login.defs
grep -E '^(minlen|minclass|dcredit|ucredit|lcredit|ocredit)' /etc/security/pwquality.conf
grep 'pam_pwhistory' /etc/pam.d/common-password

# Prueba creando usuario con clave débil (debe rechazarla):
sudo adduser usuari_prova
```

---

## Bloque L2: Bloqueo de Cuentas por Fuerza Bruta y Auditoría (`RA1-A1`)

### Si pide: "Bloquear tras X intentos fallidos durante Y minutos y reiniciar contador tras Z minutos"
1. **Primero** pasa los minutos a segundos (`30 min = 1800`, `15 min = 900`). Edita `/etc/security/faillock.conf`:
   ```bash
   sudo nano /etc/security/faillock.conf
   ```
   Descomenta o añade:
   ```ini
   deny = 3
   unlock_time = 1800
   fail_interval = 900
   ```
2. **Segundo** activa `pam_faillock.so` en `/etc/pam.d/common-auth` (rodeando `pam_unix.so` exactamente en este orden):
   ```bash
   sudo nano /etc/pam.d/common-auth
   ```
   ```text
   auth    required                        pam_faillock.so preauth
   auth    [success=1 default=ignore]      pam_unix.so nullok
   auth    [default=die]                   pam_faillock.so authfail
   auth    sufficient                      pam_faillock.so authsucc
   ```
3. **Tercero** añade el control de cuenta en `/etc/pam.d/common-account` (al principio del bloque `account`):
   ```bash
   sudo nano /etc/pam.d/common-account
   ```
   ```text
   account required                        pam_faillock.so
   ```

### Cómo probar y demostrar L2 (y desbloquear si lo piden)
```bash
# 1. Provocar 3 fallos por SSH contra un usuario de prueba:
ssh usuari_prova@127.0.0.1

# 2. Ver intentos y estado de bloqueo (columna Valid: V = bloqueo activo):
sudo faillock --user usuari_prova

# 3. Ver logs de autenticación:
sudo journalctl -n 25 _COMM=sshd
# O si existe auth.log:
sudo tail -n 25 /var/log/auth.log

# 4. Desbloquear manualmente si el profesor lo pide:
sudo faillock --user usuari_prova --reset
```

---

## Bloque L3: Integridad (Hash) y Cifrado Simétrico de Ficheros (`RA1-A3`)

### Si pide: "Verificar integridad con SHA-256"
```bash
echo "Contrasenya de root: supersecreta123" > dades_critiques.txt
sha256sum dades_critiques.txt > hash_original.txt
cat hash_original.txt

# Modificar mínimamente (1 carácter o espacio):
echo "Contrasenya de root: supersecreta123 " > dades_critiques.txt
sha256sum dades_critiques.txt
sha256sum -c hash_original.txt   # Debe salir FAILED
```

### Si pide: "Cifrar un fichero con GPG (simétrico) y recuperarlo"
```bash
gpg -c dades_critiques.txt                 # Pide contraseña -> crea .gpg
cat dades_critiques.txt.gpg                # Verificar ilegible (si rompe terminal: reset)
rm dades_critiques.txt                     # Borrar original en claro
gpgconf --kill gpg-agent                   # Limpiar caché para que vuelva a pedir clave
gpg -d dades_critiques.txt.gpg > dades_critiques.txt
cat dades_critiques.txt
```

### Si pide: "Cifrar un fichero con OpenSSL (alternativa a GPG)"
```bash
openssl enc -aes-256-cbc -pbkdf2 -salt -in dades_critiques.txt -out dades_critiques.txt.enc
rm dades_critiques.txt
openssl enc -aes-256-cbc -pbkdf2 -d -in dades_critiques.txt.enc -out dades_critiques.txt
```

---

## Bloque L4: Cifrado de Disco con LUKS (`RA1-A3`)

### Si pide: "Crear disco/imagen virtual de X GB, cifrarlo con LUKS, formatear, montar y verificar"
```bash
# 1. Instalar cryptsetup si falta
sudo apt update && sudo apt install -y cryptsetup

# 2. Crear fichero de 2 GB (2048 MB) y asignarlo a un /dev/loopX libre
dd if=/dev/zero of=disc_virtual.img bs=1M count=2048 status=progress
LOOP=$(sudo losetup -fP --show disc_virtual.img)
echo "$LOOP"

# 3. Formatear con LUKS (AES-XTS 256 bits) -> escribir YES en mayúsculas
sudo cryptsetup luksFormat -c aes-xts-plain64 -s 256 "$LOOP"
sudo cryptsetup luksDump "$LOOP" | head -n 25

# 4. Abrir volumen cifrado y formatear EL MAPPER (nunca el /dev/loopX!)
sudo cryptsetup open "$LOOP" volum_xifrat
sudo mkfs.ext4 /dev/mapper/volum_xifrat

# 5. Montar, probar, desmontar y cerrar
sudo mount /dev/mapper/volum_xifrat /mnt
echo "Dades secretes" | sudo tee /mnt/prova.txt
df -h /mnt
sudo umount /mnt
sudo cryptsetup close volum_xifrat

# 6. Lectura cruda sin descifrar (debe salir ruido ilegible)
sudo dd if="$LOOP" bs=512 skip=40000 count=4 | hexdump -C | head -n 20
```

### Si ADEMÁS pide: "Montaje automático / semiautomático al arranque con Keyfile y `/etc/crypttab`"
*(Esto era el punto opcional 5.5 de la práctica; tenlo a mano por si entra en examen).*
```bash
# 1. Crear fichero de clave seguro (solo lectura root)
sudo dd if=/dev/urandom of=/root/luks.key bs=4096 count=1
sudo chmod 400 /root/luks.key

# 2. Añadir el keyfile a una keyslot del volumen LUKS (te pedirá la contraseña actual)
sudo cryptsetup luksAddKey "$LOOP" /root/luks.key

# 3. Sacar el UUID del dispositivo LUKS (no del mapper)
sudo blkid "$LOOP"

# 4. Añadir línea en /etc/crypttab (sustituye EL_UUID)
# Formato: <nombre_mapper>  UUID=<EL_UUID>  <ruta_keyfile>  luks
echo 'volum_xifrat UUID=PEGA_AQUI_EL_UUID /root/luks.key luks' | sudo tee -a /etc/crypttab

# 5. Probar arranque con cryptdisks_start y montar
sudo cryptdisks_start volum_xifrat
sudo mount /dev/mapper/volum_xifrat /mnt
```
*(Nota: si usas un fichero `.img` con `losetup`, tras un `reboot` habría que reasociar el loop o usar un disco/partición real `/dev/sdX` en la VM para que `/etc/crypttab` lo encuentre solo al arrancar).*

---

## Bloque L5: Apache HTTPS + PKI + Hardening TLS (`RA1-A3`)

### Paso 1: Instalar Apache + OpenSSL y crear web de prueba
```bash
sudo apt update && sudo apt install -y apache2 openssl
ip -4 a
sudo tee /var/www/html/index.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"><title>Web Segura</title></head>
<body><h1>Servidor Web Seguro HTTPS</h1></body>
</html>
EOF
```

### Paso 2: Elegir RUTA A (Certificado Autofirmado) o RUTA B (CA Propia + CSR)

#### RUTA A — Certificado Autofirmado rápido (sustituye `TU_IP`)
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/apache-selfsigned.key \
  -out /etc/ssl/certs/apache-selfsigned.crt \
  -subj "/C=ES/ST=Catalunya/L=Barcelona/O=ITICBCN/OU=ASIX2/CN=TU_IP" \
  -addext "subjectAltName=IP:TU_IP,DNS:localhost"

sudo chmod 600 /etc/ssl/private/apache-selfsigned.key
```

#### RUTA B — PKI completa con CA propia interna + CSR (si el enunciado exige crear una CA y firmar un CSR)
```bash
mkdir -p ~/pki && cd ~/pki

# 1. Crear Autoridad de Certificación (CA) propia
openssl genrsa -out ca.key 2048
openssl req -x509 -new -nodes -key ca.key -sha256 -days 1095 -out ca.crt \
  -subj "/C=ES/ST=Catalunya/L=Barcelona/O=ITICBCN/CN=CA-Interna"

# 2. Crear clave privada del servidor Apache y su CSR (petición de certificado)
sudo openssl genrsa -out /etc/ssl/private/apache-selfsigned.key 2048
sudo chmod 600 /etc/ssl/private/apache-selfsigned.key
openssl req -new -key /etc/ssl/private/apache-selfsigned.key -out server.csr \
  -subj "/C=ES/ST=Catalunya/L=Barcelona/O=ITICBCN/CN=TU_IP"

# 3. Fichero de extensiones SAN (para que el navegador acepte la IP/DNS)
cat > san.ext << 'EOF'
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
subjectAltName = IP:TU_IP,DNS:localhost
EOF

# 4. Firmar el CSR del servidor con la CA interna -> genera el certificado final .crt
sudo openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out /etc/ssl/certs/apache-selfsigned.crt -days 365 -sha256 -extfile san.ext

# 5. Verificar que la CA firma al certificado
openssl verify -CAfile ca.crt /etc/ssl/certs/apache-selfsigned.crt
```
*(Si usas la Ruta B, además puedes copiar `ca.crt` a tu navegador si el enunciado pide instalar la CA de confianza).*

### Paso 3: Redirección HTTP (80) -> HTTPS (443) y Hardening TLS (solo 1.2 y 1.3)
```bash
sudo a2enmod ssl rewrite

sudo tee /etc/apache2/sites-available/000-default.conf > /dev/null << 'EOF'
<VirtualHost *:80>
    DocumentRoot /var/www/html
    RewriteEngine On
    RewriteCond %{HTTPS} off
    RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
EOF

sudo tee /etc/apache2/sites-available/default-ssl.conf > /dev/null << 'EOF'
<VirtualHost *:443>
    DocumentRoot /var/www/html
    SSLEngine on
    SSLCertificateFile      /etc/ssl/certs/apache-selfsigned.crt
    SSLCertificateKeyFile   /etc/ssl/private/apache-selfsigned.key
    SSLProtocol -all +TLSv1.2 +TLSv1.3
    SSLCipherSuite HIGH:!aNULL:!MD5:!3DES
    SSLHonorCipherOrder on
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
EOF

sudo sed -i 's/^\s*SSLProtocol.*/\tSSLProtocol -all +TLSv1.2 +TLSv1.3/' /etc/apache2/mods-available/ssl.conf
sudo a2ensite default-ssl.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
```

### Paso 4: Comprobar redirección y versiones TLS
```bash
curl -I http://127.0.0.1                                                # Debe dar 301 -> https://
echo | openssl s_client -connect 127.0.0.1:443 -tls1_1 2>&1 | grep -E "Protocol|error|alert"  # Debe FALLAR
echo | openssl s_client -connect 127.0.0.1:443 -tls1_2 2>&1 | grep -E "Protocol|Cipher"       # Debe CONECTAR
echo | openssl s_client -connect 127.0.0.1:443 -tls1_3 2>&1 | grep -E "Protocol|Cipher"       # Debe CONECTAR
```

---

## Bloque L6: Hardening de Servidors Linux — 25 Reglas CIS (`RA2-A2`)

### 6.1 Bastionat SSH (7 reglas)
```bash
# Preparar grupo VIP y usuario de prueba ANTES de restringir SSH
sudo groupadd sshusers
sudo usermod -aG sshusers "$USER"
sudo adduser --disabled-password --gecos "" usuari_bloquejat
echo "usuari_bloquejat:Proba1234!" | sudo chpasswd

# Regla 1.1: permisos estrictos sobre sshd_config
sudo chown root:root /etc/ssh/sshd_config
sudo chmod 600 /etc/ssh/sshd_config

# Reglas 1.2 a 1.7 en 00-hardening.conf (00- gana primero en OpenSSH)
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null << 'EOF'
PermitRootLogin no
MaxAuthTries 4
X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 0
AllowGroups sshusers
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
EOF

sudo sshd -t
sudo sshd -T | grep -E "permitrootlogin|maxauthtries|x11forwarding|clientalive|allowgroups|ciphers"
sudo systemctl restart ssh
```

### 6.2 Cortafuegos UFW, loopback, `avahi-daemon` y `dccp` (5 reglas)
```bash
sudo apt install -y ufw
sudo ufw allow OpenSSH                # SIEMPRE antes de deny incoming / enable!
# Si también hay Apache HTTPS en la misma VM:
# sudo ufw allow 80/tcp; sudo ufw allow 443/tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on lo
sudo ufw allow out on lo
sudo ufw deny in from 127.0.0.0/8
sudo ufw deny in from ::1
sudo ufw --force enable
sudo ufw status verbose

# Deshabilitar avahi-daemon
sudo systemctl stop avahi-daemon.service avahi-daemon.socket 2>/dev/null || true
sudo systemctl disable avahi-daemon.service avahi-daemon.socket 2>/dev/null || true
sudo systemctl mask avahi-daemon.service avahi-daemon.socket 2>/dev/null || true

# Bloquear dccp en el kernel
sudo tee /etc/modprobe.d/dccp.conf > /dev/null << 'EOF'
install dccp /bin/true
blacklist dccp
EOF
sudo rmmod dccp 2>/dev/null || true
modprobe -n -v dccp
```

### 6.3 Parámetros del Kernel / `sysctl` (5 reglas)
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
*(Comprueba en la salida que `rp_filter` queda en `1` y no en `2` por culpa de otro archivo en `/etc/sysctl.d/`).*

### 6.4 Permisos críticos, Sticky Bit y `umask 027` (4 reglas)
```bash
sudo chown root:root /etc/passwd /etc/group
sudo chmod 644 /etc/passwd /etc/group

# Aplicar bit sticky a cualquier directorio world-writable que no lo tenga
sudo df --local -P | awk '{if (NR!=1) print $6}' | xargs -I '{}' find '{}' -xdev -type d \( -perm -0002 -a ! -perm -1000 \) -exec chmod a+t {} + 2>/dev/null
ls -ld /tmp /var/tmp

# umask 027 en perfiles y login.defs
sudo sed -i 's/^UMASK.*/UMASK\t\t027/' /etc/login.defs
echo "umask 027" | sudo tee /etc/profile.d/99-umask.sh > /dev/null
sudo chmod 644 /etc/profile.d/99-umask.sh
grep -q "umask 027" /etc/bash.bashrc || echo "umask 027" | sudo tee -a /etc/bash.bashrc > /dev/null
```

### 6.5 Auditoría `auditd`, `/var/log`, `unattended-upgrades` y Lynis + GRUB (4 reglas + pruebas)
```bash
# 1. auditd
sudo apt install -y auditd audispd-plugins
sudo systemctl enable --now auditd

# 2. Log de sudo (solo si es sudo clásico; en Ubuntu 26.04 sudo-rs NO soporta Defaults logfile!)
if ! sudo --version | grep -qi "sudo-rs"; then
  echo 'Defaults logfile="/var/log/sudo.log"' | sudo tee /etc/sudoers.d/99-sudo-log > /dev/null
  sudo chmod 440 /etc/sudoers.d/99-sudo-log
  sudo visudo -c
fi

# Reglas auditd para sudoers, sudo.log y comandos privilegiados
sudo tee /etc/audit/rules.d/99-hardening.rules > /dev/null << 'EOF'
-w /etc/sudoers -p wa -k scope
-w /etc/sudoers.d/ -p wa -k scope
-w /var/log/sudo.log -p wa -k sudo_log_file
-a always,exit -F path=/usr/bin/sudo -F perm=x -F auid>=1000 -F auid!=unset -k privileged
-a always,exit -F path=/usr/bin/su -F perm=x -F auid>=1000 -F auid!=unset -k privileged
EOF
sudo augenrules --load
sudo auditctl -l

# 3. Permisos restrictivos en /var/log
sudo find /var/log -type f -exec chmod g-wx,o-rwx "{}" +

# 4. Actualizaciones automáticas
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -f noninteractive unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades
```

**Reinicio, pruebas SSH, Lynis y GRUB (CIS 1.4.2 y opcional 1.4.1):**
```bash
sudo reboot
```
Tras reiniciar:
```bash
# Comprobar persistencia y SSH
sudo ufw status
sudo systemctl is-active auditd ssh
ssh "$USER"@127.0.0.1          # Debe entrar
ssh root@127.0.0.1             # Debe denegar (PermitRootLogin no)
ssh usuari_bloquejat@127.0.0.1 # Debe denegar (AllowGroups sshusers)

# Lynis inicial (+ exportar HTML con aha / ver con w3m)
sudo apt install -y lynis aha w3m
sudo lynis audit system | sudo tee /tmp/lynis_inicial.txt
# Exportar en HTML si lo piden:
# sudo lynis audit system | aha --black --title "Auditoria Lynis - $(hostname)" > /tmp/sortida-lynis.html

# CIS 1.4.2: Proteger permisos de GRUB
sudo chown root:root /boot/grub/grub.cfg
sudo chmod og-rwx /boot/grub/grub.cfg
ls -l /boot/grub/grub.cfg

# Si ADEMÁS piden CIS 1.4.1 (contraseña de GRUB):
# 1) Ejecuta: grub-mkpasswd-pbkdf2  (copia el hash grub.pbkdf2.sha512...)
# 2) Añade a /etc/grub.d/40_custom:
#    set superusers="root"
#    password_pbkdf2 root PEGA_EL_HASH_AQUI
# 3) Ejecuta: sudo update-grub

# Lynis final para comparar puntuación
sudo lynis audit system
```

---

# PARTE 2: WINDOWS SERVER — Guía "Si me pide ESTO -> Haz ESTO"

*(Recuerda el Check 0B: en Workgroup usa `secpol.msc` / `gpedit.msc` + `lusrmgr.msc`; en Active Directory / DC usa `gpmc.msc` + `dsa.msc`)*.

## Bloque W1: Contraseñas, Bloqueo y Auditoría de Logon (`RA1-A1`)

### Si pide: "Política de contraseñas y bloqueo"
1. Abre `Win + R` -> **`secpol.msc`** (o en `gpmc.msc` -> `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies`).
2. **`Account Policies > Password Policy`:**
   * *Enforce password history:* `3` (o el del enunciado)
   * *Maximum password age:* `90` días *(configura primero la máxima antes que la mínima)*
   * *Minimum password age:* `2` días
   * *Minimum password length:* `10` caracteres
   * *Password must meet complexity requirements:* **Enabled**
3. **`Account Policies > Account Lockout Policy`:**
   * *Account lockout threshold:* `3` intentos
   * *Account lockout duration:* `30` minutos
   * *Reset account lockout counter after:* `15` minutos
4. **Auditoría básica (si solo es RA1-A1):** `Local Policies > Audit Policy > Audit logon events` -> marcar **Success** y **Failure**.
5. **Aplicar al instante:** En PowerShell Admin ejecuta **`gpupdate /force`**.

### Cómo probar W1 y sacar los Event IDs `4625` y `4740`
1. Crea usuario de prueba en `compmgmt.msc` > *Local Users and Groups* > *Users* (en PowerShell: `New-LocalUser -Name "test_sad" -NoPassword` o desde GUI prueba clave `1234` -> captura error de contraseña débil).
2. Créalo con contraseña válida (desmarcando *User must change password at next logon*).
3. Cierra sesión o bloquea (`Win + L`) y falla **3 veces** su clave -> al 4º intento aparece *"The referenced account is currently locked out"*.
4. Entra como Admin, abre `Win + R` -> **`eventvwr.msc`** > `Windows Logs > Security` > *Filter Current Log*:
   * **`4625`**: fallo previo de inicio de sesión.
   * **`4740`**: cuenta bloqueada.
5. **Si piden desbloquearla:** `compmgmt.msc` > Usuarios > doble clic en el usuario > desmarcar *Account is locked out* (o en PowerShell: `Unlock-LocalUser -Name "test_sad"`).

---

## Bloque W2: Hashing, VeraCrypt y BitLocker (`RA1-A3` en Windows)

### Si pide: "Hash SHA-256 en PowerShell"
```powershell
"Contrasenya de root: supersecreta123" | Out-File -Encoding utf8 dades_critiques.txt
Get-FileHash dades_critiques.txt -Algorithm SHA256
```

### Si pide: "Contenedor cifrado con VeraCrypt"
1. **Create Volume** -> *Create an encrypted file container* -> *Standard VeraCrypt volume*.
2. Ruta en Escritorio (ej. `caixa_forta.hc`), Algoritmo **AES** + Hash **SHA-512**, Tamaño **500 MB**, Contraseña >= 12 caracteres, mover ratón para entropía -> **Format**.
3. Pantalla principal: elegir letra libre (`V:`) -> *Select File* -> **Mount** -> probar creando archivos en `V:` -> **Dismount**.

### Si pide: "BitLocker sobre disco virtual VHD"
1. `Win + R` -> **`diskmgmt.msc`** -> menú *Action > Create VHD* -> **2 GB** (en Documentos) -> clic derecho en el disco -> *Initialize Disk* (GPT/MBR) -> clic derecho en espacio sin asignar -> *New Simple Volume* -> formato **NTFS**, letra **`B:`**.
2. Explorador de archivos -> clic derecho en `B:` -> **Turn on BitLocker** -> usar **contraseña** -> guardar **Recovery Key en archivo FUERA de `B:`** -> *Encrypt used disk space only* -> **Compatible mode** -> Iniciar cifrado.
3. Para probar: clic derecho en `B:` -> *Eject* (o en `diskmgmt.msc` > *Detach VHD*) -> doble clic al `.vhd` -> aparece el candado y pide contraseña.

---

## Bloque W3: Hardening Windows Server 2025 — 25 Reglas CIS (`RA2-A1`)

### Preparación previa en PowerShell Admin (Regla 3 y chequeo)
```powershell
# Crear grupo Admins_Remots y añadir tu usuario actual
New-LocalGroup -Name "Admins_Remots" -Description "Acceso RDP autorizado"
$me = (whoami).Split('\')[-1]
Add-LocalGroupMember -Group "Admins_Remots" -Member $me
Get-LocalGroupMember -Group "Admins_Remots"
```
*(Si estás en Active Directory, créalo en `dsa.msc`)*.

### Bloque 1 — `User Rights Assignment` (`gpedit.msc` > `Computer Configuration > Windows Settings > Security Settings > Local Policies > User Rights Assignment`)
1. `Access this computer from the network`: **solo** `Administrators`, `Authenticated Users`.
2. `Allow log on locally`: **solo** `Administrators`.
3. `Allow log on through Remote Desktop Services`: `Administrators`, `Admins_Remots`.
4. `Deny access to this computer from the network`: `Guests`, `Local account`.
5. `Deny log on as a batch job` y `Deny log on as a service`: `Guests` (en ambas).
6. `Debug programs`: **solo** `Administrators`.

### Bloque 2 — `Security Options` (`... > Local Policies > Security Options`)
7. `Accounts: Guest account status`: **Disabled**.
8. `Accounts: Rename administrator account`: **Enabled** -> `Admin_Sec` *(¡OJO: no deshabilites `Administrator account status` si no tienes otro admin verificado!)*.
9. `Interactive logon: Do not display last signed-in` *(o `last user name`)*: **Enabled**.
10. `Interactive logon: Message title` y `Message text`: banner legal de acceso restringido.
11. `Microsoft network client: Digitally sign communications (always)`: **Enabled**.
12. `Microsoft network server: Digitally sign communications (always)`: **Enabled**.
13. `Network access: Do not allow anonymous enumeration of SAM accounts and shares`: **Enabled**.
14. `Network security: LAN Manager authentication level`: **Send NTLMv2 response only. Refuse LM & NTLM**.
15. `UAC: Behavior of the elevation prompt for administrators in Admin Approval Mode`: **Prompt for credentials on the secure desktop**.
* *(Extra clave para el Bloque 3)*: `Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings`: **Enabled**.

### Bloque 3 — `Advanced Audit Policy Configuration` (`... > System Audit Policies`)
16. `Account Logon > Audit Credential Validation`: **Success and Failure**.
17. `Account Management > Audit User Account Management`: **Success and Failure**.
18. `Logon/Logoff > Audit Logon`: **Success and Failure**.
19. `Detailed Tracking > Audit Process Creation`: **Success**.
20. `Policy Change > Audit Audit Policy Change`: **Success**.

### Bloque 4 — Plantillas Administrativas, Firewall y Serveis
En `gpedit.msc` > `Computer Configuration > Administrative Templates`:
* **21.** `Windows Components > AutoPlay Policies > Turn off Autoplay`: **Enabled** -> **All drives**.
* **22.** `Windows Components > Windows Installer > Always install with elevated privileges`: **Disabled**.
* **24.** `System > Audit Process Creation > Include command line in process creation events`: **Enabled**.

En **PowerShell como Administrador** (Regla 23 SMBv1 + Regla 25 Firewall + Regla 26 Servicios + `gpupdate`):
```powershell
# Regla 23: Deshabilitar SMBv1
Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol

# Regla 25: Windows Firewall activo en los 3 perfiles (Domain, Private, Public) bloqueando entrantes
# (OJO: Si usas RDP desde fuera, habilita primero la regla de Remote Desktop o añade tu IP!)
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True -DefaultInboundAction Block -DefaultOutboundAction Allow
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
# Abrir wf.msc para verificar y comprobar que ICMPv4 Echo Request-In está deshabilitado si lo pide

# Regla 26: Desactivar Print Spooler y revisar servicios innecesarios candidatos
Stop-Service -Name Spooler -Force
Set-Service -Name Spooler -StartupType Disabled

# Comprobar cuáles de estos servicios innecesarios existen para desactivar al menos 2 más:
Get-Service -Name Audiosrv, bthserv, RemoteRegistry, PrintNotify, WSearch, XblAuthManager, XboxGipSvc -ErrorAction SilentlyContinue | Select-Object Name, DisplayName, Status, StartType
# Ejemplo para desactivar dos extra (si existen en tu server):
# Stop-Service -Name PrintNotify, RemoteRegistry -Force
# Set-Service -Name PrintNotify, RemoteRegistry -StartupType Disabled

# Aplicar todas las GPOs al instante:
gpupdate /force
```

### Cómo probar W3 en `eventvwr.msc` (`4625` y `4688`)
1. Provoca un error de login (ej. `runas /user:Admin_Sec cmd` poniendo mal la contraseña, o fallo por RDP).
2. Ejecuta un comando con argumentos en CMD/PowerShell: `whoami /all` o `ipconfig /all`.
3. Abre `eventvwr.msc` > `Windows Logs > Security` > *Filter Current Log*:
   * Filtra **`4625`**: señala `Account Name`, `Source Network Address`, `Logon Type` (`2` local, `3` red, `10` RDP) y `Failure Reason` (`0xC000006A` clave errónea / `0xC0000064` usuario inexistente).
   * Filtra **`4688`**: busca `whoami.exe` / `ipconfig.exe` y comprueba que aparece el campo **`Process Command Line`** con los argumentos completos.

---

# PARTE 3: Botiquín Rápido y Webs Oficiales Permitidas

## Qué comprobar si algo falla en el examen
| Síntoma | Causa más probable | Solución inmediata |
| :--- | :--- | :--- |
| En Linux no aplica tu regla de `sshd_config.d` | Hay otro fichero en `/etc/ssh/sshd_config.d/` con un número menor (en SSH gana el primero) o línea activa en `/etc/ssh/sshd_config` | `sudo sshd -T \| grep <directiva>` para ver qué gana; nombra tu archivo `00-hardening.conf` o comenta la línea en `/etc/ssh/sshd_config` |
| En Linux `rp_filter` sigue saliendo `2` | Otro archivo en `/etc/sysctl.d/` (ej. `99-isard-...conf`) se carga después | Pon el tuyo como `zz-hardening.conf` o revisa `grep -rn rp_filter /etc/sysctl*` |
| `sudo` da error `unknown setting: 'logfile'` | Estás en Ubuntu 26.04 con `sudo-rs` | Elimina `/etc/sudoers.d/99-sudo-log` (`sudo rm -f ...`) |
| `ufw enable` te ha cortado el SSH | No diste `ufw allow OpenSSH` antes | Entra por consola VNC de Isard y ejecuta `sudo ufw allow OpenSSH` |
| `Event ID 4688` sale sin línea de comandos | Falta la regla 24 (`Include command line in process creation events`) o falta `gpupdate /force` | Actívala en `Administrative Templates > System > Audit Process Creation` y ejecuta `gpupdate /force` |
| `Advanced Audit Policy` no registra eventos en Windows | Las políticas de auditoría básica pisan a las avanzadas | Activa `Audit: Force audit policy subcategory settings...` en `Security Options` + `gpupdate /force` |
| En Windows `gpupdate /force` o `secpol.msc` no deja fijar Edad Mínima `2` | La Edad Máxima actual es menor o `0` | Configura primero *Maximum password age* (`90`) y luego *Minimum password age* (`2`) |

---

## Webs Oficiales de Referencia (Extraídas de los PDFs de la asignatura)

Si necesitas consultar documentación oficial durante el examen (sin IA):

### Linux — PAM, Contraseñas, Bloqueo y Hardening
* Ubuntu Server User Management & Security: https://ubuntu.com/server/docs/how-to/security/user-management/
* Server World Debian — PAM Password Rules (`pwquality` / `pwhistory`): https://www.server-world.info/en/note?os=Debian_13&p=pam&f=1
* Server World Debian — `pam_faillock`: https://www.server-world.info/en/note?os=Debian_13&p=pam&f=2
* ArchWiki Security — Passwords (muy claro para PAM): https://wiki.archlinux.org/title/Security#Passwords
* CIS Debian Linux 13 Benchmark (Moodle ITICBCN): https://educaciodigital.cat/iticbcn/moodle/pluginfile.php/96026/mod_assign/intro/CIS_Debian_Linux_13_Benchmark_v1.1.0.pdf

### Criptografía — Hash, GPG, LUKS, Apache HTTPS & TLS
* `sha256sum` Manual: https://man7.org/linux/man-pages/man1/sha256sum.1.html
* GnuPG Manual & `gpg-agent`: https://gnupg.org/documentation/manuals/gnupg/
* LUKS Cheat Sheet (`cryptsetup`): https://mahdi-n0rouzi.github.io/luks-cheatsheet/
* LUKS boot volume (`/etc/crypttab` + keyfile en Ubuntu): https://discourse.ubuntu.com/t/add-an-additional-luks-volume-to-be-opened-at-boot-time-to-my-24-10-installation/57367/2
* DigitalOcean — Self-Signed SSL Certificate for Apache (Ubuntu): https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-22-04
* SSL.com — Disable TLS 1.0 and 1.1 in Apache: https://www.ssl.com/guide/disable-tls-1-0-and-1-1-apache-nginx/
* VeraCrypt Documentation: https://veracrypt.io/en/Documentation.html

### Windows Server — `secpol.msc`, Auditoría, BitLocker y CIS
* Microsoft Learn — Audit Logon Events: https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/basic-audit-logon-events
* Microsoft Learn — `Get-FileHash` (PowerShell): https://learn.microsoft.com/ca-es/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-7.6
* Microsoft Learn — BitLocker: https://learn.microsoft.com/es-es/windows/security/operating-system-security/data-protection/bitlocker/
* CIS Microsoft Windows Server 2025 Benchmark PDF: https://rayasec.com/wp-content/uploads/CIS-Benchmark/Microsoft-Windows-Server/CIS_Microsoft_Windows_Server_2025_Benchmark_v1.0.0.pdf
