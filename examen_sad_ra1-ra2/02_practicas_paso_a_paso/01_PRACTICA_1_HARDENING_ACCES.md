# Practica 1 (RA1-A1): Hardening d'Accés — Guia Completa de Estudio

> **Como usar este archivo:** Es 100% autocontenido para estudiar desde cero y para consultar en el examen practico. Primero entiendes que problema resuelve, luego ves el enunciado oficial literal, y despues tienes cada apartado explicado con su por que, sus clics/comandos exactos y como adaptarlo si cambian los numeros en el examen.

---

## 1. Contexto de la practica (desde cero)

### Que problema de seguridad resuelve
Cuando arrancas un servidor nuevo (Windows o Linux), la puerta de entrada viene demasiado blanda:
* Un usuario puede ponerse una clave como `1234` (facil de adivinar con un diccionario).
* Un atacante o bot puede probar 10.000 contrasenas por minuto por red (ataque de **fuerza bruta**) porque nadie le corta el paso.
* Si no registras los fallos en un registro (**logs**), nadie sabe que te estan intentando entrar.

El **Hardening d'accés** consiste en cerrar esas tres grietas en la puerta de entrada del sistema:
1. **Contrasenas fuertes y con caducidad** (politica de contrasenas).
2. **Bloqueo temporal tras X fallos seguidos** (politica de bloqueo).
3. **Registro de quien entra, quien falla y quien queda bloqueado** (auditoria).

### Como lo hace Windows vs Linux
* **Windows Server:** Todo esta centralizado en ventanas graficas de politicas de seguridad (`secpol.msc` en equipo local o `gpmc.msc` en dominio) y los registros se ven en el Visor de Eventos (`eventvwr.msc`).
* **Linux Server:** No hay una sola ventana; la puerta de entrada se divide en archivos de texto:
  * `/etc/login.defs`: calendario (caducidad de claves).
  * `/etc/pam.d/...`: cadena de modulos de seguridad (**PAM**) que revisan cada login de arriba a abajo.
  * `/etc/security/*.conf`: archivos donde se escriben los limites (longitud, complejidad, intentos de bloqueo).

### Mini-glosario basico (6 terminos)
* **`secpol.msc`:** Consola de Windows para configurar reglas locales de seguridad (contrasenas, bloqueos, auditoria).
* **`gpupdate /force`:** Comando de Windows que obliga al sistema a aplicar de golpe los cambios hechos en politicas, sin esperar ni reiniciar.
* **`Event ID`:** Numero identificador de cada tipo de suceso en el Visor de Eventos de Windows (por ejemplo, `4625` = login fallido, `4740` = cuenta bloqueada).
* **`PAM` (Pluggable Authentication Modules):** Sistema de Linux que encadena modulos ("guardias") al hacer login o cambiar clave. Si un modulo dice que no, se corta el acceso.
* **`SSH`:** Servicio para conectarse por terminal de forma remota a Linux (puerto `22` por defecto).
* **`sudo`:** Comando de Linux para ejecutar una orden con permisos de administrador (`root`).

---

## 2. Enunciado literal oficial (`SAD-RA1-A1 Hardering d'accés`)

> *Transcripcion literal de los ejercicios del PDF oficial de la practica:*

### Exercici 1 (Windows Server)

**Part 1) Configuració i Validació de Polítiques de Seguretat de Comptes Locals en Windows Server**

Accedeix a les Polítiques de Seguretat Local de Windows Server i configura les **Directives de contrasenyes** amb els següents paràmetres:
* **L'historial de contrasenyes:** S'han de recordar les últimes **3** contrasenyes (per evitar que els usuaris les reutilitzin).
* **Edat màxima de la contrasenya:** Les contrasenyes han de caducar als **90 dies**.
* **Edat mínima de la contrasenya:** S'ha d'establir en **2 dies** (per evitar que l'usuari canviï la contrasenya 3 vegades seguides per saltar-se l'historial).
* **Longitud mínima de la contrasenya:** Ha de ser de **10 caràcters**.
* **Complexitat:** La contrasenya ha de complir els requisits de complexitat activats (majúscules, minúscules, números i símbols).

**Part 2) Configuració de la Política de Bloqueig de Comptes en Windows Server**

