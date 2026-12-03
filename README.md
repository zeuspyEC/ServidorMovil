# ServidorMovil

Un **teléfono Android viejo convertido en servidor 24/7**, administrable desde cualquier lugar: panel web, consola SSH,
copia de archivos y escritorio Linux, todo por una VPN cifrada (Tailscale) y sin abrir puertos en el router. Se vigila,
se resucita, se respalda y **se actualiza solo**; cada versión se prueba **en el teléfono real** antes de darla por buena.

Hoy aloja el servidor de [AutoPublicador](https://github.com/zeuspyEC/AutoPublicador) (consultas oficiales de placas del
SRI, la ATM y la AMT, catálogo compartido con fotos y cambios en tiempo real) y está pensado para sumar más proyectos.

![Arquitectura: celulares → puerta fija de Cloudflare → teléfono con Termux; la PC administra por Tailscale](media/arquitectura.svg)

| La autorrevisión del teléfono (salida real) | Puntos de restauración en el panel |
|---|---|
| ![autopublicador revisar](media/revisar.gif) | ![Panel: respaldos y recuperación](media/respaldos-panel.gif) |

## Qué tiene

| | |
|---|---|
| **Servidor de la app** | Python + aiohttp en Termux: consultas oficiales, catálogo en SQLite, fotos verificadas (SHA-256 y huella visual), tiempo real por WebSocket, cola sin conexión idempotente y papelera de 30 días. |
| **Dirección fija del negocio** | Un Worker de Cloudflare que no cambia aunque cambie el servidor. Reenvía con una **marca derivada del secreto** (HMAC) y solo dice «conectada» si el servidor responde por el túnel. La IP de casa queda oculta. |
| **Panel de administración** | Estado del teléfono (batería, memoria, carga, tiempo encendido), procesos, registros en vivo, acciones, configuración con historial y reversión, respaldos y puntos de restauración, llaves SSH, usuarios y auditoría. |
| **Consola SSH** | Solo con llave, por Tailscale. Las llaves se autorizan o quitan desde el panel. |
| **Conector de la PC** | Un doble clic: busca el teléfono, actualiza si hace falta, crea la llave, activa SSH y deja listo `ssh autopublicador`. |
| **Respaldos en tres capas** | Copia completa diaria verificada (SQLite en caliente), **puntos de restauración** incrementales a las 3, 13 y 20 h (deduplicados por SHA-256; restaurar todo o **un solo vehículo**), y **copia visible** en la memoria del teléfono (sobrevive a desinstalar Termux, sin claves). Ensayo de restauración automático cada semana. |
| **Se actualiza solo** | Cada 10 minutos compara con la versión publicada en GitHub; si hay una nueva, guarda un respaldo, la instala, **comprueba que lea el catálogo y hable el mismo contrato** que la app, y si algo falla vuelve sola a la anterior. |
| **Datos y auditoría** | Bitácora permanente de todo lo que pasa (ingresos, precios, estados, fotos, consultas, uso de las apps) con hora de Ecuador; 33 indicadores (inventario, días hasta la venta, rebajas, marcas, calidad de las fichas) y descarga en Excel con diccionario de datos, CSV o JSON. |
| **Escritorio Kali** | VNC por túnel SSH (opcional). |

## Cómo se comprueba (nada se da por bueno en simulación)

| Prueba | Dónde corre | Qué cubre |
|---|---|---|
| `prueba_real.sh` (35) | **En el teléfono**, con datos de prueba en una carpeta temporal y otros puertos | Servidor de verdad, clave y freno, fotos verificadas, cola que llega tarde, papelera, tiempo real por WebSocket, historial del equipo, **bitácora de auditoría e indicadores, libro de Excel**, respaldos, restaurar e importar |
| `pruebas_comando.sh` (10) | **En el teléfono** | El comando `autopublicador`: restaurar e importar sin tocar producción, copias cortadas que no reemplazan nada |
| Servidor, panel, respaldos y SRI (95) | PC y GitHub, antes de publicar | Incluye **paridad** con la app y la puerta: las reglas escritas en TypeScript y en Python dan lo mismo con los mismos casos |
| Contrato único | PC y GitHub | `contrato.json` (rutas, cabeceras, límites, versión): si la app, el servidor o la puerta se desfasan, no se publica |

`autopublicador revisar` repasa todo y repara lo que falte (es lo que muestra el GIF de arriba).

## Cómo está armado

```text
Teléfono Android (Termux, sin root)
  Termux:Boot ──► autopublicador iniciar ──┬─ wake-lock (la CPU no duerme)
                                           ├─ vigilante ─► servidor de la app      :8790  (y túnel a la puerta fija)
                                           ├─ vigilante ─► panel de administración :8799 ─► vuelve a encender SSH
                                           └─ sshd :8022 (solo llave)
  Resucitador (JobScheduler de Termux:API, cada 15 min): si Android cerró algo, lo enciende otra vez.
  Vigilante de la app: respaldo diario, puntos de restauración, copia visible y revisión de versión publicada.

PC u otro equipo ──(Tailscale, WireGuard)──► panel · app · ssh · scp · VNC por túnel
Celulares del equipo ──https──► dirección fija (Cloudflare) ──túnel de salida──► servidor de la app
```

Ningún servicio administrativo se publica en internet: solo Tailscale (y SSH por el Wi-Fi de casa como puerta de
rescate). Desde internet sin Tailscale solo se llega a la **app**, y por https de Cloudflare.

## Instalación paso a paso

