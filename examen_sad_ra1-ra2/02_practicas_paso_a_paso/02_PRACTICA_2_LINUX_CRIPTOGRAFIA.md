# Practica 2 (RA1-A3) — LINUX SERVER: Criptografia Aplicada

> **Como usar este archivo:** Es 100% autocontenido para estudiar la parte de **Linux Server** de la Practica 2 desde cero. Cubre integridades con Hash, cifrado de archivos con GPG/OpenSSL, discos virtuales cifrados con LUKS, y servidor web Apache con HTTPS/TLS.

---

## 1. Contexto de Linux Server (desde cero)

### Que problema de seguridad resuelve
Esta practica protege los datos de **tres formas** distintas:
1. **Integridad de archivos (`sha256sum`):** detectar si alguien ha alterado aunque sea un solo caracter de un fichero importante.
2. **Confidencialidad en disco (GPG y LUKS):** si alguien entra al servidor o roba el disco duro, que no pueda leer tus ficheros sueltos ni el volumen entero.
3. **Confidencialidad en red (Apache HTTPS + TLS):** una web normal por **HTTP** (puerto `80`) envia usuarios y contrasenas en **texto plano**, asi que cualquiera en la red puede leerlos escuchando el trafico (*sniffing*). Pasandola a **HTTPS** (puerto `443`) todo el trafico viaja cifrado.

### Mini-glosario basico (Linux Cripto)
* **Hash (`sha256sum`):** Huella digital unica de un archivo. **No cifra** (es irreversible); solo comprueba que el archivo no ha cambiado (**integridad**). Cambiar 1 bit cambia todo el hash (**efecto avalancha**).
* **Cifrado simetrico (`gpg -c` / `openssl enc` / `LUKS`):** Usa **la misma contrasena** para cifrar y para descifrar. Es rapidisimo para archivos grandes y discos.
* **Cifrado asimetrico y PKI (`.key`, `.csr`, `.crt`, CA):** Usa **dos claves**: una **privada** (`.key`, secreta del servidor) y una **publica** (va dentro del certificado `.crt`).
  * **CSR (`.csr`):** Solicitud que generas con los datos de tu servidor para que una **CA** (Autoridad de Certificacion) te firme el certificado.
  * **Autofirmado:** Te firmas tu propio certificado sin una CA externa. **Ojo trampa:** el navegador saca aviso rojo porque no conoce a quien firma, **pero el trafico SI viaja cifrado igual**.
* **Dispositivo `/dev/loopX` vs `/dev/mapper/...`:** En LUKS, `/dev/loopX` es el archivo de disco virtual **cifrado por fuera**; cuando lo abres con `cryptsetup open`, Linux crea un puente descifrado en `/dev/mapper/volum_xifrat`. **Siempre formateas el mapper, nunca el loop.**
* **TLS 1.2 y TLS 1.3:** Protocolos modernos seguros para HTTPS. Las versiones viejas (`SSLv2`, `SSLv3`, `TLS 1.0`, `TLS 1.1`) estan rotas y hay que bloquearlas.

---

## 2. Enunciado literal oficial — Partes de Linux (`SAD-RA1-A3`)

> *Transcripcion literal de las partes de Linux del PDF `SAD-RA1-A3 Criptografia aplicada`:*

### Exercici 1 — Part 1: Integritat i Confidencialitat de fitxers
**Tasca 1: Comprovació de la Integritat (Hashing)**
1. Crea un fitxer `dades_critiques.txt` amb una línia de text (p. ex. `"Contrasenya de root: supersecreta123"`).
2. Calcula el hash SHA-256 i guarda el resultat a `hash_original.txt`.
3. Edita `dades_critiques.txt` i fes una modificació mínima (p. ex. una lletra o un espai al final).
4. Torna a calcular el hash SHA-256 i compara'l documentant què ha passat.