Per evitar atacs de força bruta, configura les **Directives de bloqueig de compte** amb els següents valors:
* **Llindar de bloqueig del compte:** El compte s'ha de bloquejar després de **3 intents** d'inici de sessió no vàlids.
* **Durada del bloqueig del compte:** El compte ha de romandre bloquejat durant **30 minuts** (o fins que un administrador el desbloquegi manualment).
* **Restablir el comptador de bloquejos:** El comptador d'intents fallits s'ha de reiniciar passats **15 minuts** des de l'últim intent fallit.

**Part 3) Activació de l'Auditoria d'Inicis de Sessió en Windows Server**

Per poder fer un seguiment dels bloquejos, cal que configuris les **Directives d'auditoria local**:
* Activa l'auditoria dels esdeveniments d'inici de sessió de compte (**Logon Events**) tant per als **èxits (Success)** com per a les **errades (Failure)**.

**Lliurables (Exercici 1):**
1. Captures de pantalla de la configuració de `secpol.msc` on es vegin aplicades les polítiques.
2. Captura de pantalla de l'error en intentar crear un usuari amb una contrasenya feble.
3. Captura de pantalla de la pantalla d'inici de sessió de Windows mostrant el missatge de *"Compte referenciat bloquejat"*.
4. Captura de pantalla del Visor d'Esdeveniments on es ressalti l'esdeveniment (Event ID) exacte que registra l'error d'autenticació previ al bloqueig.

---

### Exercici 2 (Linux Server)

**Part 1) Configura la política de contrasenyes en Linux Server**

Configura els fitxers del sistema i els mòduls PAM de Linux Server per establir els requisits de seguretat de contrasenya:
* **Edat de les contrasenyes:**
  * Edat màxima: Les contrasenyes han de caducar als **90 dies**.
  * Edat mínima: S'ha d'establir en **2 dies** per evitar canvis consecutius.
* **Longitud i Complexitat:**
  * Instal·la el mòdul de qualitat si no hi és.
  * Longitud mínima: **10 caràcters**.
  * Complexitat: Exigeix la presència de **4 classes de caràcters** (majúscules, minúscules, números i símbols/especials) o ajustant els crèdits.
* **Historial de contrasenyes:**
  * Configura el mòdul `pam_pwhistory.so` per recordar les últimes **3 contrasenyes** utilitzades i evitar-ne la reutilització immediata.

**Part 2) Configuració de la Política de Bloqueig de Comptes en Linux Server**

Per mitigar atacs de força bruta sobre la consola local o accés SSH, configura el mòdul `pam_faillock` (mitjançant `/etc/security/faillock.conf` o la seva inclusió a `/etc/pam.d/common-auth`):
* **Llindar de bloqueig:** El compte s'ha de bloquejar després de **3 intents** fallits.
* **Durada del bloqueig:** El compte ha de romandre bloquejat durant **30 minuts / 1800 segons**.
* **Restabliment del comptador:** El comptador d'intents fallits s'ha de reiniciar si han passat **15 minuts / 900 segons** des de l'últim intent.

**Part 3) Activació i Verificació de l'Auditoria en Linux Server**

Assegura't que el sistema de registres auditii tant els inicis de sessió satisfactoris com els intents fallits:
* Verifica que el servei `systemd-journald` / `rsyslog` registra correctament les accions d'autenticació del sistema.
* Utilitza les eines `journalctl` i l'ordre `faillock` per monitorar els intents d'inici de sessió en temps real.

**Lliurables (Exercici 2):**
1. Captures de pantalla de la configuració del sistema (fitxers de política de contrasenyes i fitxers de bloqueig).
2. Captura de pantalla de la prova de contrasenya feble (error a la línia de comandes en crear o modificar usuari amb clau no admesa).
3. Captura de pantalla del bloqueig de compte (denegació d'accés en superar el límit d'intents fallits).
4. Captura de pantalla de l'auditoria i registres (estat del compte bloquejat i línies dels logs asociades a l'error i bloqueig).

---

## 3. Explicacion y solucion paso a paso — Exercici 1 (Windows Server)

