# Guia Practica de Examen — LINUX SERVER (MP0378 SAD: RA1 y RA2)

> **Uso en examen:** Abre este archivo cuando estes delante de la VM de **Linux**. Esta ordenado de arriba a abajo en el orden seguro para no auto-bloquearte. **Adapta siempre los numeros** (dias, intentos, puertos, tamanos, IPs) al enunciado real.

---

## Reglas de Supervivencia (Antes de tocar nada)

1. **No te cortes la rama:**
   * Crea el grupo `sshusers` y mete a tu usuario **antes** de poner `AllowGroups sshusers`.
   * Ejecuta `sudo ufw allow OpenSSH` **antes** de `sudo ufw enable`.
   * Ejecuta `sudo sshd -t` **antes** de reiniciar `ssh`.
   * Plan B si pierdes SSH: entra por la **consola VNC** de IsardVDI.
2. **Orden de ficheros en `/etc/`:**
   * En `/etc/ssh/sshd_config.d/` gana el **PRIMER** valor encontrado -> nombra el tuyo **`00-hardening.conf`**.
   * En `/etc/sysctl.d/` gana el **ULTIMO** fichero -> nombra el tuyo **`99-hardening.conf`** (o `zz-hardening.conf` si hay otro `99-`).
3. **Deja las pruebas destructivas para el final:** primero configura todo, haz `reboot` y al final provoca fallos de login, bloqueos y pasa `Lynis`.

---

## FASE 0: Check Inicial Obligatorio (Copiar y pegar al abrir la VM)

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

**Que mirar en la salida:**
* Si `sudo --version` dice **`sudo-rs`** (Ubuntu 26.04+), **no** uses `Defaults logfile="/var/log/sudo.log"` en `/etc/sudoers.d/` porque da error.
* Anota tu IP (`ip -4 a`) para Apache/TLS y mira que `/dev/loopX` estan ocupados por `snap`.

---

## BLOQUE 1: Usuarios, Contrasenas y Bloqueo PAM (`RA1-A1`)

### 1.1 Edad maxima y minima de contrasenas
Edita `/etc/login.defs` (afecta a usuarios **nuevos**):
```bash
sudo nano /etc/login.defs
```
Ajusta segun el enunciado (ejemplo `90` y `2`):
```text
PASS_MAX_DAYS   90
PASS_MIN_DAYS   2
PASS_WARN_AGE   7
```
Si pide aplicarlo a un usuario que **YA existe**:
```bash
sudo chage -M 90 -m 2 NOMBRE_USUARIO
sudo chage -l NOMBRE_USUARIO
```

### 1.2 Longitud minima y complejidad
```bash
sudo apt update && sudo apt install -y libpam-pwquality
sudo nano /etc/security/pwquality.conf
```
* **Si pide "4 clases" (mayusculas, minusculas, numeros, simbolos):**
  ```ini
  minlen = 10
  minclass = 4
  enforce_for_root
  ```
* **Si pide "creditos" (ej. minimo 1 de cada tipo):**
  ```ini
  minlen = 10
  dcredit = -1
  ucredit = -1
  lcredit = -1
  ocredit = -1
  enforce_for_root
  ```
Comprueba que `pam_pwquality.so` esta activo en `/etc/pam.d/common-password`:
```bash
grep pam_pwquality /etc/pam.d/common-password
```

### 1.3 Historial de contrasenas (`pam_pwhistory`)
Edita `/etc/pam.d/common-password` y justo **ENCIMA** de `pam_unix.so` anade (ejemplo `remember=3`):
```text
password        requisite                       pam_pwhistory.so remember=3 use_authtok
```
*(Imprescindible `use_authtok` para no pedir la clave dos veces).*

### 1.4 Bloqueo tras intentos fallidos (`pam_faillock`)
1. Pasa los minutos del enunciado a **segundos** (ej. `30 min = 1800`, `15 min = 900`). Edita `/etc/security/faillock.conf`:
   ```ini
   deny = 3
   unlock_time = 1800
   fail_interval = 900
   ```
2. Edita `/etc/pam.d/common-auth` rodeando `pam_unix.so` exactamente en este orden:
   ```text
   auth    required                        pam_faillock.so preauth
   auth    [success=1 default=ignore]      pam_unix.so nullok
   auth    [default=die]                   pam_faillock.so authfail
   auth    sufficient                      pam_faillock.so authsucc
   ```
3. Edita `/etc/pam.d/common-account` y pon al principio del bloque `account`:
   ```text
   account required                        pam_faillock.so
   ```

