# Practica 1 (RA1-A1) — LINUX SERVER: Hardening d'Accés

> **Como usar este archivo:** Es 100% autocontenido para estudiar la parte de **Linux Server** desde cero y para tenerlo abierto durante el examen practico. Primero entiendes que problema resuelve, luego ves el enunciado oficial literal, y despues tienes cada apartado explicado con su por que, sus comandos exactos y como adaptarlo si cambian los numeros en el examen.

---

## 1. Contexto de Linux Server (desde cero)

### Que problema de seguridad resuelve
Cuando arrancas un servidor Linux nuevo, la puerta de entrada viene demasiado permisiva:
* Un usuario puede ponerse una clave facil como `1234` (facil de adivinar con un diccionario).
* Un bot puede lanzar miles de intentos de conexion por **SSH** por minuto (ataque de **fuerza bruta**) porque nadie le corta el paso.
* Si no revisas los registros (**logs**), no sabes quien esta intentando entrar ni si alguna cuenta quedo bloqueada.

### Esquema mental: por que Linux usa 3 piezas separadas
En Linux no hay una sola ventana grafica; la puerta de entrada se divide en archivos de texto:
1. **`/etc/login.defs`:** el **calendario** (cuantos dias dura una clave como maximo y como minimo para usuarios nuevos).
2. **`/etc/pam.d/common-password` y `common-auth`:** la fila de **"guardias" de PAM** que revisan cualquier cambio de clave o inicio de sesion de arriba a abajo.
3. **`/etc/security/pwquality.conf` y `faillock.conf`:** las **hojas de normas** donde esos guardias leen los numeros exactos (longitud, complejidad, intentos permitidos, segundos de bloqueo).

### Mini-glosario basico (Linux)
* **`PAM` (Pluggable Authentication Modules):** Sistema de Linux que encadena modulos ("guardias") al hacer login o cambiar clave. Se leen de arriba a abajo; si un modulo dice que no, se corta el paso.
* **`SSH`:** Servicio para conectarse por terminal de forma remota a Linux (puerto `22` por defecto).
* **`sudo`:** Comando para ejecutar una orden con permisos de administrador (`root`).
* **`/etc/login.defs`:** Archivo de configuracion base de cuentas (caducidad maxima/minima para usuarios **nuevos**).
* **`faillock`:** Modulo de PAM (`pam_faillock.so`) y comando de terminal que cuenta los fallos de login y bloquea temporalmente al usuario.

---

## 2. Enunciado literal oficial — Exercici 2 (Linux Server)

> *Transcripcion literal de la parte de Linux del PDF `SAD-RA1-A1 Hardering d'accés`:*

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
1. Captures de pantalla de la configuració del sistema:
   * Captura dels fitxers de configuració corresponents on es visualitzin clarament els paràmetres aplicats per a l'edat màxima/mínima, longitud, complexitat i historial de contrasenyes.
   * Captura dels fitxers de configuració editats per establir la directiva de bloqueig de comptes (intents permesos, temps de bloqueig i interval de restabliment).
2. Captura de pantalla de la prova de contrasenya feble (error a la línia de comandes en crear o modificar un usuari amb una contrasenya no admesa).
3. Captura de pantalla del bloqueig de compte (denegació d'accés a la consola o sessió en superar el límit establert d'intents fallits).
4. Captura de pantalla de l'auditoria i registres (estat del compte bloquejat amb les eines del sistema + línies dels logs associades a l'error i al bloqueig).

---

## 3. Explicacion y solucion paso a paso (Linux Server)

### Part 1: Politica de contrasenyes en Linux

#### 1.1 Edad maxima y minima (`/etc/login.defs` y `chage`)
* **Por que:**
  * `90` dias maximos: si roban una clave en silencio, deja de servir a los 3 meses.
  * `2` dias minimos: **frena la trampa del historial.** Sin edad minima, un usuario cambiaria su clave 3 veces seguidas en 1 minuto para "empujar" el historial y volver a su clave de siempre.
