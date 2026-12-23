# Universal Game Build Pipeline

> **Proyecto en planificación y desarrollo inicial.**
>
> El objetivo es crear una herramienta universal para preparar paquetes completos de videojuegos sin DRM y, en una segunda etapa, generar un instalador de Windows (`Setup.exe`) que reconstruya el juego y un desinstalador personalizado.

## 1. Objetivo del proyecto

Universal Game Build Pipeline será una herramienta para convertir la carpeta de una versión de un juego en un paquete comprimido, verificable y autónomo.

El flujo completo que queremos construir es:

1. Recibir la carpeta original del juego y sus metadatos básicos.
2. Analizar los archivos y dividir su contenido en bloques.
3. Calcular el hash de cada bloque original y detectar bloques duplicados.
4. Comprimir los bloques nuevos mediante una estrategia automática.
5. Guardar los bloques y crear un manifiesto que describa cómo reconstruir cada archivo.
6. Generar un paquete **Standalone completo** para esa versión.
7. En una fase posterior, incluir ese paquete en un `Setup.exe` que instale y reconstruya el juego.
8. Generar un desinstalador personalizado que retire los archivos y elementos creados por la instalación.

La meta es ofrecer una experiencia de instalación offline, sin exigir un launcher ni una conexión a Internet.

El proyecto toma como referencias conceptuales los flujos de construcción y distribución de SteamPipe, GOG GALAXY Pipeline y Butler. No pretende copiar formatos privados ni afirmar compatibilidad con sus sistemas internos.

## 2. Alcance actual

### Incluido

- Un único Pipeline reutilizable para distintos juegos.
- Procesamiento de versiones completas e independientes.
- Análisis automático de archivos.
- División en bloques (*chunking*).
- Compresión y descompresión sin pérdida.
- Identificación de bloques mediante hashes.
- Deduplicación en el repositorio interno de trabajo.
- Manifiestos para describir archivos y bloques.
- Creación de paquetes completos.
- Reconstrucción y verificación exacta de los archivos originales.
- Preparación de la arquitectura para un futuro instalador y desinstalador.

### Fuera del alcance inicial

Por ahora no se desarrollarán:

- Actualizaciones Delta ni parches incrementales.
- Actualizadores online.
- Descargas por streaming.
- Un launcher de juegos.
- Una plataforma o servidor de distribución.
- DRM o sistemas de protección de licencias.
- El generador de `Setup.exe` y el desinstalador: se abordarán después de validar el Pipeline.

Cada versión publicada deberá ser un paquete completo. No será necesario instalar una versión anterior para instalar otra.

> **Aclaración sobre DRM:** El Pipeline no elimina ni evade DRM. Procesa juegos que ya están libres de DRM o cuyo empaquetado y distribución están autorizados.

## 3. Arquitectura general

El proyecto se divide en dos grandes etapas: **preparación del paquete** e **instalación del juego**.

```text
ETAPA A — BUILD PIPELINE

Carpeta original del juego
          |
          v
     File Scanner
          |
          v
      Chunk Engine
   (división en bloques)
          |
          v
      Hash Engine
 (identidad e integridad)
          |
          v
  Deduplication Engine
(detección de duplicados)
          |
          v
  Compression Engine
 (compresión sin pérdida)
          |
          v
      Content Store
 (almacén interno de bloques)
          |
          v
    Manifest Manager
 (mapa de archivos y bloques)
          |
          v
     Package Builder
          |
          v
 Paquete Standalone completo


ETAPA B — INSTALACIÓN FUTURA

Setup.exe + datos del paquete
          |
          v
   Installation Engine
          |
          v
 Descompresión y reconstrucción
          |
          v
 Verificación de archivos
          |
          v
 Juego instalado en Windows
          |
          +----> Registro de instalación
          |       y archivos administrados
          |
          v
 Desinstalador personalizado
```

## 4. Componentes del Build Pipeline

### 4.1. File Scanner

Recorre la carpeta de origen y prepara un inventario de los archivos que forman parte de la versión.

Debe registrar, como mínimo:

- Ruta relativa del archivo.
- Tamaño original.
- Tipo de entrada (archivo o directorio).
- Atributos y marcas de tiempo, cuando sea necesario para reconstruir la estructura fielmente.
- Metadatos necesarios para reconstruir la estructura.
- Hash del archivo para verificar el resultado.

El escáner debe tratar las rutas con seguridad y evitar incluir accidentalmente archivos temporales o contenido que el proyecto haya excluido explícitamente.

### 4.2. Chunk Engine

Divide los archivos en bloques para que puedan procesarse y almacenarse individualmente.

