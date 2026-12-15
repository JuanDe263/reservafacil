# H06 · Integración, redes y recuperación

## Guest Additions y carpeta compartida

Guest Additions 7.2.16 está activo. La carpeta `A1-evidencias` se monta sola en `/media/sf_A1-evidencias` y se ha comprobado la lectura y escritura desde los dos sistemas. Solo sirve para intercambiar archivos: el repositorio de trabajo está en `~/reservafacil`.

Pruebas: [salida](../infraestructura/integracion-red.txt) y [captura](../evidencias/H06/H06-01-integracion.png).

## Modos de red

| Modo | Qué permite | Resultado en esta VM |
|---|---|---|
| NAT | Salir a internet a través del host | IP 10.0.2.15, DNS correcto y HTTP 200 ([salida](../infraestructura/red-nat.txt)) |
| Red interna | Hablar solo con otras VM de la misma red interna | Sin IPv4, sin ruta y sin internet ([salida](../infraestructura/red-interna.txt)) |
| Puente | Ser un equipo más de la red física | IP y puerta de enlace de la red física, DNS correcto y HTTP 200 ([salida](../infraestructura/red-puente.txt)) |

En la red interna falta la IPv4 porque no hay ningún servidor DHCP. En modo puente la VM recibió una IP de la misma red que el host, así que otros equipos podrían verla. Se probó solo unos segundos, por indicación del alumno, y las IP se ocultaron en la salida.

La VM ha quedado en **NAT**, que basta para descargar software y usar GitHub sin exponerla a la red.

## Instantánea y restauración

1. Se comprobó que el commit `7d3c5c2` y la etiqueta `H02` estaban en GitHub.
2. Con la VM apagada se creó la instantánea `A1-base-antes-docker`.
3. Se arrancó y se creó `~/prueba-restauracion-A1.txt`.
4. Se apagó la VM y se restauró la instantánea.
5. Se arrancó de nuevo y se repitieron las comprobaciones.

| Comprobación | Antes de restaurar | Después de restaurar |
|---|---|---|
| Archivo de prueba | Existe | No existe |
| Último commit | `7d3c5c2` | `7d3c5c2` |
| `git status` | Limpio | Limpio |
| `git fsck` | Sin errores | Sin errores |

**Resultado:** la recuperación funciona. Pruebas: [salidas completas](../infraestructura/verificacion-restauracion.txt), [antes](../evidencias/H06/H06-02-archivo-creado.png) y [después](../evidencias/H06/H06-03-restaurado.png).

## Recuperación desde GitHub

El repositorio se clonó en una carpeta nueva, `~/recuperacion-ud3`, sin tocar el original. Se recuperaron los dos commits y la etiqueta `H02` que había entonces en GitHub, y `git fsck` no encontró errores: [salida](../infraestructura/recuperacion-github.txt).

Clonar recupera solo lo que se ha subido: no recupera la VM ni los programas instalados.

## Instantánea, clonado y exportación

| Método | Para qué sirve | Límite |
|---|---|---|
| Instantánea | Volver rápido a un punto anterior | Depende del disco original: si se pierde, se pierde también |
| Clonado completo | Tener otra VM independiente | Ocupa espacio y, en el mismo disco físico, no protege de su avería |
| Exportación (OVA) | Llevar la VM a otro equipo | Es lenta y pesada; no incluye las instantáneas |

Una instantánea no es una copia de seguridad. La copia externa del proyecto es el repositorio de GitHub, que no incluye el resto de la VM.
