# Arquitectura

Al iniciar, el `AGENTS.md` del proyecto identifica sus fuentes y resuelve `../general-harness/` desde la raíz Git. El [flujo](../workflow.md) combina las restricciones locales con las condiciones de la [tabla](../skills-por-tarea.md). El [selector](../.skills/using-superpowers/SKILL.md) lee únicamente los paquetes pertinentes y sus referencias necesarias.

Un README de un módulo sigue la guía académica de ese proyecto. Al editar el README de un servicio, el selector usa `github-readme-generator`. Si el pedido abarca ambos, separá las operaciones y verificá cada resultado con su propia guía.

El paquete resuelve recursos desde su carpeta. El directorio de ejecución y los archivos de salida corresponden al proyecto activo. Los permisos del entorno siguen vigentes. La carpeta `.skills/` se consulta explícitamente. El sistema no requiere registro global ni enlaces simbólicos.

Referencias de Codex para [instrucciones](https://learn.chatgpt.com/docs/agent-configuration/agents-md) y [skills](https://learn.chatgpt.com/docs/build-skills).
