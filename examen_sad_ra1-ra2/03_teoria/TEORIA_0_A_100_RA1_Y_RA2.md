# MP0378 Seguretat i Alta Disponibilitat (SAD) — Teoría de 0 a 100 (RA1 y RA2)

> **Propósito del documento:** Entender desde cero toda la teoría que hay detrás de las **4 prácticas evaluables de RA1 y RA2** antes de ponerte a ejecutar las guías paso a paso.  
> **Alcance exacto:** RA1 (Activitat 1 y Activitat 3; *la Activitat 2 de Backups no entra*) + RA2 (Activitat 1 Windows Server y Activitat 2 Linux Server).

---

## Mapa General: ¿Cómo se conectan las 4 prácticas?

Imagina que montas el servidor de una empresa desde cero. Si no lo aseguras por capas (*defensa en profundidad*), basta con que falle un solo punto para que un atacante entre o robe datos. Las 4 prácticas siguen exactamente este orden lógico de capas:

```mermaid
flowchart LR
    A["1. RA1-A1: Hardening d'Accés<br/>¿Quién puede entrar?<br/>(Contrasenyes, bloqueos, auditoría)"] --> B["2. RA1-A3: Criptografia Aplicada<br/>¿Cómo protegemos los datos?<br/>(Hash, GPG, VeraCrypt, BitLocker, LUKS, HTTPS/TLS)"]
    B --> C["3. RA2-A1: Hardening Windows Server<br/>25 reglas CIS en el sistema Windows<br/>(Derechos, NTLM, UAC, Firewall, Servicios, Logs)"]
    C --> D["4. RA2-A2: Hardening Linux Server<br/>25 reglas CIS en el sistema Linux<br/>(SSH, UFW, Kernel sysctl, Permisos, auditd, Lynis)"]
```

| Bloque | Práctica | Problema real que resuelve | Qué configuras en esencia |
| :--- | :--- | :--- | :--- |
| **RA1** | **A1: Hardening d'accés** | Contraseñas débiles, reutilización de claves, ataques de fuerza bruta y accesos sin registro | Reglas de contraseña, política de bloqueo y auditoría de login (Windows `secpol.msc` y Linux PAM) |
| **RA1** | **A3: Criptografia aplicada** | Archivos alterados, robo de portátiles/USB con datos legibles y tráfico web en texto plano (`http://`) | Hash (`SHA-256`), cifrado simétrico (`GPG`), contenedores/discos cifrados (`VeraCrypt`, `BitLocker`, `LUKS`) y `Apache HTTPS + TLS` |
| **RA2** | **A1: Hardening Windows Server** | Configuraciones por defecto permisivas en servidor Windows (movimiento lateral, Mimikatz, WannaCry/SMBv1, PrintNightmare) | 25 controles del **CIS Benchmark** en Windows Server 2025 (`gpedit.msc`, `wf.msc`, `services.msc`, `eventvwr.msc`) |
| **RA2** | **A2: Hardening Linux Server** | Acceso `root` por SSH, servicios innecesarios, ataques de red al kernel, permisos laxos y falta de vigilancia | 25 controles del **CIS Benchmark** en Ubuntu/Debian (`sshd_config`, `UFW`, `sysctl`, permisos/`umask`, `auditd`, `Lynis`) |

---

# BLOQUE 1: RA1 — Tractament Segur de la Informació

---

## Tema 1.1: Hardening d'Accés (RA1 - Activitat 1)

### 1. ¿Qué significa "Hardening d'Accés" y "Superfície d'Atac"?

