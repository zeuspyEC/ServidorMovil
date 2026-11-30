# ServidorMovil

Un **teléfono Android viejo convertido en servidor 24/7**, administrable desde cualquier lugar: panel web, consola SSH,
copia de archivos y escritorio Linux, todo por una VPN cifrada (Tailscale) y sin abrir puertos en el router.

Hoy aloja el servidor de [AutoPublicador](https://github.com/zeuspyEC/AutoPublicador) (consultas oficiales de placas,
catálogo con fotos y cambios en tiempo real) y está pensado para sumar más proyectos.

![Conectar la PC al teléfono en un paso](media/conector.gif)

```text
App y equipo ──https──► dirección fija del negocio (Cloudflare) ──túnel de salida──► servidor (teléfono hoy, otro mañana)
Tus equipos ──Tailscale (WireGuard)──► panel y SSH (nunca en internet)
```

## Qué tiene

| | |
|---|---|
| **Servidor de la app** | Python + aiohttp en Termux, con vigilante que lo reinicia si cae o deja de responder. |
| **Panel de administración** | Estado del teléfono (batería, memoria, carga, tiempo encendido), procesos, registros en vivo, acciones, configuración con historial y reversión, respaldos, usuarios y auditoría. |
| **Consola SSH** | Solo con llave, por Tailscale. Las llaves se autorizan o quitan desde el panel. |
| **Conector de la PC** | Un doble clic: busca el teléfono, actualiza si hace falta, crea la llave, activa SSH y deja listo `ssh autopublicador`. |
| **Respaldos** | Diarios y en caliente (SQLite WAL) a la memoria del teléfono, con restauración verificada. |
| **Actualización** | Un botón o un comando: respaldo previo, código nuevo y, si algo falla, vuelve solo a la versión anterior. |
| **Escritorio Kali** | VNC por túnel SSH (opcional). |

## Cómo está armado

```text
Teléfono Android (Termux, sin root)
  Termux:Boot ──► autopublicador iniciar ──┬─ wake-lock (la CPU no duerme)
                                           ├─ vigilante ─► servidor de la app   :8790
                                           ├─ vigilante ─► panel de administración :8799 ─► vuelve a encender SSH
                                           └─ sshd :8022 (solo llave)
  Resucitador (JobScheduler de Termux:API, cada 15 min): si Android cerró algo, lo enciende otra vez.

PC u otro equipo ──(Tailscale, WireGuard)──► panel · app · ssh · scp · VNC por túnel
```

Ningún servicio administrativo se publica en internet: solo red local y Tailscale. Si se quiere, la **app** (nunca el
panel) puede abrirse a internet con un túnel https de Cloudflare.

## Instalación paso a paso

**1. En el teléfono** instala desde **F-Droid** (no Play Store): Termux, Termux:API y Termux:Boot. Abre Termux:Boot una vez.
Instala Tailscale e inicia sesión.

**2. En Termux**, una sola línea:

```bash
curl -fsSL https://raw.githubusercontent.com/zeuspyEC/AutoPublicador/main/servidor-local/android/instalar.sh | bash
```

Instala todo, deja el arranque automático y **muestra una sola vez la contraseña del panel** (anótala).

**3. Ajustes de Android** (una vez): batería «Sin restricciones» para Termux, Termux:API, Termux:Boot y Tailscale;
en Tailscale, «VPN siempre activa»; en Samsung, sacarlos de «Aplicaciones en suspensión».

**4. En la PC** (Windows, con Tailscale en la misma cuenta): doble clic en
`servidor-local\conectar-telefono.bat`. Pide solo la contraseña del panel y hace el resto (ver el GIF de arriba).

## Uso diario

```text
Panel             http://<ip-tailscale-del-telefono>:8799
App               http://<ip-tailscale-del-telefono>:8790/AutoPublicador/
Enlace del equipo http://<ip-tailscale-del-telefono>:8790/AutoPublicador/catalogo/#clave=…   (lo da «autopublicador estado»)
Consola           ssh autopublicador
Un comando        ssh autopublicador "autopublicador estado"
Archivos          scp archivo autopublicador:~/
Escritorio Kali   ssh autopublicador-escritorio   → visor VNC en localhost:5901
```

