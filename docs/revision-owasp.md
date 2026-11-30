# Revisión defensiva con OWASP Top 10:2025

Revisión local del 30 de noviembre de 2026. Se inspeccionaron la web estática, el proceso principal y el renderer de Electron, el puente IPC, el manejo de copias y los flujos de compilación y publicación. OWASP Top 10 es una guía de riesgos web. Para la app de escritorio se aplicó a las superficies equivalentes, como IPC y archivos locales. [OWASP Top 10:2025](https://top10.owasp.org/2025/es/)

| Categoría | Resultado y seguimiento |
| --- | --- |
| A01 · Control de acceso | Electron mantiene listas de orígenes, destinos de restauración y discos. Las comprobaciones de pertenencia en [core.js](../lib/core.js) son léxicas. Priorizar la validación de rutas reales y componentes reparse en las operaciones sobre disco, con pruebas defensivas en rutas temporales. La web inspeccionada es estática y carece de cuentas y backend propio. |
| A02 · Configuración | Se verificaron CSP en la web y el renderer, aislamiento de contexto, sandbox, y bloqueo de navegación y ventanas en Electron. Queda validar la política efectiva en la app empaquetada y las cabeceras del despliegue. |
| A03 · Cadena de suministro | Se revisaron el lockfile y los workflows. Se aplicaron actualizaciones compatibles con el manifiesto existente. npm marcó 13 paquetes antes y 6 después, todos moderados. Las acciones de GitHub se referencian mediante etiquetas de versión. Revisar fijación de acciones y probar el empaquetado con las nuevas dependencias. |
| A04 · Criptografía | El formato local usa cifrado autenticado mediante AES-CBC y HMAC, y PBKDF2 para la contraseña. Las pruebas existentes cubren archivos alterados y recuperación con PowerShell. Queda revisar de forma independiente el formato, sus límites y su compatibilidad histórica. |
| A05 · Inyección | Se revisaron los puntos de salida DOM y las llamadas al sistema. No se detectaron usos de `innerHTML`, `insertAdjacentHTML` ni `eval` en el renderer y la web inspeccionados. Queda ampliar la revisión de los límites IPC y de los argumentos de PowerShell. |
| A06 · Diseño | La copia y la restauración verifican los archivos antes de reemplazar el destino. Las pruebas físicas previas cubrieron corrupción y copia incompleta. Queda probar el cambio de volumen entre la copia y el guardado desde la interfaz. |
| A07 · Autenticación | La web inspeccionada carece de inicio de sesión. En la app se revisaron el desbloqueo con contraseña o clave de recuperación y el vínculo de la clave abierta con el disco. Queda revisar las transiciones de bloqueo en la app empaquetada. |
| A08 · Integridad | Se comprobaron la integridad del lockfile y las verificaciones de copia. El README documenta que los instaladores se distribuyen sin firma. Priorizar la firma y la publicación de sumas verificables para una futura entrega. |
| A09 · Registro y alertas | El respaldo genera informes y el renderer muestra errores de copia y restauración. Queda comprobar qué eventos de seguridad quedan registrados y revisar que los registros no incluyan secretos. |
| A10 · Condiciones excepcionales | Las pruebas reproducen cancelación, fallos de lectura o escritura, y corrupción. El ensayo con USB física cubrió una actualización incompleta y una restauración dañada. Queda ejercer una desconexión física y la recuperación desde la interfaz. |

## Dependencias

`npm audit fix --package-lock-only --ignore-scripts` actualizó versiones dentro de los rangos existentes, incluido Electron a 43.8.13 y electron-builder a 26.18.1. La segunda ejecución de `npm audit` informó cero paquetes críticos o altos y seis moderados, ligados a electron-builder y minimatch. La solución automática propuesta pasa por electron-builder 25.1.0, un cambio mayor hacia atrás. Se dejó pendiente evaluar una solución compatible y verificar los artefactos Windows antes de publicarlos.

Esta revisión cubre código y dependencias locales. Quedan por validar la web desplegada, el instalador y la aplicación empaquetada.

## Correcciones posteriores

- **A01.** Se añadió una comprobación de componentes con `lstat` en las rutas de origen autorizadas y en operaciones de backup, restauración y metadatos. Rechaza enlaces simbólicos y uniones de directorio detectadas y permite crear rutas nuevas. La prueba automatizada usa una unión de Windows. La validación no garantiza contención si un componente cambia después de comprobarlo.
- **A03.** Se fijó `minimatch` 11.0.1 para las dos dependencias de empaquetado afectadas (`@electron/universal` y `app-builder-lib`). Los consumidores de otras ramas de `minimatch` conservan su resolución. `npm ci --ignore-scripts` y el análisis de npm devolvieron cero alertas para el árbol resuelto. Las 171 pruebas y el lint pasaron.

Se verificó una copia y restauración normal en la Kingston exFAT con la comprobación de rutas activa. La compilación aislada de Windows x64 generó la portable y el instalador con Electron 43.8.13. Se confirmó que el código actualizado estaba dentro de `app.asar` y que la portable incluida en el empaquetado coincidía por SHA-256. Queda pendiente ejecutar el flujo desde la interfaz instalada.
