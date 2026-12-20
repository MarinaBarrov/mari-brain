# Números: Lashup

## Ventas 2026 (Bases, tabla `orders`, consultado el 20/12/2026)
| Mes | Pedidos | Ventas | Clientas | Ticket | Pauta Meta | Compras según Meta |
|---|---|---|---|---|---|---|
| Ene | 82 | $4.954.873 | 71 | $60.425 | $512.497 | 54 |
| Feb | 51 | $2.534.558 | 46 | $49.697 | $53.456 | 1 |
| Mar | 50 | $3.343.075 | 43 | $66.861 | $57.527 | 11 |
| Abr | 50 | $2.759.292 | 45 | $55.186 | $89.195 | 37 |
| May | 58 | $3.377.357 | 50 | $58.230 | $92.503 | 42 |
| Jun | 48 | $3.806.290 | 44 | $79.298 | $90.982 | 37 |
| Jul | 82 | $5.144.538 | 69 | $62.738 | $232.090 | 59 |
| Ago | 92 | $8.043.853 | 83 | $87.433 | $510.599 | 63 |
| Sep | 69 | $4.590.816 | 60 | $66.534 | $845.794 | 36 |
| Oct | 89 | $7.230.164 | 80 | $81.238 | $484.425 | 53 |
| Nov | 71 | $5.069.120 | 59 | $71.396 | $346.476 | 36 |
| Dic (al 19) | 66 | $4.771.585 | 60 | $72.297 | sin pauta | — |

Lectura: de julio a noviembre la pauta se multiplicó, pero las ventas no crecieron en la misma proporción. En septiembre se gastaron $845.794 y se vendió menos que en agosto. En diciembre no hubo pauta: la estrategia fue retargeting por WhatsApp.

## Parámetros de rentabilidad (Bases, `org_settings`)
- Mercado Pago: 3,9%. Transferencia: 5% de descuento, sobre el 60% de las ventas.
- Plataforma: 2%. Pauta presupuestada: 9% de la venta.
- Packaging: 0% en Bases. La calculadora de Marina usa 3,5% sobre el precio final. **Hay que unificarlo.**
- Piso de margen en Bases: 5%. Objetivo: 15%. **Marina fijó 25% como mínimo: Bases todavía no lo refleja.**
- Modo de costo: reposición (tipo de cambio del día).

## Costos fijos mensuales (Bases, `fixed_costs`)
| Concepto | Monto |
|---|---|
| Sueldo Ara | $300.000 (**Marina dijo el 20/12 que es $350.000**) |
| Sueldo Fran | $100.000 (**Marina dijo el 20/12 que la única que cobra sueldo es Ara**) |
| Monotributo (ARCA + IIBB) | $95.000 |
| Combustible | $80.000 |
| Plan Tiendanube | $27.000 |
| Dominio y hosting | $8.500 por año |
| **Total mensual aprox.** | **$602.700** |

Retiro de Marina: $0 (dato del 20/12). Corregir en Bases el sueldo de Ara ($350.000) y sacar el de Fran: es un cambio en Bases y necesita el sí de Marina. Con esos cambios, los fijos quedan en unos $553.000 por mes.

## Caja y deudas (dato de Marina, 20/12/2026; Marina pidió guardarlo)
| Concepto | Monto | Detalle |
|---|---|---|
| Naranja X (cuenta de Lashup) | $280.360 | captura 20/12 |
| Pago Nube, disponible | $44.536 | captura 20/12 |
| Mercado Pago, disponible | $15.584 | captura 20/12 (el "adelanto disponible" de $102.946 es crédito, no saldo) |
| **Disponible total** | **$340.480** | |
| Pago Nube, futuros ingresos | $380.352 | fechas de liberación sin dato |
| **Deuda:** Mercado Pago, Dinero Plus | $1.983.719 | se pidieron $1.730.000 el 16/12 para pagar a Plenitude. **Un solo pago el 13/01/2027.** |
| **Deuda:** Browlash Essencials | ~$1.529.970 | mercadería de la factura del 19/12 (50 Probenefit y 50 Lashlock), sin pagar. No hay plazo; lo ideal para Marina es pagar antes de enero. |
| **Deuda:** Fran | USD 600 + $1.000.000 | préstamo con el que se pagó el pedido de Maxymova del 17/12. Sin apuro. |
| **A pagar cuando llegue:** traslado del pedido de Maxymova de Madrid a Carlos Paz | sin dato | depende del peso; se sabe cuando llegue a Madrid |

- Marina no retira dinero de Lashup. Solo usa insumos para su propio trabajo de pestañas (no es mucho).
- La única que cobra sueldo es Ara: $350.000 por mes. No cobra aguinaldo.
- Envío gratis: en pedidos de más de $100.000, por Correo Argentino a sucursal. Lo paga Lashup (11 envíos en diciembre al 19/12). Los pedidos sin envío de menos de $100.000 son entregas en Carlos Paz.

## Objetivo
- Margen mínimo del 25% por producto.
- Tope de CPA propuesto para enero: $11.000 por clienta nueva (propuesta del gerente, pendiente de que Marina lo confirme).

## Embudo a medir cada semana
Inversión en pauta → visitas → pedidos → clientas nuevas y recurrentes → CPA → ticket → margen de contribución → LTV/CPA.