El **enlace del equipo** lleva la clave después del `#` (el navegador no la envía al servidor): quien lo abre queda
conectado al catálogo compartido en tiempo real, sin configurar nada. Compártelo solo con quien debe editar.

Comandos en el teléfono: `autopublicador estado · iniciar · reiniciar · apagar-todo · registro -f · actualizar ·
revertir · respaldo · verificar · ssh-iniciar · admin-clave · admin-usuario …`

## Qué lo mantiene encendido 24/7

1. **Wake-lock** de Termux: Android no duerme la CPU con la pantalla apagada.
2. **Vigilantes**: si el servidor o el panel caen, vuelven en segundos (medido en el teléfono real: ~10 s y ~6 s);
   si SSH cae, el vigilante del panel lo enciende otra vez (~45 s).
3. **Termux:Boot**: al encender el teléfono arranca todo sin abrir Termux.
4. **Resucitador**: tarea de Android cada 15 minutos que sobrevive a reinicios y a que Android cierre Termux.
5. **Tailscale «siempre activa»**: el acceso remoto vuelve solo cuando vuelve la red.

Lo único que lo detiene: teléfono apagado o sin batería, sin internet (sigue funcionando en la red local), o
`autopublicador apagar-todo` (apagado pedido a mano: el resucitador lo respeta hasta `autopublicador iniciar`).

## Seguridad

- Panel con usuarios propios (scrypt), roles admin / lector, sesión con cookie HttpOnly + SameSite=Strict + CSRF,
  bloqueo tras intentos fallidos y auditoría de cada acción.
- Sin comandos libres en el panel: lista cerrada de acciones, una a la vez y con tiempo máximo.
- SSH solo con llave; contraseñas desactivadas.
- **App y panel solo por Tailscale** (cifrado WireGuard): por el Wi-Fi de casa responden 403. SSH (cifrado, solo llave)
  queda como puerta de rescate en casa.
- Clave de la app con freno a intentos (429), fuera de registros y direcciones; respaldos en carpeta privada.
- Desde internet sin Tailscale, solo la app y por https de Cloudflare (la IP de casa queda oculta). El panel nunca.

## Estado y documentación

- [`ESTADO.md`](ESTADO.md): qué está comprobado en el teléfono real, qué solo en simulación y qué falta.
- [`CONTEXTO.md`](CONTEXTO.md): arquitectura completa, ciclo de cambios, reglas y lecciones técnicas (para personas e IA).
- [`proyectos/`](proyectos/): proyectos alojados en el teléfono y la pauta para sumar otro.

## Dónde está el código

El código vive hoy junto a su primer proyecto, en
[`AutoPublicador/servidor-local`](https://github.com/zeuspyEC/AutoPublicador/tree/main/servidor-local)
(`admin.py`, `admin_web/`, `android/`, `conectar-telefono.ps1`), porque el teléfono se actualiza desde ese repositorio.
Siguiente paso de la hoja de ruta: separar la plataforma (panel, comando, conector) en este repositorio para que cada
proyecto alojado tenga su puerto, vigilante, acciones y respaldo propios.

## Migrar a otro servidor (sin tocar ningún teléfono)

1. En el servidor actual: `autopublicador exportar` (paquete con datos, fotos, clave, ajustes, usuarios y la dirección
   del negocio; cópialo por `scp`).
2. En el nuevo: instalar y `autopublicador importar PAQUETE --con-ajustes`. Al encender se registra en la dirección fija y
   **la app y todo el equipo lo siguen solos**.
3. En el anterior: `autopublicador apagar-todo` (se da de baja).

## Uso diario

Nada que hacer: arranca solo, se vigila y se resucita. `autopublicador estado` muestra cómo está y `autopublicador
revisar` revisa todo y repara lo que falte. El PC no hace falta: solo se usa para editar y publicar.
