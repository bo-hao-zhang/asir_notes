# ⚡ DNS — Repaso Final de Examen (Corto y Conciso)

> **Lectura rápida (10 min):** qué es cada cosa y qué parámetro/regla cae en el test.

---

## 1. Base y Resolución
- **DNS:** traduce nombres ↔ IPs. **Puerto 53**: **UDP** (consultas normales) y **TCP** (transferencias `AXFR`/`IXFR` y respuestas grandes `tc`).
- **BIND9:** software del servidor DNS. El proceso se llama **`named`**. Control remoto: `rndc` (TCP **953**).
- **FQDN:** nombre completo hasta la raíz acabado en punto (`www.demobind.test.`). Se lee de derecha a izquierda: `.` (raíz) → TLD (`.com`, `.cat`, `.test`) → dominio → subdominio → host.
- **Regla del punto final:** en un fichero de zona, **sin punto** BIND pega el nombre de la zona detrás; un nombre completo **sin punto** se duplica (`www.demobind.test.demobind.test.`) y rompe la resolución (`named-checkzone` **no** avisa).
- **Orden del resolver del PC:** 1º `/etc/hosts` → 2º caché local → 3º DNS de `/etc/resolv.conf` (`nameserver IP`, `search dominio`).
  - `ping` usa el resolver (lee `/etc/hosts`). **`dig` ignora `/etc/hosts`** y pregunta directo al DNS.
- **Consultas:**
  - **Recursiva (`rd`):** cliente → su DNS (*"tráeme la IP final"*).
  - **Iterativa:** DNS recursivo → raíz / TLD / autoritativo (*"dime a quién preguntar"*).
- **Caché y TTL:** segundos que dura una respuesta en memoria. Antes de migrar una IP, **baja el TTL ≥ 24 h antes**.
- **Caché negativa:** guarda los `NXDOMAIN` durante el último campo del SOA. Se limpia con **`rndc flush`**.

---

## 2. Roles de Servidor y Delegación
- **Autoritativo (flag `aa`):** dueño oficial de la zona.
  - **Primario (`master` / `primary`):** original, **editable** (`/etc/bind/zones/`).
  - **Secundario (`slave` / `secondary`):** fotocopia de **solo lectura** (`/var/cache/bind/`). **También responde con `aa`**.
- **Recursivo (flag `ra`):** busca dominios externos por Internet y los cachea. (*Caching-only* = solo recursivo sin zonas propias; *Forwarder* = reenvía externas a otro DNS como `8.8.8.8`.)
- **Delegación (`delegació`):** la zona padre cede un subdominio a otros servidores añadiendo en el **fichero padre** registros `NS` + los `A` de esos servidores (*glue records* si el nombre del servidor está dentro del propio subdominio delegado, para evitar bucles infinitos). El padre responde por el subdominio **sin `aa`**.

---

## 3. El Registro `SOA` y Sincronización
Es la portada obligatoria de cada zona (solo uno por zona, al principio):
```dns
@   IN  SOA dns1.demobind.test. hostmaster.demobind.test. (
        2026052801  ; Serial
        3600        ; Refresh
        900         ; Retry
        604800      ; Expire
        86400 )     ; Negative TTL (Minimum)
```
| Parámetro | Qué es |
| :--- | :--- |
| **`MNAME`** (`dns1...`) | Servidor primario de la zona |
| **`RNAME`** (`hostmaster...`) | Email del admin (`@` cambiada por `.` → `hostmaster@demobind.test`) |
| **`Serial`** (`AAAAMMDDNN`) | Versión (10 dígitos). **El secundario SOLO copia si sube.** Si no sube: primario nuevo / secundario viejo |
| **`Refresh`** | Cada cuánto el secundario pregunta al primario si cambió el Serial |
| **`Retry`** | Cada cuánto reintenta si el primario no respondió |
| **`Expire`** | Tiempo límite sin contactar al primario antes de dejar de responder (`SERVFAIL`) |
| **`Negative TTL`** | Tiempo que se cachea un `NXDOMAIN` |

- **`NOTIFY`:** aviso inmediato del primario al recargar (va a los `NS` de la zona + **`also-notify`**).
- **`AXFR`:** transferencia **completa** de la zona (TCP 53). **`IXFR`:** solo los cambios.

---

## 4. Tipos de Registros (`RR`)

