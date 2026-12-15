# H04 - Diagnóstico

> Estado: informe del sistema hecho. **Pendiente el registro individual asignado por el profesor.**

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

[PENDIENTE: registro individual]

## Patrones, recuentos y resultados

[PENDIENTE: comandos, totales y enlaces a `infraestructura/resultados_registros/`]

## Incidencias y conclusión

Sin incidencias en el diagnóstico. La VM tiene recursos suficientes para continuar.
