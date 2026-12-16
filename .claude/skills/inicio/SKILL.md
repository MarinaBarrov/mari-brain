---
name: inicio
description: Abre una sesión de trabajo de una marca con la situación actual y la prioridad del día.
disable-model-invocation: true
---

Trabajá con la marca de la carpeta actual. Si la sesión se abrió en la raíz de la agencia, usá la marca indicada en "$ARGUMENTS"; si no hay ninguna, preguntá cuál es.

1. Leé `estado.md`, `decisiones.md` y `numeros.md` de la marca.
2. Fijate qué hay nuevo en `reportes/`.
3. Respondé en menos de 12 líneas:
   - Situación actual
   - La prioridad de hoy y por qué
   - Decisiones cuya fecha de revisión ya llegó
   - El dato que falta, si bloquea algo
4. Si `estado.md` tiene más de 7 días, avisá que puede estar desactualizado.
