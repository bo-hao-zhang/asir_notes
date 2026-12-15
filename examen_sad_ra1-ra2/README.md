# Examen SAD (MP0378) — RA1 y RA2

Indice de material organizado para estudiar y consultar en el examen practico.

## Estructura

### 1. Guias rapidas de examen (`01_guias_examen/`)
Documentos pensados para tener abiertos durante el examen practico, separados por maquina virtual:
* [GUIA_WINDOWS_EXAMEN.md](01_guias_examen/GUIA_WINDOWS_EXAMEN.md) — Flujo completo para Windows Server (Check inicial, `secpol.msc`, Hash/VeraCrypt/BitLocker, 25 reglas CIS y `eventvwr.msc`).
* [GUIA_LINUX_EXAMEN.md](01_guias_examen/GUIA_LINUX_EXAMEN.md) — Flujo completo para Linux Server (Check inicial, PAM/`faillock`, Hash/GPG/LUKS, Apache TLS, 25 reglas CIS y Lynis/GRUB).
* [MANUAL_ESTRATEGIA_EXAMEN_PRACTICO.md](01_guias_examen/MANUAL_ESTRATEGIA_EXAMEN_PRACTICO.md) — Guia unificada de estrategia, botiquin rapido y enlaces oficiales permitidos.

### 2. Practicas paso a paso (`02_practicas_paso_a_paso/`)
Desarrollo explicado desde cero con contexto, enunciado literal y resolucion detallada:
* [01_PRACTICA_1_WINDOWS_HARDENING_ACCES.md](02_practicas_paso_a_paso/01_PRACTICA_1_WINDOWS_HARDENING_ACCES.md) — Practica 1 (`RA1-A1`) Windows Server: Hardening d'acces.
* [01_PRACTICA_1_LINUX_HARDENING_ACCES.md](02_practicas_paso_a_paso/01_PRACTICA_1_LINUX_HARDENING_ACCES.md) — Practica 1 (`RA1-A1`) Linux Server: Hardening d'acces.
* [02_PRACTICA_2_WINDOWS_CRIPTOGRAFIA.md](02_practicas_paso_a_paso/02_PRACTICA_2_WINDOWS_CRIPTOGRAFIA.md) — Practica 2 (`RA1-A3`) Windows Server: Criptografia (SHA-256, VeraCrypt y BitLocker).
* [02_PRACTICA_2_LINUX_CRIPTOGRAFIA.md](02_practicas_paso_a_paso/02_PRACTICA_2_LINUX_CRIPTOGRAFIA.md) — Practica 2 (`RA1-A3`) Linux Server: Criptografia (SHA-256, GPG, LUKS y Apache HTTPS/TLS).
* [03_PRACTICA_3_WINDOWS_HARDENING_CIS.md](02_practicas_paso_a_paso/03_PRACTICA_3_WINDOWS_HARDENING_CIS.md) — Practica 3 (`RA2-A1`) Windows Server: Hardening (25 reglas CIS).
* [04_PRACTICA_4_LINUX_HARDENING_CIS.md](02_practicas_paso_a_paso/04_PRACTICA_4_LINUX_HARDENING_CIS.md) — Practica 4 (`RA2-A2`) Linux Server: Hardening (25 reglas CIS + Lynis).
* [MANUAL_PRACTICAS_HECHAS_1_A_4.md](02_practicas_paso_a_paso/MANUAL_PRACTICAS_HECHAS_1_A_4.md) — Resumen de las 4 practicas entregadas (`RA1-A1`, `RA1-A3`, `RA2-A1`, `RA2-A2`).

### 3. Teoria (`03_teoria/`)
* [EXPLICACION_TEORICA_RESUMIDA.md](03_teoria/EXPLICACION_TEORICA_RESUMIDA.md) — Resumen corto de conceptos y trampas tipicas.
* [TEORIA_0_A_100_RA1_Y_RA2.md](03_teoria/TEORIA_0_A_100_RA1_Y_RA2.md) — Teoria completa de RA1 y RA2 de 0 a 100.

### 4. Diagramas (`04_diagramas/`)
* [DIAGRAMA_WINDOWS_RA1_RA2.excalidraw](04_diagramas/DIAGRAMA_WINDOWS_RA1_RA2.excalidraw) — Esquema visual de Windows Server.
* [DIAGRAMA_LINUX_RA1_RA2.excalidraw](04_diagramas/DIAGRAMA_LINUX_RA1_RA2.excalidraw) — Esquema visual de Linux Server.
