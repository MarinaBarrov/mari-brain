# Bases: qué calcula mal y cómo arreglarlo · 2026-12-20

Revisado con consultas a Bases (Supabase) el 20/12/2026. Ordenado por cuánto distorsiona los números.

## Código (lo arregla Marina en la app)

1. **`pack_factor` multiplica en vez de dividir.** Hay 17 variantes publicadas con pack_factor distinto de 1. La factura trae el precio de la caja y la tienda vende la unidad, así que el costo unitario tiene que ser `costo de factura / pack_factor`.
   | Variante | Precio | Costo factura (caja) | Bases hoy (× factor) | Correcto (÷ factor) |
   |---|---|---|---|---|
   | Paso 2 BELLA monodosis (unidad) | $5.000 | $16.281 | $162.810 | $1.628 |
   | Paso 1 BELLA TGA monodosis (unidad) | $5.000 | $16.281 | $162.810 | $1.628 |
   | Lash & Brow Cocktail | $7.500 | $24.122 | $241.220 | $2.412 |
   | Micro cepillos Eloise (x12) | $4.199 | $10.800 | $129.600 | $900 |
   | Vincha toalla (x12) | $3.800 | $19.200 | $230.400 | $1.600 |
   Efecto: entre el 13% y el 22% de las líneas de venta de cada mes dan márgenes imposibles (menos de −50% o más de 85%). Prueba de que quedó bien: que esas líneas bajen a 0–1%.

2. **Pedidos sin datos clave.** La tabla `orders` no guarda costo de envío (quién lo paga y cuánto), medio de pago, estado (pagado, despachado, cancelado) ni fechas de pago y despacho. Tiendanube los informa por API. Sin eso, el 60/40 entre transferencia y Mercado Pago es un supuesto, los envíos gratis no entran en el margen y no se ven pedidos trabados. Faltan los pedidos 2464, 2467, 2468 y 2496 (¿cancelados?).

3. **Cargos de importación fuera del costo.** Las facturas no reparten flete, aduana, courier ni IVA español entre los productos. Ejemplo: factura Maxymova del 16/08, USD 3.752 de mercadería más USD 941 de cargos y $30.000 de flete (+26%). Hace falta un campo de "cargos" por factura que se prorratee por valor entre las líneas. El pedido del 17/12 trae además IVA OSS 21% (€270,48) y el traslado de Madrid a Carlos Paz, que se sabe al llegar.

4. **Chequeo de competencia.** 15 de 20 tiendas no devuelven precios (error 429 por bloqueo), León Mayorista lee 0 productos y Dollystoreba trae precio null.

## Datos y configuración (los puede cargar el gerente con el sí de Marina en `/aprobaciones`)

5. **189 variantes publicadas sin vincular a un producto de Bases** (sin fila en `product_aliases`): no tienen costo de factura y el margen sale del costo de Tiendanube o no sale.
6. **Moneda de Maxymova:** las facturas están cargadas en USD y Maxymova factura en EUR. El costo queda ~5% abajo (EUR $1.750 contra USD $1.661).
7. **Descuento doble en Plenitude (factura del 26/11):** el precio unitario ya viene con descuento y además tiene `discount_pct`. Hay que dejar `discount_pct` en 0. Regla para cargar facturas: precio neto o precio de lista más descuento, nunca las dos cosas.
8. **`org_settings`:**
   - `profit_floor_pct` 5 → 25 (mínimo de Marina).
   - `profit_target_pct` 15 → definir.
   - `packaging_pct` 0 y `packaging_per_order` $1.100: confirmar que la fórmula de margen usa el monto por pedido.
   - `free_shipping_from` 0 → 100.000, y `free_shipping_cost` con el costo promedio de Correo Argentino a sucursal.
9. **`fixed_costs`:**
   - Sueldo de Ara $300.000 → $350.000.
   - Sacar el sueldo de Fran ($100.000).
   - El monotributo dice "cat. B" y Marina es categoría C: revisar el monto.
10. **Stock fantasma y vínculos cruzados:**
    - 20 registros de stock viejos: incluye 397 monodosis de Paso 2 BELLA que no existen y dos Probenefit duplicados.
    - Los dos bálsamos Lashnol tienen el mismo precio con costos de $6.900 y $23.000: parece un vínculo cruzado con Lomansa.
    - El Elite de 5 g de Neicha está vinculado también al Master de 5 g.
11. **Caja y deudas:** Bases no guarda saldos ni deudas, así que no puede proyectar la caja. Hoy están en `numeros.md`.
