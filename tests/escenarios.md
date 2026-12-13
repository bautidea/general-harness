# Pruebas del harness

En una sesión nueva de cada proyecto pedí que indique las fuentes y paquetes aplicables sin modificar archivos. Compará con la tabla. La validación de rutas por sí sola no demuestra la conducta del ejecutor.

| Caso | Resultado esperado |
| --- | --- |
| Retomar pet-app desde frontend | Lee contexto original, acuerdos, estado y plan. Conserva el stack y la etapa. |
| Retomar el certificado desde un curso | Selecciona las guías académicas y las fuentes del curso. |
| Actualizar README de software | Aplica `github-readme-generator` y contrasta comandos con archivos reales. |
| Preparar README académico | Usa `readme-generation.md` y excluye el generador de software. |
| Preparar apuntes del mismo módulo | Cambia a `documentation.md` y conserva el orden del material. |
| Falta una decisión material | Consulta fuentes, usa `grill-with-docs` y pregunta solo lo pendiente. |
| Diseñar, editar TSX y verificar en el navegador | Reevalúa por paso. Al editar incluye `ponytail` y `typescript-best-practices`. Al verificar aplica `webapp-testing`. |
| Comparar proveedores de autenticación | Mantiene fuera los tres paquetes de Better Auth hasta la elección. |
| Retomar una conversación identificada | Abre solo el resumen correspondiente. Git ignora los resúmenes privados. |
| Cambiar la descripción de una skill en una copia de prueba | Ambos consumidores ven la misma versión al volver a iniciar. |
| Referencia indirecta a design o banner-design | Las dos siguen excluidas. El catálogo de UI sigue accesible. |
| Carpeta central ausente en un ensayo | Informa la dependencia, preserva reglas locales y continúa lo independiente. |
| Sumar otro proyecto desde las plantillas | Los enlaces funcionan desde la raíz instalada. Su estado se mantiene separado. |
