# ServidorMovil — contexto del teléfono-servidor y su administración remota

> **Para quien llegue nuevo (persona o IA):** esta carpeta es el espacio de trabajo del **teléfono Android que
> funciona como servidor permanente** y de todo lo que se administre o se aloje en él. Lee este archivo completo
> y luego [ESTADO.md](ESTADO.md) (qué está verificado y qué falta) antes de tocar nada. Si el trabajo toca la app
> AutoPublicador en sí (React, plantillas, catálogo), lee también el **contexto general**:
> `Documentos\AutoPublicador\CONTEXTO.md` (acceso directo en esta carpeta: `Contexto general AutoPublicador.lnk`).
> Ese archivo se actualiza siempre allá; aquí **no se copia** para que nunca quede desactualizado.

Última actualización: 2026-11-29.

---

## 1. Qué es y para qué sirve

Un teléfono Android viejo quedó como **servidor propio 24/7 en Ecuador** (en casa, Quito). Primero se montó para
**AutoPublicador** (consultas SRI/ATM/AMT —la AMT solo responde a IPs de Ecuador—, catálogo, fotos y tiempo real)
y ahora se quiere usar como **plataforma para más proyectos** dentro del mismo ambiente, todos administrables a
distancia: panel web, consola SSH, copia de archivos y escritorio de Kali, siempre por **Tailscale** (VPN cifrada),
nunca publicando servicios administrativos en internet.

## 2. Dónde vive cada cosa

| Qué | Dónde |
|---|---|
| Código del servidor y del panel (fuente de verdad) | `Documentos\AutoPublicador\servidor-local\` → repo público `github.com/zeuspyEC/AutoPublicador`, rama `main` |
| Esta carpeta (contexto, estado, proyectos nuevos) | `Documentos\ServidorMovil\` → repo público `github.com/zeuspyEC/ServidorMovil` (los datos privados van en `LOCAL.md`, que no se sube) |
| Guía de uso del teléfono para el usuario | `servidor-local\android\LEEME.md` |
| Guía del servidor en PC | `servidor-local\LEEME.md` |

Archivos de `servidor-local\`:

| Archivo | Rol |
|---|---|
| `servidor.py` | Servidor de AutoPublicador (Python + aiohttp), puerto **8790**: `/consulta`, `/amt`, `/placa`, `/catalogo`, `/fotos`, WebSocket `/ws`, `/salud`; sirve la app compilada en `/AutoPublicador/`. Datos en SQLite + carpeta de fotos + `clave.txt`. |
| `admin.py` | Panel de administración (servicio aparte), puerto **8799**, `VERSION = "1.1.0"`. API `/api/...` + archivos de `admin_web/`. |
| `admin_web/` | Panel web (`panel.html`, `panel.js`, `panel.css`), sin dependencias, CSP estricta (nada en línea). |
| `android/instalar.sh` | Instalación en una línea en Termux (`curl … | bash`). |
| `android/autopublicador` | Comando principal en el teléfono (bash, ~550 líneas): iniciar, vigilantes, actualizar con reversión, respaldos, SSH, etc. |
| `android/arranque.sh` | Script de Termux:Boot (arranque al encender). |
| `conectar-telefono.ps1` / `.bat` | Script de la PC: conecta todo de una vez (Tailscale → panel → llave SSH → SSH → `ssh autopublicador`). |
| `pruebas_admin.py` (28) / `pruebas_servidor.py` (12) | Pruebas de Python. |
| `iniciar.bat` | Servidor en la PC de desarrollo (crea `.venv`). |

## 3. Equipos y red

| Equipo | Datos |
|---|---|
| **Teléfono-servidor** | Samsung Galaxy S7 Edge, **Android 8**, sin root. Termux (F-Droid) + Termux:API + Termux:Boot. Kali NetHunter en `proot` con VNC (comando `nh`). Optimización de batería desactivada para las tres apps de Termux. Nombre en Tailscale `galaxy-s7-edge`, **IP Tailscale <ip-tailscale-del-telefono>**, IP en el Wi-Fi de casa <ip-wifi-del-telefono>. |
| **PC de desarrollo** | Windows 10 LTSC, `mi-pc`, IP Tailscale <ip-tailscale-de-la-pc>. CLI: `C:\Program Files\Tailscale\tailscale.exe`. Cliente OpenSSH de Windows. Llave propia `~\.ssh\autopublicador_ed25519` y bloque `autopublicador` en `~\.ssh\config`. |

Puertos en el teléfono: **8790** app · **8799** panel · **8022** SSH (solo llave, apagado hasta activarlo) ·
**5901** VNC de Kali (solo por túnel SSH). Ningún puerto se abre en el router.

## 4. Arquitectura en el teléfono

```text
Termux:Boot (al encender) → ~/.termux/boot/autopublicador → autopublicador iniciar
   ├─ termux-wake-lock (la CPU no duerme)
   ├─ vigilante de la app   → servidor.py :8790  (reinicia si cae o no responde 3 min; respaldo diario; avisa cambio de red)
   ├─ vigilante del panel   → admin.py   :8799   (reinicia si cae; vuelve a encender SSH si SSH=1)
   ├─ túnel https opcional (Cloudflare Quick Tunnel) SOLO para la app, nunca para el panel
   └─ sshd :8022 solo con llave (opcional, SSH=1)
