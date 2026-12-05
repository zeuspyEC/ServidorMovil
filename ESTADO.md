# Estado verificado del sistema

> Actualiza este archivo cada vez que se pruebe algo. Regla: **físico** = comprobado en el Galaxy S7 Edge real;
> **simulación** = comprobado solo en la PC imitando Termux; **pendiente** = nadie lo ha comprobado todavía.

Última verificación: **2026-12-05** (en el teléfono y desde la PC por SSH). Código en el teléfono: `8c793d0`
(app 0.33.0 · servidor 1.5.2 · contrato 5; actualizado el 2026-12-05: encuadre solo automático, criterio 3), puesto por `actualizar`; `revisar`: «Todo en orden».

## Comprobado en el teléfono físico

| Comprobación | Resultado | Evidencia |
|---|---|---|
| Tailscale del teléfono caído un día entero (04→05-12) y rescate | ✅ | 2026-12-05: `ssh` por Tailscale sin respuesta; `ssh autopublicador-casa` (SSH por la Wi-Fi de casa) entró y `revisar` dijo «Tailscale NO está activo» |
| Reconectar Tailscale sin tocar el teléfono | ✅ | 2026-12-05: `am broadcast -a com.tailscale.ipn.CONNECT_VPN -n com.tailscale.ipn/.IPNReceiver` desde Termux → en 20 s el teléfono volvió a «en línea» y `ssh` por Tailscale entró. Desde v0.29 el vigilante lo hace solo cada 10 min y `revisar` también |
| Actualización sola a la versión publicada | ✅ | 2026-12-05: el registro muestra «Hay una versión publicada nueva (…): se actualiza sola» para la 0.27.0 y la 0.28.0, cada una ~30 min después de publicar, con reinicio y «Actualizado a …» |
| La actualización sola espera a que nadie use la app (v0.29) | pendiente | Solo sintaxis y pruebas del comando en la PC; falta verlo en el registro del teléfono con alguien conectado («se espera a que nadie esté usando la app») |
| Pillow del paquete de Termux enlazado al entorno del servidor | ✅ | 2026-12-05: `pkg install python-pillow` (13.0.0) + `.pth` al final de la búsqueda: el servidor importa Pillow y aiohttp sigue saliendo de su propio entorno (misma versión) |
| Encuadre automático de las fotos (YOLOX-tiny en ONNX Runtime) | ✅ | 2026-12-05, v0.33.0 (criterio 3, sin ajuste manual): las 302 fotos → 219 con vehículo, 83 completas, 0 errores, igual que en la PC. v0.31.0: `python-numpy` y `python-onnxruntime` de Termux + modelo con SHA-256 comprobada; el servidor analizó solo las 302 fotos (248 con vehículo, 54 sin, 0 errores; 0,55 s por foto). Aviso «Unsupported platform (android)» de ONNX Runtime: funciona igual (silenciado) |
| Fotos reducidas por la puerta pública (`?lado=`) | ✅ | 2026-12-05: una foto real de 533 KB → 252 KB (`lado=840`) y 46 KB (`lado=360`); la segunda vez sale de `fotos-reducidas/` (más rápida); 0,18 s por foto en el S7 |
| PDF del catálogo real (52 hojas, 287 fotos) por la puerta | ✅ (medido en la PC) | 2026-12-05, v0.30.0 publicada: 52 hojas listas en 18 s, 0 fotos rotas, compartir 0,47 s. Falta medirlo en el celular del dueño |
| Arranque solo tras un reinicio real | ✅ | 2026-12-03: `autopublicador estado` mostraba todo encendido sin abrir nada; `revisar`: «Termux:Boot arrancó todo en el último encendido» |
| Bitácora de auditoría e indicadores (v0.25.0) | ✅ | `prueba_real.sh` 35/35: el uso de las apps, los ingresos y las consultas llegan a los indicadores y el libro de Excel sale con sus 10 hojas; en producción la bitácora se reconstruyó con 406 hechos |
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
| **Se actualiza solo** a la versión publicada | ✅ 2026-11-30 / 12-02 | `registro.log`: «Hay una versión publicada nueva… se actualiza sola»; comprueba catálogo y contrato antes de quedarse con ella |
| **Prueba real en Android** (`prueba_real.sh`) | ✅ 2026-12-02 | **33/33** con datos de prueba en carpeta temporal y otros puertos (no toca producción), tras cada versión |
| **Comando en Android** (`pruebas_comando.sh`) | ✅ 2026-12-02 | **10/10**: restaurar e importar, copias cortadas que no reemplazan nada |
| **Restaurar e importar de verdad** (con datos de prueba) | ✅ 2026-12-02 | Dentro de `prueba_real.sh` y `pruebas_comando.sh`, en el teléfono: vuelve el vehículo y la clave sigue igual |
| **Puerta con marca derivada** (HMAC) | ✅ 2026-12-02 | El servidor aceptó la marca nueva antes de publicar el Worker; catálogo 200 con clave / 401 sin clave por la puerta |
| **«Conectada» comprobada de verdad** | ✅ 2026-12-02 | `/_puerta/estado` → `registrado: true, conectado: true` solo si `/salud` responde por el túnel |
| **Historial de placas del equipo** | ✅ 2026-12-02 | Una fila por placa, suma las veces y no pierde el vehículo (dentro de la prueba real) |
| **Copia visible** en la memoria del teléfono | ✅ 2026-12-02 | Almacenamiento interno → AutoPublicador, al día a las 20:00 (fotos por vehículo, copias sin claves, lista) |
| **Ensayo de restauración** semanal | ✅ 2026-11-30 | `revisar`: «Último ensayo de restauración: correcto», se repite solo cada semana |
| `revisar` completo | ✅ 2026-12-02 | Servidor, panel, SSH, puerta, Tailscale, resucitador, respaldo, punto, ensayo y copia visible OK (ver `media/revisar.gif`) |