| Tipo | Qué guarda | Regla clave |
| :--- | :--- | :--- |
| **`A`** | Nombre → IPv4 | Base de cualquier host |
| **`AAAA`** | Nombre → IPv6 | Puede convivir con `A` |
| **`CNAME`** | Alias (nombre → otro nombre) | **Solo** (no convive con otros registros), **nunca** en `@`, destino con `.` |
| **`MX`** | Servidor de correo | **Menor número = más prioridad** (`10` antes que `20`). Destino con `A` |
| **`NS`** | Servidores DNS de la zona / delegación | Mínimo 2 por redundancia. Destino con `A` |
| **`PTR`** | IP → Nombre (zona inversa) | Destino FQDN con `.` |
| **`TXT`** | Texto libre (SPF, verificaciones) | Siempre entre **comillas** |
| **`SRV`** | Servicio (`prio peso puerto destino.`) | Respuesta añade IPs en **`ADDITIONAL SECTION`** |

**Atajos:** `@` = zona actual · `;` = comentario en zona · **espacio al inicio de línea** = hereda el nombre de arriba.

---

## 5. Zona Inversa
- Traduce **IP → nombre** (`dig -x 10.25.50.80`).
- Octetos de red **al revés** + `.in-addr.arpa`: `10.25.50.0/24` → **`50.25.10.in-addr.arpa`**.
- Dentro usa registros **`PTR`** con el último octeto (`80 IN PTR www.demobind.test.`) y tiene su propio `SOA`/`Serial`.

---

## 6. Ficheros de BIND9 y Seguridad (`ACLs`)

| Fichero | Para qué sirve |
| :--- | :--- |
| `named.conf` | Índice (`include` de los demás) |
| `named.conf.options` | Listas `acl` (definidas **arriba**) + bloque `options` |
| `named.conf.local` | Declaración de tus zonas (`master` o `slave`) |
| `named.conf.logging` | Canales de logs (`query.log`, `error.log`) |
| `zones/db.xxx` | Registros de la zona (solo se edita en el **primario**) |
| `/var/cache/bind/` | Donde el **secundario** guarda sus copias |

- **Sintaxis:** todo acaba en **`;`**, incluida cada IP (`{ 10.25.50.12; };`) y cada `};`. Comentarios: `//`, `#`, `/* */`.
- **Directivas de control (`zone` manda sobre `options`):**
  - **`allow-query`**: quién pregunta por mis zonas (normalmente `any`).
  - **`allow-recursion`**: para quién resuelvo dominios externos (`xarxa-local` en recursivos; `none` + `recursion no;` en solo autoritativos para evitar **resolutor abierto** / DDoS amplificación).
  - **`allow-transfer`**: quién puede copiar la zona por `AXFR` (`none` en `options` y en secundarios; solo IP del secundario en la `zone` del primario).
- **ACLs predefinidas:** `any`, `none`, `localhost`, `localnets`.

---

## 7. Comandos y Lectura de `dig`
- **Validar:** `named-checkconf` (silencio = OK) · `named-checkzone <zona> <fichero>` (`OK`).
- **Aplicar:** **`rndc reload <zona>`** (editaste fichero de zona) · **`rndc reconfig`** (zona nueva o editaste `named.conf`) · **`rndc flush`** (vaciar caché).
- **Flags `dig`:** `qr` respuesta · **`aa`** autoritativo · `rd` pido recursión · **`ra`** servidor acepta recursión.
- **Status `dig`:**
  - **`NOERROR`**: OK (si `ANSWER: 0`, el nombre existe pero no tiene ese tipo de registro).
  - **`NXDOMAIN`**: no existe.
  - **`REFUSED`**: bloqueado por ACL / sin permiso de recursión.
  - **`SERVFAIL`**: error interno (zona no cargó, transferencia fallida o delegación rota).

---

## 8. Las 10 Trampas Clásicas de Test
1. Destino de `CNAME`, `PTR`, `NS`, `MX`, `SRV` **sin punto final** → dominio duplicado.
2. Editar zona sin **subir el Serial** → primario nuevo, secundario viejo.
3. Falta `;` dentro de `{ 10.25.50.11; }` o `acl` usada antes de definirse.
4. Zona nueva aplicada con `rndc reload` en vez de **`rndc reconfig`**.
5. Secundario con `masters` apuntando a sí mismo o `file` en `/etc/bind/` (solo lectura).
6. `CNAME` conviviendo con `A`/`TXT`, o puesto en `@`.
7. `allow-transfer` abierto en secundarios o `none` en el primario.
8. `recursion yes; allow-recursion { any; };` = **resolutor abierto**.
9. Red de gestión (`172.20.20.x`) **fuera** de `xarxa-local` → recursión `REFUSED`, pero zonas propias (`allow-query any`) sí responden.
10. `dig` **ignora `/etc/hosts`**; `ping` sí lo lee.
