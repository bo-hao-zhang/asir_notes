# Practica 2 (RA1-A3) — WINDOWS SERVER: Criptografia Aplicada

> **Como usar este archivo:** Es 100% autocontenido para estudiar la parte de **Windows Server** de la Practica 2 desde cero. Primero entiendes que problema resuelve, luego ves el enunciado oficial literal, y despues tienes cada tarea clic a clic con el por que de cada paso y como adaptarlo si cambian los nombres o tamanos en el examen.

---

## 1. Contexto de Windows Server (desde cero)

### Que problema de seguridad resuelve
Tener buenas contrasenas (Practica 1) no basta si alguien **toca tus archivos** o te **roba el disco duro**:
* **Integridad (`SHA-256`):** si alguien modifica una sola coma de un archivo critico (por ejemplo un script o una factura), necesitas saber al instante si el archivo sigue intacto o fue alterado.
* **Confidencialidad de datos en reposo (VeraCrypt y BitLocker):** si alguien te roba un pendrive, un archivo `.vhd` o arranca el servidor con un USB Live, podria leer todo tu disco duro sin saber tu clave de Windows. Al **cifrar** el contenedor o la unidad, sin la clave de descifrado solo vera basura binaria.

### Mini-glosario basico (Windows)
* **Hash (`SHA-256` / `Get-FileHash`):** Es como la huella digital matematica de un archivo. **No es cifrado** (no se puede revertir para recuperar el archivo); solo sirve para comprobar **integridad**. Si cambias 1 espacio del archivo, el hash cambia por completo (**efecto avalancha**).
* **VeraCrypt:** Programa para crear un archivo normal (por ejemplo `caixa_forta.hc`) que funciona como una **caja fuerte virtual**: cuando lo montas aparece una letra de disco (`V:`), metes archivos dentro, y al desmontarlo la unidad desaparece.
* **VHD (Virtual Hard Disk):** Un archivo `.vhd` que Windows trata como si fuera un disco duro fisico extra enchufado al servidor.
* **BitLocker:** Cifrador de discos integrado en Windows. Bloquea toda una unidad (como `B:`) con candado y contrasena.
* **Recovery Key (Clave de recuperacion):** Codigo de 48 digitos que genera BitLocker para rescatar tus datos si olvidas la contrasena. **Siempre se guarda fuera del disco cifrado** (si la guardas dentro de `B:`, cuando `B:` este bloqueado no podras abrirla).

---

## 2. Enunciado literal oficial — Partes de Windows (`SAD-RA1-A3`)

> *Transcripcion literal de las tareas que aplican a Windows Server del PDF oficial:*

### Exercici 1 — Part 1, Tasca 1: Comprovació de la Integritat (Hashing)
1. **Creació del fitxer:** Obre una terminal i crea un fitxer de text anomenat `dades_critiques.txt` que contingui una línia de text amb informació simulada (per exemple, `"Contrasenya de root: supersecreta123"`).
2. **Càlcul del hash inicial:** Calcula el hash SHA-256 del fitxer i guarda el resultat en un nou fitxer anomenat `hash_original.txt`. *(En Windows: `Get-FileHash` a PowerShell).*
3. **Modificació de les dades:** Edita el fitxer `dades_critiques.txt` i fes una modificació mínima (per exemple, canvia una sola lletra o afegeix un espai al final).
4. **Càlcul del nou hash:** Torna a calcular el hash SHA-256 del fitxer modificat.
5. **Comparació:** Compara el hash original amb el nou hash obtingut. Documenta què ha passat.