### Antes de empezar: Workgroup vs Domain Controller
En PowerShell como Administrador, comprueba si el servidor es local o parte de un dominio Active Directory:
```powershell
(Get-CimInstance Win32_ComputerSystem).PartOfDomain
(Get-CimInstance Win32_ComputerSystem).DomainRole
```
* **Si `PartOfDomain` es `False` (Workgroup, lo normal):** usas **`secpol.msc`** para politicas y **`compmgmt.msc`** (o `lusrmgr.msc`) para crear/desbloquear usuarios.
* **Si `PartOfDomain` es `True` y `DomainRole` es `4` o `5` (Domain Controller):** en un DC las cuentas estan en Active Directory, asi que usas **`gpmc.msc`** (*Default Domain Policy* -> `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies`) y **`dsa.msc`** para usuarios.

---

### Part 1: Politica de contrasenyes

#### Por que se hace cada regla
* **Historial (`3`):** impide que alguien vuelva a poner su clave anterior cuando caduca.
* **Edad maxima (`90` dias):** si alguien robo una contrasena sin que nadie lo sepa, al cabo de 90 dias deja de valer.
* **Edad minima (`2` dias):** **esta regla protege a la del historial.** Sin edad minima, un usuario cambiaria su clave 3 veces seguidas en 1 minuto para "empujar" el historial y volver a su clave vieja. Con 2 dias minimos, tendria que esperar 6 dias para hacerlo.
* **Longitud (`10`) + Complejidad (`Enabled`):** aumenta exponencialmente las combinaciones posibles frente a diccionarios y fuerza bruta.

#### Pasos y clics exactos
1. Pulsa `Win + R`, escribe `secpol.msc` y pulsa **Enter**.
2. En el panel izquierdo entra en:
   `Account Policies` > `Password Policy` *(en espanol/catalan: Directives de compte > Directiva de contrasenyes)*.
3. Haz doble clic y configura en **este orden**:
   1. **Enforce password history:** `3` passwords remembered.
   2. **Maximum password age:** `90` days *(IMPORTANTE: pon siempre la maxima ANTES que la minima; si la maxima es menor que la minima, Windows da error)*.
   3. **Minimum password age:** `2` days.
   4. **Minimum password length:** `10` characters.
   5. **Password must meet complexity requirements:** `Enabled`.
4. Abre PowerShell o CMD como Administrador y ejecuta:
   ```powershell
   gpupdate /force
   ```

---

### Part 2: Politica de bloqueig de comptes

#### Por que se hace cada regla
* **Llindar / Threshold (`3` intentos):** corta los ataques de fuerza bruta automaticos despues de 3 fallos.
* **Durada / Duration (`30` minutos):** deja la cuenta congelada media hora para que el atacante pierda el tiempo.
* **Restablir comptador / Reset counter (`15` minutos):** si alguien se equivoco 1 vez hoy y 2 veces la semana que viene, no deberia bloquearse. Esta ventana hace que, si pasan 15 minutos sin fallos, el contador vuelva a `0`. *(Regla de Windows: el reset counter nunca puede ser mayor que la duracion del bloqueig).*

#### Pasos y clics exactos
1. Dentro de `secpol.msc`, ve a:
   `Account Policies` > `Account Lockout Policy`.
2. Configura:
   1. **Account lockout threshold:** `3` invalid logon attempts.
      *(Al pulsar Aplicar, Windows te rellenara automaticamente duracion y reset a 30 min; ajustalos ahora).*
   2. **Account lockout duration:** `30` minutes.
   3. **Reset account lockout counter after:** `15` minutes.

---

### Part 3: Auditoria d'inicis de sessio

#### Por que se hace
Sin auditoria activada, si bloquean una cuenta por la noche no queda rastro de desde que IP paso ni a que hora. Activando **Success** y **Failure** guardas tanto los accesos validos como los intentos fallidos en el registro de Seguridad.

#### Pasos y clics exactos
1. En `secpol.msc`, ve a:
   `Local Policies` > `Audit Policy`.
2. Haz doble clic en **Audit logon events**.
3. Marca ambas casillas:
   * `Success`
   * `Failure`
4. Acepta y aplica al instante en PowerShell Admin:
   ```powershell
   gpupdate /force
   ```

---

### Pruebas y Lliurables (Windows Server)

> **Regla de oro:** Haz estas pruebas **al final**, cuando ya tengas configuradas las politicas.

