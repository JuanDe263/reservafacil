# Registro de incidencias

## INC-001 | H02 | Kernel panic al arrancar el instalador

- **Fecha:** 2026-12-15
- **Síntoma:** en el primer arranque de la ISO aparece «KERNEL PANIC! Fatal exception in interrupt».
- **Evidencia:** [captura](../evidencias/H02/H02-01-kernel-panic-instalador.png)
- **Comprobaciones:** el hash de la ISO coincide con el oficial. El log de VirtualBox indica «VT-x is not available» y el uso de NEM, porque Windows tiene activo su hipervisor.
- **Hipótesis (no demostrada):** inestabilidad de VirtualBox al funcionar sobre el hipervisor de Windows.
- **Acción:** apagar la VM y arrancar de nuevo, añadiendo una consola serie para registrar el error si se repetía.
- **Verificación:** el segundo arranque superó ese punto con los mismos recursos.
- **Estado:** en observación; causa no confirmada.
- **Impacto:** ningún dato perdido; el disco virtual estaba vacío.

## Ayuda externa utilizada

- 2026-12-15: asistente de IA (Claude Code). Ejecutó el inventario, verificó la ISO, creó la VM, manejó el instalador hasta la pantalla de la cuenta, instaló las herramientas y Guest Additions, ejecutó mediante scripts las comprobaciones de H02 a H06 y redactó los borradores de la documentación. El alumno creó la cuenta y completó la instalación.