**1. En el teléfono** instala desde **F-Droid** (no Play Store): Termux, Termux:API y Termux:Boot. Abre Termux:Boot una vez.
Instala Tailscale e inicia sesión.

**2. En Termux**, una sola línea:

```bash
curl -fsSL https://raw.githubusercontent.com/zeuspyEC/AutoPublicador/main/servidor-local/android/instalar.sh | bash
```

Instala todo, deja el arranque automático y **muestra una sola vez la contraseña del panel** (anótala).

**3. Ajustes de Android** (una vez): batería «Sin restricciones» para Termux, Termux:API, Termux:Boot y Tailscale;
en Tailscale, «VPN siempre activa»; en Samsung, sacarlos de «Aplicaciones en suspensión». Cargador conectado.

**4. En la PC** (Windows, con Tailscale en la misma cuenta): doble clic en
`servidor-local\conectar-telefono.bat`. Pide solo la contraseña del panel y hace el resto.

![Conectar la PC al teléfono en un paso](media/conector.gif)

## Uso diario

Nada que hacer: arranca solo, se vigila, se resucita, se respalda y se actualiza. Para mirar:

```text
Panel             http://<ip-tailscale-del-telefono>:8799
App               http://<ip-tailscale-del-telefono>:8790/AutoPublicador/
Enlace del equipo https://zeuspyec.github.io/AutoPublicador/catalogo/#clave=…   (lo da «autopublicador estado»)
Consola           ssh autopublicador
Revisar todo      ssh autopublicador "autopublicador revisar"
Archivos          scp archivo autopublicador:~/
Escritorio Kali   ssh autopublicador-escritorio   → visor VNC en localhost:5901
```

El **enlace del equipo** lleva la clave después del `#` (el navegador no la envía a ningún servidor): quien lo abre
queda conectado al catálogo compartido, sin configurar nada. Compártelo solo con quien debe editar.

Comandos en el teléfono: `estado · revisar · iniciar · detener · reiniciar · apagar-todo · registro -f · actualizar ·
revertir · respaldo · punto · puntos · restaurar ID [--placa X] · ensayo · exportar · importar · clave-nueva · ssh-iniciar ·
admin-clave · admin-usuario …`

## Qué lo mantiene encendido 24/7

1. **Wake-lock** de Termux: Android no duerme la CPU con la pantalla apagada.
2. **Vigilantes**: si el servidor o el panel caen, vuelven en segundos (medido en el teléfono real: ~10 s y ~6 s);
   si SSH cae, el vigilante del panel lo enciende otra vez (~45 s).
3. **Termux:Boot**: al encender el teléfono arranca todo sin abrir Termux.
4. **Resucitador**: tarea de Android cada 15 minutos que sobrevive a reinicios y a que Android cierre Termux; también
   revive el túnel de la dirección fija.
5. **Tailscale «siempre activa»**: el acceso remoto vuelve solo cuando vuelve la red.

Lo único que lo detiene: teléfono apagado o sin batería, sin internet (sigue funcionando en la red local), o
`autopublicador apagar-todo` / `detener` (apagado pedido a mano: el resucitador lo respeta hasta `iniciar`).

## Seguridad

- Panel con usuarios propios (scrypt), roles admin / lector, sesión con cookie HttpOnly + SameSite=Strict + CSRF,
  bloqueo tras intentos fallidos y auditoría de cada acción. Sin comandos libres: lista cerrada de acciones.
- SSH solo con llave; contraseñas desactivadas.
- **App y panel solo por Tailscale** (WireGuard): por el Wi-Fi de casa responden 403.
- Clave de la app con freno a intentos (429), fuera de registros, direcciones y copias visibles; en la terminal se tapa.
- La puerta fija reenvía con una marca **derivada** del secreto (filtrarla no permite registrar otro túnel) y frena a
  quien prueba secretos para registrarse. Rechaza el túnel directo sin esa marca.
- Ajustes leídos como datos (nunca se ejecutan), copias que se comprueban antes de reemplazar nada y restauraciones que
  guardan antes un punto de lo actual (se pueden deshacer).

## Migrar a otro servidor (sin tocar ningún teléfono)

1. En el servidor actual: `autopublicador exportar` (paquete con datos, fotos, clave, ajustes, usuarios y la dirección
   del negocio; cópialo por `scp`).
2. En el nuevo: instalar y `autopublicador importar PAQUETE --con-ajustes`. Al encender se registra en la dirección fija y
   **la app y todo el equipo lo siguen solos**.
3. En el anterior: `autopublicador apagar-todo` (se da de baja).

## Estado y documentación

- [`ESTADO.md`](ESTADO.md): qué está comprobado en el teléfono real, qué solo en la PC y qué falta.
- [`CONTEXTO.md`](CONTEXTO.md): arquitectura completa, ciclo de cambios, reglas, lecciones técnicas y bitácora.
- [`proyectos/`](proyectos/): proyectos alojados en el teléfono y la pauta para sumar otro.

## Dónde está el código

El código vive junto a su primer proyecto, en
[`AutoPublicador/servidor-local`](https://github.com/zeuspyEC/AutoPublicador/tree/main/servidor-local)
(`servidor.py`, `admin.py`, `respaldos.py`, `comun.py`, `admin_web/`, `android/`, `prueba_real.sh`,
`conectar-telefono.ps1`), porque el teléfono se actualiza desde ese repositorio. Siguiente paso de la hoja de ruta:
separar la plataforma (panel, comando, conector) en este repositorio para que cada proyecto alojado tenga su puerto,
vigilante, acciones y respaldo propios.