**Tasca 2: Garantir la Confidencialitat (Xifratge i Recuperació)**
1. Xifra `dades_critiques.txt` amb una eina de xifratge simètric (`gpg -c dades_critiques.txt` o `openssl enc`).
2. Fes un `cat` o `less` del fitxer xifrat per comprovar que no és llegible.
3. Esborra el fitxer original `dades_critiques.txt` perquè només quedi la versió xifrada.
4. Desxifra'l per recuperar el fitxer original (si no demana contrasenya, neteja la caché amb `gpgconf --kill gpg-agent`).

### Exercici 1 — Part 2, Tasca 5: Xifratge de disc amb LUKS
1. **Preparació de l'entorn:** Afegeix un disc virtual de **2 GB** (`/dev/loopX`) a la màquina virtual de Linux.
2. **Xifratge amb LUKS:** Inicialitza el disc amb `cryptsetup luksFormat /dev/loopX` (xifratge **AES-XTS de 256 bits**) i crea una contrasenya.
3. **Obertura i formatatge:** Obre'l amb `cryptsetup open /dev/loopX volum_xifrat` i crea sistema de fitxers `ext4` amb `mkfs.ext4 /dev/mapper/volum_xifrat`.
4. **Muntatge i tancament:** Munta la unitat (p. ex. `/mnt`), comprova accés, desmunta-la i tanca-la amb `cryptsetup close volum_xifrat`.
5. **Clau d'arrencada (Opcional avançat):** Configura un `keyfile`, afegeix-lo amb `cryptsetup luksAddKey`, edita `/etc/crypttab`, reinicia, executa `cryptdisks_start <nom_volum>` i munta manualment.
6. **Verificació:** Lectura crua a nivell de blocs sense desxifrar (`dd if=/dev/loopX bs=512 count=10`) comprovant que surt soroll inintel·ligible.

### Exercici 2: Apache HTTPS + PKI + Hardening TLS
* Instal·lar i configurar un servidor web **Apache** que mostri una pàgina de prova.
* Integrar el servidor amb la **PKI** utilitzant **OpenSSL** per generar una petició de certificat (**CSR**) i emetre el certificat digital (CA pròpia interna o certificat autosignat).
* Configurar Apache perquè utilitzi les claus de la PKI (certificat i clau privada) i forci el **readreçament automàtic d'HTTP a HTTPS (port 80 a 443)**.
* Realitzar un **hardening bàsic del xifratge**, assegurant que només es permetin protocols segurs (**TLS 1.2 i TLS 1.3**).
* **Lliurables:** captura carregant la web per `https://` i captura de *"Detalls del certificat"* des del navegador.

---

## 3. Explicacion y solucion paso a paso (Linux Server)

### Tasca 1: Integridad con `sha256sum`

#### Comandos paso a paso
```bash
mkdir -p ~/practica_cripto && cd ~/practica_cripto

# 1. Crear fichero y guardar hash original
echo "Contrasenya de root: supersecreta123" > dades_critiques.txt
sha256sum dades_critiques.txt > hash_original.txt
cat hash_original.txt

# 2. Modificar 1 caracter (un espacio al final) y comprobar
echo "Contrasenya de root: supersecreta123 " > dades_critiques.txt
sha256sum dades_critiques.txt        # Hash totalmente distinto (efecto avalancha)
sha256sum -c hash_original.txt       # Imprime: dades_critiques.txt: FAILED
```
*(Antes de pasar a la Tasca 2, vuelve a dejar el contenido limpio si quieres, o usa el mismo fichero).*

---

### Tasca 2: Cifrado simetrico de ficheros (`gpg -c` o `openssl enc`)

#### Por que `gpgconf --kill gpg-agent`
Cuando descifras un archivo con GPG, Linux guarda tu contrasena en memoria unos minutos (`gpg-agent`). Si pruebas a descifrar justo despues, no te la vuelve a pedir. Con `gpgconf --kill gpg-agent` vacias esa memoria para demostrar que si pide clave.

