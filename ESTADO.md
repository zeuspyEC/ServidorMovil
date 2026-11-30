# Estado verificado del sistema

> Actualiza este archivo cada vez que se pruebe algo. Regla: **físico** = comprobado en el Galaxy S7 Edge real;
> **simulación** = comprobado solo en la PC imitando Termux; **pendiente** = nadie lo ha comprobado todavía.

Última verificación: **2026-11-29 20:20** (desde la PC, por Tailscale y por SSH). Código en el teléfono: `28a7fa5`.

## Comprobado en el teléfono físico

| Comprobación | Resultado | Evidencia |
|---|---|---|
| Teléfono visible en Tailscale | ✅ | `tailscale status`: `galaxy-s7-edge <ip-tailscale-del-telefono> android` |
| Panel por Tailscale y en el Wi-Fi | ✅ | `:8799/api/ping` → `ok`, versión 1.1.0; `/api/ssh-llaves` y `/api/procesos` → 401 sin sesión |
| App (servidor 8790) | ✅ | `/salud` → `ok`, SRI/ATM/AMT/catálogo/fotos/tiempo real, consultas con clave; app compilada = último commit |
| **SSH con llave** (8022) | ✅ | `ssh autopublicador` entra como `u0_aXXX`; 1 llave autorizada (`autopublicador-MI-PC`); `SSH=1` guardado |
| **SSH vuelve solo si se cae** | ✅ (tras corrección) | `kill sshd` → vuelve en ~45 s («SSH vuelto a encender» en admin.log). Antes NO volvía: ver lecciones |
| **Vigilante del servidor** | ✅ | `kill -9 servidor.py` → responde de nuevo en ~10 s |
| **Vigilante del panel** | ✅ | `kill -9 admin.py` → responde de nuevo en ~6 s |
| **Tiempo encendido** | ✅ | 85,7 h (`CLOCK_BOOTTIME`) |
| **Carga del sistema** | ✅ (tras corrección) | `[6.81, 6.63, 6.56]`. Antes salía vacía: ver lecciones |
| **Procesos** | ✅ | `procesos()` lista AutoPublicador, Panel, SSH y vigilantes con memoria y tiempo activo |
| **Respaldo diario automático** | ✅ | `autopublicador-2026-11-29_030042.tar.gz` (03:00) en `/sdcard/AutoPublicador/respaldos` |
| Respaldo manual | ✅ | `autopublicador respaldo` → archivo nuevo |
| Integridad de la base | ✅ | `autopublicador verificar` → `ok`, modo WAL |
| Actualizar por SSH | ✅ | `ssh autopublicador "autopublicador actualizar"` → 39a067f → 28a7fa5, reinicio correcto |
| Arranque: script y apps instaladas | ✅ | `~/.termux/boot/autopublicador` existe; paquetes `com.termux.boot` y `com.termux.api` instalados |
| Batería por Termux:API | ✅ | 71 %, cargando por USB, salud GOOD, 26 °C |
| Recursos | ℹ️ | Android 8.0.0 aarch64 · 9,1 GB libres de 24 GB · RAM 3,7 GB (≈1,3 GB disponibles, 1 GB de swap en uso) |

| **Conector de la PC** (`conectar-telefono.bat`) | ✅ | Ejecutado por el usuario con la contraseña correcta: sesión, llave autorizada, SSH activado, `~/.ssh/config` y prueba `autopublicador estado` por SSH, todo OK |

| **Solo Tailscale** (app y panel) | ✅ | Desde la PC por el Wi-Fi: app 403 «solo atiende por Tailscale», panel 403; dentro del teléfono ambos OK |
| Resucitador programado | ✅ | `termux-job-scheduler --pending`: job 8790 cada 900000 ms, persistente |
| SSH de rescate por el Wi-Fi | ✅ | `ssh autopublicador-casa` entra (llave) aunque Tailscale del teléfono esté caído |
| Respaldos privados | ✅ | 11 respaldos movidos de /sdcard a `~/autopublicador/respaldos` (700); clave.txt en 600; registros sin la clave |

