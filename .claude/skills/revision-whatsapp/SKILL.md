---
name: revision-whatsapp
description: Revisa cómo una marca atiende las consultas por WhatsApp, a partir de chats exportados. Mide tiempos de respuesta, detecta qué hace perder ventas y propone mensajes listos para usar. Usar con marcas que cierran ventas o turnos por WhatsApp, o cuando Marina pida revisar la atención, los mensajes o las respuestas de un cliente.
argument-hint: "[archivos de chats exportados o carpeta]"
---

# Revisión de WhatsApp

En las marcas que venden por WhatsApp, el chat es el checkout: ahí se gana o se pierde la venta que trajo el anuncio. Esta revisión mide cómo se atiende y propone cómo mejorar.

Material recibido: $ARGUMENTS

## 1. El material
Necesitás chats reales exportados desde WhatsApp Business, en `.txt` o `.zip`. Lo ideal son entre 20 y 40 consultas de las últimas 4 semanas, incluyendo fines de semana y consultas que no terminaron en venta.

Si no hay material, no sigas. Dale a Marina este pedido para el cliente:
> "Para revisar la atención necesito que me exportes unas 20 conversaciones de consultas de este último mes, incluidas las que no se concretaron. En WhatsApp Business: abrís el chat, tocás el nombre, Exportar chat, Sin archivos. Me las podés mandar todas juntas."

Pedí también, si las tienen: capturas del mensaje de bienvenida, del mensaje de ausencia, de las respuestas rápidas y de las etiquetas.

Nunca escribas a la marca haciéndote pasar por un cliente.

## 2. Privacidad
- Trabajá los chats en una carpeta temporal fuera del repositorio. No los copies a `reportes/` ni los subas a git.
- En el informe, reemplazá nombres y teléfonos por "Consulta 1", "Consulta 2", etc.
- Si citás frases textuales, que no identifiquen a nadie.

## 3. Medir
Calculá con código, no a ojo. Los exports pueden venir como `dd/mm/aa, HH:MM - Nombre: mensaje` o `[dd/mm/aa, HH:MM:SS] Nombre: mensaje`. Identificá cuál es la marca y cuál el cliente.

Por cada consulta:
- Fecha, día y hora del primer mensaje
- Tiempo hasta la primera respuesta de una persona, sin contar los automáticos
- Si se ofreció el siguiente paso (clase de prueba, turno, presupuesto, link de pago) y cuántos mensajes tardó
- Si se dio el precio y cuándo
- Cómo terminó: agendó o compró, quedó sin respuesta del cliente, quedó sin respuesta de la marca, o dijo que no
- Si hubo seguimiento cuando el cliente dejó de responder

En total:
- Tiempo de respuesta: mediana y peor caso, separando días de semana, fines de semana y fuera de horario
- Porcentaje de consultas que llegan al siguiente paso
- Dónde se cortan las conversaciones que no avanzan
- Preguntas y objeciones más repetidas, con frases textuales anonimizadas

Indicá siempre cuántas consultas hay detrás de cada número. Con menos de 20, aclará que es orientativo.

## 4. Revisar la calidad
- **Primer mensaje:** ¿saluda con el nombre de la marca? ¿Pregunta lo necesario para orientar, como para quién es, la edad o el objetivo? ¿O responde solo con una lista de precios?
- **Siguiente paso:** ¿se ofrece claro y con días y horarios concretos, o queda en "cualquier cosa avisame"?
- **Objeciones:** ¿se responden las dudas del `marca.md`?
- **Tono:** ¿coincide con el del `CLAUDE.md` de la marca? ¿Se usan palabras prohibidas?
- **Herramientas de WhatsApp Business:** mensaje de bienvenida, mensaje de ausencia, respuestas rápidas, etiquetas y catálogo. ¿Están, sirven y están actualizados?

## 5. Entregable
Guardá el informe en `reportes/AAAA-MM-DD_revision-whatsapp.md` de la marca.

1. **En una frase:** qué está haciendo perder más consultas.
2. **Números:** tabla de tiempos y resultados, con la cantidad de consultas.
3. **Dónde se pierden las ventas:** los 3 puntos principales, cada uno con un ejemplo anonimizado.
4. **Mensajes listos para usar**, en el tono de la marca y sin emojis de relleno:
   - Bienvenida, que pregunte lo necesario para orientar
   - Ausencia para fuera de horario y fines de semana, con cuándo se responde
   - Ofrecimiento del siguiente paso con días y horarios
   - Respuesta a las 2 objeciones más frecuentes
   - Seguimiento a las 24 horas para quien dejó de responder
5. **Etiquetas sugeridas** para medir el embudo: consulta, prueba o turno agendado, asistió, compró, no avanzó.
6. **Qué no pude revisar.**

Actualizá `estado.md` con lo más urgente y sumá a `aprendizajes.md` lo que tenga evidencia.

Terminá diciéndole a Marina en 3 líneas lo más importante.
