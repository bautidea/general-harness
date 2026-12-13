# Integrar un repositorio

1. Comprobá que `git rev-parse --show-toplevel` devuelve la raíz del proyecto y que desde allí podés leer `../general-harness/workflow.md`. El nombre del directorio central debe ser estable.
2. Adaptá [la entrada](../templates/AGENTS.md) al `AGENTS.md` de la raíz. Preservá las instrucciones y enlaces existentes. Las rutas de la plantilla se resuelven una vez instalada.
3. Revisá [acuerdos](../templates/proyecto.md) y [estado](../templates/actual.md). Si el proyecto carece de equivalentes, instalalos en `harness/memory/proyecto.md` y `harness/context-session/actual.md`. Adaptá [la guía](../context-session/README.md), la plantilla y el `.gitignore` de sesiones. Para versionar `actual.md` agregá `!/actual.md` a ese archivo.
4. Identificá los entregables especializados y vinculá sus guías locales. Probá desde la raíz y desde una subcarpeta antes de retirar copias anteriores. Verificá que las sesiones privadas se ignoren y el conocimiento compartido permanezca versionado.

Si falta acceso, informá la ruta, conservá las reglas locales y resolvé lo independiente. No descargues paquetes ni cambies configuración global para suplir el central.
