---
name: aprobaciones
description: Muestra a Marina lo que los agentes de Lashup dejaron listo para aprobar y ejecuta lo que ella apruebe. Usar cuando Marina diga /aprobaciones, "qué tengo para aprobar" o apruebe un ítem.
disable-model-invocation: true
---

1. Leé `aprobaciones.md`. Si está vacío, decilo en una línea.
2. Mostrá cada ítem en 2 o 3 líneas: qué es, cuánto cuesta o impacta, y cómo se revierte. Ordenalos por urgencia.
3. Esperá la respuesta de Marina ítem por ítem: aprobado, rechazado o cambiar.
4. Ejecutá solo lo que Marina aprobó en esta conversación, y solo con las herramientas que tengas:
   - Enviar un mail o borrador de Gmail ya armado: mostrale el texto final antes de enviarlo.
   - Cambios de datos en Bases (costos, pack_factor, parámetros): mostrá la consulta y el antes y el después.
   - Cambios en la tienda o en Meta que no puedas hacer desde acá: dejale los pasos exactos para hacerlo en 2 minutos, o asignalo como tarea a quien corresponda.
5. Pasá cada ítem resuelto a `decisiones.md` (aprobado o rechazado, con el motivo si lo dio) y sacalo de `aprobaciones.md`.
6. Commit y push con el mensaje "Aprobaciones AAAA-MM-DD".

Un sí vale para ese ítem, no para los siguientes ni para ítems parecidos en el futuro.
