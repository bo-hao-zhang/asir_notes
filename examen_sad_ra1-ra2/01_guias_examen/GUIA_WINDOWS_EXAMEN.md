# Guia Practica de Examen — WINDOWS SERVER (MP0378 SAD: RA1 y RA2)

> **Uso en examen:** Abre este archivo cuando estes delante de la VM de **Windows Server**. Esta ordenado en el flujo seguro para no perder acceso ni pisar politicas. **Adapta siempre los numeros y nombres** al enunciado real.

---

## Reglas de Supervivencia (Antes de tocar nada)

1. **Comprueba primero si es Workgroup o Active Directory (DC):**
   * **Workgroup (`PartOfDomain = False`):** usa **`secpol.msc`**, **`gpedit.msc`** y **`lusrmgr.msc`** (`compmgmt.msc`).
   * **Domain Controller (`PartOfDomain = True`, `DomainRole` 4 o 5):** usa **`gpmc.msc`** (*Default Domain Policy* / *Default Domain Controllers Policy* -> `Computer Configuration > Policies > Windows Settings...`) y **`dsa.msc`** para usuarios y grupos (`lusrmgr.msc` no funciona en un DC).
2. **No te cortes la rama:**
   * Crea el grupo `Admins_Remots` y mete tu usuario **antes** de restringir RDP.
   * Si renombras `Administrator` (`Admin_Sec`), **NO lo deshabilites** salvo que tengas otra cuenta dentro de `Administrators` verificada.
   * Si activas Firewall por RDP, asegurate de tener regla entrante para `3389` (Remote Desktop) antes de bloquear entradas.
3. **Orden critico en politicas:**
   * Pon siempre **Maximum password age** antes que **Minimum password age**.
   * En Auditoria Avanzada, activa **Audit: Force audit policy subcategory settings...** en *Security Options* para que funcionen las subcategorias.
4. **Deja las pruebas destructivas para el final:** aplica todo con `gpupdate /force` y al final provoca los fallos de login y bloqueos para sacar los Event IDs limpios.

---

## FASE 0: Check Inicial Obligatorio (PowerShell como Administrador)

