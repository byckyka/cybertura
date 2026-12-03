# CyberTura — Una aventura de ciberseguridad

<img width="1600" height="900" alt="cybertura-animada" src="https://github.com/user-attachments/assets/1bc41757-7b71-43c3-baf6-0df2e7d2f286" />

https://github.com/user-attachments/assets/1518e25c-a358-4e6f-9e3a-534b86edf574

**Videojuego serio** para Android que facilita la apropiación de conceptos básicos de **ciberseguridad** en **niños**. Está pensado para que el niño lo use por su cuenta en el teléfono, en la casa o en cualquier espacio de aprendizaje, y no depende de colegios. El jugador recorre una ciudad 2D en vista cenital y habla con ocho maestros. Cada uno le da una mini lección, un minijuego y una pregunta de situación real sobre su tema: ciberacoso, privacidad, contraseñas, juegos en línea, Wi-Fi y dispositivos, descargas y virus, phishing y redes sociales.

Los temas se eligieron a partir de los riesgos digitales documentados para la infancia, analizados desde datos globales y con enfoque en América Latina. El juego es una **herramienta complementaria**: no da por hecho que logre aprendizajes por sí solo.

> Proyecto de Grado de Ingeniería de Sistemas (UNAB). Este repositorio contiene el **producto mínimo viable, versión 1.0**, que se valida por **juicio de cinco expertos**: tres en tecnología y dos docentes de educación infantil. La validación no involucra menores de edad. Nivel de madurez objetivo: **TRL 4**.

---

## Contenido

