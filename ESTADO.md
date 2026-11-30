# Estado verificado del sistema

> Actualiza este archivo cada vez que se pruebe algo. Regla: **físico** = comprobado en el Galaxy S7 Edge real;
> **simulación** = comprobado solo en la PC imitando Termux; **pendiente** = nadie lo ha comprobado todavía.

Última verificación: **2026-11-30 01:40** (desde la PC, por Tailscale y por SSH). Código en el teléfono: `b01cfe1`
(app 0.22.0 · servidor y panel 1.2.0).

## Comprobado en el teléfono físico

| Comprobación | Resultado | Evidencia |
|---|---|---|
| Teléfono visible en Tailscale | ✅ | `ssh autopublicador` entra por el nombre de Tailscale (MagicDNS) |
| Panel por Tailscale y en el Wi-Fi | ✅ | `:8799/api/ping` → `ok`; `/api/ssh-llaves` y `/api/procesos` → 401 sin sesión |
| App (servidor 8790) | ✅ | `/salud` → `ok`, SRI/ATM/AMT/catálogo/fotos/tiempo real, consultas con clave; app compilada = último commit |
| **SSH con llave** (8022) | ✅ | `ssh autopublicador` entra como `u0_aXXX`; 1 llave autorizada; `SSH=1` guardado |
| **SSH vuelve solo si se cae** | ✅ (tras corrección) | `kill sshd` → vuelve en ~45 s («SSH vuelto a encender» en admin.log) |
| **Vigilante del servidor** | ✅ | `kill -9 servidor.py` → responde de nuevo en ~10 s |
| **Vigilante del panel** | ✅ | `kill -9 admin.py` → responde de nuevo en ~6 s |
| **Respaldo diario automático** (copia completa) | ✅ | `autopublicador-AAAA-MM-DD_030042.tar.gz` a las 03:00 |
| Respaldo manual | ✅ | `autopublicador respaldo` → archivo nuevo |
| Integridad de la base | ✅ | `autopublicador verificar` → `ok`, modo WAL |
| Actualizar por SSH | ✅ | `ssh autopublicador "autopublicador actualizar"`: respaldo previo, código nuevo, reinicio correcto |
| Arranque: script y apps instaladas | ✅ | `~/.termux/boot/autopublicador` existe; `com.termux.boot` y `com.termux.api` instalados |
| Batería por Termux:API | ✅ | Porcentaje, carga, salud y temperatura |
| **Conector de la PC** (`conectar-telefono.bat`) | ✅ | Sesión, llave autorizada, SSH activado, `~/.ssh/config` y prueba por SSH |
| **Solo Tailscale** (app y panel) | ✅ | Desde el Wi-Fi: app 403, panel 403; dentro del teléfono ambos OK |
| Resucitador programado | ✅ | `termux-job-scheduler --pending`: job cada 15 min, persistente |
| SSH de rescate por el Wi-Fi | ✅ | `ssh autopublicador-casa` entra aunque Tailscale del teléfono esté caído |
| Respaldos privados | ✅ | En `~/autopublicador/respaldos` (700); `clave.txt` en 600; registros sin la clave |
| **Dirección fija del negocio** (puerta) | ✅ | `/_puerta/estado` conectado sin revelar el túnel; catálogo 401 sin clave / 200 con clave; túnel directo con la clave → 403; panel por la puerta → 404; WebSocket `wss` conectado |
| Enlace del equipo en GitHub Pages | ✅ | La clave se borra de la barra, conecta a la dirección fija, «Servidor del negocio · tiempo real» |
| `revisar` (al final de `iniciar`) | ✅ | Servidor, panel, SSH, puerta, Tailscale, resucitador, respaldo y **punto de restauración** OK |
| Clave de la app rotada | ✅ | `clave-nueva`: permiso 600, la puerta se re-registró sola |
| **Esquema v0.22** (fotos con `sha256`, `huella`, `origen`; tabla `cambios`) | ✅ 2026-11-30 | Tras `actualizar`: `sha256` rellenado para **125 de 125** fotos; tabla `cambios` creada |
| **Huellas visuales** de las fotos existentes | ✅ 2026-11-30 | Calculadas desde la app publicada: 125/125; revisión: **1 posible duplicado** (placa con y sin 0) y **1 foto repetida** en dos tamaños; 0 archivos faltantes o huérfanos |
| **Puntos de restauración** | ✅ 2026-11-30 | `autopublicador punto`: 18 vehículos, 125 fotos, 54,8 MB. Al minuto, el vigilante creó solo el punto **programado** (turno de las 20 h que faltaba) con **0 B nuevos**. Verificado: 129 archivos íntegros. 2 puntos = 54,8 MB (110 MB sin deduplicar) |
| `actualizar` reinicia el vigilante de la app con el código nuevo | ✅ 2026-11-30 | El punto programado salió del vigilante recién actualizado (función nueva) |
| App publicada con los datos reales | ✅ 2026-11-30 | Chrome 390 px: 18 vehículos, sin errores de página, revisión del catálogo visible |

