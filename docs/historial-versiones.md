# Historial y comparativa de Kiopia Desk

Kiopia Desk comenzó como una herramienta web para copiar carpetas y evolucionó hacia una aplicación de Windows con copias verificadas y cifrado opcional. El nombre **Kopia Desk** se usó hasta V3.0.1. Las fechas de los prototipos proceden del archivo de funcionamiento, mientras que las etiquetas enlazan el código y los ejecutables publicados. Se conserva la numeración original. V0.5 corresponde a la rama web, que siguió evolucionando después de la migración a Electron.

## Cronología

| Versión | Fecha | Cambio principal | Dónde recuperarla |
| --- | --- | --- | --- |
| V0.1 | 27 jun 2026 | Web en el navegador y primer esqueleto Electron. Compara tamaño y fecha con un manifiesto para identificar archivos nuevos, modificados y eliminados. | Archivo local, con instalador reconstruido. |
| V0.2 | 27 jun 2026 | Servidor Python local. Detecta discos y espacio libre y escribe en `AlfombraBackup`. | Código local. |
| V0.3 | 28 jun 2026 | El manifiesto viaja con el disco de destino. Añade copias concurrentes y cambia el lector de formularios de Python. | Código local. |
| V0.4 | 28 jun 2026 | Cambia la carpeta de destino a `KopiaDesk` y muestra si el manifiesto se leyó del disco o del historial local. | Código local. |
| V0.6 | 29 jun 2026 | Migra a Electron 35 con diálogos nativos, progreso de escaneo y datos internos en `.kopia-data`. Usa `KopiaDesk_Backup`. | Archivo local, con instalador reconstruido. |
| V0.7 | 30 jun 2026 | Mejora la presentación del progreso, los contadores y el registro. | Archivo local, con instalador reconstruido. |
| V1.0 | 1–2 jul 2026 | Beta en Electron 43. Separa el núcleo, incorpora CI y facilita la selección y exclusión de carpetas. | [V1.0.0 en Beta 1](https://github.com/Pachanga12/Kopia_Desk_Beta_1/releases/tag/v1.0.0) |
| V0.5 | 10 jul 2026 | Variante web posterior. Usa `Kopia_Desk` y recurre al historial local si el manifiesto del disco está dañado. | Código local. |
| V2.0 | 27 sep 2026 | Copia por archivo a un temporal, verifica el SHA-256 y solo entonces reemplaza el respaldo previo. Añade controles de BitLocker. | [V2.0.0 en Beta 1](https://github.com/Pachanga12/Kopia_Desk_Beta_1/releases/tag/v2.0.0) |
| V2.1 | 27 sep 2026 | Reintenta archivos bloqueados temporalmente y limita la app a una instancia. | [V2.1.0 en Beta 1](https://github.com/Pachanga12/Kopia_Desk_Beta_1/releases/tag/v2.1.0) |
| V2.2 | 27 sep 2026 | Refuerza el diario de operaciones, el índice incremental, la identificación del disco y la verificación al restaurar. | [V2.2.0 en Beta 1](https://github.com/Pachanga12/Kopia_Desk_Beta_1/releases/tag/v2.2.0) |
| V2.3 | 27 sep 2026 | Publica la etapa V2.2 con numeración V2.3.0. La historia de funcionamiento atribuye los cambios principalmente a la versión y a los enlaces del proyecto. | [V2.3.0](https://github.com/Pachanga12/Kiopia-Desk/releases/tag/v2.3.0) |
| V2.4 | 29 sep 2026 | Estima el tiempo, permite detener la copia, amplía exclusiones e incorpora optimizaciones de copia y escaneo. | [V2.4.0](https://github.com/Pachanga12/Kiopia-Desk/releases/tag/v2.4.0) |
| V3.0 | 30 sep 2026 | Añade cifrado con contraseña del contenido y los nombres, clave de recuperación y herramientas para abrir el respaldo desde la USB. | [V3.0.0](https://github.com/Pachanga12/Kiopia-Desk/releases/tag/v3.0.0) y variante local. |
| V3.0.1 | 30 sep 2026 | Permite desbloquear la copia cifrada desde Comparar y Restaurar. | [V3.0.1](https://github.com/Pachanga12/Kiopia-Desk/releases/tag/v3.0.1) |
| V4.0 | 30 sep 2026 | Renombra el producto y los archivos de recuperación en la USB. Conserva la configuración de la app al actualizar. | [V4.0.0](https://github.com/Pachanga12/Kiopia-Desk/releases/tag/v4.0.0) |
| V4.0.1 | 30 sep 2026 | Corrige los botones del disco cuando coinciden con la actualización de su estado tras una copia. | [V4.0.1](https://github.com/Pachanga12/Kiopia-Desk/releases/tag/v4.0.1) |
| V4.0.2 | 1 oct 2026 | Coloca la tarjeta del tutorial antes de mostrarla para evitar el parpadeo. | [V4.0.2](https://github.com/Pachanga12/Kiopia-Desk/releases/tag/v4.0.2) |
| V4.0.3 | 1 oct 2026 | Muestra el avance al copiar la portable a la USB y avisa una vez si se desconecta durante la operación. También añade Misión y visión a la web. | [V4.0.3](https://github.com/Pachanga12/Kiopia-Desk/releases/tag/v4.0.3) |
| V4.0.4 | 30 nov 2026 | Guía la recuperación después de una interrupción y permite omitir, conservar ambos o reemplazar al restaurar. | [V4.0.4](https://github.com/Pachanga12/Kiopia-Desk/releases/tag/v4.0.4) |
| V4.0.5 | 7 dic 2026 | Protege el respaldo existente si falla el versionado, conserva los archivos eliminados en Restaurar y avisa de copias incompletas. | [V4.0.5](https://github.com/Pachanga12/Kiopia-Desk/releases/tag/v4.0.5) |

## Qué cambia al copiar y recuperar

| Etapa | Qué decide o comprueba la copia | Cifrado y recuperación |
| --- | --- | --- |
| V0.1–V0.5 | La comparación inicial usa tamaño y fecha. A partir de V0.3, el manifiesto se guarda en el destino. | El historial documentado de esta etapa se organiza alrededor de carpetas y manifiestos. Los nombres de las raíces varían según el prototipo. |
| V0.6–V1.0 | Electron asume el acceso a archivos y discos. La beta separa el núcleo y lo cubre con pruebas automatizadas. | El formato temprano de escritorio usa `KopiaDesk_Backup` y `.kopia-data`. |
| V2.0–V2.4 | V2.0 verifica con SHA-256 antes de reemplazar un archivo. V2.2 refuerza la recuperación tras interrupciones y verifica la restauración. | Los controles de BitLocker de esta etapa trabajan con el cifrado del volumen de Windows. |
| V3.0–V3.0.1 | El motor conserva la verificación e incorpora copias cifradas y deduplicación. | Cifrado de contenido y nombres gestionado por Kiopia. Se puede recuperar con contraseña o clave y con las herramientas del disco. El desbloqueo desde Comparar y Restaurar llega en V3.0.1. |
| V4.0–V4.0.5 | Se conservan las capacidades de V3 y se pulen el tutorial, los controles del disco y la instalación de la portable en la USB. | La raíz pasa a `KiopiaDesk_Backup`. En el disco quedan `Abrir-KiopiaDesk.cmd`, `Recuperar-KiopiaDesk.ps1` y, tras el backup, la portable cuando se puede copiar. |

Para recuperar una **USB de prueba de V3**, conserva el ejecutable y las herramientas de la versión que creó el respaldo. V4 cambia la raíz y los nombres de las herramientas. El procedimiento de migración de una USB de V3 a V4 sigue sin validarse. Para el formato actual, consulta la [arquitectura](arquitectura.md) y la [guía de cifrado](../README.md#cifrado-de-las-copias).

La cronología registra optimizaciones de copia. La comparación de velocidad contra Windows sigue pendiente de una prueba con el mismo origen, el mismo destino y condiciones comparables. También queda pendiente repetir en la USB original el caso de copia de la portable corregido en V4.0.3.

## Variantes y archivos locales

- **V3.0 local.** El instalador y la portable coinciden por SHA-256 con ejecutables publicados. El código local agrega una corrección que evita dejar archivos temporales al volver a respaldar archivos que ya comparten un enlace físico, junto con una prueba de regresión. La corrección y la prueba están en V4.0.3. La copia local también contiene diferencias de documentación y web. Conviene conservarla como referencia histórica sin duplicar la corrección en otra rama.
- **Prueba-4, copia (3).** Su base Git es `e5503b0`. Los tres archivos modificados (`main.js`, `renderer/app.js` y `renderer/styles.css`) coinciden byte por byte con el prototipo V0.7 que conserva el archivo local. Si se archiva ese prototipo con su código, un parche con esos tres archivos duplicaría el contenido. La carpeta `dist/` se mantiene como material local de procedencia por verificar.
- **V2.5.0.** El instalador local declara el producto «Kopia Desk v2» y la versión `2.5.0` en sus metadatos de Windows. No apareció una publicación equivalente ni un `package.json` con esa versión en las referencias Git revisadas. Su SHA-256 es `cbef6f75e6f63c299644c568019a526fe45ce4ef1cda67e2be02089d3a03ea3d`. Se conserva como compilación de origen pendiente, sin atribuirle funciones.
- **Compilaciones locales de V4.0.3.** El instalador y la portable de `dist/` tienen SHA-256 distintos de los publicados. La copia local preparada a partir de la publicación sí coincide con GitHub. Esos hashes solo establecen que los ejecutables son distintos.

## Qué conservar en cada sitio

| Destino | Contenido |
| --- | --- |
| Repositorio principal | Este historial, la arquitectura, los enlaces a Releases y, cuando aporten contexto, capturas seleccionadas y revisadas. |
| Ramas o etiquetas históricas | Para preservar V0.1–V0.7 públicamente, preparar instantáneas de código y recursos con su origen documentado. Mantener los instaladores reconstruidos identificados como tales. |
| GitHub Releases | Instalador y portable de versiones con etiqueta de código y archivos identificados. Los Releases existentes cubren las versiones publicadas de la tabla. |
| Archivo local | Compilaciones de prueba sin código identificado, logs, cachés, dependencias, datos personales y copias de trabajo. Revisar los logs de prototipos y las capturas antes de incluir material histórico en Git. |