### 1.5 Comprobacion rapida de configuracion (sin bloquear nada aun)
```bash
grep -E '^(PASS_MAX_DAYS|PASS_MIN_DAYS)' /etc/login.defs
grep -E '^(minlen|minclass|dcredit|ucredit|lcredit|ocredit)' /etc/security/pwquality.conf
grep 'pam_pwhistory' /etc/pam.d/common-password
grep -E '^(deny|unlock_time|fail_interval)' /etc/security/faillock.conf
```

---

## BLOQUE 2: Hash, Cifrado de Ficheros y LUKS (`RA1-A3`)

### 2.1 Integridad con SHA-256
```bash
echo "Contrasenya de root: supersecreta123" > dades_critiques.txt
sha256sum dades_critiques.txt > hash_original.txt
cat hash_original.txt

# Modificar 1 caracter (ej. espacio al final) y comprobar fallo:
echo "Contrasenya de root: supersecreta123 " > dades_critiques.txt
sha256sum dades_critiques.txt
sha256sum -c hash_original.txt
```

### 2.2 Cifrado simetrico con GPG (o OpenSSL)
**GPG:**
```bash
gpg -c dades_critiques.txt                 # Crea .gpg
cat dades_critiques.txt.gpg                # Verificar ilegible (si rompe terminal: reset)
rm dades_critiques.txt                     # Borrar original en claro
gpgconf --kill gpg-agent                   # Limpiar cache para que vuelva a pedir clave
gpg -d dades_critiques.txt.gpg > dades_critiques.txt
cat dades_critiques.txt
```
**OpenSSL (si piden openssl en vez de gpg):**
```bash
openssl enc -aes-256-cbc -pbkdf2 -salt -in dades_critiques.txt -out dades_critiques.txt.enc
rm dades_critiques.txt
openssl enc -aes-256-cbc -pbkdf2 -d -in dades_critiques.txt.enc -out dades_critiques.txt
```

### 2.3 Cifrado de disco virtual con LUKS (`cryptsetup`)
```bash
sudo apt update && sudo apt install -y cryptsetup

# 1. Crear fichero de 2 GB (adapta count= en MB si piden otro tamano) y asignar loop libre
dd if=/dev/zero of=disc_virtual.img bs=1M count=2048 status=progress
LOOP=$(sudo losetup -fP --show disc_virtual.img)
echo "$LOOP"

# 2. Formatear con LUKS (escribir YES en mayusculas)
sudo cryptsetup luksFormat -c aes-xts-plain64 -s 256 "$LOOP"
sudo cryptsetup luksDump "$LOOP" | head -n 25

# 3. Abrir y formatear EL MAPPER (NUNCA /dev/loopX!)
sudo cryptsetup open "$LOOP" volum_xifrat
sudo mkfs.ext4 /dev/mapper/volum_xifrat

# 4. Montar, probar, desmontar y cerrar
sudo mount /dev/mapper/volum_xifrat /mnt
echo "Dades secretes" | sudo tee /mnt/prova.txt
df -h /mnt
sudo umount /mnt
sudo cryptsetup close volum_xifrat

# 5. Lectura cruda sin descifrar (ruido binario ilegible)
sudo dd if="$LOOP" bs=512 skip=40000 count=4 | hexdump -C | head -n 20
```

**Si ADEMAS piden montaje automatico con Keyfile y `/etc/crypttab`:**
```bash
sudo dd if=/dev/urandom of=/root/luks.key bs=4096 count=1
sudo chmod 400 /root/luks.key
sudo cryptsetup luksAddKey "$LOOP" /root/luks.key
sudo blkid "$LOOP"
# Sustituye PEGA_AQUI_EL_UUID por el UUID devuelto arriba:
echo 'volum_xifrat UUID=PEGA_AQUI_EL_UUID /root/luks.key luks' | sudo tee -a /etc/crypttab
sudo cryptdisks_start volum_xifrat
sudo mount /dev/mapper/volum_xifrat /mnt
```

---

## BLOQUE 3: Apache HTTPS + PKI + Hardening TLS (`RA1-A3`)

### 3.1 Instalar Apache + OpenSSL y crear web de prueba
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

### 3.2 Certificado: elige RUTA A (Autofirmado) o RUTA B (CA propia + CSR)

#### RUTA A — Certificado autofirmado rapido (sustituye `TU_IP`)
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/apache-selfsigned.key \
  -out /etc/ssl/certs/apache-selfsigned.crt \
  -subj "/C=ES/ST=Catalunya/L=Barcelona/O=ITICBCN/OU=ASIX2/CN=TU_IP" \
  -addext "subjectAltName=IP:TU_IP,DNS:localhost"
sudo chmod 600 /etc/ssl/private/apache-selfsigned.key
```

#### RUTA B — PKI con CA propia + CSR (si exigen CA y firma de CSR)
```bash
mkdir -p ~/pki && cd ~/pki

