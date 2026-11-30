# Pruebas de Kiopia Desk con USB física

Corrida del 30 de noviembre de 2026 en Windows, con el motor de Kiopia del commit `e5bea7b` ejecutado directamente con Node.js. El destino fue una Kingston DataTraveler 3.0, unidad E:, etiqueta PRUEBA 1, con exFAT.

## Copia y restauración de dos versiones completas

Se usaron las carpetas V4.0.1 (30-09-2026) y V4.0.2 (01-10-2026) de la colección de Vídeos, con código, documentación e instaladores. Se copiaron a una carpeta temporal de la USB con `copyFileVerified` y se restauraron a una carpeta temporal del PC con `restoreFileVerified`. Cada etapa usó hasta tres archivos en paralelo. Se compararon el tamaño y SHA-256 de cada archivo restaurado con su original.

| Origen | Archivos | Bytes | Copia verificada | Restauración |
| --- | ---: | ---: | ---: | ---: |
| V4.0.1 | 54 | 292 684 586 | 44,09 s | 3,10 s |
| V4.0.2 | 54 | 292 682 749 | 41,97 s | 3,15 s |
| **Total** | **108** | **585 367 335** | **86,06 s** | **6,24 s** |

Los totales se calcularon antes de redondear. Coincidieron los 108 hashes y los recuentos de archivos en el respaldo y en la restauración. Se retiraron ambas carpetas temporales al terminar. Son tiempos de una corrida con posible caché del sistema. La comparación final con los originales se hizo fuera de los tiempos de copia y restauración.

## Regresiones de la auditoría

| Caso | Corrección | Resultado |
| --- | --- | --- |
| Respaldo dañado al restaurar sobre un archivo existente | Se compara el hash del manifiesto antes de reemplazar el archivo de destino. | En la USB física, se rechazó el respaldo dañado y se conservó el archivo existente. |
| Cambio de volumen entre la copia y el guardado del manifiesto | Se pasa el identificador esperado al guardado del manifiesto. | Con los volúmenes reales conectados, la función de comparación reconoció la USB y rechazó el identificador de otro disco. Queda pendiente intercambiar físicamente dos unidades con la misma letra y comprobar el guardado desde la interfaz. |
| Actualización de la portable con copia incompleta | Se comprueban los bytes escritos y el tamaño del temporal antes del reemplazo. | La portable de 93 176 027 bytes se copió con 12 avisos de progreso y SHA-256 idéntico. Al acortar el origen durante una actualización de prueba, se conservó la portable anterior. |
| Espacio insuficiente para mantener dos copias de la portable | Se exige espacio para el temporal completo más la reserva. | La prueba automatizada simula espacio insuficiente y confirma que se conserva la portable anterior. |

## Fallas provocadas con archivos de 197 MB

| Falla controlada | Resultado |
| --- | --- |
| Se cambió un byte en la copia del instalador V4.0.1 (197 231 442 bytes) guardada en la USB. | La restauración devolvió `BACKUP_CORRUPTED`. El archivo preexistente del PC conservó su SHA-256 y se limpió el temporal. |
| Se truncó una copia local del instalador V4.0.2 después de escribir 100 663 296 de 197 230 444 bytes en la USB. | El proceso de actualización de la portable rechazó la copia incompleta. El archivo anterior conservó su SHA-256 y se limpió el temporal. |
| Se reintentó la actualización con el instalador V4.0.2 intacto. | La copia terminó y el SHA-256 del archivo nuevo coincidió con el original. |

Los instaladores sirvieron como datos de prueba. La interrupción se provocó truncando una copia temporal del origen. Se retiraron las carpetas de prueba del PC y de la USB. Ambos fallos se manejaron como se esperaba y la corrida no requirió cambios de código.

## Alcance

La corrida de las dos carpetas cubrió copia completa y restauración sin cifrar con el motor de Kiopia. Las pruebas de esta sección usaron archivos reales como datos, sin ejecutar los instaladores. Queda pendiente medir contra el Explorador o Robocopy con un protocolo comparable, y repetir el flujo desde la aplicación empaquetada.
