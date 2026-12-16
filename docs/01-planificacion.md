# H01 - Planificación

## Objetivo

NubeLocal S.L. necesita una estación Linux donde desarrollar ReservaFácil y que sirva de base para Docker (A2) y Kubernetes (A3). Se implanta como máquina virtual para no modificar el equipo Windows.

## Inventario

Datos del equipo físico (host), obtenidos con PowerShell. Salida completa: [inventario-host.txt](../infraestructura/inventario-host.txt).

| Recurso | Valor |
|---|---|
| CPU | Intel Core i7-12650H, 10 núcleos, 16 procesadores lógicos |
| RAM instalada | 15,71 GiB |
| Arquitectura | x86-64 (amd64) |
| Disco C: | unos 465 GiB libres |
| Sistema | Windows 11 Pro |
| Hipervisor | VirtualBox 7.2.16 |

[Captura del inventario](../evidencias/H01/H01-01-inventario-host.png), repetido el 16/12/2026. El espacio libre de C: bajó a unos 450 GiB después de crear la VM; el resto de los datos es igual.

## Comparación

| Criterio | Windows 11 | Ubuntu LTS | Rolling release (p. ej. Arch) |
|---|---|---|---|
| Kernel | Windows NT | Linux | Linux |
| Licencia | Propietaria | Principalmente software libre | Principalmente software libre |
| Actualizaciones | Versiones anuales y parches | Versión estable con soporte prolongado | Continuas, sin versiones cerradas |
| Software | Instaladores, Store, winget | APT y repositorios firmados | Gestor propio, versiones muy recientes |
| Docker y Kubernetes | Los contenedores Linux necesitan una capa de virtualización | Nativos | Nativos, con más riesgo de cambios inesperados |

## Configuración propuesta

| Elemento | Decisión |
|---|---|
| Distribución | Ubuntu Desktop 26.04.1 LTS, amd64 |
| Nombre de la VM | LAB-Ubuntu |
| vCPU | 4 |
| RAM | 6 GiB (6144 MB) |
| Disco | VDI dinámico de 60 GiB |
| Red | NAT |

## Justificación

- **Ubuntu LTS:** aporta estabilidad y soporte prolongado. LTS no significa que todos los paquetes tengan la misma cobertura.
- **Versión 26.04.1:** el enunciado propone la 24.04 LTS y admite otra si el profesor la autoriza. El profesor aceptó la 26.04, según indica el alumno. Se usa la 26.04.1, también LTS, cuya ISO ya estaba descargada.
- **amd64:** es la arquitectura del procesador del host.
- **4 vCPU:** bastan para compilar y ejecutar contenedores, y dejan libres la mayoría de los 16 procesadores lógicos.
- **6 GiB de RAM:** es el 38 % de la memoria física. Deja cerca de 10 GiB para Windows.
- **60 GiB dinámicos:** dan margen para las imágenes de A2 y A3, y el archivo solo crece con el uso.
- **NAT:** permite salir a Internet sin exponer la VM a la red del aula.

## Kernel y espacio de usuario

El kernel gestiona CPU, memoria, dispositivos y procesos, y trabaja con privilegios completos. En el espacio de usuario se ejecutan el shell, las bibliotecas y las aplicaciones, que piden servicios al kernel mediante llamadas al sistema. Linux es el kernel; Ubuntu es una distribución que le añade herramientas, paquetes y mantenimiento.

## Conclusión y riesgos

El equipo puede alojar la VM con la configuración propuesta. Riesgos:

- La RAM es el recurso más limitado: conviene cerrar aplicaciones de Windows mientras la VM funciona.
- Windows tiene activo su propio hipervisor, lo que puede reducir el rendimiento de VirtualBox.
- Los materiales del curso están escritos para la 24.04, así que puede haber diferencias menores.
