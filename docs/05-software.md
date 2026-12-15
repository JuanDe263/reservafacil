# H05 - Software y mantenimiento

> Estado: terminado. El profesor autorizó usar `tree`, el ejemplo de la guía, según indica el alumno.

## Herramientas

Estado previo e instalación: [instalacion-herramientas.txt](../infraestructura/instalacion-herramientas.txt). Versiones: [software-versiones.txt](../infraestructura/software-versiones.txt).

| Herramienta | Antes | Después | Uso |
|---|---|---|---|
| JDK | No instalado | 21.0.13.1 | `javac` compila y `java` ejecuta |
| Git | No instalado | 2.53.0 | Control de versiones |
| curl | No instalado | 8.18.0 | Peticiones de red |
| nano | 8.7.1 | 8.7.1 | Editor de texto |

## Órdenes de APT

| Orden | Efecto |
|---|---|
| `apt update` | Actualiza los índices; no instala versiones nuevas |
| `apt upgrade` | Actualiza los paquetes instalados |
| `apt remove` | Elimina un paquete y puede conservar su configuración |
| `apt purge` | Elimina también la configuración que gestiona el paquete |
| `apt autoremove` | Propone retirar dependencias que ya no se necesitan |

APT consulta repositorios y resuelve dependencias. `dpkg` gestiona los paquetes ya instalados.

## Ciclo del paquete asignado

Se usó `tree`, que no estaba instalado. Detalle: [ciclo-paquete.md](../infraestructura/ciclo-paquete.md). Capturas: [eliminación](../evidencias/H05/H05-01-eliminacion-paquete.png) y [comprobación](../evidencias/H05/H05-02-comprobacion-shell-nueva.png).

Antes de instalar y de eliminar se simuló la operación con `apt-get -s` para revisar la propuesta. Se usaron `apt-get` y `apt-cache`, equivalentes a `apt` y más adecuados para scripts.

**Resultado que podía confundir:** tras eliminar el paquete, `command -v tree` seguía mostrando `/usr/bin/tree`. Bash recuerda la ruta de los programas que ya ha ejecutado. En una shell nueva no aparece y el archivo no existe.

## Servicio consultado

`systemctl status systemd-journald` muestra `active (running)`. Es el servicio que recoge los registros del sistema. Solo se consultó; no se detuvo ni se reinició.

## Incidencias y conclusión

Sin incidencias. APT propuso retirar cabeceras de un kernel anterior y no se ejecutó `autoremove`.