1. **Lliurable 1 (Configuracion aplicada):**
   * Abre `secpol.msc` en `Password Policy` y `Account Lockout Policy` y comprueba que los numeros coinciden con el enunciado.
2. **Lliurable 2 (Error por contrasena debil):**
   * Pulsa `Win + R` -> `compmgmt.msc` -> `Local Users and Groups` > `Users`.
   * Clic derecho > **New User...** -> nombre `usuari_prova`, contrasena `1234`.
   * Debe saltar la ventana de error indicando que no cumple los requisitos de politica de contrasena.
3. **Lliurable 3 (Bloqueo de cuenta):**
   * Crea `usuari_prova` con una clave valida (ej. `Segura2026!`) y **desmarca** *"User must change password at next logon"*.
   * Cierra sesion o bloquea pantalla (`Win + L`), elige `usuari_prova` y falla la clave **3 veces**.
   * Al 4o intento saldra el mensaje: *"The referenced account is currently locked out and may not be logged on to."* (*"Compte referenciat bloquejat"*).
4. **Lliurable 4 (Visor de Eventos):**
   * Entra de nuevo como Administrador.
   * Pulsa `Win + R` -> `eventvwr.msc` -> `Windows Logs` > `Security`.
   * En el panel derecho pulsa **Filter Current Log** y filtra por:
     * **`4625`:** *An account failed to log on* (cada fallo de autenticacion previo al bloqueo; veras el usuario `usuari_prova`).
     * **`4740`:** *A user account was locked out* (confirma el bloqueo exacto).
5. **Si necesitas desbloquear la cuenta manualmente:**
   * En `compmgmt.msc` > `Users` > doble clic en `usuari_prova` > desmarca *Account is locked out*, o en PowerShell Admin:
     ```powershell
     Unlock-LocalUser -Name "usuari_prova"
     ```

---

## 4. Explicacion y solucion paso a paso — Exercici 2 (Linux Server)

### Esquema mental de como funciona Linux
Imagina la puerta de entrada de Linux con **3 piezas**:
1. **`/etc/login.defs`:** el calendario (dias maximos y minimos de validez).
2. **`/etc/pam.d/common-password` y `common-auth`:** la fila de "guardias" de PAM que revisan cualquier cambio de clave o inicio de sesion de arriba a abajo.
3. **`/etc/security/pwquality.conf` y `faillock.conf`:** los archivos donde esos guardias leen los numeros exactos.

---

### Part 1: Politica de contrasenyes en Linux

#### 1.1 Edad maxima y minima (`/etc/login.defs` y `chage`)
* **Por que:** Igual que en Windows (`90` dias caducidad, `2` dias minimos para impedir cambiar la clave 3 veces seguidas y saltarse el historial).
* **Trampa de Linux:** `/etc/login.defs` solo se aplica a usuarios **nuevos** que crees a partir de ese momento. No cambia a usuarios que ya existian.

```bash
# Editar politica por defecto para usuarios nuevos:
sudo nano /etc/login.defs
```
Busca estas lineas (o cambialas) y dejalas asi:
```text
PASS_MAX_DAYS   90
PASS_MIN_DAYS   2
PASS_WARN_AGE   7
```
*(En `nano`: guardar con `Ctrl + O`, `Enter`, y salir con `Ctrl + X`.)*

Si el examen pide aplicarlo tambien a un usuario **que ya existe**:
```bash
sudo chage -M 90 -m 2 NOMBRE_USUARIO
sudo chage -l NOMBRE_USUARIO
```

#### 1.2 Longitud y complejidad (`libpam-pwquality`)
* **Por que:** Sin este modulo, Linux apenas controla si pones `1234` o `hola`. Al instalar `libpam-pwquality`, se engancha a PAM para rechazar claves debiles al crear o cambiar usuario.

```bash
sudo apt update && sudo apt install -y libpam-pwquality
sudo nano /etc/security/pwquality.conf
```
Elige segun lo que pida el enunciado:
* **Si pide "4 clases" (mayusculas, minusculas, numeros, simbolos):**
  ```ini
  minlen = 10
  minclass = 4
  enforce_for_root
  ```
