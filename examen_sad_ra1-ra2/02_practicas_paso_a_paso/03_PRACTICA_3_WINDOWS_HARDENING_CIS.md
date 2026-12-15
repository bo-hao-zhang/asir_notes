# Practica 3 (RA2-A1) — WINDOWS SERVER: Hardening (25 Reglas CIS)

> **Como usar este archivo:** Es 100% autocontenido para estudiar las **25 reglas CIS de Windows Server 2025** desde cero. Primero entiendes que ataques frenan, luego ves el enunciado oficial literal, y despues tienes las 4 tareas explicadas clic a clic y con los comandos exactos de PowerShell.

---

## 1. Contexto de Windows Server RA2 (desde cero)

### Que problema de seguridad resuelve
Tener buenas contrasenas (Practica 1) no basta si el servidor deja puertas abiertas por dentro o servicios viejos encendidos. En esta practica blindas el servidor aplicando **25 controles del CIS Benchmark** (un estandar internacional de configuracion segura) para frenar 4 ataques reales:
1. **Movimiento lateral:** un atacante entra a un PC cualquiera de la oficina y salta hacia tu servidor usando cuentas locales o recursos compartidos SMB.
2. **Robo de contrasenas en memoria (Mimikatz):** herramientas que leen la memoria RAM (`lsass.exe`) del servidor para sacar hashes y claves en claro.
3. **Escalada de privilegios:** un usuario normal consigue ejecutar algo con permisos de administrador total (`SYSTEM`), por ejemplo aprovechando instaladores `.msi` o el servicio de impresoras (`Print Spooler`).
4. **Ceguera en logs:** si no activas la auditoria avanzada (y la linea de comandos en procesos), te atacan y no sabes que comandos ejecutaron.

### Mini-glosario basico (Windows RA2)
* **CIS Benchmark:** Guia oficial con buenas practicas para endurecer sistemas operativos reduciendo su superficie de ataque.
* **`gpedit.msc` vs `gpmc.msc`:** En Workgroup (lo normal en IsardVDI) configuras todo en **`gpedit.msc`** (*Local Group Policy Editor*). Si fuera un Domain Controller, seria **`gpmc.msc`**.
* **SMBv1:** Version antigua y rota del protocolo de carpetas compartidas de Windows (la que exploto el ransomware **WannaCry / EternalBlue**). Hay que apagarla.
* **NTLMv2 vs LM/NTLM:** Protocolos de autenticacion en red de Windows. `LM` y `NTLM` v1 son faciles de romper; por eso se exige **solo `NTLMv2`**.
* **UAC en *Secure Desktop*:** Cuando sale el aviso de *"Quieres permitir que esta app haga cambios?"*, *Secure Desktop* congela y oscurece la pantalla real para que un virus no pueda simular un clic ni leer tus teclas.
* **`Print Spooler` (`Spooler`):** Servicio de cola de impresion. En un servidor sin impresoras no sirve de nada y tuvo un fallo critico famoso (**PrintNightmare**) que dejaba tomar control total del servidor.
* **Event ID `4625` y `4688`:** `4625` registra logins fallidos; `4688` registra cada programa/comando ejecutado (y gracias a la regla 24, guarda el comando exacto con todos sus parametros).

---

## 2. Enunciado literal oficial (`SAD-RA2-A1 Hardening de servidors Windows`)

> *Transcripcion literal de las tareas y entregables del PDF oficial:*

*Nota: Totes les rutes de polítiques parteixen de `Configuració de l'equip > Directives > Configuració de Windows` (en `gpmc.msc`) o directament `Configuració de l'equip > Configuració de Windows` (en `gpedit.msc`).*

### Tasca 1: Bloc 1 - Assignació de drets d'usuari (*User Rights Assignment*)

* **Ruta en `gpedit.msc` (CA):** `Configuració de l'equip > Configuració de Windows > Configuració de seguretat > Directives locals > Assignació de drets d'usuari`
* **Ruta en `gpedit.msc` (EN):** `Computer Configuration > Windows Settings > Security Settings > Local Policies > User Rights Assignment`

