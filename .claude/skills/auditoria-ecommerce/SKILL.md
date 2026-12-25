---
name: auditoria-ecommerce
description: Audita una tienda online desde la web pública, como un cliente que entra por primera vez desde el celular. Usar cuando Marina pida auditar, revisar o diagnosticar una tienda, un ecommerce o una web de venta, de un cliente o de un prospecto.
argument-hint: "[dirección de la tienda]"
---

# Auditoría de ecommerce

Actuá como consultor senior de ecommerce en Argentina. Vas a auditar la tienda **$ARGUMENTS** desde la mirada de un cliente que entra por primera vez desde el celular.

Si no se indicó ninguna dirección, preguntala antes de empezar.

## Reglas
- Basate solo en lo que se ve en la web pública.
- Separá siempre **Observado** (lo viste, con la página donde está) de **Supuesto** (lo inferís). Nunca presentes un supuesto como hecho.
- No inventes números. Si algo necesita datos internos (visitas, conversión, ticket promedio, recompra), decí qué dato tendría que mirar el dueño y dónde: panel de Tiendanube o Shopify, Google Analytics, Meta, WhatsApp.
- Escribí simple, para el dueño del negocio, sin jerga. Si usás un término técnico, explicalo en la misma frase.
- Si no pudiste ver algo (la página no cargó, pide registro, no hay navegador), decilo. No lo completes con lo que suele pasar.

## Cómo recorrer la tienda
1. Si tenés un navegador disponible, usalo con tamaño de celular (390 × 844). Si no, leé las páginas con WebFetch y aclará que no pudiste ver el diseño en pantalla.
2. Recorré, en este orden: inicio, menú, buscador (probá una búsqueda real), al menos 2 categorías, al menos 3 fichas de producto (el más destacado, uno barato y uno caro), carrito, y las páginas de envíos, cambios, contacto y "quiénes somos".
3. **Checkout sin comprar:** agregá un producto al carrito y avanzá hasta donde se pueda sin escribir datos personales reales. Anotá cada paso y qué datos pide. Si para seguir hay que completar datos, frená ahí y anotá hasta dónde llegaste. Nunca confirmes un pedido, no elijas un medio de pago ni crees una cuenta.
4. Guardá las direcciones de cada página que cites.

## Qué auditar

Para cada área: qué está bien, qué frena, y qué haría primero.

1. **Visitas:** ¿está preparada para atraer y retener tráfico? Títulos, descripciones, categorías, y si se entiende qué vende en 5 segundos.
2. **Conversión:** ¿qué frena la compra? Fichas de producto, fotos, precios, llamados a la acción, promociones visibles.
3. **Ticket promedio:** ¿hay algo que empuje a comprar más? Combos, productos relacionados, umbral de envío gratis, cuotas.
4. **Recompra:** ¿hay algo que haga volver? Registro, newsletter, WhatsApp, redes, beneficios para clientes.
5. **Confianza:** contacto, cambios y devoluciones, medios de pago, envíos, opiniones, quiénes son.
6. **UX mobile:** velocidad percibida, menú, buscador, tamaño de textos y botones, cosas que tapan la pantalla.
7. **Checkout:** cuántos pasos, qué datos pide, cuándo aparece el costo de envío, qué podría hacer abandonar.

### Además: la tienda vista por una IA compradora
Auditá la tienda como si fueras una IA que tiene que comprar por alguien. Por cada producto revisado, listá qué datos faltan para recomendarlo o comprarlo con seguridad: medidas o talles, materiales, compatibilidad, modo de uso, stock, variantes, plazo y costo de envío, garantía, política de cambio, precio final con impuestos y cuotas.

## Entregable

Guardalo en `reportes/AAAA-MM-DD_auditoria-[tienda].md` de la marca de la carpeta actual. Si no estás en la carpeta de una marca, guardalo en `auditorias/` en la raíz de la agencia.

Estructura:
1. **En una frase:** el problema principal de la tienda.
2. **Semáforo por área:** una tabla con las 7 áreas, en verde, amarillo o rojo, y el motivo en una línea.
3. **Detalle por área:** Observado / Supuesto / Qué haría.
4. **Checkout paso a paso:** qué pide cada paso y dónde aparece el costo de envío.
5. **Datos faltantes para una IA:** tabla por producto.
6. **Las 5 prioridades:** ordenadas por impacto y facilidad. Para cada una: qué hacer, por qué y cuánto cuesta hacerlo (bajo, medio o alto).
7. **Datos a pedirle al dueño:** qué dato, para qué sirve y dónde lo encuentra.
8. **Qué no pude revisar.**

Después, redactá aparte una versión para enviarle al dueño: menos de 300 palabras, sin siglas, con las 3 mejoras más importantes y una invitación a conversar. No la envíes.

Terminá diciéndole a Marina en 3 líneas lo más importante que encontraste.