* **Si pide "creditos" (ej. minimo 1 digito, 1 mayuscula, 1 minuscula, 1 simbolo):**
  ```ini
  minlen = 10
  dcredit = -1
  ucredit = -1
  lcredit = -1
  ocredit = -1
  enforce_for_root
  ```
  *(Por que negativo `-1`: en `pwquality`, un numero negativo significa "minimo X caracteres obligatorios de esa clase". `d`=digito, `u`=mayuscula, `l`=minuscula, `o`=otro/simbolo. `enforce_for_root` obliga a que incluso `root` cumpla la regla).*

Comprueba que PAM tiene cargado el modulo:
```bash
grep pam_pwquality /etc/pam.d/common-password
```

#### 1.3 Historial de contrasenas (`pam_pwhistory.so`)
* **Por que:** Guarda los hashes de las ultimas `3` claves en `/etc/security/opasswd` para impedir reutilizarlas.
* **Por que va ENCIMA de `pam_unix.so`:** PAM lee `common-password` de arriba a abajo. Primero `pwquality` revisa fuerza, luego `pwhistory` revisa que no sea repetida, y solo si pasa ambos filtros llega a `pam_unix.so` (que la guarda en el sistema). Si lo pusieras debajo, primero la guardaria y seria tarde.
* **Que hace `use_authtok`:** le dice a `pwhistory` que reutilice la clave que el usuario ya escribio en el modulo anterior (`pwquality`) para no pedirla dos veces.

Edita `/etc/pam.d/common-password`:
```bash
sudo nano /etc/pam.d/common-password
```
Justo **ENCIMA** de la linea de `pam_unix.so`, anade:
```text
password        requisite                       pam_pwhistory.so remember=3 use_authtok
```

---

### Part 2: Politica de bloqueig de comptes (`pam_faillock`)

#### Por que se tocan 3 archivos
* `/etc/security/faillock.conf` **por si solo no bloquea a nadie**: solo guarda los numeros (`3` intentos, `1800` segundos = 30 min, `900` segundos = 15 min).
* Quien realmente cuenta los fallos y corta la puerta es el modulo `pam_faillock.so` dentro de `/etc/pam.d/common-auth` y `/etc/pam.d/common-account`.

#### Paso 1: Configurar los limites en `/etc/security/faillock.conf`
```bash
sudo nano /etc/security/faillock.conf
```
Descomenta o anade (siempre en **segundos**: minutos x 60):
```ini
deny = 3
unlock_time = 1800
fail_interval = 900
```

#### Paso 2: Activar `pam_faillock.so` en `/etc/pam.d/common-auth`
```bash
sudo nano /etc/pam.d/common-auth
```
Rodea la linea de `pam_unix.so` exactamente en este orden:
```text
auth    required                        pam_faillock.so preauth
auth    [success=1 default=ignore]      pam_unix.so nullok
auth    [default=die]                   pam_faillock.so authfail
auth    sufficient                      pam_faillock.so authsucc
```
**Que hace cada linea (de arriba a abajo):**
1. `preauth`: antes de pedir/validar la clave, comprueba si el usuario ya esta bloqueado. Si lo esta, le corta el paso aqui mismo.
2. `pam_unix.so`: comprueba si la contrasena tecleada es correcta. Si acierta (`success=1`), salta la linea siguiente (`authfail`) y va directo a `authsucc`.
3. `authfail`: si la clave fallo, suma `+1` al contador de fallos (al 3o fallo bloquea).
4. `authsucc`: si la clave fue buena, resetea el contador de fallos a `0`.

#### Paso 3: Activar validacion de cuenta en `/etc/pam.d/common-account`
```bash
sudo nano /etc/pam.d/common-account
```
Anade al principio del bloque `account`:
```text
account required                        pam_faillock.so
```

---

### Part 3: Auditoria i verificacio en Linux Server

#### Por que se hace
Para comprobar que los intentos de login y los bloqueos quedan registrados y sabes consultarlos en tiempo real.

```bash
# 1. Comprobar que el servicio de logs esta activo:
systemctl is-active systemd-journald

# 2. Ver estado de bloqueos e intentos de un usuario:
sudo faillock --user NOMBRE_USUARIO

# 3. Ver logs de SSH en tiempo real / ultimas lineas:
sudo journalctl -n 25 _COMM=sshd
# O en fichero de logs si existe en la distro:
sudo tail -n 25 /var/log/auth.log
```

---

### Pruebas y Lliurables (Linux Server)

