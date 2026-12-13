# Flujo de trabajo

Un único ejecutor conserva el objetivo, las decisiones y la evidencia durante todo el pedido. Realizá el trabajo y la verificación sin delegar. Los enlaces de este documento parten del central. Para las rutas del proyecto, usá la raíz Git del consumidor o la del propio central cuando estés manteniéndolo.

## 1. Entender la entrega

Identificá el proyecto activo, el entregable y su criterio de aceptación. Leé las [preferencias generales](memory/preferencias-generales.md) y las instrucciones locales. Conservá los lineamientos originales y los cambios expresamente aprobados. Una plantilla o una tecnología sugerida no modifica el stack. Aplicá las guías locales específicas al producto, al material académico y al formato solicitado.

Consultá solo la memoria y las fuentes pertinentes del proyecto activo. Al retomar, contrastá el estado con los archivos actuales. Si falta una decisión material tras esa revisión, aplicá `grill-with-docs`, preguntá lo mínimo y continuá el trabajo independiente.

## 2. Ejecutar por operación

1. Ordená las operaciones según sus dependencias. Antes de intervenir en un área, consultá su guía local.
2. Aplicá el [selector](.skills/using-superpowers/SKILL.md) y la [tabla](skills-por-tarea.md) al inicio y al cambiar de operación, alcance o tecnología, incluida la verificación. Los paquetes se leen desde este central. Trabajá sobre los archivos del proyecto activo.
3. Reutilizá las herramientas presentes. Explicá qué resuelve cada dependencia necesaria. Limitá el cambio al alcance pedido. Mantené los criterios locales de aceptación.

## 3. Verificar y corregir

| Resultado pedido | Comprobación pertinente |
| --- | --- |
| Documento o instrucción | Recorré sus enlaces y contrastá la regla con un caso concreto. |
| Actualización de un README | Limitá la edición al alcance pedido. Aplicá la guía del tipo de README solicitado y conservá los acuerdos locales. Distinguí lo previsto de lo que ya se puede ejecutar. |
| Cambio de interfaz | Comprobá en el navegador el recorrido afectado y el estado de error relevante. |
| Cambio de API | Probá una solicitud válida y el rechazo esperado. Revisá la compatibilidad con el cliente. |
| Cambio de persistencia | Comprobá la regla o migración en una base de prueba aislada. |
| Funcionalidad que cruza varias áreas | Además de comprobar cada parte, verificá el resultado desde el punto de entrada del usuario. |

Si una comprobación falla, volvé a la operación responsable, ajustá la selección y repetí la prueba. Si falta un requisito para ejecutarla, registrá qué quedó pendiente y por qué. Cerrá cuando cada resultado pedido tenga evidencia o un impedimento concreto.


## 4. Dejar continuidad

Aplicá la [política de memoria](memory/README.md). Registrá acuerdos duraderos con procedencia, actualizá pendientes relevantes y omití credenciales, datos personales y transcripciones. Respondé con el resultado, las comprobaciones realizadas y los límites pendientes.