La estrategia inicial que se evaluará es **FastCDC (Content-Defined Chunking)**. Como punto de partida experimental se propone un tamaño medio cercano a 1 MiB, con mínimos y máximos configurables internamente.

Estos valores no son una exigencia para cada juego ni una configuración que el usuario deba ajustar. Se validarán mediante pruebas con distintos tipos de contenido.

### 4.3. Hash Engine e integridad

Se utilizará SHA-256 para identificar el contenido original de los bloques **antes de comprimirlos** y verificar archivos reconstruidos.

Calcular el hash sobre los bytes originales permite reconocer bloques idénticos independientemente del algoritmo de compresión utilizado.

El sistema deberá detectar:

- Bloques repetidos.
- Datos incompletos.
- Bloques dañados o alterados.
- Archivos reconstruidos que no coincidan con el original.

La verificación final será obligatoria: la reconstrucción deberá producir archivos idénticos byte por byte a los de origen.

### 4.4. Deduplication Engine

Compara el hash original de cada bloque contra los bloques ya registrados en el almacén interno para evitar almacenar y recomprimir datos idénticos.

- Si el bloque ya existe en el `ContentStore`, se reutiliza su referencia.
- Si es nuevo, pasa al `Compression Engine` antes de almacenarse.

### 4.5. Compression Engine

Comprime cada bloque nuevo sin pérdida. La instalación deberá poder recuperar exactamente los bytes originales.

Algoritmos candidatos para las primeras pruebas:

- **Zstandard (Zstd):** candidato para compresión y extracción rápidas.
- **LZMA2:** candidato cuando convenga priorizar una mayor reducción del tamaño.
- **Sin compresión:** opción para bloques que ya estén comprimidos o cuya compresión no aporte una reducción suficiente.

El objetivo es que la selección sea automática y común para todos los juegos. No se crearán perfiles obligatorios ni código de compresión específico por título.

La selección automática deberá considerar el tamaño resultante y el coste de procesamiento. Se elegirá la estrategia final después de medirla con juegos reales; no se presupone que un algoritmo gane en todos los casos.

Cada bloque almacenará los metadatos necesarios para identificar su método de compresión y poder descomprimirlo posteriormente.

### 4.6. Content Store

Es el almacén interno de bloques procesados (ubicado en `storage/ContentStore/`). Los bloques idénticos podrán compartirse entre distintas versiones o juegos, siempre que coincidan sus hashes originales y se pueda reutilizar de forma segura la representación almacenada.

Esto evita duplicar innecesariamente los mismos datos dentro del repositorio de trabajo.

**Importante:** que el repositorio interno comparta bloques no significa que los paquetes publicados dependan unos de otros. Cada paquete Standalone deberá incluir todos los bloques que necesita para reconstruir su propia versión.

### 4.7. Manifest Manager

Genera un manifiesto por juego y versión. El manifiesto describe cómo reconstruir todos los archivos a partir de los bloques.

Deberá incluir, como mínimo:

- Identificador del juego y versión.
- Rutas relativas de los archivos.
- Tamaños originales.
- Atributos y marcas de tiempo de los archivos, cuando sea necesario.
- Hashes de los archivos.
- Lista ordenada de bloques que forma cada archivo.
- Tamaño original y método de compresión de cada bloque, cuando corresponda.
- Versión del formato del manifiesto y del paquete.

El manifiesto no contendrá rutas absolutas del equipo del desarrollador. Las rutas del juego se conservarán de forma relativa para permitir instalarlo en distintas ubicaciones.

### 4.8. Package Builder

Construye un paquete completo para una versión concreta.

El paquete contendrá:

- El manifiesto.
- Todos los bloques necesarios para esa versión.
- Los metadatos del paquete.
- Información suficiente para verificar y reconstruir el contenido.

El formato y la extensión definitivos del paquete se decidirán durante el desarrollo. El paquete podrá dividirse en varios archivos de datos si el tamaño lo requiere; no dependerá de que todos los datos quepan dentro de un único ejecutable.

## 5. Versiones Standalone

Cada versión se procesa como una compilación completa e independiente.

El Content Store es interno, mientras que cada paquete publicado es independiente.

Ejemplo conceptual:

```text
storage/
├── ContentStore/
│   ├── Block_A
│   ├── Block_B
│   ├── Block_C
│   └── Block_D
├── Games/
└── Builds/

Releases/
├── Game_v1.0.pkg
├── Game_v1.1.pkg
└── Game_v1.2.pkg
```

