# Mantenimiento y recuperación

La copia local se comparte en vivo. Los consumidores pueden leer cambios sin confirmar. Para trabajar en aislamiento creá otra carpeta de trabajo con `git worktree add -b cambio-harness ../prueba-harness` desde el central y probá con consumidores de ensayo que apunten a esa carpeta. Verificá los [escenarios](../tests/escenarios.md) antes de integrar. Reiniciá la sesión del consumidor para que vuelva a leer las instrucciones.

Para cada paquete compará nombre, carpeta, selector, recursos y efectos. Conservá licencias y documentación. Actualizá la auditoría al cambiar los permisos o las condiciones de uso. Versioná correcciones, ampliaciones compatibles y cambios incompatibles con el tercer, segundo y primer número de versión respectivamente.

Para revertir una integración, recuperá los archivos afectados desde el punto de partida de ese consumidor, preservando cambios posteriores y sesiones privadas. Verificá la entrada local antes de desconectar el central. Referencias iniciales de la migración del 13 de diciembre de 2026, `pet-app` en `633ecae` y `Professional-AI-Engineer-Certificate` en `3832f99`. Para corregir una versión central ya compartida, revertí únicamente el cambio responsable y repetí las pruebas en los consumidores.