# 1. CA propia
openssl genrsa -out ca.key 2048
openssl req -x509 -new -nodes -key ca.key -sha256 -days 1095 -out ca.crt \
  -subj "/C=ES/ST=Catalunya/L=Barcelona/O=ITICBCN/CN=CA-Interna"

# 2. Clave privada del servidor y CSR
sudo openssl genrsa -out /etc/ssl/private/apache-selfsigned.key 2048
sudo chmod 600 /etc/ssl/private/apache-selfsigned.key
openssl req -new -key /etc/ssl/private/apache-selfsigned.key -out server.csr \
  -subj "/C=ES/ST=Catalunya/L=Barcelona/O=ITICBCN/CN=TU_IP"

# 3. Extensiones SAN (sustituye TU_IP!)
cat > san.ext << 'EOF'
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
subjectAltName = IP:TU_IP,DNS:localhost
EOF

# 4. Firmar CSR con la CA -> genera .crt final
sudo openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out /etc/ssl/certs/apache-selfsigned.crt -days 365 -sha256 -extfile san.ext

# 5. Verificar cadena
openssl verify -CAfile ca.crt /etc/ssl/certs/apache-selfsigned.crt
```

### 3.3 Redireccion HTTP (80) -> HTTPS (443) y Hardening TLS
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

### 3.4 Comprobar redireccion y versiones TLS
```bash
curl -I http://127.0.0.1                                                # 301 -> https://
echo | openssl s_client -connect 127.0.0.1:443 -tls1_1 2>&1 | grep -E "Protocol|error|alert"  # Debe FALLAR
echo | openssl s_client -connect 127.0.0.1:443 -tls1_2 2>&1 | grep -E "Protocol|Cipher"       # Debe CONECTAR
echo | openssl s_client -connect 127.0.0.1:443 -tls1_3 2>&1 | grep -E "Protocol|Cipher"       # Debe CONECTAR
```

---

## BLOQUE 4: Hardening Linux — 25 Reglas CIS (`RA2-A2`)

### 4.1 Bastionat SSH (7 reglas)
```bash
# Preparar grupo VIP y usuario de prueba ANTES de AllowGroups
sudo groupadd sshusers
sudo usermod -aG sshusers "$USER"
sudo adduser --disabled-password --gecos "" usuari_bloquejat
echo "usuari_bloquejat:Proba1234!" | sudo chpasswd

# Permisos estrictos sobre sshd_config
sudo chown root:root /etc/ssh/sshd_config
sudo chmod 600 /etc/ssh/sshd_config

# 00-hardening.conf gana primero en OpenSSH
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

### 4.2 Cortafuegos UFW, Loopback, `avahi-daemon` y `dccp` (5 reglas)
```bash
sudo apt install -y ufw
sudo ufw allow OpenSSH                # SIEMPRE antes de deny incoming / enable!
# Si hay Apache HTTPS en la misma VM, abre tambien 80 y 443:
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

### 4.3 Parametros del Kernel / `sysctl` (5 reglas)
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
*(Si `rp_filter` sale `2`, renombra el archivo a `/etc/sysctl.d/zz-hardening.conf` y repite `sudo sysctl --system`).*

### 4.4 Permisos criticos, Sticky Bit y `umask 027` (4 reglas)
```bash
sudo chown root:root /etc/passwd /etc/group
sudo chmod 644 /etc/passwd /etc/group

# Sticky bit a directorios world-writable que no lo tengan
sudo df --local -P | awk '{if (NR!=1) print $6}' | xargs -I '{}' find '{}' -xdev -type d \( -perm -0002 -a ! -perm -1000 \) -exec chmod a+t {} + 2>/dev/null
ls -ld /tmp /var/tmp

# umask 027
sudo sed -i 's/^UMASK.*/UMASK\t\t027/' /etc/login.defs
echo "umask 027" | sudo tee /etc/profile.d/99-umask.sh > /dev/null
sudo chmod 644 /etc/profile.d/99-umask.sh
grep -q "umask 027" /etc/bash.bashrc || echo "umask 027" | sudo tee -a /etc/bash.bashrc > /dev/null
```

### 4.5 Auditoria `auditd`, `/var/log`, `unattended-upgrades` y GRUB (4 reglas + Lynis)
```bash
# 1. auditd
sudo apt install -y auditd audispd-plugins
sudo systemctl enable --now auditd

# 2. Log de sudo (solo si es sudo clasico; en sudo-rs da error)
if ! sudo --version | grep -qi "sudo-rs"; then
  echo 'Defaults logfile="/var/log/sudo.log"' | sudo tee /etc/sudoers.d/99-sudo-log > /dev/null
  sudo chmod 440 /etc/sudoers.d/99-sudo-log
  sudo visudo -c
fi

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

# 4. Actualizaciones automaticas
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -f noninteractive unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades

