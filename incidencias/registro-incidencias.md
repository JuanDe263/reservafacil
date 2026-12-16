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

## INC-002 | H02 | GitHub rechaza el token al hacer push

- **Fecha:** 2026-12-15
- **Síntoma:** `git push` responde «Invalid username or token».
- **Comprobaciones:** el token tenía el formato correcto, pero la API de GitHub devolvía 401. Se había guardado por error en un repositorio público.
- **Hipótesis:** GitHub lo anuló automáticamente al detectarlo publicado.
- **Acción:** el alumno creó otro token y no lo guardó en el repositorio.
- **Verificación:** la API devolvió 200 con el token nuevo, y `main` y la etiqueta `H02` se subieron correctamente.
- **Recaída:** a las 13:55 el segundo token también se guardó en un repositorio público y dejó de funcionar después de la primera subida.
- **Medida:** guardar los tokens solo en un gestor de contraseñas.
- **Cierre (2026-12-16):** se creó un tercer token, limitado a `reservafacil` y con caducidad de 7 días, que no se guardó en ningún archivo. `main` y las etiquetas `H03`, `H04` y `H05` se subieron correctamente.
- **Estado:** resuelta.

## Decisiones

- 2026-12-15: el repositorio se mantiene público. El manual lo pedía privado; el profesor autorizó el cambio, según indica el alumno.

- 2026-12-15: en H03, H04 y H05 se usan los ejemplos de la guía como reto. El profesor lo confirmó, según indica el alumno.

- 2026-12-15: se usa Ubuntu 26.04 en lugar de la 24.04. El profesor lo aceptó, según indica el alumno.

## Ayuda externa utilizada

- 2026-12-15: asistente de IA (Claude Code). Ejecutó el inventario, verificó la ISO, creó la VM, manejó el instalador hasta la pantalla de la cuenta, instaló las herramientas y Guest Additions, ejecutó mediante scripts las comprobaciones de H02 a H06 y redactó los borradores de la documentación. El alumno creó la cuenta y completó la instalación.
- 2026-12-16: el mismo asistente, con permiso del alumno, creó el tercer token después de que el alumno verificara su identidad en GitHub, subió los cambios, repitió el inventario para la captura de H01 y preparó la entrega. El alumno dio por buena la planificación de H01.
