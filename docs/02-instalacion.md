# H02 - Instalación

## Objetivo y requisitos

Instalar Ubuntu Desktop 26.04.1 LTS en una VM de VirtualBox 7.2.16 y comprobar que funciona. Los recursos se justifican en [la planificación](01-planificacion.md).

## Integridad de la ISO

El SHA-256 calculado con `Get-FileHash` coincide con el publicado en `releases.ubuntu.com`. Detalle: [hash-iso.txt](../infraestructura/hash-iso.txt). No se verificó la firma GPG del archivo de hashes, así que se confía en la descarga por HTTPS del sitio oficial.

## Configuración y procedimiento

Configuración completa: [configuracion-vm.txt](../infraestructura/configuracion-vm.txt).

1. Crear la VM `LAB-Ubuntu`: 4 vCPU, 6144 MB de RAM, VDI dinámico de 60 GiB, EFI y NAT.
2. Conectar la ISO y arrancar el instalador en modo interactivo.
3. Elegir idioma y teclado español, selección predeterminada de aplicaciones y sin software privativo.
4. Borrar el disco virtual, el único conectado, y usarlo entero sin cifrado: es un laboratorio sin datos reales.
5. Crear el usuario `alumno`, el equipo `lab-ubuntu` y la zona horaria Europe/Madrid.
6. Reiniciar e iniciar sesión.

## Verificación

Salidas completas: [verificacion-instalacion.txt](../infraestructura/verificacion-instalacion.txt) y [apt-update.txt](../infraestructura/apt-update.txt).

| Comprobación | Resultado | Interpretación |
|---|---|---|
| `whoami`, `hostnamectl` | `alumno`, `lab-ubuntu` | Identidad de la VM, no la de Windows |
| `/etc/os-release` | Ubuntu 26.04.1 LTS | Versión de la distribución |
| `uname -r`, `uname -m` | 7.0.0-48-generic, x86_64 | Versión del kernel y arquitectura |
| `lscpu` | 4 CPU | Las vCPU asignadas |
| `free -h` | 5,3 GiB en total, 3,9 disponibles | Menos de 6 GiB porque parte queda reservada |
| `lsblk` | `sda` de 60 GB, raíz ext4 en `sda2` | Es el disco virtual; arranca desde él |
| `df -h /` | 21 % usado, 44 GB libres | Espacio del invitado, no del host |
| `ip -br a`, `ip route` | 10.0.2.15, salida por 10.0.2.2 | Direcciones propias del NAT de VirtualBox |
| `getent hosts` | Devuelve direcciones | Funciona la resolución de nombres |
| `apt update` | Contacta con los repositorios | Hay salida a Internet |

Capturas: [instalador](../evidencias/H02/H02-02-instalador-iniciado.png) y [escritorio](../evidencias/H02/H02-03-escritorio-ubuntu.png).

## Incidencias y conclusión

El primer arranque de la ISO terminó en *kernel panic* y el segundo funcionó: ver INC-001 en el [registro](../incidencias/registro-incidencias.md). Ubuntu queda instalado, con red y repositorios operativos.