# 5. CIS 1.4.2: Permisos GRUB
sudo chown root:root /boot/grub/grub.cfg
sudo chmod og-rwx /boot/grub/grub.cfg
ls -l /boot/grub/grub.cfg
```

**Si ADEMAS piden CIS 1.4.1 (contrasena en GRUB):**
```bash
grub-mkpasswd-pbkdf2   # Copia el hash grub.pbkdf2.sha512...
# Anade al final de /etc/grub.d/40_custom:
#   set superusers="root"
#   password_pbkdf2 root PEGA_EL_HASH_AQUI
sudo update-grub
```

---

## BLOQUE 5: Pruebas Finales (Hacer AL TERMINAR TODO)

### 5.1 Reiniciar y comprobar persistencia
```bash
sudo reboot
```
Tras reiniciar:
```bash
sudo ufw status
sudo systemctl is-active auditd ssh
```

### 5.2 Pruebas SSH (grupo VIP y root)
```bash
ssh "$USER"@127.0.0.1          # Debe entrar
ssh root@127.0.0.1             # Debe denegar
ssh usuari_bloquejat@127.0.0.1 # Debe denegar
```

### 5.3 Pruebas de contrasena debil y bloqueo `faillock`
```bash
# Probar rechazo de clave debil:
sudo adduser usuari_prova

# Provocar 3 fallos por SSH contra usuari_prova (si esta en sshusers; si no, por su / consola):
ssh usuari_prova@127.0.0.1

# Ver bloqueo activo (Valid: V) y logs:
sudo faillock --user usuari_prova
sudo journalctl -n 25 _COMM=sshd
sudo tail -n 25 /var/log/auth.log

# Desbloquear manualmente si lo piden:
sudo faillock --user usuari_prova --reset
```

### 5.4 Auditoria Lynis
```bash
sudo apt install -y lynis aha w3m
sudo lynis audit system | sudo tee /tmp/lynis_audit.txt
# Si piden HTML:
# sudo lynis audit system | aha --black --title "Auditoria Lynis - $(hostname)" > /tmp/sortida-lynis.html
```

---

## Botiquin Rapido Linux

| Sintoma | Causa probable | Solucion inmediata |
| :--- | :--- | :--- |
| No aplica una regla de `sshd_config.d` | Otro archivo con numero menor o linea en `/etc/ssh/sshd_config` | `sudo sshd -T \| grep <directiva>` y pon `00-hardening.conf` |
| `rp_filter` sigue saliendo `2` | Otro archivo en `/etc/sysctl.d/` se carga despues | Renombra a `zz-hardening.conf` o busca `grep -rn rp_filter /etc/sysctl*` |
| `sudo` da error `unknown setting: 'logfile'` | Ubuntu 26.04+ con `sudo-rs` | `sudo rm -f /etc/sudoers.d/99-sudo-log` |
| `ufw enable` te corto el SSH | Faltaba `ufw allow OpenSSH` antes | Entra por consola VNC de Isard y ejecuta `sudo ufw allow OpenSSH` |
| `mkfs.ext4` sobre `/dev/loopX` falla o borra LUKS | Formateaste el loop en vez del mapper | Repite `luksFormat` + `open` y formatea `/dev/mapper/volum_xifrat` |

---

## Webs Oficiales Permitidas (Linux)
* Ubuntu Server User Management & Security: https://ubuntu.com/server/docs/how-to/security/user-management/
* Server World Debian — PAM (`pwquality` / `pwhistory`): https://www.server-world.info/en/note?os=Debian_13&p=pam&f=1
* Server World Debian — `pam_faillock`: https://www.server-world.info/en/note?os=Debian_13&p=pam&f=2
* ArchWiki Security — Passwords: https://wiki.archlinux.org/title/Security#Passwords
* CIS Debian Linux 13 Benchmark (Moodle): https://educaciodigital.cat/iticbcn/moodle/pluginfile.php/96026/mod_assign/intro/CIS_Debian_Linux_13_Benchmark_v1.1.0.pdf
* `sha256sum`: https://man7.org/linux/man-pages/man1/sha256sum.1.html
* GnuPG Manual: https://gnupg.org/documentation/manuals/gnupg/
* LUKS Cheat Sheet: https://mahdi-n0rouzi.github.io/luks-cheatsheet/
* LUKS `/etc/crypttab` + keyfile: https://discourse.ubuntu.com/t/add-an-additional-luks-volume-to-be-opened-at-boot-time-to-my-24-10-installation/57367/2
* DigitalOcean — Self-Signed SSL Apache: https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-22-04
* SSL.com — Disable TLS 1.0/1.1 Apache: https://www.ssl.com/guide/disable-tls-1-0-and-1-1-apache-nginx/
