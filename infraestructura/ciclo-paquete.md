# Ciclo del paquete `tree`

| Fase | Orden | Resultado |
|---|---|---|
| Estado inicial | `dpkg -s tree` | No instalado |
| Búsqueda | `apt-cache search --names-only '^tree$'` | Muestra directorios en forma de árbol |
| Consulta | `apt-cache show tree` | Versión 2.3.1-1; depende de `libc6` |
| Simulación | `apt-get -s install tree` | Un paquete nuevo y ninguno eliminado |
| Instalación | `sudo apt-get install -y tree` | `install ok installed` |
| Uso | `tree -L 3` | [Árbol del proyecto](arbol-proyecto-h05.txt) |
| Eliminación | `sudo apt-get remove -y tree` | Un paquete eliminado |
| Estado final | `dpkg -s tree` en una shell nueva | No instalado; `/usr/bin/tree` no existe |

Salidas: [ciclo completo](ciclo-paquete-salida.txt) y [comprobación final](ciclo-paquete-comprobacion.txt).