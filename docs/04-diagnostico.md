# H04 - Diagnóstico

> Estado: terminado. El profesor autorizó usar el registro de ejemplo de la guía, según indica el alumno.

## Estado de CPU, RAM y disco

Salida completa: [diagnostico.txt](../infraestructura/diagnostico.txt).

| Recurso | Host (Windows) | Invitado (Ubuntu) |
|---|---|---|
| Procesador | 16 procesadores lógicos | 4 vCPU del mismo modelo |
| RAM | 15,71 GiB | 5,3 GiB visibles, 3,9 disponibles |
| Disco | unos 465 GiB libres al hacer el inventario | 58 GB en `/`, 44 libres |
| Kernel | Windows NT | Linux 7.0.0-48-generic |

- **Memoria:** hay margen y la swap no se usa. `available` estima lo que se puede usar sin recurrir a swap.
- **Disco:** la raíz está al 21 %. Ese dato no indica el espacio libre del host.
- **Procesos:** `gnome-shell` es el que más memoria usa (7,5 %), normal por ser el escritorio. Es una observación puntual, no un consumo sostenido.

## Redirecciones y tuberías

`{ ...; } > diagnostico.txt 2>&1` reúne la salida y los errores de varias órdenes en un archivo. `ps ... | head -n 11` pasa la lista a `head`, que deja el encabezado y diez procesos.

## Registro asignado y formato

[reto.log](../infraestructura/registros/reto.log) contiene las cinco líneas del ejemplo de la guía. Cada línea empieza por el nivel (`INFO`, `WARN` o `ERROR`), seguido de un espacio y un mensaje. No tiene fechas.

El archivo no se modificó: su SHA-256 es el mismo antes y después del análisis.

## Patrones, recuentos y resultados

| Orden | Para qué sirve | Resultado |
|---|---|---|
| `wc -l < reto.log` | Contar líneas | 5 |
| `grep -n '^ERROR '` | Buscar errores | 2: líneas 2 (red) y 4 (disco) |
| `grep -n '^WARN '` | Buscar avisos | 1: línea 3 (memoria) |
| `cut`, `sort` y `uniq -c` con tuberías | Contar por nivel | 2 ERROR, 2 INFO y 1 WARN |
| `find . -type f -name '*.log'` | Localizar registros | `./registros/reto.log` |
| `ls /ruta-inexistente 2> archivo` | Guardar solo el error | Mensaje en `error-ejemplo.txt` |

`^` obliga a que la palabra esté al principio de la línea. Así no se cuenta un mensaje que mencione «ERROR» en medio del texto.

Resultados: [errores](../infraestructura/resultados_registros/errores.txt), [advertencias](../infraestructura/resultados_registros/advertencias.txt), [resumen](../infraestructura/resultados_registros/resumen.txt) y [salida completa](../infraestructura/analisis-registro.txt). Captura: [H04-01](../evidencias/H04/H04-01-filtrado.png).

**Límites:** el registro indica que hubo un error de red y otro de disco, pero no la causa ni el momento. Es un registro de ejemplo: no describe fallos de esta VM.

## Incidencias y conclusión

Sin incidencias. La VM tiene recursos suficientes para continuar.