## Probado solo en simulación

- Panel «Respaldos y recuperación» (crear punto, métricas, verificar, «Un vehículo…») con el `admin.py` real en Chrome a 390 px.
- Restaurar sobre los datos **reales** de producción: no se hace a propósito (regla: nunca probar una restauración destructiva en producción). En el teléfono se prueba con datos de prueba (arriba).
- Sección «Llaves SSH» del panel (agregar, rechazar, quitar).

## Pendiente (necesita al usuario o el teléfono en la mano)

| # | Qué | Cómo |
|---|---|---|
| 1 | ~~Termux:Boot no arrancó en el último encendido~~ | ✅ Hecho (2026-12-03): batería sin restricciones y app abierta. |
| 2 | ~~Reinicio real del teléfono~~ | ✅ Hecho (2026-12-03): tras reiniciar, `revisar` dijo «Termux:Boot arrancó todo en el último encendido»; prueba real y del comando bien. |
| 3 | Pasar los datos de cada teléfono (navegador y app instalada) | En el catálogo: «Pasar de este teléfono al servidor» (versión nueva: no duplica ni pisa). Después, «Revisar duplicados y fotos repetidas». |
| 4 | Probar restaurar un vehículo desde el panel | Panel → Respaldos y recuperación → «Un vehículo…» (antes guarda un punto: se puede deshacer). |
| 5 | ~~Subdominio neutro de la dirección fija~~ | ✅ Hecho: `autopublicador-placas.tuprimercarro.workers.dev` (la app migra sola los teléfonos que tenían el nombre anterior). |
| 6 | Escritorio de Kali por túnel | `ESCRITORIO=1` + `ssh autopublicador-escritorio` + visor VNC en `localhost:5901`. |
| 7 | **El teléfono no está cargando** (2026-12-02) | Dejarlo conectado al cargador: `revisar` lo avisa. Sin cargador se apaga cuando se acabe la batería. |

## Observaciones

- La base tiene **18 vehículos y 125 fotos (52 MB)** al 2026-11-30; 10 GB libres en el teléfono.
- 2026-12-02: la AMT respondió 403 a la **PC de desarrollo** tras muchas consultas de prueba; desde el teléfono responde normal. No se intenta esquivar: las pruebas de punta a punta que dependen de la AMT se repiten cuando vuelva a atender a la PC.
- La **carga** (~6,6) es de todo Android, no de AutoPublicador: Termux solo ve sus procesos y esos usan <10 % de CPU.
- Recomendado: «VPN siempre activa» para Tailscale, sin «Exit node», cargador siempre conectado.

## Lo siguiente en el desarrollo

1. Cerrar los pendientes 1 y 2 (arranque tras reinicio) para dar el sistema base por completo.
2. Copia de respaldo **fuera** del teléfono: por decisión del dueño (2026-12-02), por ahora todo queda en el teléfono (copia visible + puntos + copia diaria).
3. Definir el primer proyecto nuevo y crearlo en `proyectos/` (pauta en CONTEXTO.md §9).
4. Generalizar el panel para varios proyectos (servicios con puerto, vigilante, acciones y respaldo propios).
5. ~~Que `actualizar` también reinicie el panel~~ ✅ (v0.23: «El panel se reinicia en unos segundos»).
