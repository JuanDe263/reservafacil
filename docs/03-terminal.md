# H03 - Terminal y archivos

> Estado: entrenamiento hecho. **Pendiente el reto individual asignado por el profesor.**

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

[PENDIENTE: enunciado, comandos y resultados del reto asignado]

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

Sin incidencias en el entrenamiento. No se modificó ningún directorio del sistema.