#### Comandos paso a paso (Opcion A: GPG)
```bash
# 1. Cifrar simetricamente (-c = symmetric). Pide contrasena dos veces -> crea .gpg
gpg -c dades_critiques.txt

# 2. Comprobar que el .gpg es ilegible (si la terminal muestra caracteres raros, escribe: reset)
cat dades_critiques.txt.gpg

# 3. Borrar el original en texto plano
rm dades_critiques.txt

# 4. Vaciar cache de GPG y descifrar recuperando el fichero
gpgconf --kill gpg-agent
gpg -d dades_critiques.txt.gpg > dades_critiques.txt
cat dades_critiques.txt
```

#### Opcion B: OpenSSL (por si el examen pide `openssl enc` en vez de `gpg`)
```bash
openssl enc -aes-256-cbc -pbkdf2 -salt -in dades_critiques.txt -out dades_critiques.txt.enc
rm dades_critiques.txt
openssl enc -aes-256-cbc -pbkdf2 -d -in dades_critiques.txt.enc -out dades_critiques.txt
cat dades_critiques.txt
```

---

### Tasca 5: Cifrado de disco virtual con LUKS (`cryptsetup`)

#### Por que cada paso va en este orden
1. Creas un archivo vacio de 2 GB (`disc_virtual.img`) y lo enganchas a un dispositivo virtual (`/dev/loopX`) para que Linux lo trate como un disco duro real.
   * **Ojo trampa:** en Ubuntu los `snap` ocupan `/dev/loop0`, `loop1`... Nunca escribas `/dev/loop0` a mano; usa `losetup -fP --show` para que te de el primero libre y lo guarde en `$LOOP`.
2. **`cryptsetup luksFormat`** crea la "caja fuerte" LUKS dentro de `$LOOP`.
3. **`cryptsetup open`** abre la caja fuerte con tu contrasena y crea el dispositivo descifrado al vuelo en `/dev/mapper/volum_xifrat`.
4. **`mkfs.ext4`** formatea `/dev/mapper/volum_xifrat`. **Si lo hicieras sobre `$LOOP` directo, destruirias la cabecera LUKS.**

#### Comandos paso a paso
```bash
# 1. Instalar cryptsetup
sudo apt update && sudo apt install -y cryptsetup

# 2. Crear imagen de 2 GB (2048 MB) y asignarla a un loop libre
mkdir -p ~/luks_lab && cd ~/luks_lab
dd if=/dev/zero of=disc_virtual.img bs=1M count=2048 status=progress
LOOP=$(sudo losetup -fP --show disc_virtual.img)
echo "$LOOP"

# 3. Inicializar LUKS (AES-XTS 256 bits) -> te pedira escribir YES en MAYUSCULAS y una clave
sudo cryptsetup luksFormat -c aes-xts-plain64 -s 256 "$LOOP"
sudo cryptsetup luksDump "$LOOP" | head -n 25

# 4. Abrir volumen y formatear EL MAPPER (NUNCA $LOOP!)
sudo cryptsetup open "$LOOP" volum_xifrat
sudo mkfs.ext4 /dev/mapper/volum_xifrat

# 5. Montar en /mnt, crear prueba, desmontar y cerrar
sudo mount /dev/mapper/volum_xifrat /mnt
echo "Dades confidencials dins del volum LUKS" | sudo tee /mnt/prova.txt
cat /mnt/prova.txt
df -h /mnt
sudo umount /mnt
sudo cryptsetup close volum_xifrat

# 6. Lectura cruda sin descifrar (debe mostrar ruido aleatorio ilegible)
sudo dd if="$LOOP" bs=512 skip=40000 count=4 | hexdump -C | head -n 20
```

#### Punto 5 opcional: Keyfile + `/etc/crypttab` (solo si el examen lo pide)
```bash
# 1. Crear fichero de clave aleatoria protegido (solo root lee)
sudo dd if=/dev/urandom of=/root/luks.key bs=4096 count=1
sudo chmod 400 /root/luks.key

# 2. Anadir esa clave al volumen LUKS (te pedira tu contrasena actual)
sudo cryptsetup luksAddKey "$LOOP" /root/luks.key

# 3. Sacar el UUID de la particion/loop LUKS (no del mapper)
sudo blkid "$LOOP"

# 4. Anadir linea en /etc/crypttab (sustituye PEGA_AQUI_EL_UUID)
echo 'volum_xifrat UUID=PEGA_AQUI_EL_UUID /root/luks.key luks' | sudo tee -a /etc/crypttab

# 5. Abrir usando cryptdisks_start y montar
sudo cryptdisks_start volum_xifrat
sudo mount /dev/mapper/volum_xifrat /mnt
```
*(Nota: si usas un archivo `.img` con `losetup`, tras hacer `reboot` el loop se suelta; para que arranque solo al reiniciar en un examen real usarian un segundo disco fisico `/dev/sdb` en vez de `.img`).*

