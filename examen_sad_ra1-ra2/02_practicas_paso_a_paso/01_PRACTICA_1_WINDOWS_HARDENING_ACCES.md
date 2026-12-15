# Practica 1 (RA1-A1) — WINDOWS SERVER: Hardening d'Accés

> **Como usar este archivo:** Es 100% autocontenido para estudiar la parte de **Windows Server** desde cero y para tenerlo abierto durante el examen practico. Primero entiendes que problema resuelve, luego ves el enunciado oficial literal, y despues tienes cada apartado explicado con su por que, sus clics exactos y como adaptarlo si cambian los numeros en el examen.

---

## 1. Contexto de Windows Server (desde cero)

### Que problema de seguridad resuelve
Cuando arrancas un servidor Windows nuevo, la puerta de entrada viene demasiado permisiva:
* Un usuario puede ponerse una clave facil como `1234` (facil de adivinar con un diccionario).
* Un atacante o bot puede probar miles de contrasenas por red o por escritorio remoto (**fuerza bruta**) porque nadie le bloquea la cuenta.
* Si no activas el registro de sucesos (**auditoria**), no queda rastro de quien intento entrar ni cuando se bloqueo.

El **Hardening d'accés en Windows** cierra esas tres grietas desde las consolas graficas de politicas de seguridad (`secpol.msc` o `gpmc.msc`) y lo comprueba en el Visor de Eventos (`eventvwr.msc`).

### Mini-glosario basico (Windows)
* **`secpol.msc`:** Consola de Politicas de Seguridad Local en Windows (sirve cuando el servidor esta en **Workgroup**, es decir, sin dominio).
* **`gpmc.msc`:** Consola de Politicas de Grupo de dominio (se usa si la VM del examen es un **Domain Controller** con Active Directory).
* **`compmgmt.msc` / `dsa.msc`:** Consolas para crear, probar y desbloquear usuarios (`compmgmt.msc` en Workgroup; `dsa.msc` en Domain Controller).
* **`gpupdate /force`:** Comando en PowerShell o CMD que obliga a Windows a aplicar al instante los cambios que hiciste en las politicas, sin reiniciar.
* **`eventvwr.msc` y `Event ID`:** El Visor de Eventos de Windows. Cada tipo de evento tiene un numero identificador: **`4625`** = fallo de inicio de sesion, **`4740`** = cuenta bloqueada.

---

## 2. Enunciado literal oficial — Exercici 1 (Windows Server)

> *Transcripcion literal de la parte de Windows del PDF `SAD-RA1-A1 Hardering d'accés`:*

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

## 3. Explicacion y solucion paso a paso (Windows Server)

### Paso 0: Comprobar si es Workgroup o Domain Controller
Abre **PowerShell como Administrador** y ejecuta:
```powershell
(Get-CimInstance Win32_ComputerSystem).PartOfDomain
(Get-CimInstance Win32_ComputerSystem).DomainRole
```
* **Si `PartOfDomain` es `False` (Workgroup, lo normal):** usas **`secpol.msc`** para politicas y **`compmgmt.msc`** (o `lusrmgr.msc`) para gestionar usuarios.
* **Si `PartOfDomain` es `True` y `DomainRole` es `4` o `5` (Domain Controller):** en un DC las cuentas viven en Active Directory, asi que usas **`gpmc.msc`** (*Default Domain Policy* -> `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies`) y **`dsa.msc`** para usuarios.

---

### Part 1: Politica de contrasenyes

#### Por que se hace cada regla
* **Historial (`3`):** impide que el usuario vuelva a reutilizar sus ultimas 3 contrasenas cuando le toca cambiarla.
* **Edad maxima (`90` dias):** si alguien robo una clave en silencio, deja de servir a los 3 meses.
* **Edad minima (`2` dias):** **protege al historial.** Sin edad minima, un usuario cambiaria su clave 3 veces seguidas en 1 minuto para "empujar" el historial y volver a su clave vieja. Con 2 dias minimos, tendria que esperar 6 dias.
* **Longitud (`10`) + Complejidad (`Enabled`):** multiplica combinaciones posibles y frena ataques de diccionario.