| **Dirección fija del negocio** (puerta) | ✅ | Producción: `/_puerta/estado` conectado sin revelar el túnel; `/salud` llega del teléfono; catálogo 401 sin clave / 200 con clave; **túnel directo con la clave → 403**; panel por la puerta → 404; WebSocket `wss` conectado |
| Enlace del equipo en GitHub Pages | ✅ | Chrome 390 px: la clave se borra de la barra, conecta a la dirección fija, «Servidor del negocio · tiempo real», sin detalles internos |
| `revisar` (al final de `iniciar`) | ✅ | En el teléfono: servidor, panel, SSH, puerta, resucitador y respaldo OK; detectó Tailscale inactivo para Termux, Termux:Boot sin correr y teléfono sin cargar |
| Clave de la app rotada | ✅ | `clave-nueva`: huella distinta, permiso 600, la puerta se re-registró sola |

## Probado solo en simulación

- Sección «Llaves SSH» del panel (agregar, rechazar, quitar) en Chrome a tamaño celular.
- Resucitador (`termux-job-scheduler`, commit `6df7925`) y enlace del equipo en `autopublicador estado`: código
  publicado, falta instalarlo en el teléfono (`autopublicador actualizar`) y comprobarlo.

## Incidente 2026-11-29 ~20:25

Tras las pruebas, todo lo de Termux quedó apagado (servidor, panel y SSH) y luego Tailscale mostró el teléfono
desconectado. Causa aún sin confirmar: reinicio del teléfono sin que arrancara Termux:Boot, o Android cerró Termux.
Para saberlo la próxima vez: `arranque.log` ahora anota cada arranque de Termux:Boot, y el resucitador anota en
`resucitador.log` qué encontró apagado. Al volver: leer `~/autopublicador/arranque.log`, `admin.log` y el tiempo encendido.

## Pendiente (necesita al usuario o el teléfono en la mano)

| # | Qué | Cómo |
|---|---|---|
| 0 | **Tailscale del teléfono offline** (desde ~20:50 del 2026-11-29) | Abrir Tailscale en el teléfono y conectar; Ajustes → Conexiones → Más ajustes → VPN → Tailscale → «VPN siempre activa»; batería sin restricciones para Tailscale. Sin esto no hay acceso fuera de casa. |
| 1 | **Reinicio real del teléfono** (Termux:Boot enciende todo solo) + **resucitador** | `autopublicador actualizar`, luego reiniciar, esperar 2 min sin abrir Termux, y desde la PC: `ssh autopublicador "autopublicador estado"`. Para el resucitador: Ajustes → Aplicaciones → Termux → Forzar detención y esperar ≤15 min. |
| 2 | Contraseña del panel | Si no se recuerda: en Termux `autopublicador admin-clave` (muestra una nueva una sola vez). |
| 3 | Escritorio de Kali por túnel | `ESCRITORIO=1` + `ssh autopublicador-escritorio` + visor VNC en `localhost:5901`. |
| 4 | Restaurar un respaldo | Panel → Respaldos → Restaurar (la base hoy está vacía: buen momento para probarlo sin riesgo). |
| 5 | Fuera de casa | Desde datos móviles en otro equipo con Tailscale: panel, app y `ssh autopublicador`. |

## Observaciones

- La **carga** (~6,6) es de todo Android, no de AutoPublicador: Termux solo ve sus 12 procesos y esos usan <10 % de CPU.
- La base del catálogo está vacía en el teléfono y en la PC (0 vehículos, 0 fotos): no hay datos que migrar.
- Recomendado: quitar «Exit node» en Tailscale del teléfono, «VPN siempre activa», cargador siempre conectado.

## Lo siguiente en el desarrollo

1. Cerrar el pendiente 1 (reinicio) para dar el sistema base por completo.
2. Definir el primer proyecto nuevo y crearlo en `proyectos/` (pauta en CONTEXTO.md §9).
3. Generalizar el panel para varios proyectos (registro de servicios con puerto, vigilante, acciones y respaldo propios).
4. Que `actualizar` también reinicie los vigilantes cuando cambie su código (hoy siguen con el código viejo en memoria hasta reiniciar el teléfono o `admin-detener` + `admin-iniciar`).
5. Opcional: aviso si el servidor cae y no vuelve (Termux:API o ntfy por Tailscale).