---

### Exercici 2: Apache HTTPS + PKI + Hardening TLS

#### Por que cada paso
1. **Apache (`apache2`)** sirve la web. Por defecto escucha solo en HTTP (puerto `80`, texto plano).
2. **OpenSSL** crea la clave privada (`.key`, `chmod 600` para que solo `root` la lea) y el certificado (`.crt`) con la IP del servidor en el campo **`SAN` (`subjectAltName`)** para que el navegador sepa que el certificado pertenece a esa IP.
3. **`a2enmod ssl rewrite`** activa en Apache el soporte HTTPS (`ssl`) y las reglas de redireccion (`rewrite`) para que quien entre a `http://` sea expulsado con un codigo **`301`** hacia `https://`.
4. **`SSLProtocol -all +TLSv1.2 +TLSv1.3`** apaga todos los protocolos viejos inseguros y deja vivos solo TLS 1.2 y 1.3.

#### Paso 1: Instalar Apache + OpenSSL y crear web de prueba
```bash
sudo apt update && sudo apt install -y apache2 openssl
ip -4 a   # Anota tu IP real (ej. 192.168.x.x)

sudo tee /var/www/html/index.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"><title>Web Segura</title></head>
<body><h1>Servidor Web Seguro HTTPS</h1></body>
</html>
EOF
```

#### Paso 2: Generar certificado (elige RUTA A o RUTA B segun pida el enunciado)

**RUTA A — Certificado autofirmado directo (mas rapido, sustituye `TU_IP`):**
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/apache-selfsigned.key \
  -out /etc/ssl/certs/apache-selfsigned.crt \
  -subj "/C=ES/ST=Catalunya/L=Barcelona/O=ITICBCN/OU=ASIX2/CN=TU_IP" \
  -addext "subjectAltName=IP:TU_IP,IP:127.0.0.1,DNS:localhost"

sudo chmod 600 /etc/ssl/private/apache-selfsigned.key
```

**RUTA B — PKI completa con CA propia + CSR (si exigen crear CA y firmar CSR, sustituye `TU_IP`):**
```bash
mkdir -p ~/pki && cd ~/pki

# 1. Crear tu propia Autoridad Certificadora (CA)
openssl genrsa -out ca.key 2048
openssl req -x509 -new -nodes -key ca.key -sha256 -days 1095 -out ca.crt \
  -subj "/C=ES/ST=Catalunya/L=Barcelona/O=ITICBCN/CN=CA-Interna"

# 2. Clave privada del servidor Apache + peticion CSR
sudo openssl genrsa -out /etc/ssl/private/apache-selfsigned.key 2048
sudo chmod 600 /etc/ssl/private/apache-selfsigned.key
openssl req -new -key /etc/ssl/private/apache-selfsigned.key -out server.csr \
  -subj "/C=ES/ST=Catalunya/L=Barcelona/O=ITICBCN/CN=TU_IP"

# 3. Fichero de extensiones SAN (cambia TU_IP!)
cat > san.ext << 'EOF'
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
subjectAltName = IP:TU_IP,IP:127.0.0.1,DNS:localhost
EOF

# 4. Firmar el CSR con tu CA -> genera el certificado .crt del servidor
sudo openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out /etc/ssl/certs/apache-selfsigned.crt -days 365 -sha256 -extfile san.ext

# 5. Comprobar firma
openssl verify -CAfile ca.crt /etc/ssl/certs/apache-selfsigned.crt
```

#### Paso 3: Configurar redireccion HTTP (80) -> HTTPS (443) y Hardening TLS
```bash
sudo a2enmod ssl rewrite