### Exercici 1 — Part 2, Tasca 3: Creació d'un contenidor xifrat amb VeraCrypt
1. **Creació del volum:** Obre VeraCrypt i crea un nou "Volum dins d'un fitxer" (*Create a file container*). Situa'l a l'Escriptori amb el nom `caixa_forta.hc`.
2. **Paràmetres de xifratge:** Configura la mida del contenidor a **500 MB**. Tria l'algorisme de xifratge **AES** i l'algorisme de hash **SHA-512**.
3. **Seguretat:** Assigna-li una contrasenya robusta (mínim 12 caràcters). Moveu el ratolí aleatòriament durant la generació per augmentar l'entropia de les claus criptogràfiques.
4. **Muntatge i ús:** A la pantalla principal de VeraCrypt, selecciona una lletra d'unitat lliure (per exemple, la `V:`), selecciona el teu fitxer `caixa_forta.hc` i clica a "Muntar" (*Mount*).
5. **Comprovació:** Obre l'explorador de Windows. Veuràs una nova unitat `V:`. Crea-hi un parell de fitxers de text a dins. Després, torna al VeraCrypt i fes clic a "Desmuntar" (*Dismount*). Comprova que la unitat desapareix i ningú pot llegir els teus fitxers.

### Exercici 1 — Part 2, Tasca 4: Xifratge de disc amb BitLocker (sobre Disc Virtual VHD)
1. **Preparació de l'entorn:** Obre l'Administrador de Discs de Windows (`diskmgmt.msc`). Al menú Acció, selecciona **Crear VHD**. Crea un disc virtual de **2 GB** a Documents, inicialitza'l (MBR o GPT) i crea un volum simple NTFS (assigna-li la lletra `B:`).
2. **Activació de BitLocker:** Fes clic dret sobre la nova unitat `B:` a l'explorador de fitxers i selecciona **Activar BitLocker** (*Turn on BitLocker*).
3. **Mètode d'autenticació:** Selecciona l'opció per desbloquejar la unitat amb una contrasenya.
4. **Clau de recuperació:** Guarda la clau de recuperació (*Recovery Key*) en un fitxer de text fora de la unitat xifrada. Fes una captura de pantalla del contingut d'aquest fitxer (ocultant-ne la meitat).
5. **Mode de xifratge:** Selecciona xifrar només l'espai de disc utilitzat (per fer-ho més ràpid) i tria el **"Mode compatible"** (ideal per unitats extraïbles).
6. **Verificació:** Un cop finalitzat, expulsa/desmunta el VHD. Torna a fer doble clic al fitxer VHD per muntar-lo; el sistema t'ha d'exigir la contrasenya de BitLocker per poder accedir a la unitat.

---

## 3. Explicacion y solucion paso a paso (Windows Server)

### Tasca 1: Integridad con `SHA-256` en PowerShell

#### Por que se hace
Para demostrar el **efecto avalancha**: si alguien altera aunque sea 1 bit (un simple espacio al final), el hash cambia de punta a punta y detectas la manipulacion.

#### Comandos paso a paso (PowerShell)
1. Abre **PowerShell** (`Win + R` -> `powershell` -> Enter).
2. Ve al Escritorio (o carpeta de trabajo) y crea el archivo:
   ```powershell
   cd "$HOME\Desktop"
   "Contrasenya de root: supersecreta123" | Out-File -Encoding utf8 dades_critiques.txt
   ```
3. Calcula el hash original y guardalo en `hash_original.txt`:
   ```powershell
   Get-FileHash dades_critiques.txt -Algorithm SHA256 | Tee-Object -FilePath hash_original.txt
   ```
4. Modifica minimamente el archivo (anadiendo un espacio al final) y recalcula:
   ```powershell
   "Contrasenya de root: supersecreta123 " | Out-File -Encoding utf8 dades_critiques.txt
   Get-FileHash dades_critiques.txt -Algorithm SHA256
   Get-Content hash_original.txt
   ```
5. **Que tienes que ver:** el codigo hexadecimal del nuevo hash es **totalmente distinto** al guardado en `hash_original.txt`.

---

### Tasca 3: Contenedor cifrado con VeraCrypt

#### Por que se hace
Porque te permite guardar datos sensibles dentro de un archivo normal (`caixa_forta.hc`) que puedes llevar en un USB o subir a la nube sin que nadie vea que hay dentro. El **AES** cifra los datos, el **SHA-512** protege el derivador de la clave, y **mover el raton** mete aleatoriedad real (**entropia**) para que las claves internas no sean predecibles.