El almacén puede reutilizar bloques entre versiones para ahorrar espacio durante la preparación, pero cada paquete contiene todos los bloques necesarios para reconstruir su propia versión.

Así se mantiene la eficiencia de almacenamiento sin perder la independencia de los instaladores. Las versiones anteriores no serán necesarias para instalar una versión nueva y no se generarán cadenas de parches ni paquetes Delta en el alcance actual.

## 6. Instalador de Windows (fase posterior)

Una vez que el Build Pipeline produzca paquetes fiables, se desarrollará un instalador que utilice el paquete completo como fuente de datos.

El instalador tendrá un ejecutable principal (`Setup.exe`) y podrá acompañarse de uno o más archivos de datos. El usuario ejecutará el instalador; no tendrá que abrir manualmente los archivos internos ni utilizar herramientas externas de compresión.

El instalador deberá:

1. Mostrar la información del juego y su versión.
2. Permitir seleccionar la carpeta de destino.
3. Comprobar que los datos del paquete estén disponibles y sean válidos.
4. Leer el manifiesto.
5. Descomprimir los bloques y reconstruir los archivos y directorios originales (validando que ninguna ruta malformada permita escribir fuera de la carpeta de destino, y restaurando atributos y marcas de tiempo cuando sea necesario).
6. Verificar los archivos reconstruidos mediante sus hashes.
7. Crear los accesos directos solicitados.
8. Instalar dependencias únicamente cuando estén declaradas y se haya definido cómo obtenerlas o incluirlas offline.
9. Registrar los elementos que instaló para permitir una desinstalación segura.

La instalación no deberá requerir Internet. Los paquetes necesarios para instalar el juego deberán estar incluidos en el conjunto de distribución.

## 7. Desinstalador personalizado

El instalador registrará qué archivos, accesos directos y entradas de Windows creó. A partir de ese registro se generará o instalará un desinstalador asociado al juego.

El desinstalador deberá:

- Identificar el juego y la instalación correspondiente.
- Eliminar los archivos instalados por nuestro instalador.
- Eliminar los accesos directos creados.
- Retirar únicamente las entradas de registro que pertenecen a esa instalación.
- Limpiar directorios que queden vacíos y que hayan sido creados por el instalador.
- Ofrecer, cuando corresponda, conservar o eliminar partidas guardadas y configuraciones del usuario.
- Evitar borrar archivos desconocidos o archivos personales que el instalador no haya creado.

La instalación deberá quedar registrada en Windows para que el usuario pueda desinstalar el juego desde la lista de aplicaciones instaladas. La implementación concreta de ese registro se definirá en la fase del instalador.

## 8. Metadatos por juego

El Pipeline será universal: el mismo motor procesará todos los juegos. Los datos que cambian por título se guardarán en un archivo de proyecto, por ejemplo `project.json`.

Ese archivo contendrá metadatos como:

- Nombre e identificador del juego.
- Versión de la compilación.
- Carpeta de origen.
- Ejecutable principal.
- Icono e imágenes del instalador, cuando se implemente.
- Idiomas o componentes incluidos, si corresponde.
- Dependencias declaradas.

Los metadatos no deberán obligar al desarrollador a elegir manualmente el algoritmo de compresión ni el tamaño de cada bloque. El motor tomará esas decisiones automáticamente.

## 9. Tecnologías previstas

La selección inicial de tecnologías es:

| Tecnología | Responsabilidad |
|---|---|
| C# y .NET 10 LTS | Aplicación y lógica principal |
| Visual Studio | Entorno de desarrollo y depuración |
| FastCDC | División experimental basada en contenido |
| Zstandard | Compresión candidata |
| LZMA2 | Compresión candidata |
| SHA-256 | Identificación y verificación |
| System.Text.Json | Lectura y escritura de manifiestos |
| SQLite / Microsoft.Data.Sqlite | Índice del repositorio y metadatos locales |
| Git | Control de versiones del código fuente |

Bibliotecas candidatas para evaluar:

