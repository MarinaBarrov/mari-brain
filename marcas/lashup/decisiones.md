# Decisiones: Lashup

La más nueva va arriba. Solo se anota lo que Marina confirmó.

## 2026-12-26 · Limpieza de la tienda: 129 variantes ocultas
- **Decisión:** ejecutar la tarea "Limpiar la tienda". Lo hizo el gerente en Tiendanube el 26/12: 129 variantes publicadas sin stock y sin ventas nunca quedaron ocultas (Masscaku 58, Russian Elite 43, extensiones The Lion Beauty 13, adhesivos Neicha Easy/Master+/Vibe 6, DeceMars 3, parches de silicona 2, guantes de nitrilo 1). Se despublicaron 3 kits viejos sin stock ni ventas ("KIT advance para lamimakers" y los dos "KIT starter pack pro"). Se corrigió la marca del Bálsamo AWA (de Lomansa a The Lion Beauty) y el color "CAPUCCHINO" de Tinta Líquida pasó a "CAPPUCCINO".
- **Criterio:** stock 0 en Bases y en la tienda (verificado en vivo antes de ocultar), sin ventas contando la historia del producto. Quedaron afuera los digitales y todo Maxymova que llega con la importación. Eran 139; 7 eran digitales y 3 de Maxymova.
- **Quién la tomó:** Marina, el 26/12.
- **Cómo se revierte:** volver a poner visibles las variantes de `reportes/stock/2026-12-26_ocultar.json` y republicar los 3 kits.
- **Pendiente (Ara, desde el admin):** sacar los agotados de la home y corregir "espezante" (no está en el menú principal). El tema Recife no se edita desde acá.

## 2026-12-26 · Recordatorio del corte de fin de año a la comunidad
- **Decisión:** el martes 29/12 a la mañana sale un mensaje a los 4 grupos de la comunidad de WhatsApp: el 31/12 se despacha solo a la mañana lo pagado hasta las 18 h del 30/12 (delivery en Carlos Paz, pagado hasta las 11 h); el 1/1 no se despacha; el 2/1 se vuelve a despachar. Variante A o B según si el correo recibe los sábados. Texto en `reportes/logistica/2026-12-26.md`, sección 4.2.
- **Quién la tomó:** Marina, el 26/12. **Ejecución:** Ara, dentro de su tarea de despacho (estaba en el tope de 5 tareas).
- **Cómo se revierte:** un mensaje enviado no se revierte.
- **Cómo sabremos si funcionó:** pedidos pagados el 29 y el 30/12 antes de las 18 h.

## 2026-12-26 · Los envíos de la tarea de reactivación quedan autorizados
- **Decisión:** los WhatsApp que manda la tarea programada de reactivación y que quedan registrados en el CRM se toman como autorizados por Marina. El gerente no los marca como alerta: los informa y mide sus resultados.
- **Quién la tomó:** Marina, el 26/12.
- **Cómo se revierte:** sacar la línea de `CLAUDE.md` de Lashup.

## 2026-12-26 · Mensajes de WhatsApp A a D salen hoy
- **Decisión:** salen hoy, sábado 26/12, los borradores A (33 frecuentes dormidas), B (8 que hicieron un curso), C (9 con el aviso pendiente; versión del 26/12: Oily Glue Balm, Full Btox y bálsamos Lashnol, sin Paso 1 ni Paso 2 Lashnol sueltos ni Kit Charito) y D (19 nuevas de diciembre; a las de afuera de Córdoba que compraron del 19 al 24/12, cuando les llegue el pedido). Sin cupones ni fechas de llegada. E sigue pendiente para el 4–9/1.
- **Quién la tomó:** Marina, el 26/12. **Ejecución:** los envía Ara (tarea en Bases). Textos en `reportes/crm/2026-12-26.md` (A, B y D iguales a los del 25/12).
- **Cómo se revierte:** un mensaje enviado no se revierte.
- **Cómo sabremos si funcionó:** compras de esas 69 clientas hasta el 9/1 (hoy compraron 2 de las 51 originales).