| # | Directiva | Valor / Requisito |
| :---: | :--- | :--- |
| 1 | `Access this computer from the network` | Només Administradors, Usuaris autentificats |
| 2 | `Allow log on locally` | Només Administradors *(impedeix sessió física a usuaris estàndard)* |
| 3 | `Allow log on through Remote Desktop Services` | Administradors i grup `Admins_Remots` *(afegeix el teu usuari aquí)* |
| 4 | `Deny access to this computer from the network` | Convidats (`Guest`), Compte local (`Local account`) *(bloqueja moviment lateral)* |
| 5 | `Deny log on as a batch job / service` | Convidats |
| 6 | `Debug programs` | Només Administradors *(protecció contra eines tipus Mimikatz)* |

### Tasca 2: Bloc 2 - Opcions de seguretat (*Security Options*)

* **Ruta en `gpedit.msc` (CA):** `Configuració de l'equip > Configuració de Windows > Configuració de seguretat > Directives locals > Opcions de seguretat`
* **Ruta en `gpedit.msc` (EN):** `Computer Configuration > Windows Settings > Security Settings > Local Policies > Security Options`

| # | Directiva | Valor / Requisito |
| :---: | :--- | :--- |
| 7 | `Accounts: Guest account status` | Deshabilitada |
| 8 | `Accounts: Rename administrator account` | Canvia a un altre nom (ex. `Admin_Sec`) |
| 9 | `Interactive logon: Do not display last user name` | Habilitada |
| 10 | `Interactive logon: Message text / title for users attempting to log on` | Afegeix un text legal d'advertència d'accés autoritzat |
| 11 | `Microsoft network client: Digitally sign communications (always)` | Habilitada |
| 12 | `Microsoft network server: Digitally sign communications (always)` | Habilitada |
| 13 | `Network access: Do not allow anonymous enumeration of SAM accounts and shares` | Habilitada |
| 14 | `Network security: LAN Manager authentication level` | Enviar només respostes NTLMv2. Rebutjar LM i NTLM |
| 15 | `User Account Control: Behavior of the elevation prompt for administrators in Admin Approval Mode` | Demanar credencials a l'escriptori segur |

### Tasca 3: Bloc 3 - Configuració d'Auditoria Avançada (*Advanced Audit Policy*)

* **Ruta en `gpedit.msc` (CA):** `Configuració de l'equip > Configuració de Windows > Configuració de seguretat > Configuració de directiva d'auditoria avançada > Directives d'auditoria del sistema`
* **Ruta en `gpedit.msc` (EN):** `Computer Configuration > Windows Settings > Security Settings > Advanced Audit Policy Configuration > System Audit Policies - Local Group Policy Object`

| # | Subcategoria | Valor / Requisito |
| :---: | :--- | :--- |
| 16 | `Account Logon > Audit Credential Validation` | Èxit i Error |
| 17 | `Account Management > Audit User Account Management` | Èxit i Error |
| 18 | `Logon/Logoff > Audit Logon` | Èxit i Error |
| 19 | `Detailed Tracking > Audit Process Creation` | Èxit |
| 20 | `Policy Change > Audit Audit Policy Change` | Èxit |

*Prova d'auditoria: Un cop aplicat, provoca un error intencionat intentant iniciar sessió per RDP o localment amb una contrasenya incorrecta per generar un registre.*

### Tasca 4: Bloc 4 - Plantilles Administratives, Serveis i Tallafocs