#### Pasos y clics exactos
1. Pulsa `Win + R`, escribe `secpol.msc` y pulsa **Enter**.
2. En el panel izquierdo entra en:
   `Account Policies` > `Password Policy` *(Directives de compte > Directiva de contrasenyes)*.
3. Haz doble clic y configura en **este orden**:
   1. **Enforce password history:** `3` passwords remembered.
   2. **Maximum password age:** `90` days *(pon siempre la maxima ANTES que la minima; si la maxima actual es menor que la minima, Windows da error)*.
   3. **Minimum password age:** `2` days.
   4. **Minimum password length:** `10` characters.
   5. **Password must meet complexity requirements:** `Enabled`.
4. En PowerShell o CMD como Administrador ejecuta:
   ```powershell
   gpupdate /force
   ```

---

### Part 2: Politica de bloqueig de comptes

#### Por que se hace cada regla
* **Llindar / Threshold (`3` intentos):** corta los ataques de fuerza bruta automaticos tras 3 fallos seguidos.
* **Durada / Duration (`30` minutos):** deja la cuenta bloqueada media hora para frenar al atacante.
* **Restablir comptador / Reset counter (`15` minutos):** evita bloquear a un usuario normal por fallos aislados de dias distintos; si pasan 15 minutos sin fallos, el contador vuelve a `0`. *(Regla de Windows: el tiempo de reset nunca puede ser mayor que la duracion del bloqueo).*

#### Pasos y clics exactos
1. Dentro de `secpol.msc`, ve a:
   `Account Policies` > `Account Lockout Policy`.
2. Configura:
   1. **Account lockout threshold:** `3` invalid logon attempts.
      *(Al pulsar Aplicar, Windows rellena automaticamente duracion y reset a 30 min; ajustalos ahora).*
   2. **Account lockout duration:** `30` minutes.
   3. **Reset account lockout counter after:** `15` minutes.

---

### Part 3: Auditoria d'inicis de sessio

#### Por que se hace
Sin auditoria activada, si bloquean una cuenta nadie sabe desde que IP paso ni a que hora. Activando **Success** y **Failure** guardas tanto los accesos correctos como los fallidos en el registro de Seguridad.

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

> **Regla de oro:** Haz estas pruebas **al final**, cuando ya tengas configuradas las politicas y ejecutado `gpupdate /force`.

1. **Lliurable 1 (Configuracion aplicada):**
   * Abre `secpol.msc` (`Win + R` -> `secpol.msc`), entra en `Account Policies` > `Password Policy` y `Account Lockout Policy`, y verifica que los numeros coinciden con el enunciado.

2. **Lliurable 2 (Crear usuario con clave debil y ver el error):**
   1. Pulsa `Win + R` dentro de la VM, escribe `compmgmt.msc` y pulsa **Enter**.
   2. En el panel izquierdo despliega: `System Tools` > `Local Users and Groups` > haz clic en **`Users`**.
   3. En el panel central (donde ves `Administrator`, `Guest`...), haz **clic derecho en un hueco blanco** > **New User...**.
   4. Rellena:
      * `User name`: `usuari_prova`
      * `Password`: `1234`
      * `Confirm password`: `1234`
   5. Pulsa **Create**.
   6. Saltara una ventana de error diciendo que la contrasena no cumple los requisitos de longitud/complejidad/historial. **Haz captura** si te la piden y pulsa **OK** en el aviso (deja abierta la ventana *New User* para el paso siguiente).