- [Características](#características)
- [Módulos educativos](#módulos-educativos)
- [Stack tecnológico](#stack-tecnológico)
- [Arquitectura](#arquitectura)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Requisitos](#requisitos)
- [Compilar y ejecutar](#compilar-y-ejecutar)
- [Pruebas](#pruebas)
- [Editar el contenido educativo](#editar-el-contenido-educativo)
- [Modo investigador](#modo-investigador)
- [Validación por juicio de expertos](#validación-por-juicio-de-expertos)
- [Privacidad](#privacidad)
- [Documentación adicional](#documentación-adicional)
- [Autoría y créditos](#autoría-y-créditos)

---

## Características

- **Mundo 2D explorable**: mapa exterior de 50×50 tiles con interiores de casas y portales, renderizado con un motor propio sobre `Canvas` de Jetpack Compose.
- **Ocho maestros (NPC)** que entregan las misiones en un orden fijo. Una guía de objetivo (banner, brújula y flecha en la puerta) indica a dónde ir.
- **Cada módulo sigue la secuencia aprender → practicar → aplicar**, basada en los principios de instrucción de Merrill (2002): una mini lección de tres tarjetas, un minijuego (forja de contraseñas, clasificación con deslizamiento, historias de chat, búsqueda de pistas o defensa arcade) y una pregunta de situación real.
- **Mecánicas de juego al servicio del aprendizaje**: XP, niveles con rangos, medallas por módulo, estrellas (1 a 3) por minijuego con mejor marca guardada y una pantalla final al completar la aventura. Muestran el progreso y retroalimentan el desempeño. La relación entre cada mecánica de juego y lo que enseña sigue el modelo LM-GM.
- **Perfil del jugador**: al terminar el tutorial elige un alias y su personaje.
- **Retroalimentación inmediata** que no castiga el error: el niño puede reintentar sin perder progreso, y repasar cualquier módulo ya superado hablando otra vez con su maestro.
- **Narración opcional**: un botón lee en voz alta las lecciones, los diálogos y los enunciados con la voz del propio teléfono (si tiene una en español).
- **Audio**: música ambiente en bucle y efectos de pasos, entrada a casas, chat, acierto, error y módulo completado.
- **Tutorial** en la primera ejecución.
- **Modo investigador** oculto para las sesiones de validación: registra cada intento de cada reto, incluye un cuestionario de conocimientos y una encuesta de percepción, y exporta todo en un Excel con pestañas o lo envía a una hoja de Google Sheets.
- **El juego funciona sin conexión**. No tiene cuentas, no pide permisos al usuario y no recoge datos personales. Solo el envío opcional del modo investigador a Google Sheets usa internet.

## Módulos educativos

El contenido vive en [`app/src/main/assets/cyber_content.json`](app/src/main/assets/cyber_content.json).

Los módulos se juegan en el orden de misiones definido en `NpcRegistry` (`game/engine/NpcData.kt`):

Cada módulo tiene, además del minijuego de la tabla, una lección previa y una pregunta final de opción múltiple (`MULTIPLE_CHOICE`). La pregunta vale 50 XP de los puntos del módulo; el total de la aventura es 2500 XP.

| # | Módulo | Tema | Minijuego |
|---|---|---|---|
| 1 | Comunidad y Respeto Digital | Ciberacoso | `CHAT_STORY`: el chat del grupo |
| 2 | Escudo de Privacidad | Datos personales | `SWIPE_SORT`: ¿lo comparto o lo guardo? |
| 3 | Guardianes de la Contraseña | Contraseñas seguras | `FORGE_KEY`: forjar una llave fuerte |
| 4 | Jugadores Inteligentes | Juegos en línea | `SPOT_THE_CLUES`: detective del chat del juego |
| 5 | Hogar Conectado y Seguro | Wi-Fi y dispositivos | `CHAT_STORY`: el chat de la familia |
| 6 | Bosque Libre de Virus | Descargas y virus | `TAP_DEFENSE`: defiende el bosque |
| 7 | Cazadores de Trampas | Phishing | `SWIPE_SORT`: ¿seguro o trampa? |
| 8 | Huella Digital Responsable | Redes sociales | `SPOT_THE_CLUES`: detective de publicaciones |

## Stack tecnológico

| Tecnología | Versión | Uso |
|---|---|---|
| Kotlin | 2.2.10 | Único lenguaje del proyecto |
| Android Gradle Plugin | 9.4.1 | Compilación |
| Jetpack Compose (BOM) | 2026.02.01 | Interfaz declarativa y `Canvas` del juego |
| Material 3 | por BOM | Tema y componentes |
| Navigation Compose | 2.8.8 | Navegación entre pantallas |
| Lifecycle ViewModel Compose | 2.8.7 | ViewModels con `StateFlow` |
| DataStore Preferences | 1.1.2 | Guardado del progreso |
| Gson | 2.11.0 | Lectura del JSON de contenido |
| Kotlin Coroutines / Flow | — | Bucle de juego y estado reactivo |
| JUnit 4 | 4.13.2 | Pruebas unitarias |

`minSdk 24` (Android 7.0) · `targetSdk 37` · `compileSdk 37` · Java 11

## Arquitectura

La app es un solo módulo (`:app`) con **MVVM** y **flujo de datos unidireccional (UDF)**: cada pantalla observa un `StateFlow` de su ViewModel y le envía eventos mediante lambdas. Las dependencias se inyectan a mano desde `CyberturaApplication`.

```mermaid
flowchart TB
    subgraph UI["UI (Jetpack Compose)"]
        SCR["ui.screens"]
        CMP["ui.components"]
        NAV["ui.navigation"]
        REN["game.renderer (Canvas)"]
    end
    subgraph VM["Presentación"]
        GWVM["GameWorldViewModel<br/>(bucle de juego)"]
        GPVM["GameplayViewModel<br/>+ MinigameRules (reglas puras)"]
        BVM["BadgesViewModel"]
    end
    subgraph ENG["Motor de juego"]
        GW["GameWorld<br/>(mapas, portales)"]
        NPC["NpcRegistry"]
        ARC["ArcadeWaveSim"]
    end
    subgraph DATA["Datos"]
        REPO["CyberRepository"]
        DS["DataStoreManager"]
        JL["JsonDataLoader"]
    end
    AUD["audio<br/>(SoundManager, AmbientLoopPlayer, Narrator)"]
    RES["research<br/>(ResearchLogger, ResearchReport)"]

    NAV --> SCR
    SCR --> CMP & REN
    SCR --> GWVM & GPVM & BVM
    GWVM --> GW & NPC
    GPVM --> ARC
    GWVM & GPVM & BVM --> REPO
    GPVM & BVM --> RES
    SCR --> AUD
    REPO --> DS --> STORE[("DataStore<br/>cybertura_progress")]
    REPO --> JL --> JSON[("assets/<br/>cyber_content.json")]
```

### Navegación

```mermaid
flowchart LR
    START((Inicio)) -->|primera vez| TUT[Tutorial]
    START -->|ya visto| HOME[Mundo]
    TUT --> PF[Alias y personaje]
    PF --> HOME
    PF -->|sesión de investigador abierta| KT1[Cuestionario inicial] --> HOME
    HOME -->|hablar con maestro| MD[Detalle de módulo]
    MD --> LS[Mini lección]
    LS --> GP[Minijuego]
    GP --> Q[Pregunta de situación real]
    Q --> MR[Resultado del módulo]
    MR --> HOME
    MR -->|8 maestros completados| GC[Juego completado]
    GC -->|sesión de investigador abierta| KT2[Cuestionario final] --> SV[Encuesta]
    HOME & MD & MR --> BD[Medallas]
```

## Estructura del proyecto

```text
cybertura/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle/libs.versions.toml           # catálogo de versiones
└── app/
    ├── build.gradle.kts
    ├── docs/                           # documentación técnica y de diseño
    └── src/
        ├── main/
        │   ├── assets/cyber_content.json
        │   ├── java/io/github/byckyka/cybertura/
        │   │   ├── CyberturaApplication.kt   # inyección manual de dependencias
        │   │   ├── MainActivity.kt
        │   │   ├── audio/        SoundManager, AmbientLoopPlayer, SeamlessLoop, Narrator
        │   │   ├── data/
        │   │   │   ├── local/       DataStoreManager, JsonDataLoader
        │   │   │   ├── model/       ContentModels, UserProgress
        │   │   │   └── repository/  CyberRepository
        │   │   ├── game/
        │   │   │   ├── engine/      GameWorld, GameState, NpcData, KeyStrength, ArcadeWaveSim, PlayerCharacters
        │   │   │   └── renderer/    WorldRenderer, SpriteRenderer, GameSprites
        │   │   ├── research/     ResearchLogger, ResearchReport, ResearchSurvey, KnowledgeTest, ForegroundClock
        │   │   └── ui/
        │   │       ├── components/  CyberComponents, Narration, Reveal
        │   │       ├── navigation/  Screen, CyberturaNavHost
        │   │       ├── screens/     mundo, tutorial, perfil, lección, minijuegos, resultados, medallas, cuestionario, encuesta
        │   │       ├── theme/       Color, Type, Theme
        │   │       └── viewmodel/   GameWorld, Gameplay, Badges, MinigameStates, MinigameRules
        │   └── res/
        │       ├── drawable/     sprites de personajes y tiles (PNG)
        │       └── raw/          música y efectos de sonido (MP3)
        └── test/                 pruebas unitarias
```

## Requisitos

- **Android Studio** compatible con AGP 9.4.1 y Kotlin 2.2.10 (se recomienda la versión estable más reciente).
- **Android SDK 37**. Android Studio ofrece instalarlo al sincronizar si falta.
- **Java**: Gradle se ejecuta con **JDK 25** (`gradle/gradle-daemon-jvm.properties`) y lo descarga solo la primera vez. El código se compila con nivel Java 11. Desde Android Studio no hay que instalar nada aparte.
- **Conexión a internet en la primera compilación**, para descargar Gradle 9.6, el JDK y las librerías. Después compila sin conexión.
- Un dispositivo o emulador con **Android 7.0 (API 24)** o superior.

## Compilar y ejecutar

```bash
git clone https://github.com/byckyka/cybertura.git
cd cybertura
```

**Desde Android Studio:** *File → Open*, selecciona la carpeta `cybertura`, espera la sincronización de Gradle y ejecuta la configuración `app`. Android Studio crea `local.properties` con la ruta del SDK.

**Desde la terminal:**

```powershell
# Windows
.\gradlew.bat assembleDebug     # genera app/build/outputs/apk/debug/app-debug.apk
.\gradlew.bat installDebug      # instala en el dispositivo o emulador conectado
```

```bash
# macOS / Linux
./gradlew assembleDebug
./gradlew installDebug
```

### Versión release (optimizada)

```powershell
.\gradlew.bat assembleRelease   # genera app/build/outputs/apk/release/app-release.apk (~5,5 MB)
.\gradlew.bat installRelease
```

La versión release se reduce y optimiza con R8 (`proguard-rules.pro` conserva las clases de `data.model` que lee Gson). Como la app no se publica en tiendas, se firma con la **clave debug** que Android Studio genera en cada PC; por eso compila en cualquier equipo sin configurar nada. Si se instala una versión firmada en otro PC sobre una ya instalada, Android pide desinstalar primero, y eso borra el progreso y los datos del modo investigador: **exporta los resultados antes**.

En Android Studio se cambia entre debug y release en *Build → Select Build Variant*.

No hace falta configurar variables de entorno, claves ni servicios externos.

## Pruebas

```powershell
.\gradlew.bat test                   # pruebas unitarias (JVM)
```

```bash
./gradlew test                       # macOS / Linux
```

Hay 126 pruebas unitarias, todas en la JVM (no necesitan teléfono).

**Cómo reproducirlas:** clona el repositorio con los [requisitos](#requisitos) instalados y ejecuta el comando desde la raíz del proyecto. No hace falta configurar nada más. El resultado esperado es `BUILD SUCCESSFUL`, con las 126 pruebas aprobadas. El reporte detallado, con cada prueba y su resultado, queda en `app/build/reports/tests/testDebugUnitTest/index.html` y se abre en cualquier navegador. Desde Android Studio también se ejecutan con clic derecho en `app/src/test` → *Run 'Tests in…'*.

| Archivo | Pruebas | Qué cubre |

| Archivo | Pruebas | Qué cubre |
|---|---:|---|
| `ContentValidationTest` | 15 | `cyber_content.json` y el mapa: 8 módulos y 2500 XP, lección y pregunta en cada módulo, una sola respuesta correcta, minijuegos ganables, portales y maestros alcanzables |
| `MinigameRulesTest` | 25 | Reglas de los cinco minijuegos y de la pregunta: aciertos, errores, bloqueos y final |
| `ArcadeWaveSimTest` | 13 | Simulación de una oleada del arcade |
| `ResearchReportTest` | 15 | Datos del modo investigador: tiempo sin contar el segundo plano y pestañas del informe |
| `ResearchExportTest` | 7 | Archivo de Excel (partes, números, texto escapado) y mensaje a Google Sheets |
| `KnowledgeTestTest` | 10 | Cuestionario de conocimientos: puntaje, «No lo sé», filas de antes y después y mejora |
| `ResearchSurveyTest` | 7 | Encuesta: nada marcado por defecto y lo no respondido sale vacío |
| `ProfileAndNarrationTest` | 9 | Reglas del alias y texto que se le pasa a la voz |
| `ProgressStoreTest` | 8 | Progreso guardado: puntos, medalla, mejor marca de estrellas y reinicio |
| `NpcDialogTest` | 7 | Qué ofrece cada maestro: aceptar, repasar o indicar a dónde ir |
| `SeamlessLoopTest` | 6 | Bucle de la música sin cortes |
| `ContentAndProgressUnitTest` | 4 | Progreso, nivel, XP y rango en `UserProgress` |

Si alguien edita el JSON y comete un error, `test` falla y dice qué módulo y qué dato revisar.

## Editar el contenido educativo

Los textos, preguntas y minijuegos no están escritos en el código: se leen de `app/src/main/assets/cyber_content.json`. Así, docentes y expertos pueden ajustar el contenido sin tocar Kotlin. Cada módulo tiene:

- `id`, `title` y metadatos del módulo
- `lesson`: la mini lección, de 2 a 4 tarjetas con `emoji`, `title` y `text` (máximo 240 caracteres por tarjeta)
- `challenges`: dos retos. El primero es el minijuego, con un `type` (`FORGE_KEY`, `SWIPE_SORT`, `CHAT_STORY`, `SPOT_THE_CLUES` o `TAP_DEFENSE`) y sus datos. El segundo es la pregunta de situación real (`MULTIPLE_CHOICE`), con al menos tres `options` y exactamente una correcta; cada opción lleva su explicación

Después de editar el JSON, ejecuta `.\gradlew.bat test` para validarlo y vuelve a compilar la app para ver los cambios.

> Los nombres de los recursos en `res/drawable` y `res/raw` solo pueden tener minúsculas, dígitos y `_`. Cualquier otro carácter rompe la compilación.

## Modo investigador

Herramienta oculta para las sesiones de validación. Quien juega no la encuentra por accidente.

1. En la pantalla de medallas, toca **5 veces seguidas** el título *Sala de trofeos*.
2. Escribe el PIN **2026**.
3. En *Nueva sesión*, escribe un **código de participante** y pulsa *Iniciar sesión*. En la validación por expertos se usan `E1` a `E5`. Nunca escribas un nombre. La aventura se reinicia desde el tutorial para que cada participante empiece de cero.
4. Mientras la sesión está activa se registra cada intento de cada reto: tiempo, aciertos, errores, ayudas y estrellas. Con la sesión abierta, la app muestra además el **cuestionario de conocimientos** al crear el perfil y otra vez al completar la aventura (8 preguntas, una por módulo, con la opción «No lo sé»; no muestra si acertó), y después la **encuesta de percepción** (7 ítems con escala de caritas, ninguna marcada de antemano). Estos dos instrumentos quedan integrados para una evaluación futura con niños. Si el participante no alcanza a terminar, se abren desde el panel con *Abrir cuestionario final* y *Abrir encuesta del participante*. Al terminar, pulsa *Terminar sesión*.
5. En *Exportar resultados*, elige **Guardar en carpeta** o **Compartir** (WhatsApp, Drive, correo…). Se genera un archivo de Excel, `cybertura_resultados_<fecha>.xlsx`. Si configuraste una hoja de Google (ver abajo), aparece también **Enviar a Google Sheets**.

El Excel está pensado para leerlo sin saber de código. Tiene cinco pestañas:

| Pestaña | Una fila por… | Qué trae |
|---|---|---|
| **Resumen** | participante | Retos completados, tiempo jugando, errores, aciertos del cuestionario antes y después, la mejora entre los dos y el promedio de la encuesta |
| **Retos** | participante y reto (dos por módulo: minijuego y pregunta) | Módulo, Jefe, Tema, Reto, Resultado, Intentos, Tiempo, Aciertos, Errores, Ayudas, Estrellas y XP ganada |
| **Conocimientos** | participante y momento (antes / después) | Aciertos y cada pregunta, con su texto completo en el encabezado, como *Acertó*, *Falló*, *No sabe* o vacío |
| **Encuesta** | participante | Cada frase completa en el encabezado con su respuesta de 1 a 5, y el promedio |
| **Guía** | — | Qué significa cada columna y las respuestas correctas del cuestionario |

En la pregunta, *Errores* son las opciones equivocadas elegidas antes de acertar (0 = acertó a la primera). *Tiempo* no cuenta los ratos con la app en segundo plano. *Ayudas* solo aplica al minijuego de detective (`SPOT_THE_CLUES`). Los números se guardan como números, así que se pueden sacar promedios directamente.

El botón *Borrar todos los datos del piloto* elimina todas las sesiones del teléfono, así que conviene exportarlas antes.

### Enviar los resultados a Google Sheets (opcional)

Sirve para juntar en una sola hoja los resultados de varios teléfonos sin pasar archivos. Se configura una vez:

1. Crea una hoja en Google Sheets y abre **Extensiones → Apps Script**.
2. Pega el contenido de [`app/docs/google_sheets_script.gs`](app/docs/google_sheets_script.gs) y cambia `CLAVE` por una palabra secreta tuya.
3. **Implementar → Nueva implementación → Aplicación web**, con *Ejecutar como: Yo* y *Quién tiene acceso: Cualquier persona*. Autoriza y copia la URL que termina en `/exec`.
4. En `local.properties` (en la raíz del proyecto; no se sube a git) agrega:
   ```properties
   cybertura.sheets.url=https://script.google.com/macros/s/.../exec
   cybertura.sheets.token=tu-palabra-secreta
   ```
5. Vuelve a compilar e instalar la app.

Desde ese momento, en el panel aparece **Enviar a Google Sheets**. Envía todo lo guardado en el teléfono a las mismas cinco pestañas. Si se envía otra vez, o desde otro teléfono, las filas de cada sesión se reemplazan y no se repiten. Sin internet no se envía nada y los datos siguen en el teléfono. Sin esas dos líneas la app compila igual y el botón no aparece.

Si se cambia el código del script, hay que publicarlo como **nueva versión** de la misma implementación (*Implementar → Gestionar implementaciones → ✏️ → Versión: Nueva versión*). Así la URL no cambia. Una *Nueva implementación* genera otra URL, y entonces hay que actualizar `local.properties` y volver a compilar.

| Mensaje al enviar | Causa y solución |
|---|---|
| «La hoja respondió con un error (403)» | La aplicación web no tiene acceso *Cualquier persona*. Cámbialo en la implementación. Con cuentas institucionales esa opción puede estar bloqueada; en ese caso usa una cuenta personal de Gmail |
| «La clave no coincide con la del script» | `cybertura.sheets.token` es distinta de `CLAVE` en el script, o el script se editó sin publicar una nueva versión |
| «La hoja no respondió como se esperaba…» o un error 404 | La URL ya no existe (se borró o se reemplazó la implementación) o no es la de la aplicación web. Copia la URL `/exec` actual |
| «No hay conexión a internet…» | El teléfono no tiene internet. Los datos siguen guardados; vuelve a intentarlo después |

La dirección del Apps Script es la que contiene `/macros/s/…/exec`. El enlace de tipo *library* que también muestra Google no sirve para esto.

## Validación por juicio de expertos

La versión 1.0 se valida con **cinco expertos externos al proyecto**: tres en tecnología (ciberseguridad, Ingeniería de Sistemas o TI con funciones de seguridad) y dos docentes de educación infantil o básica primaria, cada uno con al menos tres años de experiencia. Ninguno es director, asesor ni jurado del proyecto. Cada experto acepta participar por escrito.

**Sesión individual de unos 90 minutos:**

| Paso | Duración aprox. |
|---|---|
| Presentación del proyecto, de los objetivos de aprendizaje de los ocho módulos y de la rúbrica, con un guion fijo | 10 min |
| Juego completo en un teléfono Android con el modo investigador abierto (código `E1` a `E5`) | 30 a 40 min |
| Revisión del contenido de cada módulo y calificación con la rúbrica | 20 a 30 min |
| Escala SUS (versión para adultos) | 5 min |
| Entrevista semiestructurada | 20 min |

**Rúbrica:** cada módulo se califica de 1 a 4 en seis criterios: claridad, coherencia, relevancia, suficiencia, corrección técnica del contenido y adecuación al público infantil.

**Indicadores de validación:**
- **Validez de contenido:** V de Aiken de **0,70 o más** en cada módulo y criterio, y ningún criterio calificado con 1 por la mayoría.
- **Usabilidad:** puntaje **SUS promedio de 80 o más**, calculado ítem por ítem para cada experto.
- Los resultados se reportan también por grupo (tecnología y docentes), con mapas de calor de la rúbrica (módulo × criterio) y del desempeño registrado en el juego (tiempo, errores y estrellas por módulo). Para esto último sirve el Excel del modo investigador.

**Control de sesgos:** el experto juega y califica solo, el autor no comenta sus respuestas, se pide una observación por módulo y se declara cualquier pago o relación con el proyecto. Las mini lecciones se mantienen porque son parte del diseño instruccional del juego y lo que los expertos deben valorar.

**Limitación:** el juicio de expertos valora si el contenido es correcto, pertinente y adecuado para los niños y si el juego es usable. **No mide si los niños comprenden o aprenden.** Una evaluación con niños queda como trabajo futuro y requeriría el aval del Comité Institucional de Ética para la Investigación (CIEI) de la UNAB.

**Si el experto no tiene Android:** compila el APK con `.\gradlew.bat assembleDebug` y que lo instale en un emulador como BlueStacks (Windows o Mac), o que controle a distancia un teléfono Android del investigador. Si el APK sale del equipo del investigador, compílalo sin las líneas `cybertura.sheets.*` de `local.properties`.

## Privacidad

CyberTura está pensada para niños:

- No pide permisos al usuario. Solo declara `INTERNET`, un permiso que Android concede sin preguntar, y únicamente lo usa el botón *Enviar a Google Sheets* del modo investigador. El juego funciona sin conexión y no envía nada por su cuenta.
- No tiene cuentas, analítica ni SDK de terceros.
- Guarda el progreso del juego en el propio dispositivo, con DataStore.
- El alias del jugador es una sola palabra de hasta 12 letras o números (no cabe un nombre completo, un correo ni un teléfono), se queda en el teléfono y no aparece en los resultados del modo investigador.
- La narración usa la voz instalada en el teléfono; no envía el texto a ningún servicio.
- La encuesta no tiene preguntas de texto libre.
- El modo investigador guarda los intentos **solo en el teléfono**, identificados con un código (`E1`), sin nombres, ubicación ni identificadores del dispositivo. Nada sale del teléfono salvo que el investigador exporte el Excel o pulse *Enviar a Google Sheets*. En ese caso los datos (anónimos) quedan en la hoja de Google del investigador, y conviene mencionarlo en la carta de aceptación de los expertos.
- Los resultados de la validación (Excel, rúbricas, SUS y notas de entrevista), los datos de los expertos, las cartas firmadas y la URL y la clave de la hoja **no deben subirse a este repositorio**, porque es público.

## Documentación adicional

- [`app/docs/DOCUMENTACION_TECNICA.md`](app/docs/DOCUMENTACION_TECNICA.md): auditoría técnica completa (arquitectura, persistencia, seguridad, pruebas y trabajo futuro). Su cuerpo es del 6 de octubre de 2026; la sección inicial «Actualización de noviembre de 2026» resume lo que cambió desde entonces.
- [`app/docs/CAPITULO_DISENO_ARQUITECTURA.md`](app/docs/CAPITULO_DISENO_ARQUITECTURA.md): capítulo de diseño de ingeniería, con la justificación de pasar de Unity a Kotlin nativo.
- [`app/docs/google_sheets_script.gs`](app/docs/google_sheets_script.gs): Apps Script que recibe los resultados del modo investigador en Google Sheets (ver [Modo investigador](#modo-investigador)).
- El documento final del proyecto de grado se entrega por separado a la universidad y no está en este repositorio.

## Autoría y créditos

Desarrollado por **Santiago Matajira Rueda** ([@byckyka](https://github.com/byckyka)) como Trabajo de Grado para optar al título de Ingeniero de Sistemas.

| Rol | Nombre |
|---|---|
| Director | Javier Pinzón |
| Asesores | Daniel Cabrera, Leonardo Talero |
| Institución | Universidad Autónoma de Bucaramanga, Facultad de Ingeniería, Ingeniería de Sistemas |

### Recursos de terceros

Los sprites, los tiles del mapa, la música y los efectos de sonido (`res/drawable/*.png` y `res/raw/*.mp3`) provienen de [Pixabay](https://pixabay.com) y se usan bajo la [Licencia de contenido de Pixabay](https://pixabay.com/service/license-summary/). Esa licencia permite el uso gratuito sin atribución obligatoria; aun así se reconoce aquí y en la pantalla de créditos del juego. El tileset del agua es de [Pipoya](https://pipoya.net). Los derechos de estos recursos pertenecen a sus autores.

El ícono de la app (`res/mipmap-*/ic_launcher*.png`) se generó con inteligencia artificial (ChatGPT, de OpenAI) y se adaptó como ícono adaptativo de Android.

© 2026 Santiago Matajira Rueda. Todos los derechos reservados sobre el código y el contenido educativo; no incluye los recursos de terceros listados arriba. Este repositorio es público para consulta académica. Para usar, copiar o redistribuir el código o el contenido hace falta autorización del autor.