* **Trampa de Linux:** `/etc/login.defs` solo aplica a usuarios **nuevos** que crees a partir de ese momento. No cambia usuarios que ya existian.

```bash
sudo nano /etc/login.defs
```
Busca estas directivas y dejalas asi (quita `#` si estan comentadas):
```text
PASS_MAX_DAYS   90
PASS_MIN_DAYS   2
PASS_WARN_AGE   7
```
*(Que es `PASS_WARN_AGE 7`: los dias de aviso antes de que caduque la clave; ya viene en `7` por defecto, no suele hacer falta tocarlo).*
*(En `nano`: guardar con `Ctrl + O`, `Enter`, y salir con `Ctrl + X`.)*

Si el examen pide aplicarlo tambien a un usuario **que ya existe**:
```bash
sudo chage -M 90 -m 2 NOMBRE_USUARIO
sudo chage -l NOMBRE_USUARIO
```

#### 1.2 Longitud y complejidad (`libpam-pwquality`)
* **Por que:** Sin este modulo, Linux apenas controla la fuerza de las claves. Al instalar `libpam-pwquality`, se engancha a PAM para rechazar claves debiles al crear o modificar usuario.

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
* **Por que va ENCIMA de `pam_unix.so`:** PAM lee `common-password` de arriba a abajo. Primero `pwquality` revisa fuerza, luego `pwhistory` revisa que no sea repetida, y solo si pasa ambos filtros llega a `pam_unix.so` (que guarda la clave en el sistema). Si lo pusieras debajo, la guardaria primero y seria tarde.
* **Que hace `use_authtok`:** le dice a `pwhistory` que reutilice la clave que el usuario ya escribio en el paso anterior (`pwquality`) para no pedirla dos veces.

```bash
sudo nano /etc/pam.d/common-password
```
Justo **ENCIMA** de la linea de `pam_unix.so`, anade la linea marcada:

**ANTES (como viene de fabrica):**
```text
password        requisite                       pam_pwquality.so retry=3
password        [success=1 default=ignore]      pam_unix.so obscure yescrypt
```

**DESPUES (anadiendo `pam_pwhistory.so` justo encima de `pam_unix.so`):**
```text
password        requisite                       pam_pwquality.so retry=3
password        requisite                       pam_pwhistory.so remember=3 use_authtok
password        [success=1 default=ignore]      pam_unix.so obscure yescrypt
```

---

### Part 2: Politica de bloqueig de comptes (`pam_faillock`)

#### Por que se tocan 3 archivos
* `/etc/security/faillock.conf` **por si solo no bloquea a nadie**: solo guarda los numeros (`3` intentos, `1800` segundos = 30 min, `900` segundos = 15 min).
* Quien realmente cuenta los fallos y corta la puerta es `pam_faillock.so` dentro de `/etc/pam.d/common-auth` y `/etc/pam.d/common-account`.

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
Cuando abras el archivo veras que ya existe la linea de `pam_unix.so`. Tienes que poner **1 linea encima** y **2 lineas debajo** de ella, dejandolo asi:

**ANTES (como viene de fabrica):**
```text
auth    [success=1 default=ignore]      pam_unix.so nullok
auth    requisite                       pam_deny.so
auth    required                        pam_permit.so
```

**DESPUES (rodeando `pam_unix.so` con 1 linea encima y 2 debajo):**
```text
auth    required                        pam_faillock.so preauth
auth    [success=1 default=ignore]      pam_unix.so nullok
auth    [default=die]                   pam_faillock.so authfail
auth    sufficient                      pam_faillock.so authsucc
auth    requisite                       pam_deny.so
auth    required                        pam_permit.so
```
*(No copies comentarios con `#` al final de las lineas de PAM porque PAM no los admite en la misma linea).*
**Que hace cada linea (de arriba a abajo):**
1. `preauth`: antes de validar la clave, mira si el usuario ya esta bloqueado. Si lo esta, corta el paso aqui mismo.
2. `pam_unix.so`: comprueba si la contrasena tecleada es correcta. Si acierta (`success=1`), salta la linea siguiente (`authfail`) y va directo a `authsucc`.
3. `authfail`: si la clave fallo, suma `+1` al contador de fallos (al 3o fallo bloquea).
4. `authsucc`: si la clave fue buena, resetea el contador de fallos a `0`.

