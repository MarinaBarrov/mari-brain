---
name: prospectos
description: Lleva el seguimiento de prospectos y clientes de la agencia en prospectos.md. Arma la agenda del día, registra contactos y redacta mensajes en la voz de Marina. Usar cuando Marina pregunte a quién escribirle, cuente que habló con alguien o pida un mensaje para un prospecto.
argument-hint: "[vacío | agregar ... | actualizar ... | mensaje ... | semana]"
---

# Prospectos

Trabajá siempre sobre `prospectos.md`, en la raíz de la agencia. Pedido: "$ARGUMENTS"

## Modos

### Sin argumentos: la agenda de hoy
1. Leé `prospectos.md` y tomá la fecha de hoy.
2. Mostrá como máximo 5 negocios, en este orden:
   - Próximo paso vencido o con fecha de hoy
   - En conversación sin contacto hace más de 3 días
   - Contactados sin respuesta hace más de 4 días, si recibieron menos de 2 seguimientos
   - Por contactar, si sobra lugar
3. Para cada uno: qué hacer hoy en una línea y el borrador del mensaje.
4. Si hay filas con "A completar" que impiden priorizar, preguntá por las de ese día, de a una.
5. Si la lista quedó vacía, decilo y sugerí sumar prospectos nuevos.

### `agregar [negocio y lo que sepas]`
Sumá una fila en Activos. Si falta el rubro o el origen, preguntá. No inventes datos.

### `actualizar [negocio y qué pasó]`
Cambiá etapa, último contacto, próximo paso y fecha. Si pasa a **Formulario enviado**, ofrecé el formulario en blanco de `formularios/`. Si pasa a **Cliente**, ofrecé correr `/onboarding-marca` y movelo a la tabla de clientes. Si no avanza, pasalo a **Pausado** con una fecha para retomar, o a **Descartado** con el motivo.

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
