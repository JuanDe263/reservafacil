# H03 - Terminal y archivos

> Estado: terminado. El profesor autorizó usar como reto el ejemplo de la guía, según indica el alumno.

## Rutas absolutas y relativas

Una ruta absoluta empieza en `/` y sirve desde cualquier sitio. Una relativa parte del directorio actual. `~` es el directorio personal, `.` el actual y `..` el padre.

| Tipo | Orden | Destino |
|---|---|---|
| Relativa | `cd docs` desde el proyecto | `/home/alumno/reservafacil/docs` |
| Absoluta | `cd /home/alumno/reservafacil/docs` | El mismo directorio |

Estructura creada: [arbol-proyecto.txt](../infraestructura/arbol-proyecto.txt).

## Entrenamiento

Ejemplo del manual, hecho en `~/laboratorio-a1`, fuera del repositorio. Salidas: [entrenamiento-terminal.txt](../infraestructura/entrenamiento-terminal.txt).

| Operación | Orden | Resultado |
|---|---|---|
| Crear | `touch`, `printf ... >` | Archivo con texto |
| Copiar | `cp` | Se conserva el original |
| Renombrar | `mv` | Pasa a `prueba-v2.txt` |
| Comodín | `ls copia/*.txt` | Lista los nombres que coinciden |
| Identificar | `file` | `ASCII text` |
| Localizar | `which ls`, `type cd` | `ls` es un programa; `cd`, una orden interna del shell |
| Eliminar | `rm -i`, tras `pwd` y `ls` | Pide confirmación; no hay papelera |

## Reto individual

**Enunciado:** registrar la solicitud de un cliente ficticio, guardar un respaldo y marcarla como procesada.

Trabajo hecho en `infraestructura/solicitudes`. Salida completa: [reto-archivos.txt](../infraestructura/reto-archivos.txt). Captura: [H03-01](../evidencias/H03/H03-01-reto-archivos.png).

| Paso | Orden | Resultado |
|---|---|---|
| Crear carpetas | `mkdir -p .../{entrada,respaldo,procesadas}` | Tres carpetas |
| Crear la solicitud | `printf ... > entrada/SOL-001.txt` | ID, cliente, solicitud, prioridad y estado |
| Respaldar | `cp entrada/SOL-001.txt respaldo/` | El original se conserva |
| Mover | `mv entrada/SOL-001.txt procesadas/` | `entrada` queda vacía |
| Renombrar | `mv` | `SOL-001-procesada.txt` |
| Cambiar el estado | `sed -i` | De `pendiente` a `procesada` |
| Usar comodines | `ls */SOL-*.txt` | Muestra los dos archivos |
| Comparar | `diff` | Solo cambia la línea 5, el estado |
| Borrar un temporal | `pwd`, `ls` y `rm -i` | Solo se borra `temporal.txt` |

`diff` devuelve el código 1 cuando encuentra diferencias; no es un error. La guía usa `nano` para escribir y editar; aquí se usaron `printf` y `sed` porque las órdenes se lanzaron desde un script. Por el mismo motivo, la confirmación de `rm -i` se envió con `echo y`.

Git no guarda carpetas vacías, así que `entrada` no aparece en GitHub.

## Ayuda consultada

`man cp` muestra el manual completo y se cierra con `q`. `ls --help` da un resumen en la propia terminal.

## Directorios del sistema

| Ruta | Función |
|---|---|
| `/home` | Directorios personales |
| `/etc` | Configuración del sistema |
| `/var` | Datos variables: registros, cachés, colas |
| `/tmp` | Archivos temporales |
| `/boot` | Kernel y archivos de arranque |
| `/dev` | Dispositivos representados como archivos |
| `/proc` | Información virtual de procesos y kernel |
| `/sys` | Información virtual de dispositivos y controladores |

## Incidencias y conclusión

Sin incidencias. No se modificó ningún directorio del sistema.
