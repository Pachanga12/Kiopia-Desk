# Verificación de la web de Kiopia Desk

Revisión del 30 de noviembre de 2026. La versión local de la web se sirvió por HTTP en localhost y se probó con Chromium, Playwright y axe. La descarga se cotejó con GitHub Releases.

| Área | Comprobación |
| --- | --- |
| Descargas | V4.0.3 era la publicación más reciente al revisar. Se cotejaron los nombres, tamaños, URLs y sumas SHA-256 de instalador y portable. Los siete enlaces externos de la página respondieron HTTP 200. |
| Navegación | Once enlaces internos con destinos únicos. Se comprobó el menú en móvil, su cierre con Escape y la devolución del foco. |
| Demo | Archivo seleccionable con teclado, cifrado de ejemplo, contraseña incorrecta y correcta, y devolución de foco. Cuando WebCrypto no está disponible, la página identifica la vista simulada. |
| Versiones y preguntas | Se abrieron las 19 entradas del historial y se probaron las teclas Inicio, Fin y flechas. Se verificaron las preguntas desplegables. |
| Adaptación | Se probó a 1440, 390 y 320 píxeles sin desbordamiento horizontal de la página. Se probó movimiento reducido y navegación y descarga sin JavaScript. |
| Accesibilidad | Se corrigió la semántica de la lista de la demo y se quitó la transición que reducía temporalmente el contraste del historial. La comprobación automatizada WCAG A/AA de axe devolvió cero infracciones en los estados probados. Queda pendiente la verificación manual con lector de pantalla. |
| Imágenes | Se convirtieron cuatro capturas a WebP sin pérdida y se comprobaron los píxeles decodificados. Pasaron de 431 857 a 224 928 bytes. Se verificó la carga de todas las imágenes. |

## Al actualizar la descarga

Actualiza en `web/index.html` el atributo `data-version-publicada`, la versión visible, los enlaces directos, los tamaños y las sumas SHA-256 a partir de los datos de GitHub Releases. Añade la nueva entrada a `web/versiones.js` y comprueba que coincide con la versión marcada como disponible. Conserva el enlace a la última publicación para que siempre haya una ruta directa a Releases.

Los resultados de navegador corresponden a la copia local. Repite las pruebas en GitHub Pages al desplegar los cambios.

## Historial con V4.0.4

Se verificó en Chromium a 1440, 390 y 320 píxeles que los 19 tramos conectan los centros de los 20 hitos. El último hito termina la línea. La selección de V4.0.4 se comprobó en los tres tamaños.