- [ZstdSharp](https://github.com/oleg-st/ZstdSharp) para Zstandard en .NET.
- [7-Zip LZMA SDK](https://www.7-zip.org/sdk.html) para LZMA/LZMA2.

Antes de integrar dependencias en una versión distribuible se revisarán sus licencias, mantenimiento, compatibilidad y forma de redistribución. Las herramientas externas como WinRAR no serán necesarias para que el Pipeline funcione: la compresión y la reconstrucción se harán mediante las bibliotecas integradas en nuestra aplicación.

## 10. Estructura prevista del repositorio de código

La estructura puede evolucionar durante el desarrollo, pero se propone comenzar con módulos separados por responsabilidad:

```text
UniversalGamePipeline/
├── global.json
├── UniversalGamePipeline.slnx
├── README.md
│
├── src/
│   ├── Pipeline.Cli/
│   ├── Pipeline.Core/
│   ├── Pipeline.Scanner/
│   ├── Pipeline.Chunking/
│   ├── Pipeline.Compression/
│   ├── Pipeline.Hashing/
│   ├── Pipeline.Storage/
│   ├── Pipeline.Manifests/
│   ├── Pipeline.Packaging/
│   ├── Pipeline.Reconstruction/
│   └── Pipeline.Verification/
│
├── tests/
│   ├── Pipeline.Chunking.Tests/
│   ├── Pipeline.Compression.Tests/
│   ├── Pipeline.Packaging.Tests/
│   └── Pipeline.Reconstruction.Tests/
│
├── storage/
│   ├── ContentStore/
│   ├── Games/
│   └── Builds/
│
└── output/
```

La solución empezará con una interfaz de línea de comandos para facilitar la automatización y las pruebas. Una interfaz gráfica podrá añadirse más adelante si resulta conveniente.

## 11. Fases de desarrollo

### Fase 1 — Base del proyecto

- Crear la solución .NET.
- Definir contratos e interfaces entre módulos.
- Configurar pruebas automatizadas y registro de errores.

### Fase 2 — División y reconstrucción

- Implementar y probar el Chunk Engine.
- Comprobar que los bloques permiten reconstruir archivos de distintos tamaños.

### Fase 3 — Identidad y deduplicación

- Incorporar SHA-256 sobre el contenido original de los bloques.
- Implementar deduplicación previa a la compresión.

### Fase 4 — Compresión y almacenamiento

- Integrar Zstandard y LZMA2.
- Añadir almacenamiento sin compresión cuando sea más conveniente.
- Medir tamaño, velocidad, memoria y tiempo de extracción.
- Implementar la selección automática con resultados medibles.
- Construir el Content Store y sus referencias en `storage/ContentStore/`.

### Fase 5 — Manifiestos y paquetes completos

- Definir un formato de manifiesto versionado.
- Crear paquetes autocontenidos por versión.
- Verificar que cada paquete contiene todo lo necesario para reconstruir el juego.

### Fase 6 — Reconstrucción y validación

- Reconstruir la carpeta del juego desde el paquete.
- Comparar hashes y tamaños.
- Probar paquetes incompletos o dañados y asegurar que se detecten los errores.

### Fase 7 — Instalador y desinstalador

- Crear el asistente de instalación y `Setup.exe`.
- Implementar la reconstrucción durante la instalación.
- Crear accesos directos y registrar la instalación en Windows.
- Implementar el desinstalador personalizado y sus opciones de conservación de datos.

## 12. Criterios de aceptación

El Pipeline no se considerará fiable hasta que cumpla estos criterios:

- Procesa juegos distintos sin exigir una configuración de compresión específica por título.
- Produce un paquete completo por versión.
- Puede procesar archivos grandes sin cargar el juego completo en memoria.
- Detecta y reutiliza bloques idénticos en su repositorio interno.
- Puede reconstruir todos los archivos y directorios desde un paquete publicado.
- Los hashes de los archivos reconstruidos coinciden con los originales.
- La reconstrucción bloquea rutas malformadas que intenten escribir archivos fuera de la carpeta de instalación (*path traversal*).
- Preserva atributos y marcas de tiempo de los archivos cuando es necesario.
- Detecta paquetes incompletos, dañados o incompatibles.
- La instalación futura funciona offline con los datos distribuidos.
- El desinstalador futuro elimina únicamente los elementos pertenecientes a esa instalación.

Los resultados de compresión se medirán con juegos reales. No se garantizará un porcentaje fijo de reducción: los archivos que ya estén comprimidos pueden ofrecer poca o ninguna reducción adicional.

## 13. Estado actual

| Tarea | Estado |
|---|---|
| Visual Studio instalado | Completo |
| .NET 10 instalado | Completo |
| `global.json` configurado | Completo |
| Solución .NET creada | Completo |
| Estructura inicial de módulos | Completo |
| `.gitignore` creado | Completo |
| Compilación inicial correcta | Completo |
| Chunk Engine | Pendiente |
| Compression Engine | Pendiente |
| Content Store | Pendiente |
| Package Builder | Pendiente |

---

**Principio del proyecto:** un único Pipeline universal, decisiones de compresión automáticas, paquetes completos e independientes por versión y reconstrucción sin pérdida. El instalador y el desinstalador se construirán después de validar el formato y el motor de empaquetado.
