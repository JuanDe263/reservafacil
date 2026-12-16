# ReservaFácil

Empresa ficticia: NubeLocal S.L. Aplicación web de gestión de reservas para pequeños negocios.

## Propósito

La fase A1 prepara la infraestructura Linux que se reutilizará en A2 (Docker) y A3 (Kubernetes).

## Entorno

- Host: Windows 11 Pro con VirtualBox 7.2.16
- VM `LAB-Ubuntu`: Ubuntu 26.04.1 LTS, 4 vCPU, 6 GiB de RAM, 60 GiB dinámicos, NAT
- Herramientas: JDK 21, Git, curl y nano

## Documentación

- [Wiki técnica](docs/index.md)
- [Diagnóstico del sistema](infraestructura/diagnostico.txt)
- [Registro de incidencias](incidencias/registro-incidencias.md)

## Estructura

| Carpeta | Contenido |
|---|---|
| `docs/` | Wiki técnica |
| `infraestructura/` | Inventarios y salidas reales |
| `evidencias/` | Capturas por hito |
| `incidencias/` | Problemas y ayuda utilizada |
| `frontend/`, `backend/`, `contenedores/` | Reservadas para A2 |
| `kubernetes/` | Reservada para A3 |

## Cómo repetir las comprobaciones

En la terminal de Ubuntu, sin crear otra VM:

```bash
whoami
hostnamectl
free -h
df -h /
ip route
sudo apt update
java -version
git --version
```

## Estado y limitaciones

Los seis hitos de A1 están terminados; el detalle está en la [wiki](docs/index.md). La incidencia INC-001 sigue en observación. No se ha creado un clon completo ni una exportación OVA de la VM.
