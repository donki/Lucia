# sOC Lucia

> Hasta la versión 2026.9.20.3 se llamó **sOC AI Chat**; los datos se trasladan solos al primer arranque.

IA privada para Windows: un modelo de lenguaje que se ejecuta en tu PC y con el que hablas desde
una ventana de chat. Nada de lo que escribes sale del ordenador. Con una **puerta local para
editores de código**, VS Code (u otro cliente compatible con la API de OpenAI) puede programar con
esa misma IA.

## Dónde conseguirla

- **Releases de GitHub** (EXE autocontenido, MSIX y la extensión de VS Code): https://github.com/donki/Lucia/releases
- No está en la Microsoft Store.

## Qué hace

- **Chat con una IA local.** El motor es `llama-server` de [llama.cpp](https://github.com/ggml-org/llama.cpp)
  (MIT), que la aplicación descarga la primera vez de sus releases oficiales, comprueba (SHA-256) y
  arranca como proceso hijo en `127.0.0.1` y un puerto libre. Con GPU NVIDIA usa la versión CUDA
  (y si no arranca, cae a Vulkan); en cualquier otra x64, Vulkan; en Windows ARM, CPU.
- **Elegir la IA.** Un catálogo corto de modelos con licencia abierta (GGUF publicados en Hugging
  Face). La aplicación **analiza el PC** (procesador, RAM, gráfica y su memoria de vídeo): solo se
  enseñan los que caben, llevan **★ los óptimos** (caben enteros en la gráfica, o son ligeros para
  el procesador), se avisa de los que irán lentos y se recomienda el mayor de los óptimos. La
  **descarga sigue en segundo plano** con Ajustes cerrado (**varias a la vez**, cada una con su barra y su cancelar) y **se retoma** donde iba si se cierra la
  aplicación a medias. Un **buscador de Hugging Face** encuentra más IA (repositorios GGUF), las pesa y
  las valora para este PC con el mismo criterio. Las IA **instaladas se pueden poner en uso o borrar**. También se puede **importar un GGUF** que ya tengas (se usa donde está, sin
  copiarlo). Cada modelo muestra su licencia antes de descargarse. La **carpeta de los modelos** se
  puede cambiar de sitio (otro disco): al cambiarla se mueven los que ya hay y el activo se apunta
  a su nueva ruta.
- **Conversaciones** guardadas en el PC (`%LOCALAPPDATA%\sOCLucia\threads`), con renombrar y
  borrar en cada fila; al abrir se empieza una nueva. La pregunta sale al momento y la respuesta
  espera con un indicador que dice por dónde va («Cargando la IA…», «Lucia está pensando…»,
  «Razonando…»); la ventana no se bloquea nunca: motor, documentos, adjuntos, streaming y
  herramientas van fuera del hilo de la interfaz. Respuestas en streaming, Markdown (títulos,
  listas anidadas, numeradas y de tareas, negrita, cursiva, tachado, citas, tablas, reglas y bloques de
  código con botón de copiar), **enlaces clicables**: las direcciones web y las rutas de ficheros y
  carpetas que existen en el PC (también con espacios, entre comillas, en código o con `:línea`) se
  abren con un clic; la consigna pide a la IA rutas completas. Botón de parar; cada pregunta se puede
  copiar, editar y reenviar. Encima del redactor, el modo (Preguntas/Agente) y la IA en uso, que se
  cambia entre las instaladas sin pasar por Ajustes.
- **Adjuntos**: ficheros de texto, código, .docx o PDF (van dentro de la pregunta) e **imágenes** (botón 📎,
  arrastrar o Ctrl+V). Las imágenes las entiende la IA si tiene **visión**: a las del catálogo que la
  tienen (Gemma 4, Qwen3.5, Ministral 3, Qwen3.8) se les descarga su parte de visión (`mmproj`) al
  adjuntar la primera imagen y el motor arranca con `--mmproj`.
- **Imágenes generadas**: «dibuja…» y la IA genera la imagen en el PC con `stable-diffusion.cpp`
  (`Engine/ImageEngine.cs`, versión fijada con SHA como llama.cpp) y Stable Diffusion 1.5 (GGUF); sale
  en la conversación con abrir y guardar como. Mientras se genera se para llama-server (no caben las
  dos en la gráfica); si la gráfica no puede, CPU. Ajustes › Imágenes instala o quita el motor y el modelo.
- **Respuestas y contexto** (Ajustes): tokens máximos por respuesta (256–32 768, por defecto 2048; el
  triple con «Pensar») y contexto **automático por defecto** (Lucia elige lo más grande que cabe rápido en
  la gráfica, dentro de los límites de la IA; se puede poner a mano, acotado por ese rango). El tope del
  contexto sale de la cabecera del GGUF (contexto de entrenamiento y cache por token, `Engine/GgufInfo.cs`)
  y de la memoria de la gráfica (`Engine/TokenLimits.cs`); cambiarlo reinicia el motor en la siguiente
  pregunta. La puerta de editores usa el máximo de Ajustes si el cliente no trae el suyo y, si lo trae,
  lo respeta recortado al contexto.
- **Registros de diagnóstico** (`logs\diagnostics.log`, rota a 1 MB y guarda 4): tiempos de cada
  pregunta, del motor y de la puerta, errores y las **congelaciones** que detecta un vigilante del hilo
  de la interfaz (`Services/UiWatchdog.cs`: más de 2 s sin responder, con la fase y la operación en
  curso) y también la ventana **bloqueada por un diálogo que no se ve** (la principal visible pero
  desactivada sin nada a la vista: lo apunta y vuelve a enseñar el diálogo), y cada ventana que se abre
  y se cierra. Los diálogos no se minimizan por su cuenta (sin botón en la barra de tareas
  desaparecían y la ventana parecía congelada). Sin texto de las conversaciones ni datos personales. Ajustes › Diagnóstico: «Copiar
  registros» (zip al portapapeles) y «Carpeta de registros».
- **Instrucciones fijas** (el «system prompt»), la casilla **Pensar** en el chat para dejar que el
  modelo razone antes de responder (el razonamiento sale plegado), tamaño de letra, español/inglés,
  tema claro/oscuro siguiendo a Windows. Una sola instancia: volver a ejecutarla trae la abierta.
- **Herramientas con permisos.** La IA puede usar el PC: **órdenes de PowerShell**,
  **leer/listar/buscar ficheros**, **escribir ficheros**, **buscar y leer en internet** (ajuste
  «acceder a internet», marcado por defecto), **portapapeles** y **abrir cosas**, más los datos del
  PC. En Ajustes › Permisos cada recurso se pone en **Preguntar, Siempre o Nunca**; cada acción se
  muestra con su motivo y se aprueba (una vez, en la conversación o siempre). En **modo preguntas**
  las usa solo si la pregunta lo pide; en **modo agente** resuelve la tarea paso a paso. Registro en
  `logs\actions.log`. El modo agente tiene **freno** (`Agent/ToolLoopGuard.cs`): un máximo de acciones
  por respuesta (Ajustes › Modo trabajo) y nunca repite una acción idéntica que ya falló; tras dos
  repeticiones o tres fallos seguidos para y lo explica. Reconoce un **programa de ventana** por su
  cabecera PE (`Agent/ProgramInfo.cs`) y avisa de que leer sus bytes no da salida, para que la IA no
  insista. Nada de esto cambia los permisos: `run_command` sigue pidiéndolos.
- **Tus documentos.** Una carpeta (`Documentos\Lucia` por defecto) con texto, Markdown, CSV, JSON,
  código, HTML, .docx o **PDF** (texto extraído con PdfPig; un PDF escaneado sin capa de texto se avisa como tal) que la IA tiene en cuenta: con cada pregunta recibe los pasajes que encajan y
  puede listarlos y leerlos; también **genera documentos** ahí (.md, .txt, .html, .csv, **.docx**).
- **Memoria sobre ti.** Frases que la IA guarda cuando le cuentas algo duradero; en Ajustes se ven
  y se borran (o se apaga). Solo en este PC.
- **Tareas programadas.** «Cada mañana a las 9…», «el viernes a las 18:00…», «cada 30 minutos…»: la
  IA las programa y se ejecutan solas como conversaciones ⏰ mientras la aplicación esté abierta
  (también en la bandeja). Desatendidas solo usan los recursos en «Siempre».
- **Bandeja y arranque**: al minimizar se queda en el área de notificación (ajustable) y puede
  **arrancar con Windows** escondida (`--tray`).
- **Editores de código (VS Code).** En Ajustes, una puerta `http://127.0.0.1:41417/v1` compatible
  con la API de OpenAI, protegida con un token y solo en loopback, que reenvía al motor
  (`/v1/models`, `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, con streaming; la
  primera petición arranca la IA). Sin indicación del cliente, el «pensamiento» del modelo va
  apagado, para que no se gaste la respuesta razonando. La extensión **sOC Lucia Code**
  (`vscode/`, `.vsix` en cada release) añade a VS Code un chat en la **barra de actividad** (icono
  propio) con lo del chat de escritorio: conversaciones guardadas, Preguntas/Agente, «Pensar»,
  adjuntos (fichero, selección, imágenes pegadas), parar, copiar/editar/reenviar, y en cada bloque de
  código copiar, insertar y guardar. En modo agente **ve y cambia el workspace** (lista, lee y busca
  ficheros, mira el editor activo; escribir un fichero o ejecutar una orden pide confirmación),
  acciones sobre la selección (preguntar, explicar, mejorar, tests) y un proveedor de modelo para el
  *Manage models…* de Copilot Chat, **con herramientas** (sirve en el modo agente de Copilot) e
  **imágenes** cuando la IA cargada tiene visión (la puerta lo dice en `/v1/models › capabilities`). Continue, Cline y similares funcionan con la misma dirección y
  token. Detalles en [vscode/README.md](vscode/README.md).

## Enseñar a Lucia (fine-tuning guiado)

Ajustes › **Enseñar a Lucia…** abre un asistente de cinco pasos para hacer fine-tuning sin saber de
fine-tuning. Todo se hace en el PC; el resultado es un **adaptador LoRA** pequeño (decenas de MB) que
llama-server pone encima de la IA con `--lora` y que se activa, desactiva o borra desde Ajustes.

1. **La IA**: se elige una de las instaladas. Lucia busca en Hugging Face su modelo original en
   safetensors (`cardData.base_model` del repositorio GGUF) y dice si cabe para entrenar en la gráfica
   (QLoRA en 4 bits: ~0,6 bytes por parámetro + ~1,2 GB). En una RTX 3050 Ti de 4 GB caben de sobra
   hasta ~2B; un 4B va justo.
2. **Ejemplos**: de las conversaciones guardadas (una respuesta de texto = un ejemplo, sin herramientas
   ni razonamiento), de un fichero (CSV `pregunta;respuesta` o JSONL en los formatos `messages`,
   `conversations`/ShareGPT, `prompt`/`completion`, `instruction`/`output`/Alpaca, `question`/`answer`)
   o escritos a mano; plantilla CSV para rellenar. Se revisan al momento (vacíos, repetidos, demasiado
   largos) y no se sigue con menos de 10.
3. **Cómo**: Rápido / Equilibrado / A fondo (pasadas, rango del LoRA, ritmo de aprendizaje) con el
   tiempo estimado y lo que se va a descargar.
4. **Entrenar**: la primera vez monta un entorno aislado en `finetune\` con **uv** (Python propio,
   PyTorch con CUDA o CPU, Transformers, PEFT, bitsandbytes; versiones fijadas en
   `FineTune/FineTunePin.cs`) y los convertidores de llama.cpp de la misma versión que el motor; baja el
   modelo original; para la IA del chat (la gráfica no da para las dos) y entrena con progreso, pérdida
   y tiempo restante. Se puede parar (no se guarda nada).
5. **Listo**: el adaptador queda en uso con esa IA; «Probarlo» abre una conversación nueva.

**Modelos que no son GGUF**: en el buscador, *Formato › GGUF y convertibles* enseña también modelos de
texto en safetensors; el botón de convertir los baja, los pasa a GGUF con `convert_hf_to_gguf.py` y los
comprime a Q4_K_M con el `llama-quantize` del motor. El buscador filtra además por **tipo** (texto,
imagen a texto, texto a imagen, voz…), **tamaño máximo** en parámetros, **licencia comercial** y orden.

Probado de punta a punta el 2026-10-22 en la RTX 3050 Ti (4 GB) con Qwen3.5 0.8B: entorno instalado
desde cero, 12 ejemplos y el adaptador cargado por llama-server respondiendo lo enseñado. El script es
`FineTune/lucia_train.py` (va dentro del exe); su salida va a `logs\finetune.log`. Para probar sin
ratón (Debug): `sOCLucia.exe --teach --teach-run ejemplos.csv` con `SOC_LUCIA_ROOT` en un arenero.

## Extensiones: MCP y autoampliación

Ajustes › **Extensiones (MCP)** conecta Lucia a servidores **MCP (Model Context Protocol)** —el estándar
abierto que usan Claude Desktop y VS Code— para ampliar el modo agente con herramientas externas (web,
ficheros, bases de datos, APIs). Se añade un servidor con su orden (`uvx mcp-server-fetch`,
`npx -y @modelcontextprotocol/server-filesystem <carpeta>`); Lucia lo arranca como proceso hijo
(`Mcp/McpClient.cs`, JSON-RPC 2.0 por stdio), descubre sus herramientas (`tools/list`) y las envuelve
como herramientas normales (`Mcp/McpManager.cs`, nombre `mcp__servidor__herramienta`, recurso
`Resource.Mcp`), así que pasan por el mismo permiso, registro (`logs\mcp.log`) y burbuja. Los servidores
se instalan solos con npx/uvx la primera vez. La propia IA puede **añadir un servidor** (`add_mcp_server`)
o **instalar un modelo** (`install_model`) en modo agente, con permiso del usuario.

## MLflow (opcional, apagado por defecto)

Ajustes › MLflow manda cada interacción a un servidor MLflow (dirección, experimento —se crea si no
existe— y usuario/contraseña o token, cifrados con DPAPI; botón «Probar la conexión»). Todo en segundo
plano (`Services/Mlflow/`): cola acotada, reintentos con espera creciente y un solo aviso en el registro
local si el servidor no responde; nunca en el hilo de la interfaz.

- **Trazas de GenAI** (pestaña *Traces* del experimento), una por pregunta del chat o petición de un
  editor: raíz `CHAT_MODEL` (modelo, temperatura, tope de tokens, contexto, tiempo al primer token,
  tokens de entrada/salida en `mlflow.chat.tokenUsage`, tokens/s, modo) e hijos `TASK` (el motor),
  `RETRIEVER` (nombres de los documentos), `LLM` (cada llamada al modelo) y `TOOL` (cada herramienta);
  estado OK/ERROR con el mensaje y las cancelaciones marcadas (`lucia.outcome = cancelled`). Agrupación
  por `session.id` (id aleatorio de la conversación) y `user.id` (id aleatorio de la instalación).
  Las congelaciones de la ventana van como traza propia. Se mandan en **OTLP/HTTP protobuf** a
  `/v1/traces` con `x-mlflow-experiment-id` (MLflow **3.6.0** o posterior; la 3.6 solo acepta protobuf),
  escrito a mano en `Otlp.cs`, sin dependencias.
- **Complemento**: una ejecución (run) por sesión y configuración con los parámetros del motor, métricas
  por pregunta y `events.log` (el registro de diagnóstico) por el proxy de artefactos si el servidor lo
  tiene. Con MLflow 2.x (o anterior a 3.6), sin trazas: las preguntas van solo como métricas de la
  ejecución; «Probar la conexión» lo dice, según `GET /version`.
- **El texto** de preguntas, respuestas, documentos y herramientas solo sale con la casilla «Enviar
  también el texto» (apagada y con aviso). Ver [PRIVACY.md](PRIVACY.md).
- **Probado contra**: MLflow **3.17.2** (servidor local `mlflow server`, sin autenticación, 2026-10-21): trazas con sus tipos y padres, sesión y usuario, uso de tokens, entradas y salidas con y sin texto, la ejecución con `events.log`; MLflow 2.x, 3.6 a 3.16 y la autenticación, contra el servidor de mentira de las pruebas.
- **Probarlo contra un MLflow propio**: `mlflow server --host 127.0.0.1 --port 5055`; en Lucia, Ajustes ›
  MLflow, dirección `http://127.0.0.1:5055`, «Probar la conexión», activar y preguntar algo; en la web de
  MLflow, experimento «sOC Lucia» › *Traces*. Sin la interfaz: `LUCIA_MLFLOW_URI=http://127.0.0.1:5055
  dotnet test Lucia.Tests --filter MlflowRealServer` (y `LUCIA_MLFLOW_TEXT=1` para mandar texto).

## Privacidad

Las conversaciones y la IA se quedan en el PC. La red se usa solo para descargar el motor y el
modelo que elijas (y, al enseñarle o convertir un modelo, las herramientas de entrenamiento y el modelo original), y solo cuando lo pides (y, si lo activas, para MLflow: ver [PRIVACY.md](PRIVACY.md)). Sin cuenta, sin anuncios, sin rastreadores ni analítica.
La puerta para editores escucha únicamente en `127.0.0.1` y rechaza (`401`) cualquier petición sin
el token que se muestra en Ajustes.

## Estructura

- `App.xaml`: sistema visual sOCratic (paleta índigo, tarjetas, botones con icono); `Services/ThemeManager.cs` sigue al tema de Windows.
- `MainWindow`: conversaciones y chat. `SettingsWindow`: la IA (catálogo, importar), instrucciones, razonamiento, letra, puerta de editores, idioma, diagnóstico. `AboutWindow`: la «Acerca de» del catálogo. `PromptWindow`: los diálogos pequeños.
- `Engine/`: `EnginePin` (versión fijada de llama.cpp y sus SHA), `EngineHost` (descarga, arranque, salud, parada; `--mmproj` si el modelo tiene visión), `ModelCatalog` (catálogo, elección del cuantizado, descarga; `PickMmprojAsync`/`DownloadMmprojAsync` para la parte de visión), `ChatClient` (SSE; imágenes como partes `image_url`), `Downloader`, `ImageEngine` (stable-diffusion.cpp fijado con SHA, modelo SD 1.5 y generación con `sd-cli`).
- `Mcp/`: soporte MCP. `McpClient` (cliente stdio JSON-RPC), `McpServers` (configuración y `McpManager`, que conecta los servidores y envuelve sus herramientas).
- `FineTune/`: Enseñar a Lucia. `FineTunePin` (uv, Python, PyTorch y bibliotecas fijadas), `PythonEnv` (el entorno aislado y los convertidores de llama.cpp), `TrainingData` (ejemplos: conversaciones, CSV, JSONL, revisión), `BaseModels` (modelo original en safetensors, si cabe, descarga), `FineTuneRunner` (lanza `lucia_train.py` y lee su progreso; convierte modelos), `Adapters` (los LoRA y cuál está en uso). `FineTuneWindow`: el asistente.
- `Services/DocumentIndex.cs`: la carpeta de documentos (trozos por palabras; PDF con PdfPig, .docx a mano).
- `App.xaml.cs`: arranque, instancia única y el gestor global de errores (un fallo inesperado se registra en `logs\engine.log`, se avisa y la aplicación sigue).
- `Chat/`: `ThreadStore` (JSON por conversación), `Markdown` (render a WPF: bloques, tablas, citas y enlaces a webs y a rutas que existen; `LinkTarget` decide qué es enlace) y `PendingAnswer` (la respuesta que llega: la llena el hilo del streaming, la lee la interfaz al repintar, con el texto del indicador de espera y el ritmo de repintado).
- `Editor/EditorDoor.cs`: la puerta para editores (`HttpListener`); `/v1/models` dice el contexto y si el modelo admite herramientas y visión.
- `Agent/`: `CommandTool` (definición de la herramienta, ejecución con PowerShell y registro) y `CommandConfirmWindow`; el bucle de vueltas vive en `MainWindow.AnswerLoopAsync`.
- `Services/TrayIcon.cs`: icono de bandeja (Shell_NotifyIcon) y `WindowsStartup` (HKCU\Run).
- `Localization/Loc.cs`: todos los textos, es/en.
- `vscode/`: la extensión de VS Code (JavaScript plano, sin compilación).
- `Package/` + `tools/empaquetar-msix.ps1`: el MSIX. `tools/entregar.ps1`: EXE + MSIX + `.vsix` + OneDrive + release.
- `constitution/`: las reglas del catálogo (submódulo).

## Compilar

```powershell
dotnet build -c Debug
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true   # exe de un solo fichero
.\tools\empaquetar-msix.ps1                                                             # MSIX sin firmar
.\tools\entregar.ps1 -Version 2026.9.20.0 -Mensaje "…"                                 # todo lo anterior + OneDrive + release
```

Requisitos: .NET 10 SDK. Para el MSIX, el SDK de Windows (MakeAppx). En Debug, `sOCLucia.exe --ask "pregunta"` envía esa pregunta al abrir, `--work` (y `--auto`) activa el modo trabajo (sin confirmaciones), `--move-models <carpeta>` mueve la carpeta de modelos y `--settings` abre Ajustes (para probar y capturar; no existe en Release). `--tray` existe también en Release: arranca escondida en la bandeja.

## Pruebas

`Lucia.Tests` (xUnit, 2026-12-07): **580 pruebas**, todas pasan (también las que abren ventanas, `MainWindowTests` y `SettingsWindowTests`); el banco tarda **unos 2 min** con el equipo muy cargado (sin
contar la compilación). Cobertura de líneas (medida el 2026-10-23, con 528): **92,9 %** de lo instrumentado (se instrumenta el
ensamblado `sOCLucia` entero) y **92,9 %** sobre toda la app (6399 de 6888 líneas ejecutables de
C#; el 2026-10-21, 92,8 %). Enseñar a Lucia se prueba con un Python de mentira (el mismo `FakeLlama`
con `FAKE_PYTHON`) que cuenta etapas y pasos como el script y deja el adaptador; la instalación real
del entorno y el entrenamiento real se probaron a mano en la RTX 3050 Ti (ver arriba).

Se prueba la lógica (documentos de texto, HTML, RTF, .docx y PDF; herramientas del agente; el
cliente de chat en streaming; la puerta de editores; descargas con reanudación y SHA-256; catálogo
y búsqueda de Hugging Face; tareas; memoria; Markdown; textos es/en) y **las ventanas de verdad**
en un hilo STA: el chat contra un **llama-server de mentira** (`FakeLlama`, un exe que solo se
queda vivo donde `EngineHost` busca el motor) y una **red de mentira** (`Downloader.Http`) que
contesta `/health` y el chat en streaming como llama-server, con razonamiento y llamadas a
herramientas; permisos, tareas desatendidas, adjuntos, visión (se baja su parte y la imagen va al
modelo), Ajustes entero, «Acerca de», avisos, bandeja y el arranque con sus opciones. Lo que se
pide a Windows (abrir, diálogos, portapapeles, registro) pasa por `Services/Desktop.cs`, que en las
pruebas es un doble. Los datos van a una carpeta temporal (`SOC_LUCIA_ROOT`, por eso en Debug),
nunca a los de verdad, y nada sale a la red.

**Cómo se cuenta «toda la app»** (`tools/cobertura-app.py`, General §8.6): todos los `.cs` de la
aplicación salvo `obj/`, `bin/`, generados y el proyecto de pruebas; solo las líneas con
sentencias (fuera llaves sueltas, `using`, declaraciones sin cuerpo, campos sin inicializar,
atributos, interfaces y comentarios). Lo instrumentado cuenta lo que marca coverlet, sin excluir
`CompilerGeneratedAttribute`. Sin cubrir quedan sobre todo el motor de imágenes (stable-diffusion,
que necesita la GPU y 1,7 GB), los diálogos de Windows de la plataforma de verdad, el menú nativo
de la bandeja y el caso de una segunda copia abierta.

```powershell
dotnet build Lucia.Tests\Lucia.Tests.csproj
dotnet test Lucia.Tests\Lucia.Tests.csproj --no-build
# cobertura
dotnet test Lucia.Tests\Lucia.Tests.csproj --no-build --collect:"XPlat Code Coverage" --settings Lucia.Tests\coverage.runsettings --results-directory cov
dotnet tool restore; dotnet tool run reportgenerator -reports:"cov\*\coverage.cobertura.xml" -targetdir:cov\informe -reporttypes:TextSummary
python tools\cobertura-app.py cov --app . --detalle
```

## Licencia

[MIT](LICENSE). Componentes de terceros en [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