## 2026-12-25 · Aviso de Lashnol, Plenitude y Charito Ferrari a 40 clientas de 2025
- **Decisión:** enviar por WhatsApp el aviso de ingreso de Lashnol, Plenitude y Charito Ferrari a 40 clientas de una sola compra de julio a septiembre de 2025 (38 enviados, 2 sin WhatsApp; registrado en el CRM el 25/12 a las 12:38).
- **Quién la tomó:** Marina (lo confirmó el 26/12; no había pasado por `aprobaciones.md`).
- **Cómo sabremos si funcionó:** compras de esas 38 hasta el 8/1. Seguimiento en el CRM el 28/12.

## 2026-12-25 · Adhesivos Neicha Elite cargados en la tienda
- **Decisión:** cargar en Tiendanube el stock contado por Marina: Elite (+) 2g 4, Elite (+) 5g 5 y Elite 3g 5 (en la publicación "Adhesivo Elite", a $29.300).
- **Motivo:** la factura de Neicha del 27/10 trajo 15 unidades que nunca se cargaron; la tienda las mostraba agotadas.
- **Quién la tomó:** Marina, el 25/12. **Ejecución:** el gerente, el 25/12.
- **Cómo se revierte:** volver las tres variantes a 0.
- **Cómo sabremos si funcionó:** ventas de Elite hasta fin de enero (no se vendía ninguno desde el 02/10).
- **Aprendizaje:** al recibir una compra hay que cargar el stock en la tienda el mismo día. Falta 1 Elite (+) 2g de esa factura.

## 2026-12-25 · Kits Lashnol: se arman 6 y se ajusta el stock de la tienda
- **Decisión:** armar 6 kits Paso 1 + Paso 2 Lashnol (pomos 10 ml) con los pomos sueltos, no 8. Quedan sueltos 1 Paso 1 y 3 Paso 2.
- **Motivo:** el kit estaba en 0 y vendió 7 en 30 días (~$159.000/mes de venta perdida); los sueltos casi no venden (1 Paso 1 en 30 días). 6 kits cubren ~3 semanas, hasta el pedido de enero.
- **Quién la tomó:** Marina, el 25/12.
- **Ejecución:** el gerente ajustó el stock en Tiendanube el 25/12 (kit 0 → 6, Paso 1 suelto 7 → 1, Paso 2 suelto 9 → 3). No se arman antes: en Lashup los kits se arman en el momento del pedido (Marina, 25/12).
- **Margen (estimación):** a $47.900, 28,6% sin packaging y 25,1% con packaging, con el costo de los pomos de la factura de Plenitude del 26/11.
- **Cómo se revierte:** volver el stock a kit 0, Paso 1 7 y Paso 2 9.
- **Cómo sabremos si funcionó:** kits vendidos hasta el 15/01.

## 2026-12-25 · Cajas x10 de Paso 1 BELLA armadas
- **Decisión:** armar 5 cajas por línea, no 8. Lo hizo Marina el 25/12, con conteo de las sueltas.
- **Resultado:** Etanolamina 6 cajas y 204 sueltas; TGA 5 cajas y 127 sueltas (la caja que faltaba es la del pedido 2531).

## 2026-12-23 · Aviso de fiestas versión 3 aprobado
- **Decisión:** reemplazar la versión 2 de la barra de la tienda por la versión 3, con el horario de corte del 24 y el 31/12 (texto en `reportes/logistica/2026-12-22.md`; versión 3b de respaldo en `reportes/logistica/2026-12-23.md`).
- **Quién la tomó:** Marina, el 23/12 a la mañana.
- **Motivo:** la versión 2 prometía llegada antes de Navidad fuera de Córdoba y eso ya no se cumple.
- **Ejecución:** el gerente no tiene acceso a Tiendanube en esta sesión, así que la publicación la hace Marina (o Fran). Si se publica después de las 18 h del 23/12, va la 3b.
- **Cómo se revierte:** volver a la versión 2.
- **Resultado:** (pendiente: confirmar que quedó publicado)