#### Paso 3: Activar validacion de cuenta en `/etc/pam.d/common-account`
```bash
sudo nano /etc/pam.d/common-account
```

**ANTES (como viene de fabrica):**
```text
account [success=1 new_authtok_reqd=done default=ignore]        pam_unix.so
account requisite                                               pam_deny.so
account required                                                pam_permit.so
```

**DESPUES (anadiendo `pam_faillock.so` arriba del todo):**
```text
account required                                                pam_faillock.so
account [success=1 new_authtok_reqd=done default=ignore]        pam_unix.so
account requisite                                               pam_deny.so
account required                                                pam_permit.so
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

### Como ver y crear usuarios de prueba (`useradd` / `adduser`)

Antes de probar bloqueos o contrasenas, necesitas saber con que usuario estas y crear uno de prueba aparte (para no bloquear tu cuenta principal):

```bash
# 1. Ver tu usuario actual y los usuarios con carpeta en el sistema:
whoami              # Suele ser isard (o tu usuario principal)
ls /home            # Lista los usuarios normales creados (ej. isard, usuari_prova)
sudo faillock       # Sin --user: muestra todos los usuarios que tienen fallos registrados

# 2. Crear usuario de prueba — Opcion A: con useradd (manual)
sudo useradd -m -s /bin/bash usuari_prova   # -m crea /home/usuari_prova; -s le da terminal bash
sudo passwd usuari_prova                    # Aqui te pide la clave (prueba primero una debil y luego una buena)

# 3. Crear usuario de prueba — Opcion B: con adduser (mas rapido en Ubuntu/Debian)
sudo adduser usuari_prova                   # Crea carpeta, shell y pide la contrasena todo seguido

# 4. Borrar el usuario si quieres repetir la prueba desde cero:
sudo userdel -r usuari_prova                # -r borra tambien su carpeta /home/usuari_prova
```

---

### Pruebas y Lliurables (Linux Server)

> **Orden seguro:** Verifica primero los archivos con `grep`, luego prueba la clave debil, y **al final del todo** provoca el bloqueo por SSH contra un usuario de prueba.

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

## 4. Adaptacion rapida para el examen y errores tipicos (Linux)

### Si el examen cambia los numeros o condiciones
| Si el enunciado pide... | Donde se cambia en Linux |
| :--- | :--- |
| Longitud distinta (ej. `12`) | `/etc/security/pwquality.conf` -> `minlen = 12` |
| Caducidad distinta (ej. `60` max, `5` min) | `/etc/login.defs` (`PASS_MAX_DAYS`/`PASS_MIN_DAYS`) + `sudo chage -M 60 -m 5 user` |
| Historial distinto (ej. `5`) | `/etc/pam.d/common-password` -> `remember=5` |
| Bloqueo distinto (ej. `5` fallos, `10` min bloqueo, `10` min reset) | `/etc/security/faillock.conf` en **segundos** (`deny = 5`, `unlock_time = 600`, `fail_interval = 600`) |
| Complejidad por creditos | `/etc/security/pwquality.conf` -> `dcredit=-1 ucredit=-1 lcredit=-1 ocredit=-1` |

### 4 errores tipicos que debes evitar en Linux
1. **Olvidar `use_authtok` en `pam_pwhistory.so`:** pide la nueva contrasena dos veces o da comportamientos raros al cambiar clave.
2. **Poner los tiempos de `faillock.conf` en minutos en vez de segundos:** `30` ahi serian 30 segundos, no 30 minutos (`1800`).
3. **Editar solo `faillock.conf` sin tocar `common-auth` y `common-account`:** el contador nunca se activa.
4. **Probar el bloqueo por SSH con tu usuario principal (`isard` / `ubuntu`):** haz la prueba siempre contra `usuari_prova` para no quedarte bloqueado fuera de tu sesion.