> **Orden seguro:** Verifica primero los archivos con `grep`, luego prueba la clave debil, y **al final del todo** provoca el bloqueo por SSH.

1. **Lliurable 1 (Configuracion aplicada):**
   ```bash
   grep -E '^(PASS_MAX_DAYS|PASS_MIN_DAYS)' /etc/login.defs
   grep -E '^(minlen|minclass|dcredit|ucredit|lcredit|ocredit)' /etc/security/pwquality.conf
   grep 'pam_pwhistory' /etc/pam.d/common-password
   grep -E '^(deny|unlock_time|fail_interval)' /etc/security/faillock.conf
   ```
2. **Lliurable 2 (Prueba de contrasena debil):**
   ```bash
   sudo adduser usuari_prova
   ```
   Introduce una clave corta o simple (ej. `1234` o `hola`) -> Linux debe rechazarla (`BAD PASSWORD` / `CONTRASENYA DOLENTA`). Luego pon una valida para crear el usuario (ej. `Segura2026!`).
3. **Lliurable 3 (Prueba de bloqueo de cuenta por SSH):**
   ```bash
   ssh usuari_prova@127.0.0.1
   ```
   Falla la contrasena 3 o 4 veces.
   * **Por que sigue diciendo `Permission denied` en lugar de "Cuenta bloqueada":** por seguridad, SSH nunca le confiesa a un atacante si el usuario existe o si ya lo ha bloqueado.
4. **Lliurable 4 (Auditoria y estado bloqueado):**
   ```bash
   sudo faillock --user usuari_prova
   # En la columna Valid veras una "V" (bloqueo activo) y las 3 marcas de tiempo.
   sudo journalctl -n 25 _COMM=sshd
   ```
   **Si el examen pide desbloquear manualmente al usuario:**
   ```bash
   sudo faillock --user usuari_prova --reset
   ```

---

## 5. Adaptacion rapida para el examen y errores tipicos

### Si el examen cambia los numeros o condiciones
| Si el enunciado pide... | Donde se cambia en Windows | Donde se cambia en Linux |
| :--- | :--- | :--- |
| Longitud distinta (ej. `12`) | `secpol.msc` > `Minimum password length` = `12` | `/etc/security/pwquality.conf` -> `minlen = 12` |
| Caducidad distinta (ej. `60` max, `5` min) | `secpol.msc` > `Maximum`/`Minimum password age` | `/etc/login.defs` (`PASS_MAX_DAYS`/`PASS_MIN_DAYS`) + `chage -M 60 -m 5 user` |
| Historial distinto (ej. `5`) | `secpol.msc` > `Enforce password history` = `5` | `/etc/pam.d/common-password` -> `remember=5` |
| Bloqueo distinto (ej. `5` fallos, `10` min bloqueo, `10` min reset) | `secpol.msc` > `Account Lockout Policy` (en minutos) | `/etc/security/faillock.conf` en **segundos** (`deny = 5`, `unlock_time = 600`, `fail_interval = 600`) |
| Complejidad por creditos en Linux | Ya viene fija en Windows (`Enabled`) | `/etc/security/pwquality.conf` -> `dcredit=-1 ucredit=-1 lcredit=-1 ocredit=-1` |
| VM Windows es Domain Controller | Cambia `secpol.msc` por `gpmc.msc` y `compmgmt.msc` por `dsa.msc` | No aplica |

### 5 errores tipicos que debes evitar
1. **En Windows, intentar poner `Minimum password age` antes que `Maximum password age`:** si la maxima actual es `0` o `42` y pones una minima invalida, Windows lo rechaza. Pon primero la maxima.
2. **En Linux, olvidar `use_authtok` en `pam_pwhistory.so`:** pide la nueva contrasena dos veces o da comportamientos raros al cambiar clave.
3. **En Linux, poner los tiempos de `faillock.conf` en minutos en vez de segundos:** `30` ahi serian 30 segundos, no 30 minutos (`1800`).
4. **En Linux, editar solo `faillock.conf` sin tocar `common-auth`:** el contador nunca se activa.
5. **En Linux, probar SSH con tu usuario principal (`isard` / `Administrator`) y auto-bloquearte:** crea siempre un usuario de prueba (`usuari_prova`) y haz las pruebas de bloqueo contra ese usuario.