## 2026-12-20 · Regla de compras de enero a marzo de 2027
- **Decisión:** no se compra nada que no se haya vendido. Cada reposición sale de lo que ya rota, con cobertura de un mes como máximo, y se paga con lo que entra, sin crédito. El stock parado se convierte en plata con kits y combos desde enero.
- **Motivo:** operar deja plata (margen de contribución estimado de ~37,6%), pero hay $8,38M a costo sin ventas en 90 días contra $340.480 en caja, y ese stock se financió con deuda cara: el crédito de Mercado Pago cuesta $253.719 de interés en menos de un mes. Además, la importación vía Madrid suma IVA español (21%) y el traslado, que no están en los costos de Bases.
- **Quién la tomó:** Marina.
- **Cómo sabremos si funcionó:** la caja al 13/01 alcanza para el crédito sin pedir otro; el stock inmovilizado baja mes a mes; no entra deuda nueva hasta marzo.
- **Resultado:** (completar a fin de marzo)

## 2026-12-20 · Lashlock: no se devuelve a Browlash; se arman kits con Probenefit
- **Decisión:** el Lashlock sobrante (entraron 50, se venden unos 4 por mes) no se devuelve. Se arman kits Lashlock + Probenefit con menos margen para que se vendan. Es una excepción al 25% que decidió Marina.
- **Quién la tomó:** Marina.
- **Precio del kit (Marina, 20/12):** $47.400 (15% menos que comprarlos por separado a $55.800; margen ~15% con pauta incluida, ~24% sin pauta). Costo de los dos ~$31.200.
- **Cómo sabremos si funcionó:** kits vendidos y unidades de Lashlock en stock a fin de enero.
- **Hecho el 20/12:** kit publicado con 25 unidades (https://www.lashup.com.ar/productos/kit-lashlock-probenefit-1-5-lnh80/). Probenefit y Lashlock quedaron con 25 unidades sueltas cada uno. Falta cargar el peso y las medidas del kit.

## 2026-12-20 · No se hace el pedido de reposición a Maxymova que propuso compras
- **Decisión:** se descarta el pedido de $1,31M que había armado compras-importaciones. Ya hay un pedido del 17/12, pagado, que llega en enero (ver `proveedores.md`). **Corrección del 20/12:** no hay monodosis de Paso 2 BELLA en el depósito; las 397 de Bases son registros viejos. Paso 2 BELLA sigue agotado hasta que llegue el pedido (trae 30 tubos de 10 ml).
- **Quién la tomó:** Marina.

## 2026-12-20 · Precios al 25% con packaging para Plenitude, Lashnol, Probenefit y Lashlock
- **Decisión:** llevar estos productos al 25% de margen contando comisiones de Bases (15,56%, con 9% de pauta) más packaging del 3,5%:
  | Producto | Antes | Nuevo |
  |---|---|---|
  | Oily Glue Balm (Plenitude) | $19.999 | $25.400 |
  | Full Btox (Plenitude) | $24.499 | $30.500 |
  | Kit Lashnol Paso 1 + Paso 2 (pomos 10 ml) | $44.999 | $59.900 |
  | Paso 1 LASHNOL 10 ml | $23.600 | $29.900 |
  | Paso 2 LASHNOL 10 ml | $23.600 | $29.900 |
  | Kit laminado One Step + Gel (Lashnol) | $46.600 | $59.800 |
  | Probenefit 1.5 | $24.500 | $26.300 |
  | Lashlock | $26.900 | $29.500 |
- **Motivo:** con el costo corregido quedaban entre 7% y 21% (con packaging). En Plenitude se deja de lado la regla "+$500" porque no llega al 25%.
- **Supuesto:** el costo de Plenitude está corregido por el descuento duplicado de la factura del 26/11 (estimación hasta que Fran lo confirme).
- **Quién la tomó:** Marina.
- **Cómo se revierte:** volver a la columna "Antes" en Tiendanube.
- **Cómo sabremos si funcionó:** unidades vendidas en los 30 días siguientes contra los 30 anteriores (Oily 12, Btox 9, kit Lashnol 6, Probenefit 16, Lashlock 4) y margen en pesos de cada uno.
- **Resultado (20/12):** se cargaron en la tienda precios distintos de los aprobados en 7 de los 8 productos. Solo Probenefit quedó en $26.300. Quedaron así: Oily $22.400, Btox $26.500, Kit Lashnol $47.900, Paso 1 y Paso 2 Lashnol $25.900, One Step $49.800 y Lashlock $27.500. Con packaging, esos precios dejan entre 11% y 21% de margen. **Marina confirmó el 20/12 que fue a propósito:** quedan esos precios, debajo del 25% salvo Probenefit, como excepción decidida por ella.

## 2026-12-20 · Aviso de fiestas aprobado
- **Decisión:** publicar la versión 2 del aviso (en `reportes/logistica/2026-12-20.md`) en la tienda y en la comunidad de WhatsApp.
- **Quién la tomó:** Marina.
- **Resultado:** publicado el 20/12 en la barra de anuncios. Reemplazó los avisos "ENVIOS A TODO EL PAÍS" y "DESPACHAMOS ENTRE 24 Y 48 HS HABILES".

## 2026-12-20 · Despachos de fiestas
- **Decisión:** se despacha todos los días excepto los domingos, el 25/12 y el 1/1 (también el 24 y el 31/12).
- **Quién la tomó:** Marina.
- **Pendiente:** confirmar el delivery en Carlos Paz y el horario de corte.

## 2026-12-20 · Pedidos locales recién en enero
- **Decisión:** no se hacen los pedidos a Charito, Tienda Sofía, The Lion Beauty, Neicha II ni Plenitude hasta enero. Se rechaza la propuesta de compras del 20/12 (unos $560.000).
- **Quién la tomó:** Marina.
- **Riesgo anotado:** según stock-reposicion, el Kit Paso 1 y 2 de Charito (7 u, vende ~12/mes) y el adhesivo Lomansa (6 u, vende ~10/mes) alcanzan para unos 17–18 días: se agotarían alrededor del 6–7/1.
- **Cómo sabremos si funcionó:** quiebres de esos productos antes de que entre el pedido de enero.

## 2026-12-20 · Lashup pasa a ser una marca de la agencia en Mari Brain
- **Decisión:** el cerebro de Lashup vive en `agencia/marcas/lashup`, con especialistas propios, y todo se sube a un repo privado de GitHub.
- **Motivo:** las corridas del gerente quedaban en conversaciones sueltas, sin memoria entre un día y otro.
- **Quién la tomó:** Marina.
- **Cómo sabremos si funcionó:** los partes diarios quedan en `reportes/diarios/` y el gerente no repite propuestas que ya se descartaron.
- **Resultado:** (completar)

## 2026-12 · Diciembre sin pauta en Meta
- **Decisión:** en diciembre no se pauta. Se hace retargeting a público tibio y caliente por WhatsApp. En enero se sale a buscar clientas nuevas.
- **Motivo:** guardar la plata para comprar Maxymova; la importación de Bella llega en enero.
- **Quién la tomó:** Marina.
- **Cómo sabremos si funcionó:** ventas de diciembre contra noviembre, con la pauta en cero.
- **Resultado:** al 19/12, $4,77M en 66 pedidos, contra $5,07M de todo noviembre con $346.476 de pauta.

## 2026-12 · Margen mínimo del 25%
- **Decisión:** ganar por lo menos un 25% en cada producto, sin importar la competencia.
- **Motivo:** igualar los precios de la competencia no estaba dejando ganancia.
- **Quién la tomó:** Marina.
- **Resultado:** (pendiente: llevar el piso de Bases al 25%)

## 2026-12 · Sin cupones en diciembre
- **Decisión:** no se dan cupones en diciembre porque es un mes fuerte. En enero o febrero sí.
- **Quién la tomó:** Marina.

## 2026-12 · Se deja de vender Maxymova Paso 1 Original
- **Quién la tomó:** Marina.

## 2026-11 · Reglas de precio de Plenitude y Charito Ferrari
- **Decisión:** precio del proveedor + $500. En Plenitude no se bajan los precios que ya están por encima.
- **Quién la tomó:** Marina.

## 2026-11 · Medios de pago
- **Decisión:** solo Mercado Pago (liberación a 35 días) y Pago Nube, más 5% off por transferencia.
- **Quién la tomó:** Marina.

# Propuestas pendientes de aprobación
Desde el 20/12 las propuestas pendientes están en `aprobaciones.md` (tope de CPA de $11.000 y plan del stock inmovilizado incluidos).