#### Pasos y clics exactos
1. **Instalar VeraCrypt si no esta en la VM:**
   Abre PowerShell como Administrador y ejecuta:
   ```powershell
   winget install IDRIX.VeraCrypt
   ```
   *(Si no funciona `winget`, descargalo desde `https://veracrypt.fr` e instala con Next -> Next -> Install).*
2. **Abrir el asistente de creacion:**
   * Abre **VeraCrypt** desde el menu Inicio.
   * Haz clic en el boton **Create Volume**.
   * Deja marcada la 1a opcion: **`Create an encrypted file container`** -> pulsa **Next**.
   * Elige **`Standard VeraCrypt volume`** -> **Next**.
3. **Elegir ubicacion y nombre:**
   * Pulsa **Select File...**.
   * Ve al **Escritorio** (`Desktop`), escribe de nombre **`caixa_forta.hc`** y pulsa **Save** -> **Next**.
4. **Algoritmos y tamano:**
   * En *Encryption Options*:
     * *Encryption Algorithm:* **`AES`**
     * *Hash Algorithm:* **`SHA-512`**
     * Pulsa **Next**.
   * En *Volume Size*: escribe **`500`** y asegurate de que esta seleccionado **MB** -> **Next**.
5. **Contrasena y entropia:**
   * En *Volume Password*: escribe una clave de al menos **12 caracteres** (ej. `CajaFuerte2026!`) y repetila abajo -> **Next**.
   * En *Volume Format*: **mueve el raton en circulos de forma aleatoria** dentro de la ventana hasta que la barra de entropia de abajo se llene en verde -> pulsa **Format**.
   * Cuando termine saldra *"The VeraCrypt volume has been successfully created"* -> pulsa **OK** y luego **Exit**.
6. **Montar, crear archivos y desmontar:**
   * En la ventana principal de VeraCrypt, arriba veras la lista de letras (`A:`, `B:`, ..., `V:`...). Haz clic en **`V:`**.
   * Abajo pulsa **Select File...** -> elige **`caixa_forta.hc`** en el Escritorio.
   * Pulsa **Mount** -> introduce tu contrasena -> pulsa **OK** (tarda unos segundos).
   * Abre el **Explorador de archivos** (`Win + E`) -> entra en **This PC** -> veras el nuevo disco **`V:`**. Entra y crea 2 archivos de texto de prueba (clic derecho > *New > Text Document*).
   * Cierra la ventana del Explorador, vuelve a **VeraCrypt**, selecciona la fila de **`V:`** y pulsa **Dismount**.
   * Vuelve al Explorador de archivos: `V:` ha desaparecido y en el Escritorio solo queda `caixa_forta.hc` cerrado.

---

### Tasca 4: BitLocker sobre Disco Virtual VHD

#### Por que se hace
Para simular el cifrado de un disco duro o pendrive completo en Windows. Usamos **Modo compatible** (`AES-CBC`) porque los discos extraibles/VHD pueden enchufarse a ordenadores con Windows antiguos que no entienden el modo moderno (`XTS-AES`), y **Solo espacio utilizado** para que tarde 5 segundos en vez de cifrar 2 GB vacios.

#### Pasos y clics exactos

**Parte A: Crear el disco virtual VHD y darle la letra `B:`**
1. Pulsa `Win + R`, escribe **`diskmgmt.msc`** y pulsa **Enter** *(Administrador de discos)*.
2. En el menu superior haz clic en **Action** > **Create VHD**.
3. Pulsa **Browse...**, ve a **Documents** (`C:\Users\Administrator\Documents`), pon de nombre `disc_bitlocker.vhd` (o el que pidan) y pulsa **Save**.
4. En *Virtual hard disk size* escribe **`2`** y selecciona **GB** (o **`2048` MB**). Formato **VHD**, tipo **Fixed size** o **Dynamically expanding** -> pulsa **OK**.
5. Abajo, en la lista de discos, veras un disco nuevo que pone **`Unknown / Not Initialized`** con una barra negra (*Unallocated*).
6. Haz **clic derecho sobre la caja izquierda** donde pone `Disk 1 Unknown` -> **Initialize Disk** -> elige **GPT** (o MBR) -> **OK**.
7. Haz **clic derecho sobre la barra negra** (*Unallocated*) -> **New Simple Volume...**:
   * **Next** -> **Next** (deja todo el tamano) -> en *Assign the following drive letter* elige **`B`** -> **Next**.
   * En *File system* deja **NTFS** -> **Next** -> **Finish**.