3. **Lliurable 3 (Crear usuario valido, salir de sesion y provocar el bloqueo):**
   1. **Crear el usuario valido:** En esa misma ventana *New User* (o abriendola de nuevo con clic derecho > *New User...*):
      * `User name`: `usuari_prova`
      * `Password`: `Segura2026!` (cumple longitud >= 10, mayuscula, minuscula, numero y simbolo)
      * `Confirm password`: `Segura2026!`
      * **IMPORTANTE:** **Desmarca** la casilla **`User must change password at next logon`** (si la dejas marcada, al iniciar sesion te obligaria a cambiar la clave primero y te lia la prueba).
      * Pulsa **Create** y luego **Close**. Comprueba en la lista de `Users` que ya aparece `usuari_prova`.
   2. **Como salir de tu cuenta de Administrator en IsardVDI:**
      * **NO pulses `Win + L` en tu teclado fisico**, porque eso bloquea tu ordenador personal, no la maquina virtual.
      * Dentro de la VM, haz clic en el boton **Inicio (Windows)** abajo a la izquierda -> haz clic en el **icono del usuario (`Administrator`)** -> pulsa **Sign out** *(Cerrar sesion)*.
      * *(Alternativa si usas barra superior de IsardVDI: pulsa el boton de enviar `Ctrl + Alt + Del` a la VM y elige **Sign out**).*
   3. **Provocar los 3 fallos de contrasena:**
      * Volveras a la pantalla de inicio de sesion de Windows Server.
      * Abajo a la izquierda haz clic en **`usuari_prova`** (si solo ves `Administrator`, pulsa **Other user** y escribe `usuari_prova`).
      * Escribe una clave **falsa** a proposito (por ejemplo `error1`) y pulsa **Enter** -> saldra *"The user name or password is incorrect"* -> pulsa **OK**.
      * Repitelo **3 veces seguidas** en total (`error1`, `error2`, `error3`). Al llegar al 3o fallo, Windows bloquea la cuenta.
   4. **Ver el bloqueo en el 4o intento:**
      * Intenta entrar una **4a vez** (da igual si pones `error4` o la buena `Segura2026!`).
      * Ahora ya NO dice clave incorrecta, sino: *"The referenced account is currently locked out and may not be logged on to."* (*"Compte referenciat bloquejat"*). Haz captura aqui si te la piden.

4. **Lliurable 4 (Volver a entrar como Administrador y revisar `4625` / `4740`):**
   1. Pulsa **OK** en el aviso de cuenta bloqueada -> abajo a la izquierda elige **`Administrator`** (o **Other user** -> `Administrator`) y pon tu contrasena de Administrador para volver al escritorio.
   2. Pulsa `Win + R`, escribe `eventvwr.msc` y pulsa **Enter**.
   3. En el panel izquierdo despliega **Windows Logs** y haz clic en **Security**.
   4. En el panel derecho (*Actions*) haz clic en **Filter Current Log...** -> en el cuadro `<All Event IDs>` escribe `4625, 4740` -> pulsa **OK**.
   5. Haz clic en el evento **`4625`** mas reciente y mira el panel inferior: veras `Account Name: usuari_prova` y el motivo del fallo previo al bloqueo. El **`4740`** confirma el momento exacto en que se bloqueo la cuenta.

5. **Si necesitas desbloquear manualmente la cuenta despues de probar:**
   * En `compmgmt.msc` > `Local Users and Groups` > `Users` > doble clic en `usuari_prova` > desmarca la casilla **`Account is locked out`** > **OK**.
   * O directamente en PowerShell como Administrador:
     ```powershell
     Unlock-LocalUser -Name "usuari_prova"
     ```

---

## 4. Adaptacion rapida para el examen y errores tipicos (Windows)

### Si el examen cambia los numeros o el entorno
| Si el enunciado pide... | Donde se cambia en Windows |
| :--- | :--- |
| Longitud distinta (ej. `12`) | `secpol.msc` > `Minimum password length` = `12` |
| Caducidad distinta (ej. `60` max, `5` min) | `secpol.msc` > `Maximum password age` (`60`) y luego `Minimum password age` (`5`) |
| Historial distinto (ej. `5`) | `secpol.msc` > `Enforce password history` = `5` |
| Bloqueo distinto (ej. `5` fallos, `10` min bloqueo, `10` min reset) | `secpol.msc` > `Account Lockout Policy` (siempre en minutos) |
| La VM es un Domain Controller (AD) | Usa **`gpmc.msc`** (*Default Domain Policy*) en vez de `secpol.msc`, y **`dsa.msc`** en vez de `compmgmt.msc` |

### 3 errores tipicos que debes evitar en Windows
1. **Intentar poner `Minimum password age` antes que `Maximum password age`:** si la maxima actual es `0` o menor que la minima que intentas poner, Windows da error. Configura siempre primero la maxima.
2. **Olvidar `gpupdate /force`:** los cambios en politicas pueden tardar en aplicarse si no fuerzas la actualizacion.
3. **Probar el bloqueo con la cuenta `Administrator`:** crea siempre un usuario de prueba (`usuari_prova`) para hacer los intentos fallidos y no quedarte fuera del equipo.