* **Superficie de ataque (*superfície d'atac*):** Es la suma de todas las puertas, ventanas y puntos débiles por donde un atacante puede intentar entrar a tu sistema (cuentas de usuario, contraseñas, puertos abiertos, servicios antiguos).
* **Hardening (endurecimiento / bastionado):** Es el proceso de cerrar ventanas innecesarias y poner buenas cerraduras en las puertas que sí tienes que dejar abiertas.
* **Hardening d'accés:** Se centra exclusivamente en el control de entrada de identidades (usuarios locales o remotos).

Para entender cómo un sistema controla el acceso, piensa en los **4 pasos AAA** (más la identificación):

1. **Identificación:** Dices quién eres (ej. introduces el usuario `bohao`).
2. **Autenticación (*Autenticació*):** Demuestras que eres tú (ej. con una contraseña, clave SSH o biometría).
3. **Autorización (*Autorització*):** Una vez dentro, qué tienes permitido hacer o leer (ej. eres usuario estándar o Administrador).
4. **Auditoría (*Auditoria*):** El sistema deja escrito en un libro de registro (*log*) quién ha entrado, cuándo, desde qué IP y si ha fallado la clave.

---

### 2. ¿Por qué existe cada regla de contraseñas y bloqueo?

Cada parámetro que pide la práctica (tanto en Windows como en Linux) existe para neutralizar un tipo de ataque concreto:

| Regla / Parámetro | Valor en la práctica | Ataque o trampa que frena | Explicación sencilla |
| :--- | :--- | :--- | :--- |
| **Longitud mínima** (*Longitud mínima*) | **10 caràcters** | Fuerza bruta por combinatoria | Cada carácter extra multiplica exponencialmente el tiempo que tarda un programa en probar todas las combinaciones posibles. |
| **Complejidad** (*Complexitat*) | **4 classes** (mayúsculas, minúsculas, números, símbolos) | Ataque de diccionario | Si solo usas minúsculas, un diccionario de palabras comunes (`password`, `barcelona`) lo rompe en segundos. Exigir 4 clases rompe los diccionarios básicos. |
| **Historial de contraseñas** (*Historial*) | Recordar las **3 últimes** | Usuario cómodo que siempre repite la misma clave | Evita que cuando caduque la clave `Estiu2026!`, el usuario vuelva a poner exactamente la misma. |
| **Edad máxima** (*Edat màxima*) | **90 dies** | Credencial robada que dura para siempre | Si alguien robó la clave hace meses sin que lo sepas, forzar el cambio cada 3 meses invalida la clave vieja. |
| **Edad mínima** (*Edat mínima*) | **2 dies** | **Burlar el historial** (pregunta clásica de examen) | Si el historial recuerda 3 claves pero NO hay edad mínima, el usuario puede cambiar la clave 3 veces seguidas en 1 minuto (`claveA` -> `claveB` -> `claveC` -> `claveOriginal`) y volver a ponerse la de siempre. Los 2 días le obligan a esperar 48 horas entre cambios. |
| **Umbral de bloqueo** (*Llindar de bloqueig*) | **3 intents fallits** | Fuerza bruta online (bots probando claves por SSH o RDP) | Un bot no puede probar millones de contraseñas si al tercer fallo la puerta se cierra. |
| **Duración del bloqueo** (*Durada del bloqueig*) | **30 minuts** (1800 s) | Ataques automatizados continuos | Frena al atacante haciéndolo esperar media hora por cada 3 intentos (o hasta que un administrador desbloquee la cuenta). |
| **Reinicio del contador** (*Restabliment*) | **15 minuts** (900 s) | Bloqueos accidentales acumulados | Si te equivocaste 2 veces por la mañana y 1 por la tarde, no es un ataque. Si pasan 15 minutos sin fallos, el contador vuelve a 0. |

> **Concepto clave de seguridad defensiva:** Cuando una cuenta se bloquea en Linux por SSH, el sistema suele mostrar igualmente `Permission denied` en lugar de decir *"Este usuario existe y está bloqueado"*. ¿Por qué? Para no dar pistas al atacante (evitar enumeración de usuarios). Quien ve el bloqueo real es el administrador consultando las herramientas internas (`faillock` o logs).

---

### 3. Cómo se aplica en Windows Server (`secpol.msc`)

En Windows Server (cuando trabaja como servidor independiente o *Workgroup*, fuera de un Dominio), las reglas locales se administran con la consola **Políticas de Seguridad Local (`secpol.msc`)**:

1. **Directives de compte > Directiva de contrasenyes (*Password Policy*):**
   * Controla historial (3), edad máxima (90), edad mínima (2), longitud mínima (10) y complejidad (Habilitada).
   * *Nota práctica:* Windows no te deja fijar una edad mínima mayor que la máxima; configura primero la máxima.
2. **Directives de compte > Directiva de bloqueig de compte (*Account Lockout Policy*):**
   * Controla umbral (3 intentos), duración (30 min) y restablecimiento (15 min).
3. **Directives locals > Directiva d'auditoria (*Audit Policy*):**
   * **Audit logon events** -> marcar **Éxito (*Success*)** y **Error (*Failure*)**.
4. **Aplicar cambios al momento:** En Windows las políticas tardan un rato en refrescarse solas; para forzar su aplicación al instante se ejecuta `gpupdate /force`.

#### Visor d'Esdeveniments (`eventvwr.msc`) — Los Event IDs clave de Windows:
Dentro de **Registros de Windows > Seguridad**:
* **Event ID `4625` (*An account failed to log on*):** Se registra cada vez que alguien falla la contraseña (es el evento previo al bloqueo). Indica qué usuario lo intentó, desde qué IP y por qué falló.
* **Event ID `4740` (*A user account was locked out*):** Se registra en el instante exacto en que se supera el umbral de 3 fallos y la cuenta queda bloqueada (*"Compte referenciat bloquejat"*).

---

### 4. Cómo se aplica en Linux (Ubuntu/Debian): Desmitificando PAM

En Linux la configuración no está en una sola ventana gráfica, sino repartida entre ficheros del sistema y **PAM (*Pluggable Authentication Modules*)**.

#### ¿Qué es PAM? (Analogía del control del aeropuerto)
Cuando un programa en Linux necesita validar a un usuario (`login`, `ssh`, `sudo`, `passwd`), el programa no comprueba la contraseña por su cuenta. Delega ese trabajo en **PAM**, que funciona como una **cadena de guardias de seguridad** dentro de `/etc/pam.d/`:

```mermaid
flowchart LR
    U["Usuario intenta entrar o cambiar clave"] --> P1["common-auth<br/>Fase AUTH: ¿Quién eres?<br/>(faillock + pam_unix)"]
    P1 --> P2["common-account<br/>Fase ACCOUNT: ¿Cuenta válida o caducada?"]
    P2 --> P3["common-password<br/>Fase PASSWORD: ¿Cambio de clave seguro?<br/>(pwquality + pwhistory + pam_unix)"]
    P3 --> P4["common-session<br/>Fase SESSION: Preparar entorno y logs"]
```

Cada módulo en `/etc/pam.d/` lleva una palabra de control al lado:
* `requisite`: Si este guardia dice que NO, se aborta todo al instante y se expulsa al usuario (no se sigue probando).
* `required`: Debe pasar este guardia, pero si falla, PAM sigue evaluando el resto antes de rechazarte (para no dar pistas).
* `sufficient`: Si este guardia dice SÍ (y no ha fallado ningún `required` previo), ya puedes pasar.

#### Los 4 ficheros que se tocan en Linux (y qué hace cada uno):

1. **`/etc/login.defs`** -> Reglas básicas de envejecimiento de cuentas:
   * `PASS_MAX_DAYS 90` y `PASS_MIN_DAYS 2`.
   * *Trampa de examen:* Editar `/etc/login.defs` solo afecta a los **usuarios nuevos** que crees después. Para los usuarios que **ya existían**, se usa el comando `chage` (ej: `sudo chage -M 90 -m 2 usuario`).

2. **`/etc/security/pwquality.conf`** -> El filtro de calidad (`libpam-pwquality`):
   * `minlen = 10` (longitud mínima).
   * `minclass = 4` (exige 4 clases de caracteres: mayúsculas, minúsculas, dígitos, símbolos).
   * `enforce_for_root` (opcional muy recomendable: por defecto `root` puede saltarse reglas de complejidad; con esto también le aplica).

3. **`/etc/pam.d/common-password`** -> El historial (`pam_pwhistory.so`):
   * Se añade una línea antes de `pam_unix.so`:
     `password requisite pam_pwhistory.so remember=3 use_authtok`
   * **¿Por qué `use_authtok`?** Porque al cambiar la contraseña, `pam_pwquality` ya ha pedido la nueva clave al usuario. `use_authtok` le dice a `pam_pwhistory`: *"Usa la misma contraseña que el usuario ya escribió en el paso anterior, no se la vuelvas a pedir dos veces"*.
   * **¿Dónde se guardan los hashes antiguos?** En el fichero oculto `/etc/security/opasswd`.

4. **`/etc/security/faillock.conf` + `/etc/pam.d/common-auth`** -> El bloqueo por fuerza bruta (`pam_faillock.so`):
   * **`faillock.conf`** es un fichero pasivo donde solo defines los números: `deny = 3`, `unlock_time = 1800`, `fail_interval = 900`.
   * **`common-auth`** es donde realmente se ejecuta el guardia rodeando a `pam_unix.so` en 3 momentos:
     1. **`preauth`** (ANTES de pedir clave): Comprueba si la cuenta ya está bloqueada. Si lo está, ni comprueba la clave.
     2. **`pam_unix.so`** (EN MEDIO): Comprueba la contraseña contra `/etc/shadow`.
     3. **`authfail`** (DESPUÉS, si falla): Suma +1 al contador de fallos del usuario.
     4. **`authsucc`** (DESPUÉS, si acierta): Pone el contador de fallos a 0.

#### Auditoría y desbloqueo en Linux:
* **Ver intentos fallidos / estado de bloqueo:** `sudo faillock --user <usuario>`
* **Desbloquear manualmente a un usuario:** `sudo faillock --user <usuario> --reset`
* **Ver registros en tiempo real / recientes:** `sudo journalctl -u ssh` o `sudo journalctl _COMM=sshd` (o consultando `/var/log/auth.log` si hay `rsyslog`). El demonio `systemd-journald` captura todos los mensajes del sistema y de autenticación.

---

## Tema 1.2: Criptografia Aplicada (RA1 - Activitat 3)

La criptografía protege los dos grandes estados en los que puede estar la información:
* **Datos en reposo (*dades en repòs / at rest*):** Ficheros guardados en el disco duro, portátiles, memorias USB.
* **Datos en tránsito (*dades en trànsit / in transit*):** Información que viaja por la red (entre el navegador y el servidor web).

Y cumple distintos objetivos de seguridad con distintas herramientas:

### 1. Funciones Resumen o Hash (Garantizan la INTEGRITAT)

Un **hash** (como `SHA-256`) es una función matemática que coge cualquier archivo (una línea de texto, una ISO de 4 GB o una película) y lo convierte en una cadena alfanumérica de **longitud fija** (256 bits = 64 caracteres hexadecimales en SHA-256). Es como la huella digital única de ese fichero.

* **Propiedades esenciales del Hash:**
  1. **Unidireccional (irreversible):** De un fichero sacas su hash, pero de un hash **JAMÁS** puedes reconstruir el fichero original. **Un hash NO cifra, no sirve para guardar secretos recuperables.**
  2. **Determinista:** El mismo fichero siempre da exactamente el mismo hash.
  3. **Efecto avalancha (*Avalanche effect*):** Si cambias **un solo bit** del fichero (por ejemplo, añades un espacio en blanco al final de un `.txt`), el hash resultante cambia totalmente de principio a fin.
  4. **Resistente a colisiones:** Es prácticamente imposible encontrar dos ficheros distintos que den el mismo hash.

* **En la práctica:**
  * Linux: `sha256sum dades_critiques.txt > hash_original.txt` y luego comprobar con `sha256sum -c hash_original.txt` (devuelve `OK` o `FAILED`).
  * Windows PowerShell: `Get-FileHash dades_critiques.txt -Algorithm SHA256`.

---

### 2. Cifrado Simétrico vs Asimétrico (Garantizan CONFIDENCIALITAT y AUTENTICITAT)

A diferencia del hash, el **cifrado** sí es **reversible** (con la clave correcta recuperas el texto original).

| Característica | Cifrado Simétrico (*Xifratge simètric*) | Cifrado Asimétrico (*Xifratge asimètric / Clave Pública*) |
| :--- | :--- | :--- |
| **Claves utilizadas** | **1 sola clave** secreta compartida (la misma cifra y descifra). | **2 claves** vinculadas matemáticamente: **Pública** (se comparte) y **Privada** (secreta). |
| **Velocidad** | **Muy rápido.** Ideal para cifrar ficheros grandes, bases de datos y discos enteros. | **Lento** (cálculos matemáticos pesados). Ideal para intercambiar claves cortas y firmar certificados. |
| **Algoritmos típicos** | `AES` (128 / 256 bits), `AES-XTS` (discos), `ChaCha20`. *(Obsoletos/débiles: DES, 3DES, RC4).* | `RSA` (2048/4096 bits), `ECC` (curvas elípticas / Ed25519). |
| **Problema principal** | **Distribución de clave:** ¿Cómo le pasas la clave secreta a la otra persona por una red insegura? | Necesitas verificar que la clave pública pertenece realmente a quien dice ser (de ahí nacen las **CA / PKI**). |
| **Dónde lo usas en RA1-A3** | `gpg -c`, `openssl enc`, `VeraCrypt`, `BitLocker`, `LUKS`, y el tráfico de datos dentro de `TLS`. | Certificados `RSA 2048` en Apache (`openssl req`) y negociación inicial del *Handshake TLS*. |

* **Nota práctica sobre GPG (`gpg -c`):** La opción `-c` (*symmetric*) cifra el fichero solo con una contraseña (sin necesidad de crear un par de claves pública/privada). GPG usa un demonio en segundo plano (`gpg-agent`) que guarda la contraseña en caché temporalmente; por eso en la práctica se ejecuta `gpgconf --kill gpg-agent` si quieres forzar que te la vuelva a pedir al descifrar (`gpg -d`).

---

### 3. Protección de Datos en Reposo: Contenedores y Cifrado de Disco

**¿Por qué no basta con la contraseña de inicio de sesión de Windows o Linux?**  
La contraseña del sistema operativo solo protege mientras el sistema está arrancado. Si alguien te roba el portátil o el pendrive, saca el disco duro (o arranca con un Live USB de Linux) y lee los sectores del disco directamente: verá todos tus ficheros sin que Windows o Linux le pidan ninguna contraseña.  
La solución es cifrar los datos en reposo para que, sin la clave, los sectores del disco sean **ruido aleatorio ilegible**.

En RA1-A3 se trabajan **3 niveles/herramientas** de cifrado en reposo:

#### A) VeraCrypt (Contenedor cifrado portable)
* **Qué es:** Crea un fichero normal (ej. `caixa_forta.hc` de 500 MB) que en realidad es un disco virtual cifrado por dentro.
* **Cómo funciona:** Cuando lo abres con VeraCrypt (*Mount*) y pones la contraseña, aparece como una unidad de disco normal (`V:`) que cifra y descifra al vuelo. Cuando pulsas *Dismount*, la unidad desaparece y solo queda un archivo `.hc` indescifrable que puedes copiar a un USB o a la nube.
* **Conceptos teóricos de la práctica:**
  * **Algoritmo de cifrado (`AES`) + Algoritmo de Hash (`SHA-512`):** AES cifra los datos; SHA-512 se usa en la derivación de la clave (*PBKDF2*) para que la contraseña del usuario se transforme en una clave criptográfica fuerte y lenta de probar por fuerza bruta.
  * **Entropía (mover el ratón):** Las claves internas se generan con números aleatorios; mover el ratón de forma imprevisible añade aleatoriedad física real (*entropía*) para que nadie pueda predecir la clave generada.

#### B) BitLocker (Cifrado nativo de Windows)
* **Qué es:** El sistema de cifrado de volúmenes integrado en Windows (disponible en ediciones **Pro, Enterprise y Education**, NO en Windows Home).
* **En un PC real vs la práctica:** En un portátil corporativo se suele vincular al chip **TPM (*Trusted Platform Module*)** de la placa base. En la práctica se crea un **disco virtual VHD** (`diskmgmt.msc`) y se protege con **contraseña**.
* **Conceptos clave de BitLocker:**
  * **Recovery Key (Clave de recuperación de 48 dígitos):** Sirve para desbloquear el disco si olvidas la contraseña o falla el hardware. **Regla de oro:** Se debe guardar SIEMPRE fuera del volumen cifrado (nunca dentro de la misma unidad `B:`, porque si está bloqueada no podrás entrar a leer la clave).
  * **Espacio utilizado vs Unidad entera:** Cifrar solo el espacio utilizado es muy rápido en discos nuevos vacíos; en discos que ya han tenido datos borrados antes, hay que cifrar la unidad entera para que los restos antiguos no queden en texto plano.
  * **Modo compatible vs Nuevo modo de cifrado:** El *Nuevo modo* usa `XTS-AES` (solo compatible con Windows 10/11 recientes); el **Mode compatible** usa `AES-CBC`, recomendado para unidades extraíbles que deban conectarse a equipos Windows más antiguos.

#### C) LUKS — Linux Unified Key Setup (`cryptsetup`)
* **Qué es:** El estándar de cifrado de discos a nivel de bloque en Linux.
* **Cómo funciona por capas (muy importante para entender los comandos):**  
  LUKS hace de capa intermedia entre el disco físico (o virtual `/dev/loopX`) y el sistema de ficheros (`ext4`).

```mermaid
flowchart LR
    D["1. Disco crudo<br/>(/dev/loopX o /dev/sdb1)"] --> L["2. cryptsetup luksFormat<br/>Cabecera LUKS + Datos cifrados AES-XTS"]
    L --> O["3. cryptsetup open<br/>Desbloquea y crea mapper virtual<br/>(/dev/mapper/volum_xifrat)"]
    O --> F["4. mkfs.ext4 /dev/mapper/...<br/>Formatea EL MAPPER, nunca el loopX"]
    F --> M["5. mount /dev/mapper/... /mnt<br/>Ya se pueden guardar archivos"]
```

* **Detalles clave de LUKS que suelen preguntar:**
  1. **¿Por qué `losetup` y `/dev/loopX`?** En Linux, un fichero normal (`disc_virtual.img`) se puede conectar como si fuera un disco duro de bloques virtual mediante un *loop device* (`/dev/loopX`).
  2. **¿Por qué formateas `/dev/mapper/volum_xifrat` y NO `/dev/loopX`?** Si hicieras `mkfs.ext4 /dev/loopX`, borrarías la cabecera LUKS y destruirías el cifrado. El formato `ext4` va **dentro** del túnel descifrado (`/dev/mapper/...`), de forma que cada bloque que `ext4` escribe pasa por `dm-crypt` y llega cifrado al disco real.
  3. **¿Cómo funciona la cabecera LUKS y las *Keyslots*?** Los datos se cifran con una única **Clave Maestra (*Master Key*)** muy larga (256 bits en `AES-XTS`). Tu contraseña NO cifra el disco directamente: desbloquea una ranura (*Keyslot*) que protege la Clave Maestra. Gracias a esto puedes tener varias contraseñas o un **fichero de clave (*keyfile*)** (`cryptsetup luksAddKey`) y cambiar contraseñas sin tener que re-cifrar todo el disco de 2 TB.
  4. **Lectura cruda (`dd`):** Cuando cierras el volumen (`cryptsetup close`) y lees `/dev/loopX` directamente con `dd`, los primeros bytes muestran la cabecera identificativa `LUKS`, pero toda la zona de datos es ruido binario totalmente ilegible.
  5. **Montaje automático (`/etc/crypttab` + keyfile):** Si un servidor se reinicia solo a las 3 AM y tiene un segundo disco cifrado, se quedaría esperando a que alguien escriba la contraseña manualmente. Para automatizarlo se usa un *keyfile* guardado con permisos de `root` y se enlaza en `/etc/crypttab` (después `/etc/fstab` monta el `/dev/mapper/...`).

---

### 4. Criptografía en Tránsito: PKI, Certificados digitales, HTTPS y Hardening TLS

Cuando una web funciona con `http://`, todo viaja en texto plano: cualquiera en la misma Wi-Fi o red intermedia que haga *sniffing* (ej. Wireshark) verá usuarios, contraseñas y páginas enteras.

#### ¿Cómo lo resuelve HTTPS? (TLS + PKI)
HTTPS es **HTTP dentro de un túnel cifrado con TLS** (*Transport Layer Security*, el sucesor moderno del antiguo SSL). Para funcionar de forma segura necesita **cifrado híbrido**:
1. **Autenticación e intercambio inicial (Asimétrico):** El servidor demuestra su identidad enviando su **Certificado Digital** (que contiene su **Clave Pública** y su nombre/IP). El cliente y el servidor negocian una clave secreta temporal para esa sesión.
2. **Transmisión de datos (Simétrico):** Una vez ambos tienen la misma clave de sesión, toda la web viaja cifrada con un algoritmo simétrico rápido (ej. `AES-GCM`).

#### ¿Qué es una PKI, una CA, un CSR y un Certificado Autofirmado?
* **PKI (*Public Key Infrastructure*):** El conjunto de normas, software y entidades que emiten, gestionan y revocan certificados digitales para que podamos confiar en las claves públicas de Internet.
* **Clave Privada (`.key`):** Fichero ultra-secreto que vive solo en el servidor (`chmod 600` para `root`). Si alguien la roba, puede suplantar al servidor.
* **CSR (*Certificate Signing Request*):** La "solicitud" que generas con OpenSSL (contiene tu clave pública y los datos de la empresa/servidor, como `CN = IP o dominio`) para enviarla a una Autoridad de Certificación para que te la firme.
* **CA (*Autoritat de Certificació*):** Una entidad de confianza (como Let's Encrypt, DigiCert, o una CA interna creada por la empresa) que firma el certificado garantizando *"Yo verifico que esta clave pública pertenece realmente a este servidor"*.
* **Certificado Autofirmado (*autosignat / self-signed*, `.crt`):** Un certificado que **firmas tú mismo** con tu propia clave privada, sin ninguna CA reconocida por el navegador.
  * *Pregunta clásica de examen:* **Si el navegador muestra el aviso rojo de seguridad con un certificado autofirmado, ¿la conexión va cifrada igualmente?**  
  * **¡SÍ!** El cifrado (confidencialidad) funciona exactamente igual. El aviso solo significa que el navegador **no puede verificar la identidad** (autenticidad) porque ninguna CA de su lista de confianza ha firmado ese certificado.

#### Hardening TLS en Apache (¿Por qué desactivar TLS 1.0 y 1.1?)
En el Exercici 2 de RA1-A3 configuras Apache (`apache2`):
* **Módulos `ssl` y `rewrite` (`a2enmod ssl rewrite`):** `ssl` permite servir HTTPS por el puerto `443`; `rewrite` permite capturar cualquier petición que llegue por el puerto `80` (`http://`) y redirigirla automáticamente (`301 Moved Permanently`) hacia `https://` (`443`).
* **Protocolos antiguos inseguros:** `SSLv2`, `SSLv3`, `TLS 1.0` y `TLS 1.1` tienen vulnerabilidades criptográficas conocidas (POODLE, BEAST, etc.) y están prohibidos por los estándares actuales.
* **Directiva de Hardening:** `SSLProtocol -all +TLSv1.2 +TLSv1.3` (desactiva TODOS los protocolos y activa **únicamente** TLS 1.2 y TLS 1.3).
* **Suites de cifrado (`SSLCipherSuite`):** `HIGH:!aNULL:!MD5:!3DES` prohíbe cifrados sin autenticación (`aNULL`), algoritmos rotos (`MD5`) o débiles (`3DES`).
* **Comprobación por consola:**
  * `curl -I http://IP` -> debe devolver `HTTP/1.1 301 Moved Permanently` hacia `https://...`.
  * `openssl s_client -connect IP:443 -tls1_1` -> debe **FALLAR** (demuestra que hemos bloqueado TLS 1.1).
  * `openssl s_client -connect IP:443 -tls1_2` / `-tls1_3` -> debe **CONECTAR**.

---

# BLOQUE 2: RA2 — Seguretat Activa i Hardening de Servidors

### Introducción a RA2: ¿Qué es el CIS Benchmark y qué cambia respecto a RA1?

En RA1-A1 solo aseguramos las contraseñas y el bloqueo de los usuarios. Pero un servidor con contraseñas perfectas sigue siendo vulnerable si tiene servicios antiguos abiertos, permite protocolos de red sin firmar o no registra qué ejecuta un atacante una vez dentro.

En RA2 implementamos **seguridad activa y bastionado completo del sistema operativo** siguiendo el **CIS Benchmark**:
* **¿Qué es el CIS (*Center for Internet Security*)?** Es una organización de referencia mundial que publica guías técnicas paso a paso (los *CIS Benchmarks*) con las configuraciones de seguridad recomendadas para cada sistema operativo (Windows Server 2025, Debian, Ubuntu, etc.).
* **Nivel 1 (*CIS Level 1*):** Son las reglas esenciales que aportan mucha seguridad **sin romper la operatividad normal** del servidor (lo que hacemos en las dos prácticas: 25 controles críticos en Windows y 25 en Linux).

Dos conceptos transversales que aparecen todo el rato en RA2:
* **Movimiento lateral (*moviment lateral*):** Cuando un atacante logra comprometer un PC normal de la oficina e intenta saltar desde ahí hacia los servidores corporativos por la red interna.
* **Escalada de privilegios (*escalada de privilegis*):** Cuando un atacante entra como usuario básico sin permisos y aprovecha una mala configuración o un servicio vulnerable para convertirse en `Administrador` / `SYSTEM` (Windows) o `root` (Linux).

---

## Tema 2.1: Hardening de Servidors Windows (RA2 - Activitat 1)

En esta práctica se configuran **25 reglas críticas del CIS Benchmark sobre Windows Server 2025** divididas en **4 grandes bloques**, aplicadas vía **Directivas de Grupo (`gpedit.msc` en local o `gpmc.msc` en Active Directory)**, más cortafuegos (`wf.msc`) y servicios (`services.msc`).

### Bloque 1: Assignació de drets d'usuari (*User Rights Assignment*) — Reglas 1 a 6
*Ubicación:* `Configuració de l'equip > ... > Directives locals > Assignació de drets d'usuari`.  
*Principio:* **Mínimo privilegio** (quién puede iniciar sesión, desde dónde y qué puede tocar a bajo nivel).

| # | Directiva | Configuración | ¿Por qué? ¿Qué ataque o riesgo frena? |
| :--- | :--- | :--- | :--- |
| **1** | `Access this computer from the network` | Solo `Administrators` y `Authenticated Users` | Quita `Everyone` (acceso anónimo). Nadie sin autenticar puede consultar recursos por red. |
| **2** | `Allow log on locally` | Solo `Administrators` | Un servidor no es un PC de escritorio; un usuario normal no debe iniciar sesión física delante de la consola del servidor. |
| **3** | `Allow log on through Remote Desktop Services` | `Administrators` + grupo propio `Admins_Remots` | Control estricto de Escritorio Remoto (RDP, puerto 3389). Solo administradores o el grupo autorizado pueden entrar remotamente. |
| **4** | `Deny access to this computer from the network` | `Guests` (Convidats) y `Local account` (Compte local) | **Frena el movimiento lateral:** En muchas empresas los equipos tienen cuentas locales idénticas (mismo usuario/clave). Bloquear `Local account` por red impide que un atacante use una cuenta local robada en un PC para saltar al servidor. *(En un Controlador de Dominio nunca afectaría a cuentas del dominio, solo a cuentas locales).* |
| **5** | `Deny log on as a batch job` / `as a service` | `Guests` | Impide que la cuenta Invitado pueda lanzar tareas programadas o servicios en segundo plano. |
| **6** | `Debug programs` | Solo `Administrators` | **Protección contra Mimikatz:** El privilegio de depuración permite leer la memoria RAM de otros procesos (como `lsass.exe`, donde Windows guarda hashes y tickets de sesión). Restringirlo frena herramientas de robo de credenciales en memoria. |

---

### Bloque 2: Opcions de seguretat (*Security Options*) — Reglas 7 a 15
*Ubicación:* `... > Directives locals > Opcions de seguretat`.  
*Objetivo:* Endurecer cuentas integradas, protocolos de autenticación en red y el UAC.

| # | Directiva | Configuración | ¿Por qué? ¿Qué ataque o riesgo frena? |
| :--- | :--- | :--- | :--- |
| **7** | `Accounts: Guest account status` | **Deshabilitada** | Elimina una cuenta genérica sin control personal. |
| **8** | `Accounts: Rename administrator account` | Cambiar nombre (ej. `Admin_Sec`) | Los bots de fuerza bruta apuntan por defecto a `Administrator` / `Administrador`. Cambiar el nombre dificulta el ataque automatizado *(aunque internamente su SID siempre termina en `-500`)*. |
| **9** | `Interactive logon: Do not display last user name` *(en WS 2025: `Do not display last signed-in`)* | **Habilitada** | En la pantalla de login no muestra el último usuario conectado. Evita regalar medio camino (el nombre de usuario válido) a quien mire la pantalla o se conecte por RDP. |
| **10** | `Interactive logon: Message text / title` | Banner legal de aviso de acceso restringido | Requisito legal y disuasorio: deja claro que es un sistema privado monitorizado para que nadie pueda alegar *"entré por error y no sabía que estaba prohibido"*. |
| **11-12** | `Microsoft network client/server: Digitally sign communications (always)` | **Habilitada** (cliente y servidor) | Obliga a firmar digitalmente todos los paquetes **SMB** (carpetas compartidas). Frena ataques **SMB Relay / Man-in-the-Middle**, donde un atacante intercepta y modifica o reenvía peticiones SMB sin autenticar. |
| **13** | `Network access: Do not allow anonymous enumeration of SAM accounts and shares` | **Habilitada** | Impide que un atacante sin usuario ni contraseña pregunte al servidor *"¿Qué usuarios y carpetas compartidas tienes?"* (fase de reconocimiento). |
| **14** | `Network security: LAN Manager authentication level` | **Enviar solo NTLMv2. Rechazar LM y NTLM** | `LM` y `NTLMv1` son protocolos de autenticación antiquísimos con hashes débiles que se rompen en segundos/minutos. `NTLMv2` es mucho más robusto. |
| **15** | `UAC: Behavior of the elevation prompt for administrators...` | **Pedir credenciales en el escritorio seguro** | Cuando un administrador necesita elevar permisos, el fondo se oscurece (**Secure Desktop**). Ningún programa normal del usuario (ni un malware) puede capturar las teclas ni hacer clic automático dentro de ese escritorio aislado. |

---

### Bloque 3: Auditoria Avançada (*Advanced Audit Policy*) — Reglas 16 a 20
*Ubicación:* `Configuració de seguretat > Configuració de directiva d'auditoria avançada > Directives d'auditoria del sistema`.

*¿Por qué "Avanzada" en lugar de la básica de RA1-A1?* La básica solo permite activar grandes bloques enteros (que llenan el disco de logs inútiles). La **Auditoria Avançada** permite elegir subcategorías exactas:
* **16. `Account Logon > Audit Credential Validation` (Èxit i Error):** Registra cuando se validan credenciales de una cuenta.
* **17. `Account Management > Audit User Account Management` (Èxit i Error):** Registra si alguien crea, borra, cambia clave o añade un usuario a `Administrators` (detecta persistencia de atacantes).
* **18. `Logon/Logoff > Audit Logon` (Èxit i Error):** Registra todos los inicios de sesión locales, por red o por RDP.
* **19. `Detailed Tracking > Audit Process Creation` (Èxit):** Registra cada programa que se ejecuta en el servidor (**Event ID `4688`**).
* **20. `Policy Change > Audit Audit Policy Change` (Èxit):** Vigila si un atacante intenta **apagar la auditoría** para borrar su rastro (*evasió de registres*).

#### Los 2 eventos que analizas en el Visor d'Esdeveniments (`eventvwr.msc`):
1. **Event ID `4625` (Error de inicio de sesión):**
   * Campos útiles: `Account Name` (usuario atacado), `Source Network Address` (IP de origen), `Logon Type` (`2` = local interactivo, `3` = red/SMB, `10` = RDP) y `Status/Failure Reason` (`0xC000006A` = usuario correcto pero contraseña errónea; `0xC0000064` = el usuario no existe).
2. **Event ID `4688` (Creación de proceso):**
   * Sin la regla 24 solo verías que se abrió `powershell.exe` o `cmd.exe`. **Gracias a la regla 24**, el Event ID `4688` incluye el campo **`Process Command Line`**, mostrando los argumentos exactos que se ejecutaron (fundamental para detectar scripts maliciosos).

---

### Bloque 4: Plantilles Administratives, Tallafocs i Serveis — Reglas 21 a 26

1. **Regla 21 — `Turn off Autoplay / Autorun` (Habilitada - Totes les unitats):** Evita que al enchufar un USB o montar una ISO se ejecuten programas automáticamente (vector clásico de infección física/USB).
2. **Regla 22 — `Always install with elevated privileges` (Deshabilitada):** *¡Peligro crítico si se activa!* Si estuviera habilitada, cualquier usuario sin permisos podría crear un instalador `.msi` trampa y Windows lo instalaría con privilegios máximos de `SYSTEM` (escalada de privilegios instantánea).
3. **Regla 23 — `Configure SMB v1 client/server` (Deshabilitada, vía PowerShell `Set-SmbServerConfiguration -EnableSMB1Protocol $false`):** SMBv1 es un protocolo de los años 90 obsoleto e inseguro. Fue la puerta de entrada del famoso ransomware **WannaCry** (exploit *EternalBlue*).
4. **Regla 24 — `Include command line in process creation events` (Habilitada):** Complementa la regla 19 para que el Event ID `4688` guarde toda la línea de comandos ejecutada.
5. **Regla 25 — `Windows Firewall` (`wf.msc`):** Activado en los **3 perfiles** (*Domain*, *Private*, *Public*) con política por defecto **Bloquear conexiones entrantes (*Block inbound*)** y permitir salientes.
   * *¿Qué son los 3 perfiles?* *Domain* (conectado al controlador de dominio), *Private* (red de oficina/casa de confianza), *Public* (red desconocida/hostil).
   * Al bloquear entrantes por defecto, incluso el **Ping (ICMPv4)** queda bloqueado; solo abrimos lo estrictamente necesario (como RDP `3389` restringido a nuestra IP).
6. **Regla 26 — Control de Serveis (`services.msc`):** Cada servicio que escucha o corre en segundo plano es código susceptible de tener fallos (*bugs*).
   * **Print Spooler (`Spooler`):** Obligatorio detenerlo y ponerlo en `Disabled`. Un servidor web o de ficheros no necesita imprimir. Tiene una vulnerabilidad histórica famosísima (**PrintNightmare**, CVE-2021-34527) que permitía ejecución remota de código y escalada a `SYSTEM`.
   * **Otros servicios innecesarios en servidor** (la práctica pide desactivar al menos 2 más): ej. `Windows Audio` (`Audiosrv`, un servidor no reproduce música), `Bluetooth Support Service` (`bthserv`), `Remote Registry` (`RemoteRegistry`, permite editar el registro de Windows por red), `Xbox Live` (`XblAuthManager` / `XboxGipSvc`).

---

## Tema 2.2: Hardening de Servidors Linux (RA2 - Activitat 2)

En esta práctica se configuran **25 reglas del CIS Benchmark Level 1 sobre Ubuntu/Debian Server** divididas en **5 bloques**, y al final se mide la mejora con la herramienta de auditoría **Lynis**.

### Bloque 1: Bastionado del servicio SSH (`/etc/ssh/sshd_config`) — 7 reglas
SSH (puerto `22`) es el túnel de administración remota de Linux. Si está expuesto, recibe miles de intentos de ataque al día.

| # | Regla / Directiva | Qué hace y por qué es crítica |
| :--- | :--- | :--- |
| **1.1** | Permisos `600` (`root:root`) en `/etc/ssh/sshd_config` | Solo `root` puede leer y modificar la configuración del servidor SSH; ningún usuario normal puede tocarla ni espiar reglas. |
| **1.2** | `PermitRootLogin no` | Prohíbe entrar directamente como `root` por SSH. Obliga al administrador a entrar con su usuario nominativo (ej. `bohao`) y usar `sudo`: así sabemos **quién** ejecutó cada comando (trazabilidad) y quitamos de diana al usuario `root` que todo el mundo sabe que existe. |
| **1.3** | `MaxAuthTries 4` | Cierra la conexión SSH si alguien falla la autenticación 4 veces seguidas dentro de la misma conexión. |
| **1.4** | `X11Forwarding no` | Desactiva el reenvío de aplicaciones gráficas por SSH. Los servidores no usan entorno gráfico y tenerlo abierto amplía la superficie de ataque. |
| **1.5** | `ClientAliveInterval 300` + `ClientAliveCountMax 0` | **Cierre automático de sesiones inactivas:** Cada 300 segundos (5 min) sin actividad, el servidor comprueba si el cliente responde. Con `CountMax 0`, no hace reintentos: a los 5 minutos de inactividad corta la sesión automáticamente (evita sesiones olvidadas abiertas). |
| **1.6** | `AllowGroups sshusers` | **Lista blanca de acceso:** Aunque existan 50 usuarios en el sistema (o cuentas de servicios), **solo** quienes pertenezcan al grupo `sshusers` pueden entrar por SSH. |
| **1.7** | `Ciphers` fuertes (sin `CBC` ni `3DES`) | Desactiva algoritmos antiguos/débiles vulnerables (como `3DES` o el modo `CBC`) y obliga a usar cifrados modernos (`aes256-gcm`, `chacha20-poly1305`, `aes256-ctr`). |

*(Recuerda siempre verificar la sintaxis con `sudo sshd -t` antes de reiniciar SSH, o te puedes quedar fuera del servidor).*

---

### Bloque 2: Tallafocs (UFW) y Servicios de Red — 5 reglas

* **2.1 - 2.2 UFW (`Uncomplicated Firewall`):** Es la interfaz sencilla de Ubuntu/Debian para gestionar el cortafuegos del kernel (`nftables` / `iptables`).
  * Política por defecto: `ufw default deny incoming` (cierra todas las puertas entrantes por defecto) y `ufw default allow outgoing`.
  * **Regla de oro antes de activar (`ufw enable`):** Hay que permitir primero el puerto SSH (`ufw allow ssh` o `22/tcp`). Si activas `deny incoming` sin abrir SSH antes, cortas tu propia conexión remota al instante.
* **2.3 Protección de `loopback` (`127.0.0.0/8`):** La interfaz `lo` (`127.0.0.1`) sirve para que procesos internos de la misma máquina hablen entre ellos. Hay que permitir el tráfico interno dentro de `lo` y **denegar** cualquier paquete que diga venir de `127.0.0.0/8` pero entre por una tarjeta de red real (falsificación/spoofing).
* **2.4 Deshabilitar `avahi-daemon`:** Avahi implementa mDNS/ZeroConf (descubrimiento automático de impresoras y equipos en redes domésticas tipo `.local`). En un servidor corporativo no sirve para nada, anuncia el servidor en la red y expone un servicio innecesario.
* **2.5 Bloquear protocolos obsoletos en el kernel (`dccp` en `/etc/modprobe.d/`):** `DCCP` es un protocolo de transporte poco usado que el kernel Linux puede cargar automáticamente como módulo si recibe un paquete especial. Ponerlo en lista negra (`install dccp /bin/true` + `blacklist dccp`) impide que un atacante aproveche posibles fallos de un protocolo que nadie utiliza.

---

### Bloque 3: Paràmetres del nucli / `sysctl` — 5 reglas

¿Qué es **`sysctl`**? Es la herramienta que permite leer y modificar parámetros internos del núcleo (*kernel*) de Linux relacionados con la red y la memoria (se guardan de forma persistente en `/etc/sysctl.conf` o en ficheros dentro de `/etc/sysctl.d/`, y se aplican con `sysctl -p` / `sysctl --system`).

| # | Parámetro `sysctl` | Valor | Ataque que frena y cómo funciona |
| :--- | :--- | :--- | :--- |
| **3.1** | `net.ipv4.ip_forward` | **`0`** | **Desactiva el enrutamiento:** Un servidor normal NO es un router. Ponerlo a `0` impide que el servidor reenvíe paquetes de una tarjeta de red a otra (evita que se use como puente para saltar a redes internas). |
| **3.2** | `accept_redirects` (IPv4 e IPv6, `all` y `default`) | **`0`** | **Rechaza redirecciones ICMP:** Un router puede enviar paquetes *ICMP Redirect* para decir "envía este tráfico por esta otra ruta". Un atacante en la red local puede enviar redirecciones falsas para desviar el tráfico hacia él mismo (**Man-in-the-Middle**). |
| **3.3** | `icmp_echo_ignore_broadcasts` | **`1`** | **Frena ataques Smurf (amplificación):** Si alguien envía un *ping* a la dirección de broadcast de toda la red falseando la IP de origen de la víctima, todas las máquinas responden a la vez a la víctima y la colapsan. A `1`, el servidor ignora pings broadcast. |
| **3.4** | `rp_filter` (*Reverse Path Filtering*) | **`1`** | **Frena IP Spoofing:** Cuando llega un paquete por la interfaz `eth0` con una IP de origen `X`, el kernel comprueba su tabla de rutas: *"Si yo quisiera responder a `X`, ¿saldría por `eth0`?"*. Si la respuesta es NO, el paquete tiene la IP de origen falsificada y se descarta. |
| **3.5** | `tcp_syncookies` | **`1`** | **Frena ataques SYN Flood (DoS):** En una conexión TCP normal (*3-way handshake*: `SYN` -> `SYN-ACK` -> `ACK`), el atacante envía miles de `SYN` y nunca devuelve el `ACK`, llenando la memoria del servidor de conexiones a medio hacer. Con `SYN Cookies`, el servidor no reserva memoria hasta que recibe el `ACK` final válido. |

---

### Bloque 4: Permisos de Fitxers Crítics y Entorno — 4 reglas

*Repaso rápido de permisos Linux:* `r` (lectura) = `4`, `w` (escritura) = `2`, `x` (ejecución/entrar en carpeta) = `1`. Se leen en 3 dígitos: **Propietario (`u`) / Grupo (`g`) / Otros (`o`)**. Ej: `644` = `rw- r-- r--`.

1. **4.1 - 4.2 `/etc/passwd` y `/etc/group` a `644` (`root:root`):**
   * Todo el mundo puede leerlos (los programas necesitan traducir UIDs a nombres de usuario), pero **solo `root`** puede escribir en ellos. *(Tranquilo: las contraseñas cifradas NO están en `/etc/passwd`, están en `/etc/shadow` que tiene permisos mucho más cerrados).*
2. **4.3 Bit Sticky (`chmod +t`) en directorios de escritura global (*world-writable*, ej. `/tmp`):**
   * Carpetas como `/tmp` necesitan permisos `777` para que cualquier usuario o servicio pueda crear ficheros temporales. El peligro es que, sin protección, el usuario A podría borrar los ficheros del usuario B.
   * El **Sticky Bit** (aparece como una `t` al final, ej. `drwxrwxrwt` o `1777`) significa: *"Aquí todo el mundo puede crear ficheros, pero **solo el propietario del fichero (o `root`) puede borrarlo o renombrarlo**"* .
3. **4.4 `umask 027` en los perfiles de usuario:**
   * **¿Qué es la `umask`?** Es la máscara que resta permisos por defecto cada vez que creas un fichero o carpeta nueva.
   * Por defecto en Linux la máscara suele ser `022` (los ficheros nuevos se crean con `644`, de modo que **"otros"** usuarios del sistema pueden leer todo lo que creas).
   * Con **`umask 027`:**
     * Directorios (`777 - 027`): **`750`** (`rwxr-x---`) -> Propietario todo, grupo lectura/entrada, **otros: NADA**.
     * Ficheros (`666 - 027`): **`640`** (`rw-r-----`) -> Propietario lectura/escritura, grupo lectura, **otros: NADA**.

---

### Bloque 5: Auditoria, Registres y Actualitzacions — 4 reglas + Verificación Lynis

1. **5.1 - 5.2 `auditd` y vigilancia de `sudo`:**
   * **`auditd`** es el sistema de auditoría a nivel de kernel de Linux (mucho más potente que un simple log de texto; vigila llamadas al sistema en tiempo real).
   * En esta práctica se configuran reglas para vigilar cambios en **`/etc/sudoers`** (quién tiene permisos de `root`), modificaciones en **`/var/log/sudo.log`** y ejecución de **comandos privilegiados** (`sudo`, `su`), detectando intentos de escalada de privilegios o manipulación de pruebas. *(Nota práctica: en Debian/Ubuntu con `sudo` clásico se configura `Defaults logfile="/var/log/sudo.log"`; en Ubuntu 26.04 con `sudo-rs` esa directiva `logfile` aún no está soportada).*
2. **5.3 Permisos restrictivos en `/var/log`:**
   * Los logs contienen datos sensibles (IPs, nombres de usuario, errores de aplicaciones). Hay que garantizar que los usuarios sin privilegios no tengan permisos de escritura (borrar huellas) ni lectura indebida.
3. **5.4 Actualizaciones automáticas (`unattended-upgrades`):**
   * Instala automáticamente los parches de seguridad sin intervención humana, reduciendo el tiempo que el servidor pasa expuesto a vulnerabilidades ya conocidas y corregidas por el fabricante.

#### ¿Qué es Lynis (y por qué lo ejecutas al final de RA2-A2)?
* **Lynis** (`sudo lynis audit system`) es una herramienta de auditoría de seguridad *open-source* para sistemas Unix/Linux. Escanea el servidor de arriba abajo y te da:
  * Un **Hardening Index** (puntuación numérica de 0 a 100 del nivel de bastionado).
  * **Warnings** (alertas importantes) y **Suggestions** (mejoras recomendadas).
* En la práctica haces una primera auditoría (que puedes convertir a HTML legible con `aha` y ver con `w3m`), y luego aplicas una regla extra (**CIS 1.4.2: proteger los permisos de `/boot/grub/grub.cfg`** con `root:root` y `og-rwx`).
  * **Matiz teórico importante (permisos vs contraseña de GRUB):** Restringir los permisos de `grub.cfg` (`CIS 1.4.2`) evita que usuarios locales sin privilegios dentro del sistema lean o alteren la configuración de arranque; pero **no** evita que alguien con acceso físico/consola edite los parámetros al arrancar (como `init=/bin/bash`) — para bloquear eso hace falta configurar una **contraseña en GRUB** (`CIS 1.4.1`).
  * **Por qué el Hardening Index de Lynis puede mantenerse igual:** Al volver a ejecutar `sudo lynis audit system` tras aplicar `CIS 1.4.2`, el *Hardening Index* puede permanecer en el mismo valor (por ejemplo, `68` sobre `265` tests) porque las alertas/sugerencias que siguen restando puntos en Lynis (contraseña de GRUB, antimalware e IDS/IPS) quedan fuera de las 25 reglas de esta práctica.

---

# RESUMEN FINAL: Chuleta de Conceptos Clave y Autocomprobación

### Tabla Comparativa Windows vs Linux (RA1 + RA2)

| Área de Seguridad | Windows Server | Linux (Ubuntu / Debian) |
| :--- | :--- | :--- |
| **Consola / Ficheros de políticas** | `secpol.msc`, `gpedit.msc`, `gpmc.msc` (+ `gpupdate /force`) | `/etc/login.defs`, `/etc/security/*.conf`, `/etc/pam.d/*`, `/etc/ssh/sshd_config` |
| **Complejidad e historial de claves** | *Password Policy* (long 10, complejidad, min 2d, max 90d, hist 3) | `pwquality.conf` + `pam_pwhistory.so` (`use_authtok`) + `login.defs` / `chage` |
| **Bloqueo fuerza bruta** | *Account Lockout Policy* (3 intentos, 30m, 15m) | `pam_faillock.so` (`faillock.conf` + `common-auth`) |
| **Cortafuegos nativo** | Windows Defender Firewall (`wf.msc`, 3 perfiles) | `ufw` (sobre `nftables`/`iptables`) |
| **Cifrado de disco nativo** | BitLocker (+ Recovery Key fuera del volumen) | LUKS (`cryptsetup` + `/dev/mapper/`) |
| **Auditoría y Logs** | *Advanced Audit Policy* + `eventvwr.msc` (IDs `4625`, `4688`, `4740`) | `systemd-journald` (`journalctl`), `auditd`, `/var/log/auth.log` |
| **Control de acceso remoto** | RDP (3389) + grupo `Admins_Remots` + firma SMB | SSH (22) + `PermitRootLogin no` + `AllowGroups sshusers` |
| **Protección red / kernel** | Deshabilitar SMBv1, deshabilitar Print Spooler, NTLMv2 | `sysctl` (`ip_forward=0`, `rp_filter=1`, `tcp_syncookies=1`, etc.), bloqueo `dccp` |

---

### 10 Preguntas Rápidas de Autocomprobación (Si las respondes, ya entiendes las 4 prácticas)

1. **¿Por qué ponemos una edad mínima de 2 días en la contraseña si ya tenemos un historial de 3 contraseñas?**  
   *Respuesta:* Para evitar que el usuario cambie la contraseña 3 veces seguidas en el mismo minuto y pueda volver a ponerse su clave original saltándose el historial.

2. **En Linux, ¿por qué si ya configuramos `/etc/security/faillock.conf` tenemos que tocar `/etc/pam.d/common-auth`?**  
   *Respuesta:* Porque `faillock.conf` solo guarda los parámetros (`deny=3`, tiempos), pero es un fichero pasivo; si no llamas a `pam_faillock.so` dentro de la pila de autenticación de `common-auth` (`preauth`, `authfail`, `authsucc`), PAM no ejecuta el bloqueo.

3. **¿Qué diferencia fundamental hay entre un hash (`SHA-256`) y un cifrado (`AES` o `GPG`)?**  
   *Respuesta:* El hash es **irreversible** y sirve para verificar **integridad** (detectar si se ha modificado 1 bit por el efecto avalancha); el cifrado es **reversible** con una clave y sirve para garantizar **confidencialidad**.

4. **¿Dónde se debe guardar la *Recovery Key* de BitLocker y por qué?**  
   *Respuesta:* Siempre **fuera** del volumen cifrado (en otro disco, USB o impresa), porque si la unidad se bloquea y la clave está dentro, no podrás acceder a ella para recuperarla.

5. **Al montar un disco con LUKS, ¿por qué ejecutamos `mkfs.ext4` sobre `/dev/mapper/volum_xifrat` y NO sobre `/dev/loopX`?**  
   *Respuesta:* Porque `/dev/loopX` contiene la cabecera LUKS; formatearlo directamente destruiría el contenedor cifrado. `/dev/mapper/volum_xifrat` es el dispositivo virtual abierto por LUKS que traduce y cifra al vuelo todo lo que se escribe en `ext4`.

6. **Si una web carga por `https://` con un certificado autofirmado y el navegador saca una alerta roja, ¿los datos viajan en texto plano?**  
   *Respuesta:* No. Los datos sí viajan cifrados (confidencialidad vía TLS). La alerta solo indica que no hay una CA de confianza que avale la identidad del servidor.

7. **En Windows Server (RA2-A1), ¿qué previenen las reglas `Debug programs` (solo Admins) y `Always install with elevated privileges = Disabled`?**  
   *Respuesta:* `Debug programs` restringido frena herramientas de robo de credenciales en memoria como Mimikatz; desactivar `Always install with elevated privileges` evita que un usuario estándar pueda escalar privilegios a `SYSTEM` mediante un paquete `.msi`.

8. **¿Por qué desactivamos `Print Spooler` y `SMBv1` en un servidor Windows que no imprime?**  
   *Respuesta:* `Print Spooler` se detiene para evitar vulnerabilidades críticas de ejecución remota y escalada como *PrintNightmare*; `SMBv1` se deshabilita porque es obsoleto y fue el vector de propagación de *WannaCry* (*EternalBlue*).

9. **En Linux (RA2-A2), ¿qué hace cada uno de estos 3 parámetros `sysctl`: `ip_forward=0`, `rp_filter=1` y `tcp_syncookies=1`?**  
   *Respuesta:* `ip_forward=0` evita que el servidor reenvíe paquetes como un router; `rp_filter=1` filtra paquetes con IP de origen falsa (*IP Spoofing*); `tcp_syncookies=1` protege contra ataques de saturación de conexiones TCP a medio hacer (*SYN Flood*).

10. **¿Qué significan `chmod +t` (Sticky Bit) en `/tmp` y `umask 027`?**  
    *Respuesta:* El Sticky Bit (`+t`) en un directorio de escritura global permite a todo el mundo crear ficheros pero impide que un usuario borre los ficheros de otro. `umask 027` hace que todo lo que crees nazca sin ningún permiso para "otros" usuarios (`750` en directorios, `640` en ficheros).