8. Comprueba en el Explorador (`Win + E`) que ya existe la unidad **`B:`**.

**Parte B: Activar BitLocker sobre `B:`**
1. En el Explorador de archivos (`Win + E`), haz **clic derecho sobre la unidad `B:`** -> **Turn on BitLocker**.
   *(Si no aparece BitLocker en la menu: en Windows Server a veces hay que instalar la caracteristica desde PowerShell Admin con `Install-WindowsFeature BitLocker -Restart`, aunque en las VMs de clase suele venir ya instalada).*
2. Marca la casilla **`Use a password to unlock the drive`** -> escribe la contrasena dos veces (ej. `BitLocker2026!`) -> **Next**.
3. En *"How do you want to back up your recovery key?"*:
   * Pulsa **`Save to a file`**.
   * **CRITICO:** Guardalo en el **Escritorio** (o en `C:\Users\...\Documents`), **NUNCA dentro de `B:`**. Pulsa **Save** -> **Next**.
4. En *"Choose how much of your drive to encrypt"*:
   * Elige **`Encrypt used disk space only (faster and best for new PCs and drives)`** -> **Next**.
5. En *"Choose which encryption mode to use"*:
   * Elige **`Compatible mode (best for drives that can be moved from this device)`** -> **Next**.
6. Pulsa **Start encrypting** -> espera unos segundos a que complete al 100% y pulsa **Close**.

**Parte C: Probar que pide contrasena al volver a montarlo**
1. En el Explorador de archivos, haz **clic derecho sobre `B:`** -> **Eject** *(o en `diskmgmt.msc` clic derecho en la caja izquierda del Disco 1 -> **Detach VHD** -> OK)*. La unidad `B:` desaparecera.
2. Ve a **Documents**, haz **doble clic** sobre el archivo `.vhd`.
3. Windows intentara montarlo, veras que la unidad `B:` aparece con un **candado dorado** y te pide la **contrasena de BitLocker** (o acceso denegado hasta que hagas doble clic y metas la clave).

---

## 4. Adaptacion rapida para el examen y errores tipicos (Windows)

### Si el examen cambia los datos
| Si el enunciado pide... | Donde se cambia |
| :--- | :--- |
| Otro algoritmo o tamano en VeraCrypt (ej. `1 GB`, `Serpent`) | En el asistente de VeraCrypt (*Volume Size* / *Encryption Options*) |
| Otra letra de unidad (ej. `Z:` o `E:`) | En VeraCrypt (lista de letras) o en `diskmgmt.msc` (*Assign drive letter*) |
| Otro tamano de VHD (ej. `1 GB`) o sistema de archivos | En `diskmgmt.msc` al crear VHD y en el asistente *New Simple Volume* |
| Cifrar todo el disco en BitLocker en vez de solo usado | Paso 4 de BitLocker -> elige *Encrypt entire drive* |

### 4 errores tipicos que debes evitar en Windows
1. **Guardar la Recovery Key de BitLocker dentro de `B:`:** Windows incluso te lo suele bloquear, y si te dejara perderias la llave dentro de la caja fuerte. Guardala siempre en `C:\` (Escritorio/Documentos).
2. **Olvidar inicializar y dar formato NTFS al VHD:** si solo haces *Create VHD* pero no haces *Initialize Disk* + *New Simple Volume*, la letra `B:` no aparecera en el Explorador.
3. **Confundir hash con cifrado:** si el examen pide comprobar si un archivo fue tocado, usa `Get-FileHash` (hash), nunca VeraCrypt ni BitLocker.
4. **No desmontar VeraCrypt o no expulsar el VHD al acabar:** mientras esten montados (`V:` o `B:` abiertas), los archivos se ven en claro. Para demostrar que esta protegido hay que desmontar/expulsar primero.