# Sitio HTTP (80): redirige todo con 301 a HTTPS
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

# Sitio HTTPS (443): usa nuestro certificado y solo permite TLS 1.2 y 1.3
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

# Asegurar tambien en la config global de mod_ssl y activar sitio SSL
sudo sed -i 's/^\s*SSLProtocol.*/\tSSLProtocol -all +TLSv1.2 +TLSv1.3/' /etc/apache2/mods-available/ssl.conf
sudo a2ensite default-ssl.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
```

#### Paso 4: Comprobar redireccion, protocolos TLS y navegador
```bash
# 1. Debe devolver HTTP/1.1 301 Moved Permanently hacia https://
curl -I http://127.0.0.1

# 2. TLS 1.1 debe FALLAR (error/handshake failure)
echo | openssl s_client -connect 127.0.0.1:443 -tls1_1 2>&1 | grep -E "Protocol|error|alert"

# 3. TLS 1.2 y TLS 1.3 deben CONECTAR
echo | openssl s_client -connect 127.0.0.1:443 -tls1_2 2>&1 | grep -E "Protocol|Cipher"
echo | openssl s_client -connect 127.0.0.1:443 -tls1_3 2>&1 | grep -E "Protocol|Cipher"
```
**En el navegador (Firefox/Chrome):** abre `http://TU_IP` -> te redirigira solo a `https://TU_IP`. Saldra un aviso de riesgo porque es autofirmado/CA interna -> pulsa *Avanzado > Aceptar el riesgo y continuar* -> veras la web cargando con `https://`. Para ver los detalles, haz clic en el **candado tachado** en la barra de direcciones > *Seguridad / Mas informacion > Ver certificado*.

---

## 4. Adaptacion rapida para el examen y errores tipicos (Linux)

### Si el examen cambia los datos
| Si el enunciado pide... | Donde se cambia |
| :--- | :--- |
| Otro tamano de disco LUKS (ej. `500 MB` o `1 GB`) | Cambia `count=` en `dd` (`count=500` o `count=1024` con `bs=1M`) |
| Otro nombre de volumen mapper (ej. `dades_segures`) | Cambia `volum_xifrat` en `cryptsetup open`, `mkfs.ext4 /dev/mapper/...`, `mount` y `close` |
| Usar un disco real en vez de imagen `.img` (ej. `/dev/sdb`) | Sustituye `"$LOOP"` directamente por `/dev/sdb` (comprobando antes con `lsblk`) |
| Otra IP o dominio web (ej. `intranet.local`) | Cambia `CN=` y `subjectAltName=DNS:intranet.local,IP:TU_IP` al crear el certificado |
| Solo TLS 1.3 (sin 1.2) | Cambia a `SSLProtocol -all +TLSv1.3` en `default-ssl.conf` y `ssl.conf` |

### 5 errores tipicos que debes evitar en Linux
1. **Formatear `/dev/loopX` en lugar de `/dev/mapper/volum_xifrat`:** borras el cifrado LUKS recien creado. `mkfs.ext4` SIEMPRE va sobre `/dev/mapper/...`.
2. **Escribir `/dev/loop0` a mano en Ubuntu:** suele estar ocupado por `snap`. Usa siempre `LOOP=$(sudo losetup -fP --show disc_virtual.img)`.
3. **Olvidar `sudo apache2ctl configtest` antes de reiniciar Apache:** si hay un fallo de ruta en el `.crt` o `.key`, `configtest` te dice exactamente la linea antes de tirar el servicio.
4. **Olvidar abrir puertos `80` y `443` en UFW si ya activaste el firewall:** si haces la Practica 4 en la misma VM, ejecuta `sudo ufw allow 80/tcp` y `sudo ufw allow 443/tcp`.
5. **Creer que un certificado autofirmado no cifra:** si cifra (confidencialidad TLS activa); el aviso rojo del navegador solo significa que ninguna CA publica conocida avala quien eres.
