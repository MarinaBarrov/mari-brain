# Proveedores y reglas de precio

Fuente: lo que dijo Marina (nov y dic 2026). Las facturas están en Bases (`invoices`, `invoice_items`, `suppliers`).

| Proveedor | Qué compramos | Condición | Regla de precio de venta |
|---|---|---|---|
| Maxymova (importación, EUR) | Línea Bella, Supreme, lifting y laminado | Importación directa. Hay que sumar flete, aduana y otros cargos, que no siempre vienen en la factura | Margen mínimo del 25% |
| Charito Ferrari | Kits y productos de lifting | 35% de descuento sobre el precio profesional de su lista | Precio profesional de la lista + $500 |
| Plenitude Academy | Oily Glue Balm, Full Btox | — | Precio de Plenitude + $500, sin bajar los precios que ya están por encima |
| Lashnol | Lifting Lotion 1, Setting Lotion 2 | — | Margen mínimo del 25% |
| The Lion Beauty | Lifting, extensiones | El precio de lista ya trae el descuento; no hay descuento aparte | Margen mínimo del 25% |
| Neicha | Adhesivos | Lista actualizada en dic 2026 | Margen mínimo del 25% |
| Tienda Sofía | Adhesivo Lomansa y otros | — | Margen mínimo del 25% |

Las reglas "+ $500" son el precio de base. Si con esa regla el margen da menos del 25%, se le avisa a Marina: la decisión es suya.

## Maxymova: cómo se compra (dato de Marina, 20/12/2026)
- Factura en euros (confirmado en el presupuesto S/2026/22010 del 17/12). En Bases las facturas viejas figuran en USD: hay que revisarlas.
- Se envía a una dirección de Madrid porque Marina es monotributista C y no puede importar directo a Argentina. Por eso la factura trae IVA español (OSS 21%) y envío dentro de la UE.
- El traslado de Madrid a Carlos Paz se cobra según el peso.
- Pedido del 17/12 (presupuesto S/2026/22010): €1.558,48 con IVA, ya pagado con el préstamo de Fran. Llega en enero. Trae tubos de 10 ml de Bella (30 de Paso 2, 20 de Paso 1 + TGA y 10 de Paso 1), After Lift, Goccia, Amino Prep, Growth Booster y cera. No trae monodosis de Paso 2 BELLA porque Maxymova no tenía stock.

## Cobertura de stock (de `org_settings`)
- Proveedor local: 1 mes.
- Importación: 3 meses.

## Productos que ya no se venden
- Maxymova Paso 1 Original.