| # | Regla / Control | Valor / Ubicació |
| :---: | :--- | :--- |
| 21 | `Turn off Autoplay / Autorun` | Habilitada (Totes les unitats). `Plantilles administratives > Components de Windows > Directives de reproducció automàtica` |
| 22 | `Always install with elevated privileges` | Deshabilitada. `Plantilles administratives > Components de Windows > Windows Installer` |
| 23 | `Configure SMB v1 client/server` | Deshabilitada *(opcional via PowerShell si no hi ha plantilla)* |
| 24 | `Include command line in process creation events` | Habilitada. `Plantilles administratives > Sistema > Auditoria de creació de processos` |
| 25 | `Windows Firewall: Domain / Private / Public` | Activat als 3 perfils *(bloquejar entrades per defecte, incloent Ping ICMPv4 excepte regla explícita d'RDP)* |
| 26 | `Control de Serveis (services.msc)` | Localitza la "Cua d'impressió" (`Print Spooler`), atura el servei i posa'l en `Desactivat` *(evita PrintNightmare)* |

### Lliurables
* **Captures de configuració:** 1 captura representativa per a cadascuna de les 4 Tasques.
* **Justificació de serveis:** A banda del `Print Spooler`, identifica i desactiva **almenys dos serveis innecessaris més** (ex: Xbox Live, Windows Audio) i justifica per què.
* **Prova d'auditoria i registres (`eventvwr.msc`):**
  1. Event ID **`4625`** (error d'inici de sessió, explicant quina informació proporciona).
  2. Event ID **`4688`** (creació de procés amb línia de comandes gràcies a les regles 19 i 24).

---

## 3. Explicacion y solucion paso a paso (Windows Server)

### Paso 0: Preparar el grupo `Admins_Remots` ANTES de tocar nada
**Por que:** Si restringes el acceso remoto (RDP) en la regla 3 sin haber creado el grupo ni metido tu usuario dentro, te puedes quedar fuera de la VM por escritorio remoto.

Abre **PowerShell como Administrador** y ejecuta:
```powershell
New-LocalGroup -Name "Admins_Remots" -Description "Acceso RDP autorizado"
$me = (whoami).Split('\')[-1]
Add-LocalGroupMember -Group "Admins_Remots" -Member $me
Get-LocalGroupMember -Group "Admins_Remots"
```
*(Comprueba que tu usuario actual aparece listado dentro de `Admins_Remots`).*

---

### Tasca 1: `User Rights Assignment` (Reglas 1 a 6)
Pulsa `Win + R` -> **`gpedit.msc`** -> Enter.
Navega en el panel izquierdo a:
`Computer Configuration` > `Windows Settings` > `Security Settings` > `Local Policies` > **`User Rights Assignment`**.

Haz doble clic en cada una (usa **Add User or Group...** para anadir y **Remove** para quitar lo que sobre):

1. **`Access this computer from the network`:** deja **solo** `Administrators` y `Authenticated Users` (quita `Everyone` si esta -> asi nadie sin cuenta entra por red).
2. **`Allow log on locally`:** deja **solo** `Administrators` (impide que usuarios basicos inicien sesion en consola fisica del servidor).
3. **`Allow log on through Remote Desktop Services`:** deja `Administrators` y anade **`Admins_Remots`**.
4. **`Deny access to this computer from the network`:** anade **`Guests`** y **`Local account`** *(frena el movimiento lateral entre maquinas usando cuentas locales clonadas)*.
5. **`Deny log on as a batch job`** y **`Deny log on as a service`:** en ambas anade **`Guests`**.
6. **`Debug programs`:** deja **solo** `Administrators` *(cierra el acceso a memoria donde Mimikatz intenta leer credenciales)*.

---

### Tasca 2: `Security Options` (Reglas 7 a 15 + extra obligatorio de auditoria)
En la misma ventana `gpedit.msc`, haz clic justo debajo en:
`Computer Configuration` > `Windows Settings` > `Security Settings` > `Local Policies` > **`Security Options`**.

Configura estas 9 reglas (mas 1 extra critica para que funcione la Tasca 3):

7. **`Accounts: Guest account status`:** **Disabled**.
8. **`Accounts: Rename administrator account`:** **Enabled** -> escribe **`Admin_Sec`** (o el nombre que pida el enunciado).
   * **OJO:** **NO** deshabilites `Accounts: Administrator account status` a menos que tengas otra cuenta dentro de `Administrators` probada, o te quedaras sin administrador.
9. **`Interactive logon: Do not display last signed-in`** *(o `Do not display last user name`)*: **Enabled** (no regala el nombre del ultimo usuario en la pantalla de login).
10. **`Interactive logon: Message title for users attempting to log on`** y **`Message text for users attempting to log on`:** pon un titulo (ej. `ACCESO RESTRINGIDO`) y un texto legal (ej. `Sistema privado de uso exclusivo para personal autorizado. Toda actividad queda registrada.`).
11. **`Microsoft network client: Digitally sign communications (always)`:** **Enabled** (firma paquetes SMB para frenar ataques *Man-in-the-Middle* / *SMB Relay*).
12. **`Microsoft network server: Digitally sign communications (always)`:** **Enabled**.
13. **`Network access: Do not allow anonymous enumeration of SAM accounts and shares`:** **Enabled** (impide listar usuarios y carpetas compartidas sin autenticarse).
14. **`Network security: LAN Manager authentication level`:** **Send NTLMv2 response only. Refuse LM & NTLM**.
15. **`User Account Control: Behavior of the elevation prompt for administrators in Admin Approval Mode`:** **Prompt for credentials on the secure desktop**.
* **EXTRA OBLIGATORIO (para que funcione la Tasca 3):**
  Busca **`Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings`** y ponlo en **Enabled**. *(Sin esto, Windows ignora la auditoria avanzada de la Tasca 3).*

---

### Tasca 3: `Advanced Audit Policy Configuration` (Reglas 16 a 20)
En `gpedit.msc`, baja en el panel izquierdo a:
`Computer Configuration` > `Windows Settings` > `Security Settings` > **`Advanced Audit Policy Configuration`** > **`System Audit Policies - Local Group Policy Object`**.

Entra en cada subcarpeta, haz doble clic en la directiva, marca **Configure the following audit events** y selecciona lo indicado:

16. **`Account Logon` > `Audit Credential Validation`:** **Success** y **Failure**.
17. **`Account Management` > `Audit User Account Management`:** **Success** y **Failure**.
18. **`Logon/Logoff` > `Audit Logon`:** **Success** y **Failure**.
19. **`Detailed Tracking` > `Audit Process Creation`:** **Success** *(genera Event ID `4688`)*.
20. **`Policy Change` > `Audit Audit Policy Change`:** **Success** *(avisa si un atacante intenta apagar los logs)*.

---

### Tasca 4: Plantillas Administrativas, SMBv1, Firewall y Servicios (Reglas 21 a 26)

#### Parte A — Plantillas Administrativas en `gpedit.msc` (Reglas 21, 22 y 24)
En el panel izquierdo ve a `Computer Configuration` > **`Administrative Templates`**:

* **Regla 21:** `Windows Components` > `AutoPlay Policies` > **`Turn off Autoplay`** -> **Enabled** -> abajo en el desplegable elige **`All drives`** *(evita que un USB/ISO lance malware solo al conectarlo)*.
* **Regla 22:** `Windows Components` > `Windows Installer` > **`Always install with elevated privileges`** -> **Disabled** *(CRITICO: si estuviera Enabled, cualquier usuario normal podria ejecutar un instalador `.msi` con permisos totales de `SYSTEM`)*.
* **Regla 24:** `System` > `Audit Process Creation` > **`Include command line in process creation events`** -> **Enabled** *(hace que el Event ID `4688` guarde exactamente que comandos/parametros se ejecutaron)*.

#### Parte B — SMBv1, Firewall y Servicios en PowerShell Admin (Reglas 23, 25 y 26)
Abre **PowerShell como Administrador** y ejecuta bloque a bloque:

```powershell
# Regla 23: Deshabilitar SMBv1 (protege contra WannaCry / EternalBlue)
Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol   # Debe devolver False
```

```powershell
# Regla 25: Windows Firewall activo en los 3 perfiles bloqueando entrantes
# OJO: Si estas conectado por RDP desde fuera, abre primero wf.msc y comprueba que Remote Desktop (TCP 3389) esta Allow!
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True -DefaultInboundAction Block -DefaultOutboundAction Allow
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```
*(Si el enunciado pide bloquear Ping explícitamente o revisar reglas, abre `Win + R` -> `wf.msc` -> `Inbound Rules` y verifica que las reglas de *File and Printer Sharing (Echo Request - ICMPv4-In)* estan deshabilitadas).*

```powershell
# Regla 26: Desactivar Print Spooler (evita PrintNightmare)
Stop-Service -Name Spooler -Force
Set-Service -Name Spooler -StartupType Disabled

# Ver que servicios innecesarios existen para desactivar AL MENOS 2 MAS:
Get-Service -Name Audiosrv, bthserv, RemoteRegistry, PrintNotify, WSearch, XblAuthManager, XboxGipSvc -ErrorAction SilentlyContinue | Select-Object Name, DisplayName, Status, StartType
```
Desactiva al menos 2 de los que aparezcan (ejemplo tipico en Windows Server: **`PrintNotify`** y **`RemoteRegistry`**, o **`Audiosrv`**):
```powershell
Stop-Service -Name PrintNotify, RemoteRegistry -Force
Set-Service -Name PrintNotify, RemoteRegistry -StartupType Disabled
```
* **Justificacion por si la piden:**
  * `Print Spooler` (`Spooler`): evita vulnerabilidades criticas de ejecucion remota y escalada (*PrintNightmare*).
  * `PrintNotify` (*Printer Extensions and Notifications*): queda sin funcion al apagar `Print Spooler` y reduce superficie de ataque.
  * `RemoteRegistry`: impide consultas o modificaciones remotas del Registro de Windows a traves de la red.
  * (`Audiosrv` / `Xbox*`): un servidor no reproduce audio ni ejecuta juegos; apagarlos libera recursos y cierra vectores innecesarios.

**Por ultimo, aplica todas las politicas al instante:**
```powershell
gpupdate /force
```

---

### Pruebas finales en `eventvwr.msc` (`4625` y `4688`)
1. **Provocar un fallo de login (`4625`):** en CMD o PowerShell ejecuta:
   ```cmd
   runas /user:Admin_Sec cmd
   ```
   Escribe una **contrasena incorrecta** y pulsa Enter -> dara error de login.
2. **Ejecutar un comando con argumentos (`4688`):** en PowerShell escribe:
   ```powershell
   whoami /all
   ipconfig /all
   ```
3. **Abrir Visor de Eventos:** `Win + R` -> **`eventvwr.msc`** -> `Windows Logs` > **`Security`** -> panel derecho **Filter Current Log...**:
   * **Filtrar `4625`:** haz clic en el evento reciente y mira abajo:
     * `Account Name`: usuario con el que fallaron (`Admin_Sec`).
     * `Logon Type`: **`2`** = login local en consola, **`3`** = por red, **`10`** = escritorio remoto (RDP).
     * `Failure Reason` / `Status`: ej. `0xC000006A` = contrasena incorrecta (`0xC0000064` = usuario no existe).
     * `Source Network Address`: IP de origen del intento.
   * **Filtrar `4688`:** busca el evento de `whoami.exe` o `ipconfig.exe` y comprueba abajo el campo **`Process Command Line`** mostrando la orden entera (`whoami /all`).

---

## 4. Adaptacion rapida para el examen y errores tipicos (Windows RA2)

### Si el examen cambia datos o entorno
| Si el enunciado pide... | Donde se cambia |
| :--- | :--- |
| La VM es un Domain Controller (AD) | Usa **`gpmc.msc`** (en *Default Domain Policy* -> `Computer Configuration > Policies > Windows Settings...`) en vez de `gpedit.msc` |
| Otro nombre de grupo RDP o cuenta admin | Crea ese nombre en `New-LocalGroup` y pon ese nombre en regla 3 o regla 8 |
| Permitir Ping o puerto web concreto | En **`wf.msc`** -> `Inbound Rules` -> habilita o crea regla *Allow* para ese puerto/IP |
| Desactivar otros servicios concretos | Cambia el nombre en `Stop-Service -Name ...` y `Set-Service -Name ... -StartupType Disabled` (o en `services.msc`) |

### 5 errores tipicos que debes evitar en Windows RA2
1. **Olvidar `Audit: Force audit policy subcategory settings... = Enabled`:** si no la activas en *Security Options*, las 5 reglas de *Advanced Audit Policy* no registran los eventos.
2. **Olvidar la regla 24 (`Include command line in process creation events`):** veras eventos `4688`, pero el campo `Process Command Line` saldra vacio.
3. **Deshabilitar `Administrator` tras renombrarlo a `Admin_Sec`:** si no tienes otro admin verificado dentro de `Administrators`, te quedas sin cuenta administradora.
4. **Activar `DefaultInboundAction Block` por RDP sin regla de entrada para el puerto `3389`:** te corta la conexion RDP al instante (solucion: consola VNC de IsardVDI).
5. **Olvidar `gpupdate /force` antes de hacer las pruebas:** las directivas de `gpedit.msc` aun no estaran activas y los eventos `4625`/`4688` no saldran como esperas.