```powershell
# 1. Es Workgroup (local) o Active Directory (Dominio)?
(Get-CimInstance Win32_ComputerSystem).PartOfDomain
(Get-CimInstance Win32_ComputerSystem).Domain
(Get-CimInstance Win32_ComputerSystem).DomainRole
# DomainRole: 2 o 3 = Servidor normal / miembro; 4 o 5 = Domain Controller (AD)

# 2. Usuario actual y administradores existentes
whoami
Get-LocalUser | Select-Object Name, Enabled
Get-LocalGroupMember -Group "Administrators" -ErrorAction SilentlyContinue

# 3. IP y volumenes disponibles (por si piden VHD / BitLocker)
Get-NetIPAddress -AddressFamily IPv4 | Select-Object InterfaceAlias, IPAddress
Get-Volume | Select-Object DriveLetter, FileSystemLabel, FileSystem, SizeRemaining

# 4. Estado actual de SMBv1 y Firewall
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

---

## BLOQUE 1: Contrasenas, Bloqueo y Auditoria Basica (`RA1-A1`)

Abre `Win + R` -> **`secpol.msc`** (en DC: **`gpmc.msc`** -> `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies`):

1. **`Account Policies > Password Policy`:**
   * *Enforce password history:* `3` (o el del enunciado)
   * *Maximum password age:* `90` dias *(configuralo ANTES que la minima)*
   * *Minimum password age:* `2` dias
   * *Minimum password length:* `10` caracteres
   * *Password must meet complexity requirements:* **Enabled**
2. **`Account Policies > Account Lockout Policy`:**
   * *Account lockout threshold:* `3` intentos
   * *Account lockout duration:* `30` minutos
   * *Reset account lockout counter after:* `15` minutos
3. **Auditoria basica (si solo piden RA1-A1; si entra RA2 usa la Avanzada del Bloque 3.3):**
   * `Local Policies > Audit Policy > Audit logon events` -> **Success** y **Failure**.
4. **Aplicar al instante en PowerShell Admin:**
   ```powershell
   gpupdate /force
   ```

---

## BLOQUE 2: Hash, VeraCrypt y BitLocker (`RA1-A3`)

### 2.1 Hash SHA-256 en PowerShell
```powershell
"Contrasenya de root: supersecreta123" | Out-File -Encoding utf8 dades_critiques.txt
Get-FileHash dades_critiques.txt -Algorithm SHA256
```

### 2.2 Contenedor cifrado con VeraCrypt
1. Si no esta instalado: `winget install IDRIX.VeraCrypt` (o usa el instalador/GUI).
2. **Create Volume** -> *Create an encrypted file container* -> *Standard VeraCrypt volume*.
3. Ruta (ej. Escritorio `caixa_forta.hc`), Algoritmo **AES** + Hash **SHA-512**, Tamano **500 MB** (o el pedido), Contrasena >= 12 caracteres, mover raton para entropia -> **Format**.
4. Pantalla principal: elegir letra libre (ej. `V:`) -> *Select File* -> **Mount** -> probar creando archivos en `V:` -> **Dismount**.

### 2.3 BitLocker sobre disco virtual VHD
1. `Win + R` -> **`diskmgmt.msc`** -> menu **Action > Create VHD** -> **2 GB** (en Documentos) -> clic derecho en el disco -> **Initialize Disk** (GPT/MBR) -> clic derecho en espacio sin asignar -> **New Simple Volume** -> formato **NTFS**, letra **`B:`**.
2. Explorador de archivos -> clic derecho en `B:` -> **Turn on BitLocker** -> usar **contrasena** -> guardar **Recovery Key en archivo FUERA de `B:`** -> *Encrypt used disk space only* -> **Compatible mode** (`AES-CBC`) -> Iniciar cifrado.
3. Para probar al final: clic derecho en `B:` -> *Eject* (o en `diskmgmt.msc` > *Detach VHD*) -> doble clic al `.vhd` -> aparece el candado y pide contrasena.

---

## BLOQUE 3: Hardening Windows Server 2025 — 25 Reglas CIS (`RA2-A1`)

### 3.0 Preparacion previa en PowerShell Admin (Grupo RDP)
```powershell
New-LocalGroup -Name "Admins_Remots" -Description "Acceso RDP autorizado"
$me = (whoami).Split('\')[-1]
Add-LocalGroupMember -Group "Admins_Remots" -Member $me
Get-LocalGroupMember -Group "Admins_Remots"
```
*(Si estas en Active Directory / DC, crealo en `dsa.msc`)*.

---

### 3.1 `User Rights Assignment` (Reglas 1-6)
En **`gpedit.msc`** (o `gpmc.msc`) -> `Computer Configuration > Windows Settings > Security Settings > Local Policies > User Rights Assignment`:

1. `Access this computer from the network`: **solo** `Administrators`, `Authenticated Users`.
2. `Allow log on locally`: **solo** `Administrators`.
3. `Allow log on through Remote Desktop Services`: `Administrators`, `Admins_Remots`.
4. `Deny access to this computer from the network`: `Guests`, `Local account`.
5. `Deny log on as a batch job` y `Deny log on as a service`: `Guests` (en ambas).
6. `Debug programs`: **solo** `Administrators`.

---

### 3.2 `Security Options` (Reglas 7-15 + clave de auditoria)
En `... > Local Policies > Security Options`:

7. `Accounts: Guest account status`: **Disabled**.
8. `Accounts: Rename administrator account`: **Enabled** -> `Admin_Sec` *(NO deshabilites `Administrator account status` si no tienes otro admin verificado)*.
9. `Interactive logon: Do not display last signed-in` *(o `last user name`)*: **Enabled**.
10. `Interactive logon: Message title` y `Message text`: banner legal de acceso restringido.
11. `Microsoft network client: Digitally sign communications (always)`: **Enabled**.
12. `Microsoft network server: Digitally sign communications (always)`: **Enabled**.
13. `Network access: Do not allow anonymous enumeration of SAM accounts and shares`: **Enabled**.
14. `Network security: LAN Manager authentication level`: **Send NTLMv2 response only. Refuse LM & NTLM**.
15. `UAC: Behavior of the elevation prompt for administrators in Admin Approval Mode`: **Prompt for credentials on the secure desktop**.
* **Extra obligatorio para el Bloque 3.3:** `Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings`: **Enabled**.

---

### 3.3 `Advanced Audit Policy Configuration` (Reglas 16-20)
En `... > Security Settings > Advanced Audit Policy Configuration > System Audit Policies - Local Group Policy Object`:

16. `Account Logon > Audit Credential Validation`: **Success and Failure**.
17. `Account Management > Audit User Account Management`: **Success and Failure**.
18. `Logon/Logoff > Audit Logon`: **Success and Failure**.
19. `Detailed Tracking > Audit Process Creation`: **Success**.
20. `Policy Change > Audit Audit Policy Change`: **Success**.

---

### 3.4 Plantillas Administrativas (Reglas 21, 22 y 24)
En `gpedit.msc` -> `Computer Configuration > Administrative Templates`:

* **21.** `Windows Components > AutoPlay Policies > Turn off Autoplay`: **Enabled** -> **All drives**.
* **22.** `Windows Components > Windows Installer > Always install with elevated privileges`: **Disabled**.
* **24.** `System > Audit Process Creation > Include command line in process creation events`: **Enabled**.

---

### 3.5 SMBv1, Firewall, Servicios y `gpupdate` (Reglas 23, 25, 26)
Ejecuta en **PowerShell como Administrador**:

```powershell
# Regla 23: Deshabilitar SMBv1
Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol

# Regla 25: Windows Firewall activo en los 3 perfiles bloqueando entrantes
# OJO: Si entras por RDP desde fuera, habilita primero Remote Desktop en wf.msc!
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True -DefaultInboundAction Block -DefaultOutboundAction Allow
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction

# Regla 26: Desactivar Print Spooler y revisar servicios innecesarios
Stop-Service -Name Spooler -Force
Set-Service -Name Spooler -StartupType Disabled

# Comprobar servicios extra candidatos para desactivar al menos 2 mas:
Get-Service -Name Audiosrv, bthserv, RemoteRegistry, PrintNotify, WSearch, XblAuthManager, XboxGipSvc -ErrorAction SilentlyContinue | Select-Object Name, DisplayName, Status, StartType
# Ejemplo para desactivar dos extra (si existen):
# Stop-Service -Name PrintNotify, RemoteRegistry -Force
# Set-Service -Name PrintNotify, RemoteRegistry -StartupType Disabled

# Aplicar todas las GPOs al instante:
gpupdate /force
```
*(Abre `wf.msc` si el enunciado pide comprobar las reglas entrantes o deshabilitar `ICMPv4 Echo Request-In`).*

---

## BLOQUE 4: Pruebas Finales (`eventvwr.msc`) — Hacer AL TERMINAR TODO

### 4.1 Probar contrasena debil y bloqueo de cuenta (`RA1-A1`)
1. Abre **`compmgmt.msc`** > *Local Users and Groups* > *Users* (en DC: `dsa.msc`):
   * Intenta crear usuario de prueba (`test_sad`) con clave debil (`1234`) -> debe rechazarla.
   * Crealo con clave valida (desmarcando *User must change password at next logon*).
2. Cierra sesion o bloquea (`Win + L`) y falla **3 veces** su clave -> al 4o intento aparece *"The referenced account is currently locked out"*.
3. **Si piden desbloquearlo:** en `compmgmt.msc` doble clic al usuario -> desmarcar *Account is locked out* (o en PowerShell: `Unlock-LocalUser -Name "test_sad"`).

### 4.2 Probar Event IDs `4625`, `4740` y `4688`
1. Provoca un login fallido (ej. `runas /user:Admin_Sec cmd` poniendo mal la clave, o fallando por RDP).
2. Ejecuta un comando con argumentos en CMD/PowerShell: `whoami /all` o `ipconfig /all`.
3. Abre `Win + R` -> **`eventvwr.msc`** > `Windows Logs > Security` > *Filter Current Log*:
   * **`4625`:** fallo de inicio de sesion (`Account Name`, `Source Network Address`, `Logon Type`: `2` local / `3` red / `10` RDP, y `Failure Reason` como `0xC000006A` clave erronea).
   * **`4740`:** cuenta bloqueada.
   * **`4688`:** creacion de proceso (`whoami.exe` / `ipconfig.exe`) mostrando **`Process Command Line`** con los argumentos completos.

---

## Botiquin Rapido Windows

| Sintoma | Causa probable | Solucion inmediata |
| :--- | :--- | :--- |
| `secpol.msc` / `gpedit.msc` no deja fijar Edad Minima `2` | Edad Maxima actual es menor o `0` | Configura primero *Maximum password age* (`90`) y luego *Minimum password age* (`2`) |
| `Event ID 4688` sale sin linea de comandos | Falta regla 24 o `gpupdate /force` | Activa `Include command line in process creation events` + `gpupdate /force` |
| `Advanced Audit Policy` no registra eventos | La auditoria basica pisa a la avanzada | Activa `Audit: Force audit policy subcategory settings...` en *Security Options* + `gpupdate /force` |
| `lusrmgr.msc` dice que no se puede usar | La VM es un Domain Controller | Usa **`dsa.msc`** para usuarios/grupos y **`gpmc.msc`** para politicas |
| Bloqueo por Firewall al entrar por RDP | `DefaultInboundAction Block` sin excepcion RDP | Entra por consola VNC de Isard y habilita la regla de Remote Desktop (`3389`) en `wf.msc` |

---

## Webs Oficiales Permitidas (Windows)
* Microsoft Learn — Audit Logon Events: https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/basic-audit-logon-events
* Microsoft Learn — `Get-FileHash`: https://learn.microsoft.com/ca-es/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-7.6
* Microsoft Learn — BitLocker: https://learn.microsoft.com/es-es/windows/security/operating-system-security/data-protection/bitlocker/
* CIS Microsoft Windows Server 2025 Benchmark PDF: https://rayasec.com/wp-content/uploads/CIS-Benchmark/Microsoft-Windows-Server/CIS_Microsoft_Windows_Server_2025_Benchmark_v1.0.0.pdf
