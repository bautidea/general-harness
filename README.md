# general-harness

Un único ejecutor usa esta copia local para seleccionar herramientas y verificar el trabajo en varios proyectos. Cada proyecto conserva su contexto y sus decisiones.

## Inicio

Ubicá `general-harness/` junto a las carpetas de los proyectos. Abrí el proyecto en el que vas a trabajar con acceso de lectura a esta carpeta. Su `AGENTS.md` debe enlazar el [flujo](workflow.md) y el [selector](.skills/using-superpowers/SKILL.md). Para sumar otro proyecto seguí la [guía de integración](docs/integrar-repositorio.md).

La selección se realiza leyendo Markdown. No requiere instalar un servicio. Los recursos ejecutables de una skill pueden tener requisitos propios. Los enlaces entre repositorios se resuelven en disco y pueden quedar fuera de la vista web de GitHub.

## Qué consultar

| Necesidad | Referencia |
| --- | --- |
| Entender la carga del contexto | [Arquitectura](docs/arquitectura.md) |
| Elegir paquetes | [Condiciones por tarea](skills-por-tarea.md) |
| Revisar restricciones | [Auditoría](auditoria-skills.md) |
| Guardar un acuerdo o retomar una conversación | [Memoria](memory/README.md) y [sesiones](context-session/README.md) |
| Cambiar el comportamiento compartido | [Mantenimiento](docs/mantenimiento.md) y [pruebas](tests/escenarios.md) |
