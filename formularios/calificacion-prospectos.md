# Formulario corto de calificación de prospectos

Se manda **antes de la primera llamada**, para saber si conviene hacerla y llegar preparada. Se carga en Tally: 19 preguntas en 6 bloques, unos 3 minutos para completarlo.

Si la llamada va bien, después completa el relevamiento completo, antes de la reunión de propuesta: `relevamiento-nuevos-clientes.md`.

Falta reemplazar [link al portfolio] por el definitivo. El nombre "Marina Barrovecchio" es provisorio, hasta definir el de la agencia.

## Portada

**Título:** Pauta publicitaria con Marina Barrovecchio

**Texto de bienvenida:**

Gracias por tu interés. Este formulario me ayuda a conocer tu negocio antes de hablar, así la llamada va directo a lo importante.

Te lleva unos 3 minutos. Respondé como si me lo contaras por WhatsApp: no hace falta usar términos técnicos.

Lo que inviertas en publicidad se paga directamente a Meta, Google o TikTok. Mi honorario de gestión es aparte y te lo detallo en la llamada.

**Botón:** Empezar

## Preguntas

Cada bloque va en una página distinta de Tally, con un bloque "Page break", así no abruma de entrada.

| N° | Bloque | Pregunta | Tipo en Tally | Opciones o texto de ayuda | Obligatoria |
|---|---|---|---|---|---|
| 1 | Sobre vos | Nombre y apellido | Texto corto | — | Sí |
| 2 | Sobre vos | Nombre de tu negocio | Texto corto | — | Sí |
| 3 | Sobre vos | Instagram del negocio | Texto corto | Ej.: @tunegocio | No |
| 4 | Tu negocio | ¿A qué rubro pertenece? | Opción única | Belleza y estética · Salud y bienestar · Servicios profesionales · Tienda de productos · Gastronomía · Otro | Sí |
| 5 | Tu negocio | ¿Qué vendés y a quién? | Texto largo | Ej.: "Hago lifting de pestañas a mujeres de 25 a 45 años en Carlos Paz" | Sí |
| 6 | Tu negocio | ¿Dónde se concretan tus ventas? | Selección múltiple | WhatsApp · Mensajes de Instagram · Tienda online · Local o consultorio · Agenda de turnos online | Sí |
| 7 | Tu negocio | Link de tu web o tienda online | Texto corto | Si no tenés, escribí "no tengo" | Sí |
| 8 | Experiencia | ¿Hiciste publicidad paga alguna vez? | Opción única | Sí, pauto actualmente por mi cuenta · Sí, con una agencia o freelancer · Probé un par de veces · Solo usé "Promocionar" desde Instagram · Nunca | Sí |
| 9 | Experiencia | ¿Qué resultado tuviste? ¿Qué funcionó y qué no? | Texto largo | Se muestra solo si en la 8 no eligió "Nunca" | No |
| 10 | Experiencia | ¿Tenés configurado el administrador de anuncios y el píxel de Meta? | Opción única | Sí · No · No sé qué es | Sí |
| 11 | Objetivos | ¿Qué querés que haga la publicidad por tu negocio? | Opción única | Vender productos online · Conseguir turnos, consultas o clientes · Que me escriban por WhatsApp · Que me conozca más gente · Lanzar algo nuevo | Sí |
| 12 | Objetivos | ¿Qué sentís que le falta hoy a tu negocio? | Texto largo | Contalo con tus palabras, como si me lo dijeras en persona | Sí |
| 13 | Objetivos | ¿En qué plataformas te interesa pautar? | Selección múltiple | Meta (Instagram y Facebook) · Google · TikTok · ChatGPT · No sé, quiero que me asesores | No |
| 14 | Objetivos | ¿Te interesa sumar alguno de estos servicios? | Selección múltiple | Tienda online lista para vender · Landing page o web · Fotos, reels o contenido UGC · Identidad de marca (brandbook) · Programación de contenido en Meta Business Suite · Automatizar tareas con IA · Por ahora, solo pauta | No |
| 15 | Números | Facturación mensual promedio | Opción única | Ayuda: "Esta información es confidencial." Menos de $1.000.000 · $1.000.000 a $3.000.000 · $3.000.000 a $6.000.000 · $6.000.000 a $10.000.000 · $10.000.000 a $20.000.000 · Más de $20.000.000 | Sí |
| 16 | Números | ¿Cuánto podés invertir por mes en publicidad? | Opción única | Ayuda: "Se paga directo a la plataforma, aparte del honorario." Menos de $200.000 · $200.000 a $400.000 · $400.000 a $800.000 · $800.000 a $1.500.000 · Más de $1.500.000 · Todavía no lo sé | Sí |
| 17 | Números | ¿Cuándo te gustaría arrancar? | Opción única | Ya mismo · En el próximo mes · En 2 o 3 meses · Estoy averiguando | Sí |
| 18 | Contacto | WhatsApp | Teléfono | Con código de área. Ej.: 3541 123456 | Sí |
| 19 | Contacto | Email | Email | — | No |

Montos en pesos argentinos. Los rangos están pensados para emprendimientos chicos y medianos.

## Mensaje de cierre

Va en la página "Thank you" de Tally.

**Título:** ¡Listo, ya tengo tus respuestas!

**Texto:**

Voy a revisar tu caso y te escribo por WhatsApp en las próximas 24 horas hábiles para coordinar una llamada de 20 minutos.

Mientras tanto, podés ver mi trabajo en [link al portfolio].

## Configuración en Tally

1. **Lógica condicional:** mostrá la pregunta 9 solo si en la 8 no eligió "Nunca".
2. **Respuestas a Google Sheets:** conectá la integración para tener todos los leads en una planilla. Anotá el link de la planilla en `prospectos.md`, así `/prospectos` la puede leer.
3. **Aviso por mail:** activá la notificación de cada respuesta nueva para escribir rápido. El primer contacto pesa mucho en el cierre.
4. **Origen del lead:** agregá campos ocultos `utm_source` y `utm_campaign`, y usá links con esos parámetros en historias, bio y anuncios, para saber de dónde llega cada consulta.
5. **Píxel de Meta:** si tu plan de Tally lo permite, conectalo y usá el envío del formulario como evento de conversión en tus propias campañas.

## Cómo leer las respuestas

Criterios ajustados el 25/12/2026, para no dejar afuera clientes como Club Vicla, que invierte unos $200.000 por mes. Revisarlos cuando haya más casos.

- **Prioridad alta:** presupuesto de $200.000 o más, y arranque "Ya mismo" o "En el próximo mes". Escribir ese mismo día.
- **Prioridad media:** presupuesto de $200.000 o más con arranque en 2 o 3 meses, o presupuesto menor a $200.000 con facturación mayor a $3.000.000 y arranque inmediato, en el próximo mes o en 2 o 3 meses. Ofrecer la llamada y evaluar si el número cierra con el fee.
- **Para nutrir:** presupuesto menor a $200.000 y facturación menor a $3.000.000, o "Estoy averiguando". Son candidatos para la mentoría grabada o para contenido, no para gestión.

"Todavía no lo sé" en el presupuesto no define la prioridad: se decide en la llamada según la facturación y la urgencia.