## Probado solo en simulación

- Panel «Respaldos y recuperación» (crear punto, métricas, verificar, «Un vehículo…») con el `admin.py` real en Chrome a 390 px.
- Restaurar un vehículo desde un punto (vehículo borrado vuelve idéntico byte a byte) y restaurar todo (`restaurar ID`): pruebas automáticas; **no** se ha ejecutado en el teléfono.
- Sección «Llaves SSH» del panel (agregar, rechazar, quitar).

## Pendiente (necesita al usuario o el teléfono en la mano)

| # | Qué | Cómo |
|---|---|---|
| 1 | **Termux:Boot no arrancó en el último encendido** | Abrir la app Termux:Boot una vez y darle batería «sin restricciones». El resucitador lo cubre en ≤15 min, pero así arranca al instante. |
| 2 | **Reinicio real del teléfono** | Reiniciar, esperar 2 min sin abrir Termux y, desde la PC: `ssh autopublicador "autopublicador revisar"`. |
| 3 | Pasar los datos de cada teléfono (navegador y app instalada) | En el catálogo: «Pasar de este teléfono al servidor» (versión nueva: no duplica ni pisa). Después, «Revisar duplicados y fotos repetidas». |
| 4 | Probar restaurar un vehículo desde el panel | Panel → Respaldos y recuperación → «Un vehículo…» (antes guarda un punto: se puede deshacer). |
| 5 | Subdominio neutro de la dirección fija | En Cloudflare: Workers & Pages → Subdominio → Cambiar. Luego actualizar la dirección en la app y en `puerta.conf`. |
| 6 | Escritorio de Kali por túnel | `ESCRITORIO=1` + `ssh autopublicador-escritorio` + visor VNC en `localhost:5901`. |

## Observaciones

- La base tiene **18 vehículos y 125 fotos (52 MB)** al 2026-11-30; 10 GB libres en el teléfono.
- La **carga** (~6,6) es de todo Android, no de AutoPublicador: Termux solo ve sus procesos y esos usan <10 % de CPU.
- Recomendado: «VPN siempre activa» para Tailscale, sin «Exit node», cargador siempre conectado.

## Lo siguiente en el desarrollo

1. Cerrar los pendientes 1 y 2 (arranque tras reinicio) para dar el sistema base por completo.
2. Copia de respaldo **fuera** del teléfono (tarjeta SD o segundo equipo por Tailscale), cifrada.
3. Definir el primer proyecto nuevo y crearlo en `proyectos/` (pauta en CONTEXTO.md §9).
4. Generalizar el panel para varios proyectos (servicios con puerto, vigilante, acciones y respaldo propios).
5. Que `actualizar` también reinicie el vigilante del **panel** cuando cambie su código.
