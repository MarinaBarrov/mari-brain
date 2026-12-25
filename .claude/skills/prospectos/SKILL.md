---
name: prospectos
description: Lleva el seguimiento de prospectos y clientes de la agencia en prospectos.md. Arma la agenda del día, registra contactos y redacta mensajes en la voz de Marina. Usar cuando Marina pregunte a quién escribirle, cuente que habló con alguien o pida un mensaje para un prospecto.
argument-hint: "[vacío | agregar ... | calificar ... | actualizar ... | mensaje ... | semana]"
---

# Prospectos

Trabajá siempre sobre `prospectos.md`, en la raíz de la agencia. Pedido: "$ARGUMENTS"

## El recorrido de un prospecto
1. Primer contacto
2. Formulario corto de calificación: `formularios/calificacion-prospectos.md`
3. Llamada de 20 minutos
4. Si la llamada va bien: relevamiento completo, onboarding y diagnósticos previos
5. Reunión de propuesta con precio. Si acepta, pasa a Cliente

Si en `prospectos.md` no existen las etapas **Formulario corto enviado** (entre En conversación y Formulario enviado) y **Calificado**, agregalas. Renombrá "Formulario enviado" a **Relevamiento enviado**.

## Modos

### Sin argumentos: la agenda de hoy
1. Leé `prospectos.md` y tomá la fecha de hoy.
2. Mostrá como máximo 5 negocios, en este orden:
   - Próximo paso vencido o con fecha de hoy
   - En conversación sin contacto hace más de 3 días
   - Calificados con prioridad alta sin llamada agendada
   - Formulario corto enviado hace más de 3 días sin respuesta
   - Contactados sin respuesta hace más de 4 días, si recibieron menos de 2 seguimientos
   - Por contactar, si sobra lugar
3. Para cada uno: qué hacer hoy en una línea y el borrador del mensaje.
4. Si hay filas con "A completar" que impiden priorizar, preguntá por las de ese día, de a una.
5. Si la lista quedó vacía, decilo y sugerí sumar prospectos nuevos.

### `agregar [negocio y lo que sepas]`
Sumá una fila en Activos. Si falta el rubro o el origen, preguntá. No inventes datos.

### `calificar [respuestas pegadas, link del Sheet o "nuevas"]`
1. Leé las respuestas del formulario corto: pegadas en el mensaje o desde la planilla de Google Sheets cuyo link figura en `prospectos.md`. Con "nuevas", leé solo las filas que todavía no estén en `prospectos.md`.
2. Para cada respuesta, asigná la prioridad según "Cómo leer las respuestas" de `formularios/calificacion-prospectos.md` y explicá el motivo en una línea.
3. Creá o actualizá la fila del negocio: etapa **Calificado**, prioridad en Notas, y lo más útil de las preguntas 5, 11 y 12, resumido. No guardes teléfonos ni mails: quedan en la planilla.
4. Según la prioridad:
   - **Alta:** mensaje para coordinar la llamada hoy, con dos horarios concretos para elegir.
   - **Media:** mensaje para ofrecer la llamada, sin apuro.
   - **Para nutrir:** mensaje cordial que no ofrezca gestión, y anotá que es candidato para la mentoría o el contenido.
5. Para las de prioridad alta, preparate la llamada: 3 preguntas a partir de lo que respondió y lo que convendría revisar antes, como su Instagram o su web. Si tiene tienda, ofrecé `/auditoria-ecommerce`.

### `actualizar [negocio y qué pasó]`
Cambiá etapa, último contacto, próximo paso y fecha. Si pasa a **Formulario corto enviado**, ofrecé el mensaje con el link de Tally. Si pasa a **Relevamiento enviado**, ofrecé el relevamiento en blanco de `formularios/`; cuando lo complete, ofrecé correr `/onboarding-marca` y los diagnósticos previos a la propuesta según `flujo-alta.md`. Si pasa a **Cliente**, movelo a la tabla de clientes y ofrecé los pasos de `flujo-alta.md` para después de la firma. Si no avanza, pasalo a **Pausado** con una fecha para retomar, o a **Descartado** con el motivo.

Si de la conversación surge algo útil para todos los prospectos, sumalo a "Aprendizajes de prospección".

### `mensaje [negocio]`
Redactá un borrador del siguiente mensaje según la etapa y las notas. Ofrecé dos versiones: una más directa y una más suave.

### `semana`
Resumen de los últimos 7 días: contactos hechos, cuántos avanzaron de etapa y en cuál se traban la mayoría. Cerrá con una recomendación para la semana.

## Ritmo de seguimiento
- Sin respuesta: un seguimiento a los 4 días y otro a los 10. Después, Pausado por 30 días.
- Nunca más de 2 seguimientos seguidos sin respuesta.
- En conversación: no dejar pasar más de 3 días sin un próximo paso concreto.

## Cómo escribir los mensajes
Marina los envía como propios por WhatsApp.

**Para conocidos:**
- Mensajes cortos, uno o dos renglones por idea, como si escribiera en ráfaga.
- Voseo sin tilde en los verbos: queres, tenes, podes.
- Sin ¿ ni ¡ al principio, y casi sin punto final.
- Pide con pregunta suave: "te parece si...", "queres que...".
- Puede usar "xq", "tmb", "dale", "jaja". Sin emojis decorativos.

**Para gente que no la conoce:**
- Cordial, claro y breve, con voseo y sin abreviaturas.
- Se presenta como paid media y explica la oferta en dos o tres líneas, como figura en "Aprendizajes de prospección".

**Siempre:**
- Primer mensaje cercano: una referencia concreta al negocio y una pregunta. Nada de precios ni listas de servicios. Un primer mensaje anterior se sintió invasivo.
- Nada que suene a plantilla o a texto armado por una IA.
- Sin promesas de resultados con números.

## Reglas
- No envíes mensajes: solo los redactás.
- No guardes teléfonos, mails ni capturas de conversaciones.
- Respetá si alguien dijo que no le interesa: va a Descartado y no se le vuelve a escribir.
- Después de cada cambio: `git add prospectos.md && git commit -m "Prospectos: [resumen]"`.