```

Carpetas en el teléfono:

```text
~/autopublicador/codigo        clon git del repo        ~/autopublicador/app           app compilada (app.zip del sitio)
~/autopublicador/datos         catálogo, fotos, clave   ~/autopublicador/ajustes.conf  configuración (PUERTO, HORA_RESPALDO, SSH, PUBLICO, ESCRITORIO…)
~/autopublicador/admin         usuarios (scrypt), auditoria.jsonl, tareas, historial de configuración
~/autopublicador/*.log         registros                ~/autopublicador/respaldos  últimos 14 (privada; antes /sdcard)
~/.ssh/authorized_keys         llaves SSH (las gestiona el panel)
```

Python corre directo en Termux (no dentro de Kali: `proot` gasta más y Android lo cierra), con dependencias en
Python puro (`*_NO_EXTENSIONS=1`) porque en Android no hay ruedas precompiladas.

## 5. Cómo se trabaja (ciclo de cambio)

1. Editar en la PC, dentro de `AutoPublicador\servidor-local\`.
2. Probar: `servidor-local\.venv\Scripts\python pruebas_admin.py` y `… pruebas_servidor.py` (el `python` global
   NO tiene aiohttp; usar el del `.venv`). Para la app: `npx vitest run` en la raíz del repo (424 pruebas).
3. Simular Termux en Git Bash cuando el cambio toca `android/autopublicador` (HOME temporal, otro puerto).
4. Commit + push a `main` → GitHub Actions «Probar y desplegar» publica el sitio, `app.zip` y `version.txt`.
5. En el teléfono: botón **Actualizar** del panel o `autopublicador actualizar` (o `ssh autopublicador "autopublicador actualizar"`):
   respaldo previo → `git fetch` + `merge --ff-only` → app nueva → reinicio → si no vuelve, **revierte solo**.
6. Registrar el cambio en la bitácora del contexto general (`AutoPublicador\CONTEXTO.md` §11) y aquí (§10).

Comandos del teléfono: `iniciar · detener · reiniciar · apagar-todo · estado · clave · registro [-f] ·
admin-registro [-f] · actualizar · revertir · dependencias · respaldo · importar ARCHIVO [--con-ajustes] ·
publico · publico-cerrar · escritorio · limpiar · verificar · rotar · ssh-iniciar · ssh-detener · ssh-llave "…" ·
admin-iniciar · admin-detener · admin-reiniciar · admin-clave [U] · admin-usuario crear|revocar|borrar|lista`.

Acceso remoto (con Tailscale conectado en el equipo que se use):

```text
Panel       http://<ip-tailscale-del-telefono>:8799
App         http://<ip-tailscale-del-telefono>:8790/AutoPublicador/
Consola     ssh autopublicador                     (tras ejecutar conectar-telefono.bat una vez)
Comando     ssh autopublicador "autopublicador estado"
Archivos    scp archivo autopublicador:~/
Kali VNC    ssh autopublicador-escritorio  → visor VNC en localhost:5901
```

## 6. Seguridad (reglas que no se negocian)

- **Nunca exponer servicios administrativos de Termux a internet** (panel, SSH, VNC): solo red local, Tailscale y
  el propio teléfono. El panel rechaza peticiones con cabeceras de proxy/túnel. El túnel de Cloudflare solo apunta a la app.
- Panel: usuarios propios (scrypt, mínimo 10 caracteres), roles `admin` / `lector`, cookie HttpOnly +
  SameSite=Strict + CSRF, sesión 12 h (2 h sin uso), bloqueo tras 5 fallos por IP o 10 por usuario, auditoría.
- **Sin comandos libres en el panel**: lista cerrada de acciones del comando `autopublicador`, una a la vez, con
  tiempo máximo. La consola completa es SSH con llave por Tailscale.
- SSH: solo llave (sin contraseña), puerto 8022. Las llaves se autorizan o quitan desde el panel (auditado).
- **App y panel solo por Tailscale** (`APP_SOLO_TAILSCALE=1`, `ADMIN_SOLO_TAILSCALE=1`): por el Wi-Fi responden 403.
  SSH queda también en el Wi-Fi (cifrado, solo llave) como puerta de rescate: `ssh autopublicador-casa` (con túnel al panel).
- Clave de la app: 600, fuera de registros, en la dirección solo para /ws, freno 10 fallos/10 min (429, por IP real
  también detrás del túnel). Fotos con nosniff + sandbox. Respaldos privados; importar sin enlaces ni ajustes peligrosos.
- La seguridad viene de criptografía probada (WireGuard, TLS, scrypt, llaves ed25519), no de código propio de bajo
  nivel: escribir cifrado «a mano» (p. ej., en ensamblador) lo haría más débil, no más fuerte.
- **El PC solo edita y publica.** Nada de producción corre en el PC: si se apaga, todo sigue en el teléfono.
- Persistencia solo por mecanismos legítimos (Termux:Boot, wake-lock). Nada de root ni de saltarse Android.
- La contraseña del panel, la clave de la app y las llaves privadas **nunca** van a archivos de esta carpeta ni al repo.

## 7. Reglas del usuario que aplican aquí

- Responder siempre en **español**.
- Documentar con **README con pasos y GIFs** grabados de lo real (sin datos privados) cuando sea posible.
- Commits **sin** líneas de atribución de IA (ni Co-Authored-By ni Claude-Session).
- **No afirmar que algo funciona en Android si solo se probó en la PC simulando Termux.** Separar siempre «probado
  en el teléfono físico» de «probado en simulación» de «pendiente de validar» (ver ESTADO.md).
- No desplegar nada de esto en AutoLab (proyecto aparte).
- No usar ni repetir la cuenta de Google con la que se inició Tailscale; no mostrar datos personales del usuario.
- Nunca usar nombres reales como ejemplo; teléfono de ejemplo `0987654321`; el número real nunca va al repo.
- Nunca usar APIs de datos de propietarios de vehículos; no saltarse captchas ni ALLOW_DOMAIN; no falsificar orígenes;
  **nunca un proxy para evadir el bloqueo geográfico de la AMT** (por eso el servidor está físicamente en Ecuador).
- Nada de financiamiento en ningún texto de AutoPublicador.

## 8. Lecciones técnicas (evitan repetir errores)

| Problema | Solución |
|---|---|
| Bash lee los scripts mientras corren: sobrescribir `autopublicador` durante `actualizar` daba «syntax error». | Reemplazar archivos con copia temporal + `mv` (`instalar_archivo()`), nunca `cp` encima. |
| Android 8+ (SELinux) bloquea `/proc/uptime` y `/proc/loadavg` → «Encendido hace —». | `time.clock_gettime(CLOCK_BOOTTIME)` y `sysinfo()` por ctypes (`_sysinfo()` en admin.py). |
| `${ts:+…}${ts:-…}` repetía la IP de Tailscale en `estado`. | if/else explícito. |
| PowerShell 5.1 desarma el `byte[]` que devuelve una función → «Datos no válidos» al entrar. | `, [Text.Encoding]::UTF8.GetBytes(...)` (coma unaria). |
| `ssh-keygen -N ""` llega mal desde PowerShell 5. | `Start-Process` con UNA sola cadena de argumentos. |
| ssh no lee bien un `config` con BOM o CRLF. | Escribir sin BOM y con LF. El `.ps1` sí va en UTF-8 con BOM + CRLF (para PowerShell 5). |
| El panel decía «SSH activado» aunque `ssh-iniciar` fallara. | `aplicar_config` revisa el código de salida y revierte la configuración (HTTP 500). |
| Python 3.13+ en Termux informa `sys.platform == "android"`, no `"linux"` → la carga salía vacía. | Aceptar `("linux", "android")` (commit `0777521`). |
| El vigilante del panel leía `SSH` una sola vez al arrancar: si SSH se activaba después, nunca lo volvía a encender. | Leer `SSH=1` de `ajustes.conf` en cada vuelta (commit `28a7fa5`). |
| `actualizar` no reinicia los vigilantes: siguen con el código viejo en memoria (días). | Tras cambiar código de un vigilante: `autopublicador admin-detener` + `admin-iniciar` (o reiniciar el teléfono). |
| Termux solo ve sus propios procesos; la carga del sistema incluye todo Android. | No atribuir la carga a AutoPublicador sin mirar `procesos()`. |
| Tras reiniciar el teléfono, Tailscale no volvió a conectarse (offline) y Termux:Boot no corrió (no hubo `arranque.log`). | «VPN siempre activa» para Tailscale, batería sin restricciones para Tailscale y abrir Termux:Boot una vez. El resucitador (JobScheduler) cubre a Termux:Boot. |
| Android 12+ mata procesos «fantasma» (vigilantes). | No aplica al S7 (Android 8); documentado para otros teléfonos. |
| En Windows el panel no ve `/proc` ni rutas de msys. | Es un artefacto de la simulación, no un fallo. |
| Hook «Fact-Forcing Gate» del plugin ECC en esta PC. | Declarar la petición y el propósito antes del primer comando/edición de cada archivo; bloquea `rm -rf` (usar `mktemp -d`). |
| Heredocs de bash en esta PC alteran `\\n`, `\b` y comillas invertidas. | Usar Write/Edit para código con barras o regex. |

## 9. Cómo sumar otro proyecto al teléfono (pauta propuesta, aún no aplicada)

Para que cada proyecto nuevo sea un módulo y no rompa lo que ya funciona:

1. Su propio código y datos: `~/<proyecto>/{codigo,datos,*.log}`; su propio puerto (libres: 8800–8899).
2. Su propio vigilante, arrancado desde el mismo `autopublicador iniciar` o desde otro script en `~/.termux/boot/`.
3. Si necesita administración, se agrega como **acción cerrada** en el panel (nunca comandos libres) y su estado en «Procesos».
4. Acceso solo por Tailscale; si algo debe ser público, solo la parte de usuario final y por túnel, nunca lo administrativo.
5. Respaldo incluido en el respaldo diario o en uno propio en `~/<proyecto>/respaldos` (carpeta privada de Termux, nunca /sdcard).
6. Documentarlo aquí en `proyectos/<nombre>/LEEME.md` y en ESTADO.md.

Antes de agregar algo pesado, recordar los límites del S7: ~3–4 GB de RAM, CPU de 2016, batería que envejece cargando 24/7.

## 10. Bitácora del módulo

| Fecha | Cambio |
|---|---|
| 2026-11-28 | v0.19.2 — servidor en el teléfono con Termux, arranque con Termux:Boot, vigilante, respaldos, túnel opcional para la app. |
| 2026-11-28 | v0.20.0 — panel de administración remota (admin.py + admin_web), usuarios, roles, auditoría, configuración con reversión. |
| 2026-11-28 | v0.20.1 — validado en el S7 físico (instalación, panel por Tailscale, batería, actualizar). Correcciones: IP repetida, actualizar que se rompía a sí mismo, tiempo encendido/carga en Android 8+. Nuevo: llaves SSH desde el panel, `conectar-telefono.bat`. Commit `39a067f`. |
| 2026-11-29 | Se crea esta carpeta `ServidorMovil` como contexto propio del módulo y se verifica el estado real (ver ESTADO.md). |
| 2026-11-29 | Verificación completa por SSH en el teléfono real: SSH, vigilantes (servidor ~10 s, panel ~6 s, SSH ~45 s), tiempo encendido, carga, procesos, respaldo diario y manual, integridad, actualizar por SSH. Corregidos: carga vacía (`sys.platform == "android"`) y SSH que no volvía solo. Falta: reinicio real del teléfono. |
| 2026-11-29 | Placas consultadas siempre al historial, enlace del equipo (`#clave=`) que conecta el catálogo al servidor del teléfono, resucitador cada 15 min con JobScheduler (commit `6df7925`). Carpeta publicada como repo público zeuspyEC/ServidorMovil (datos privados en LOCAL.md, fuera del repo) con README y GIF del conector. |
| 2026-11-29 | v0.20.4 — Endurecimiento tras la revisión de seguridad (agente security-reviewer): app y panel solo por Tailscale, freno a la clave, clave fuera de registros y URLs, respaldos privados (11 movidos desde /sdcard), importar seguro, salud discreta por el túnel, fotos con nosniff, SSH por nombre MagicDNS y `autopublicador-casa` como rescate. Verificado en el teléfono: Wi-Fi → 403, loopback OK, SSH casa OK. Hallazgo: Tailscale del teléfono no volvió tras reiniciar. |
