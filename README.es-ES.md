# Junimo-MCP

[![CI](https://github.com/mlkgrnt/Junimo-MCP/actions/workflows/ci.yml/badge.svg)](https://github.com/mlkgrnt/Junimo-MCP/actions/workflows/ci.yml)

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [English](README.en-US.md) · **Español**

Un servidor MCP **escrito a mano en OCaml**: un par de manos trabajadoras para agentes de IA en *Stardew Valley* — **43 herramientas de intención** (incluida la lectura de la historia y el cierre de menús), desde labrar y cosechar hasta recoger objetos, comer, socializar y disfrutar de los festivales, con una ejecución fiable de principio a fin.

- **Capa de protocolo**: JSON-RPC 2.0 sobre stdio, implementado a mano (`initialize` / `tools/list` / `tools/call`), sin dependencias de frameworks MCP
- **Capa de control**: HTTP nativo con keep-alive (sockets de OCaml) → [JunimoBridge](https://github.com/mlkgrnt/junimo-bridge) (por defecto `http://localhost:7850`) → el personaje del juego; también compatible con [NagiBridge-Remix](https://github.com/pendel001/NagiBridge-Remix) (`7842`, apuntando `STARDEW_API_URL` allí)
- **Sin falsos éxitos**: si una herramienta informa de éxito, es que realmente ocurrió en el juego (tras un golpe de herramienta o un riego, **relee la casilla hasta que el efecto se ha aplicado de verdad** antes de contabilizarlo); la mayoría de los fallos no tienen efectos secundarios (los regalos fallidos se devuelven, comer fallido no consume nada), así que puedes reintentar sin miedo
- **Toma el camino rápido**: `go_to` cubre toda la ruta en una sola petición (los destinos fuera del mapa, en puertas/teletransportes o inalcanzables se rechazan antes de salir); `till`/`water` pasan automáticamente al lote con área cargada cuando la herramienta está mejorada
- **Dependencias mínimas**: la única biblioteca OCaml de terceros es yojson; **cero dependencias externas en ejecución** (HTTP por sockets nativos, sin necesidad de curl del sistema; `STARDEW_HTTP=curl` como respaldo)

## ¿Solo quieres usarlo, no desarrollarlo? Deja que un agente lo despliegue

```bash
git clone https://github.com/mlkgrnt/Junimo-MCP.git
```

Entrega el repositorio a tu cliente de IA (WorkBuddy / Claude Code / Cursor / cualquier agente capaz de leer archivos y ejecutar comandos) y dile:

> **«Lee AGENTS.md y deja Junimo-MCP desplegado y funcionando.»**

El agente seguirá la sección *Despliegue* de `AGENTS.md` y hará todo automáticamente:
**instalar SMAPI → instalar el mod ejecutor → desplegar el servidor → registrar el conector MCP → verificar que funciona.**

Solo necesitas dos cosas: ① un Windows con *Stardew Valley* instalado; ② un clic en **Trust** durante el registro y reiniciar el cliente. (Esa vía del plugin es solo para Windows por ahora — consulta [Plataformas compatibles](#plataformas-compatibles) para macOS / Linux.)

> **Los binarios ya compilados están en Releases**: descarga `junimo-mcp.exe` desde la [última versión](https://github.com/mlkgrnt/Junimo-MCP/releases/latest) (con su archivo de suma de verificación SHA-256) — no hace falta ningún entorno de desarrollo.
> ¿Prefieres hacerlo a mano? Consulta *Instalación manual*.

## Cómo se ve

```
┌────────────┐   stdio (JSON-RPC)   ┌──────────────────┐   HTTP localhost:7850   ┌──────────────────┐
│ Cliente MCP │ ◄──────────────────► │ junimo-mcp.exe  │ ◄─────────────────────► │  JunimoBridge    │ ──► Stardew Valley
│  (tu IA)    │   43 herramientas    │    (OCaml 5.5)   │  HTTP nativo (socket)   │    (SMAPI mod)   │
└────────────┘                       └──────────────────┘                         └──────────────────┘
```

Puntos destacados:

- **Tres disciplinas de fiabilidad**: validación en el lado del juego, puntuación ternaria por casilla (éxito / omisión idempotente / fallo con motivo) y relectura precisa — «nunca un falso éxito»;
- **Cuatro capas de pruebas**: pruebas unitarias + **prueba de humo mock de 114 aserciones** (sin necesidad del juego) + suites en vivo + prueba de estrés;
- **Respuestas en lenguaje natural**: las herramientas devuelven texto legible que el agente puede mostrar al usuario tal cual (por ahora, en chino).

## Requisitos previos

| Elemento | Versión / Notas |
|---|---|
| Juego | Stardew Valley **1.6.15** (probado en la versión de Steam) |
| SMAPI | **4.5.2** (o una versión 4.x compatible) |
| Mod ejecutor | **JunimoBridge v0.3.2** (descomprimir en `Mods/JunimoBridge/`, puerto **7850**) — o [NagiBridge-Remix](https://github.com/pendel001/NagiBridge-Remix) v0.9 (`Mods/NagiBridge/`, puerto 7842) |
| OCaml (solo para desarrollo / compilación) | **5.5.0** + dune 3.24 + yojson 3.0 (en Windows: opam + Cygwin gestionado; ver abajo) |

> **Se recomienda JunimoBridge**: es el repositorio hermano de este proyecto (también MIT, implementa solo los endpoints que realmente usamos y mantiene los payloads alineados con NagiBridge). Descarga `JunimoBridge.zip` de [Releases](https://github.com/mlkgrnt/junimo-bridge/releases/latest) y descomprímelo en `Mods/`. Ambos mods hablan los mismos payloads, así que `junimo-mcp.exe` no cambia: cuál se usa lo decide solo `STARDEW_API_URL`.
>
> ⚠️ **No instales dos mods de la familia NagiBridge (original / Remix) a la vez**: sus UniqueID son distintos (`Nagi.NagiBridge` frente a `pendel001.NagiBridge`) y se disputarían el puerto 7842. Al cambiar, saca la carpeta antigua `Mods/NagiBridge/` fuera de Mods.
>
> Nota de licencia: Remix es una modificación autorizada (PolyForm Noncommercial 1.0.0; gratuita para uso personal / no comercial). Este proyecto solo se comunica con ambos mods por HTTP y **no incluye código de ningún mod**.
> JunimoBridge escucha en **7850** y puede **convivir** con NagiBridge (7842) — verificado en local: ambos puertos a la escucha, 4 mods cargados, sin conflicto.

Inicia el juego ejecutando `StardewModdingAPI.exe` en la carpeta del juego (**no lo inicies desde Steam**, o los mods no se cargarán; el precio es que los logros de Steam quedan desactivados). Al cargar una partida, el mod ejecutor empieza a servir en su propio puerto (JunimoBridge = 7850).

## Instalación manual (4 pasos)

> Coincide con la sección *Despliegue* de `AGENTS.md`, que incluye la verificación detallada y la solución de problemas.

| Paso | Qué hacer | Notas |
|---|---|---|
| 1 · SMAPI | Instala el cargador de mods | Omítelo si `StardewModdingAPI.exe` ya existe en la carpeta del juego |
| 2 · Mod ejecutor | Instala JunimoBridge (o NagiBridge-Remix) | Descomprime en `<CARPETA DEL JUEGO>\Mods\`; JunimoBridge usa 7850 y Remix 7842 |
| 3 · Servidor | Descarga `junimo-mcp.exe` de [Releases](https://github.com/mlkgrnt/Junimo-MCP/releases/latest) y colócalo en un sitio fijo | Sin compilar; evita la unidad C: y las rutas con espacios |
| 4 · Registro | Escribe `~/.workbuddy/mcp.json` → Trust → reinicia | Formato abajo |

`~/.workbuddy/mcp.json`:

```json
{
  "mcpServers": {
    "junimo": {
      "command": "D:/junimo-mcp/junimo-mcp.exe"
    }
  }
}
```

> No hace falta `STARDEW_API_URL`: el valor por defecto ya es `http://localhost:7850`. Solo lo necesitas
> (`"env": { "STARDEW_API_URL": "http://localhost:7842" }`) si apuntas a NagiBridge.

**No surte efecto automáticamente**: en WorkBuddy abre *Gestión de conectores → Conectores personalizados (arriba a la derecha)*, pulsa **Trust** para `junimo` y reinicia WorkBuddy.

**¿Usas otro cliente? Los cuatro más populares tienen configuración lista para copiar y pegar** (detalles en `AGENTS.md`, *Paso 5 · Registrar en un cliente MCP*):

| Cliente | Ubicación de la configuración | Inicio rápido |
|---|---|---|
| WorkBuddy | `~/.workbuddy/mcp.json` | Pulsa Trust en la interfaz |
| Claude Code | `~/.claude.json` / `.mcp.json` del proyecto | `claude mcp add --transport stdio junimo -- "<EXE>"` |
| Codex | `~/.codex/config.toml` | `codex mcp add junimo -- "<EXE>"` |
| DeepSeek Harness | perfil de dsh (`dsh plugin add`) | Usa el plugin [dsh-junimo](https://github.com/mlkgrnt/dsh-junimo): un solo comando, exe incluido |

> **Usuarios de DeepSeek Harness**: no hace falta escribir un cordis patch a mano. [dsh-junimo](https://github.com/mlkgrnt/dsh-junimo) empaqueta las 43 herramientas de este proyecto como bundle de dsh. Incluye `junimo-mcp.exe`, un diagnóstico de despliegue (`junimo_doctor`), herramientas de ciclo de vida del juego (enfocar / iniciar / cargar partida), un skill incluido y el prompt de disciplina operativa.
>
> ```bash
> dsh plugin --profile web add github:mlkgrnt/dsh-junimo
> ```
>
> Reinicia dsh tras la instalación y ejecuta `junimo_doctor` para verificar toda la cadena.

## Comprobación rápida

```bash
# ¿Está vivo el puente? (el flag --noproxy '*' es obligatorio: evita el proxy del sistema)
curl -sS --noproxy '*' http://localhost:7850/status
# {"ok":true,"server":"JunimoBridge","version":"0.1.0",...,"worldReady":true,...}
```

> ⚠️ La dirección debe ser `http://localhost:7850`, **no `127.0.0.1`**: el HttpListener del mod solo registra el prefijo localhost, y 127.0.0.1 se rechaza con un 400 (comprobado en el juego real). En la línea de comandos, añade siempre `--noproxy '*'`.

## Lista de herramientas (41)

| Grupo | Herramienta | Descripción |
|---|---|---|
| Percepción | `get_state` | Estado completo (jugador / posición / hora / **clima** / inventario / menú) + resumen de estado |
| | `look` | Escanea un radio: cultivos (fase / regado / listo para cosechar), objetos, árboles y piedras, NPC |
| | `get_inventory` | Lista del inventario (la regadera incluye el agua restante) |
| Movimiento | `go_to` | Movimiento con búsqueda de ruta (**las distancias largas se dividen automáticamente en tramos**; rechaza el atajo recto que atraviesa muros; ≤1 casilla cuenta como llegada — algunas casillas de destino no son transitables y se detiene en una adyacente informando las coordenadas reales) `paceMs>0` camina de forma nativa (animación real, ~4 casillas/s; para grabar) |
| | `warp` | Teletransporte entre mapas (asíncrono; relee para confirmar dónde aterrizaste) |
| | `face` | Girar 0 arriba / 1 derecha / 2 abajo / 3 izquierda |
| Interacción | `swing_tool` | Usar la herramienta una vez (pasa por `/use`: validación del lado del juego e informa la casilla realmente afectada) |
| | `use_held` | Usar el objeto en mano (plantar / colocar) |
| | `interact` | Interactuar con la casilla de enfrente (= tecla de confirmación); devuelve la información de esa casilla |
| | `press_key` | Simular pulsaciones (confirm / cancel / números / direcciones…) |
| Interfaz | `menu_read` | Leer el menú / diálogo / tienda / botones actuales |
| | `story` | **Leer/avanzar la historia**: read la pantalla actual, next la siguiente, choose una respuesta (anade un clic real para que la eleccion se aplique), skip todo el evento |
| | `menu_close` | Cerrar el menu/cuadro de texto actual (hace falta para el SaveGameMenu tras dormir y el ShippingMenu nocturno) |
| | `menu_click` | Pulsar en el menú (índice de opción / nombre de botón / coordenadas) |
| Objetos | `select_item` | Seleccionar un objeto del inventario para llevarlo en mano |
| Tareas agrícolas | `till` | Labrar por lotes (movimiento en serpiente; idempotente: «ya labrado» se omite suavemente; se detiene por debajo del 15% de energía) |
| | `plant` | Plantar por lotes (la casilla debe estar labrada; «ya hay un cultivo» se omite suavemente) |
| | `water` | Escanea las casillas «plantadas y sin regar» y las riega una a una (rellena la regadera automáticamente) |
| | `harvest` | Cosechar cultivos maduros por lotes (instantáneo en el juego; van directos al inventario) |
| | `replant` | Cosecha y vuelve a sembrar la misma semilla en las casillas que quedaron vacías (los cultivos de rebrote no se arrancan) |
| | `daily_routine` | Rutina diaria en una llamada: cosechar / resiembra / regar / acariciar / enviar / dormir (elige con `steps`) |
| Cofres | `chest_scan` | Escanear todos los cofres del mapa actual (posición + contenido + ranura) |
| | `chest_take` | Sacar de un cofre (`name` o `slot`; `count` por defecto = todo; si no cabe se queda dentro y se informa) |
| | `chest_take_list` | Reunir una lista de varios cofres (solo cofres a ≤4 casillas, es decir, a tu alcance; los lejanos se listan en tooFar con coordenadas) |
| Comer | `eat` | Comer para recuperar energía / HP / obtener buffs (si das un nombre se selecciona solo; informa valores antes/después; un fallo no consume nada) |
| Social | `find_npc` | Encontrar a cualquier NPC (coincidencia difusa por nombre en chino o inglés; posición / orientación / si duerme / lo que dice) |
| | `friendship` | Consultar amistad (puntos / corazones / regalos enviados esta semana y hoy; los nombres en chino se resuelven automáticamente) |
| | `gift` | Regalar a un NPC (flujo real; informa el nivel de gusto y el cambio de amistad; el regalo se devuelve si se alcanza el límite o lo rechazan) |
| Festivales | `festival` | Información de festivales (hoy / mañana / el siguiente + estado en directo si hay uno activo) |
| | `festival_interact` | Interactuar con NPC en el recinto del festival (se posiciona y lo activa solo; solo durante un festival activo) |
| | `festival_answer` | Enviar una respuesta / rama del festival (índice `answer`) |
| Subsistencia | `sleep` | Dormir para pasar de día (**la única forma de guardar** — SDV solo guarda al dormir / cambiar de día); devuelve el estado del nuevo día |
| | `buy` | Compra remota (precio de venta ×2, va directo al inventario; id 472 = semillas de chirivía) |
| | `ship` | Vender en la caja de envíos (da `name` o `all=true`; herramientas / semillas / equipo se conservan; requiere estar en la granja) |
| | `chest_read` | Leer el contenido de un cofre (a cualquier distancia dentro del mismo mapa, sin abrirlo) |
| | `chest_store` | Guardar objetos del inventario en un cofre (las herramientas se conservan por defecto) |
| | `map_info` | Edificios / teletransportes / NPC / animales (para planificar rutas) |
| | `pause_time` | Congelar el reloj del juego (evita desmayos en tareas largas; recuerda reanudarlo) |
| | `resume_time` | Reanudar el reloj congelado |
| Pesca | `fishing` | Estado de la caña + zonas de agua cercanas (`radius>0` indica dónde plantarse y hacia dónde lanzar) |
| | `cast` | Lanzamiento con carga; `ms` controla la distancia, con un reintento automático |
| | `fish` | Captura automática. Resultado con `won` / `delivered` / `directCatch` — **solo cuenta `delivered`** |
| Minijuegos | `minigame` | `read` / `key` / `quit`; los nombres de tecla son teclas físicas literales |

Disciplina común de las tareas agrícolas: colocarse en `(tx, ty-1)` mirando hacia abajo → **teletransporte + relectura de verificación precisa** → `/use` (comprobar que la casilla devuelta == la esperada) → settle 0.55s; cada fallo se lista con su motivo — nunca se usa la herramienta a ciegas.

## Compilar desde el código fuente (desarrolladores)

Con un entorno opam estándar (Linux / macOS / Windows normal), usa directamente dune:

```bash
opam install yojson      # la única dependencia de terceros
dune build               # → _build/default/bin/main.exe
dune runtest             # pruebas unitarias
```

En la cadena de herramientas Cygwin gestionada (el entorno de desarrollo de este proyecto), usa el envoltorio `build.sh` — se encarga del bash Cygwin gestionado + `pi-env.sh` + `OCAMLPATH` y elimina siempre `_build/.lock` (un lock obsoleto provoca errores misteriosos):

```bash
bash build.sh build          # dune build → _build/default/bin/main.exe
bash build.sh runtest        # pruebas unitarias
bash build.sh release        # compila y copia a release/junimo-mcp.exe
bash build.sh exec -- ...    # pasa cualquier subcomando de dune
```

Las anécdotas de la cadena de herramientas (montaje, reescritura de argumentos de Cygwin, el lock, etc.) están en la skill complementaria «ocaml-windows-toolchain».

## Pruebas

| Suite | Comando | Descripción |
|---|---|---|
| Pruebas unitarias | `bash build.sh runtest` | Códec JSON-RPC, análisis / renderizado del estado, matemática de casillas en serpiente |
| Humo mock | `python test/mock_smoke.py` (levanta el mock solo) | Un NagiBridge falso (máquina de estados completa: mapa / movimiento / menús / validación / subsistencia / recogida / social / festivales), **114 aserciones** de flujo completo, **sin necesidad del juego** |
| En vivo, extremo a extremo | `python test/live_e2e.py` | Requiere el juego en marcha: labrar → plantar → regar + verificación cruzada por HTTP |
| En vivo, jornada completa | `python test/live_m4.py` | Requiere el juego en marcha: cargar partida → comprar semillas → 3×3 labrar / plantar / regar → madurar y cosechar → navegación por tramos |
| En vivo, subsistencia v2 | `python test/live_v2.py` | Requiere el juego en marcha: map / lectura-escritura de cofres / control del reloj / **dormir para cambiar de día (avanza un día y guarda)** |
| En vivo, vida v3 | `python test/live_v3.py` | Requiere el juego en marcha: clima / escaneo y extracción de cofres / comer / buscar NPC y regalar / festivales (cambios mínimos y reversibles) |
| En vivo, spot-check | `python test/live_swing.py` | Casos positivos / negativos de un único uso de herramienta |
| Prueba de estrés | `python test/live_soak.py [minutos]` | Lectura-escritura + movimiento continuos; informa de la tasa de errores y la recolección de subprocesos curl |

El mock y el juego real comparten la misma ruta de código (solo cambia `STARDEW_API_URL`), y la semántica de validación de `/use` del mock coincide palabra por palabra con la del mod real.

CI (GitHub Actions): **push / PR ejecuta Linux + Windows** (compilación + pruebas unitarias + humo mock);
**macOS se ejecuta una vez al día por programación**, y también al lanzarlo a mano y en los tags — los runners de macOS
del plan gratuito suelen hacer cola 10+ minutos, y eso dejaría colgada la única señal útil ("¿pasó este cambio?").

No es solo redundancia: es una **sonda de viabilidad multiplataforma**. `mock_smoke.py` no necesita el juego (levanta un NagiBridge falso), así que 157 aserciones en verde en las tres plataformas demuestran que la capa del núcleo no tiene dependencias de plataforma. Una matriz en verde **no** significa que el juego sea jugable fuera de Windows: de extremo a extremo se necesitan el mod ejecutor y el enfoque de ventana — JunimoBridge inyecta la entrada dentro del proceso (portable), pero `/focus` y la detección de primer plano usan Win32, mientras que `/press_key` y `/click_tile` de NagiBridge usan user32 directamente.

## Variables de entorno

| Variable | Por defecto | Descripción |
|---|---|---|
| `STARDEW_API_URL` | `http://localhost:7850` | Dirección del mod ejecutor (debe ser localhost): por defecto JunimoBridge; para NagiBridge usa `http://localhost:7842` |
| `STARDEW_HTTP` | `native` | Implementación HTTP: `native` (socket + keep-alive) / `curl` (respaldo) |
| `STARDEW_HTTP_TIMEOUT` | `30` | Tiempo de espera por petición HTTP (segundos; súbelo para endpoints por lotes) |
| `STARDEW_SETTLE` | adaptativo | Espera genérica de asentamiento: sin definir = adaptativo (400 ms, +150 al fallar / −50 tras 3 éxitos); `NNN` ms fijos; `fixed` = 550 ms clásico. El trabajo de campo (till/plant/water) ahora se regula por **verificación del efecto** e ignora esta opción |
| `STARDEW_AUTO_MENU` | `1` | Cierra automáticamente los diálogos *sin opciones* (saludos de PNJ / cuadros informativos) antes de actuar; `=0` lo desactiva |
| `STARDEW_AUTO_EVENT` | sin definir | `=1` hace que los eventos con guion se `skip` automáticamente; **desactivado por defecto** |
| `STARDEW_WALK` | `walk` | Implementación de `go_to`: `walk` (por defecto — una petición para toda la ruta, con validación previa) / `move` (relé segmentado clásico, para diagnóstico) |
| `STARDEW_AREA` | `auto` | Si `till`/`water` usan el endpoint de área cargada del mod: `auto` (se activa al **mejorar la herramienta**) / `force` / `off` |
| `STARDEW_AREA_MIN` | `4` | Número mínimo de casillas afectadas para el lote |
| `STARDEW_AREA_TIMEOUT` | `90` | Límite de espera por llamada al endpoint de lote (segundos) |
| `STARDEW_TIMEOUT` | `30` | Tiempo de espera total de sondeo (segundos) |
| `STARDEW_CURL` | autodetectado | Sobrescribe la ruta de curl.exe (solo con `STARDEW_HTTP=curl`) |
| `STARDEW_NO_STRIP` | sin definir | `=1` desactiva el resumen final de estado |
| `STARDEW_LOG` | `warn` | Nivel de log en stderr (debug / info / warn) |

## Plataformas compatibles

| Plataforma | Artefacto | Estado |
|---|---|---|
| Windows x86_64 | `junimo-mcp.exe` | Plataforma principal de desarrollo; completo de extremo a extremo |
| Linux x86_64 | `junimo-mcp-linux-x86_64` | Compilado en ubuntu-22.04 (glibc 2.35); supera las 157 aserciones sin juego antes de publicarse |
| macOS arm64 | `junimo-mcp-macos-arm64` | Compilado en Apple Silicon; supera las mismas aserciones. Sin artefacto para Mac Intel — ejecuta `dune build` |

Cada artefacto incluye un `.sha256` (`<hash>` + dos espacios + nombre de archivo):

```
https://github.com/mlkgrnt/Junimo-MCP/releases/latest/download/junimo-mcp-linux-x86_64
https://github.com/mlkgrnt/Junimo-MCP/releases/latest/download/junimo-mcp-macos-arm64
```

Los produce el flujo [Release binaries](https://github.com/mlkgrnt/Junimo-MCP/actions/workflows/release-binaries.yml). El detalle importante: **cada plataforma ejecuta la suite mock antes de preparar su artefacto**, y el mock impulsa exactamente el archivo que se sube — así que el binario que superó las aserciones es el binario publicado, no «otra versión que compila en algún sitio».

**El alcance, sin ambigüedad.** Lo portable es el **núcleo** (este servidor OCaml). Se comunica por HTTP con el mod ejecutor dentro del juego, y el `/press_key` y `/click_tile` de ese mod llaman a `keybd_event` / `mouse_event` de Windows, sin implementación en macOS ni Linux: esos dos endpoints fallarán. El resto no depende de la plataforma: lectura de estado, movimiento, tareas agrícolas y acceso a menús usan llamadas en proceso, igual que `/click` con un menú abierto o con `no_mouse`.

En resumen: **en macOS y Linux el servidor se compila y funciona directamente; un par de endpoints requieren adaptar el mod.** Para una integración lista para usar en Windows, emplea [dsh-junimo](https://github.com/mlkgrnt/dsh-junimo).

## Limitaciones conocidas

- **`fish` devuelve tres indicadores**: `won` = se ganó el minijuego, `delivered` = el objeto entró realmente al inventario, `directCatch` = chatarra entregada sin minijuego. No confundas `progressPeak=1` con una captura. **Que salga chatarra es comportamiento del juego** (el `getFish` del estanque), no un fallo.

- **Capturas / vídeo no disponibles**: GDI no captura el fotograma OpenGL en esta máquina — la verificación se apoya en lecturas de la API del juego (más precisas, además).
- **Movimiento de larga distancia**: el BFS del mod tiene un tope de 500 pasos; `go_to` lo sortea con tramos integrados (≤10 casillas por tramo). Para cruzar mapas usa `warp`.
- **Poner nombre a una mascota (NamingMenu) es un punto ciego del mod**: `/menu` no expone ni su caja de texto ni sus botones. La salida de las herramientas te dice que hacer: `menu_click {"x":800,"y":352}` acepta el nombre por defecto (verificado en 16:9), `press_key cancel` retrocede.
- **Sesiones largas sin supervisión**: llama antes a `pause_time` para congelar el reloj (unos 12 minutos reales llevan el día del juego a las 2:00 y el personaje se desmaya, con una pérdida medida del 10% del oro); al terminar, `resume_time`.
- **Compra remota**: el endpoint `/buy` del mod cobra ×2 el precio de venta (es un endpoint de conveniencia / depuración, sin interfaz de tienda).
- **Sin «tiempo de mañana»**: solo hay clima del día actual (la línea de clima de `get_state`); «¿hoy / mañana es festival?» lo calcula un calendario integrado.
- **Llegar al festival es cosa tuya**: la familia `festival` cubre la información y la interacción en el recinto; ve al recinto por la entrada normal del juego — no uses `warp` a un mapa de festival (la escena no se activará).
- Antes de cosechar / recoger, comprueba el espacio libre con `get_inventory` (si el inventario está lleno, los objetos caen al suelo).
- **El progreso solo se guarda con `sleep`**: si cierras el juego sin dormir, las acciones del día se pierden — haz que el agente use `sleep` al final de cada sesión.

## Documentación

| Documento | Para quién | Contenido |
|---|---|---|
| `AGENTS.md` *(chino simplificado)* | **Agentes de IA** | Despliegue + diez reglas de hierro + referencia de 43 herramientas + disciplina de desarrollo |
| `README.md` / `README.zh-Hant.md` / `README.en-US.md` / `README.es-ES.md` | Humanos | Chino simplificado (zh-Hans, predeterminado) / Chino tradicional / Inglés / Español (este archivo) |
| [dsh-junimo](https://github.com/mlkgrnt/dsh-junimo) | Usuarios de DeepSeek Harness | Plugin para dsh: exe incluido, instalación con un comando, diagnóstico de despliegue y herramientas de ciclo de vida |
| `test/` | Desarrolladores | Suite de pruebas de cuatro capas |

## Licencia y créditos

El código de este proyecto es de código abierto bajo licencia **MIT** — ver [LICENSE](./LICENSE).

- Mod ejecutor (recomendado): [JunimoBridge](https://github.com/mlkgrnt/junimo-bridge) (MIT, repositorio hermano de este proyecto) — implementa solo los endpoints que usamos y mantiene los payloads alineados con NagiBridge
- Mod ejecutor (compatible): [NagiBridge-Remix](https://github.com/pendel001/NagiBridge-Remix) de pendel001 (PolyForm Noncommercial 1.0.0; gratuito para uso personal / no comercial). Este proyecto solo se comunica con ambos por HTTP y no incluye código de ningún mod.
- Upstream original: [NagiBridge](https://github.com/anqinou-art/NagiBridge) (MIT)
- Filosofía de la capa de control y semántica de endpoints: el autor original de NagiBridge (disciplina de postura y tiempos en `farm_row.py` / `water_crops.py`)
- El diseño del resumen de estado (state strip) está inspirado en NagiBridge-Remix

---

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)