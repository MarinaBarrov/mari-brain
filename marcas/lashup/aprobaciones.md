# Aprobaciones pendientes

Lo que los agentes dejaron listo y solo sale con el sí de Marina. Se aprueba con `/aprobaciones` en Claude Code.
Cada ítem lleva: fecha, agente, qué es, por qué, cuánto cuesta o impacta, dónde está el borrador y cómo se revierte.
Lo aprobado o rechazado se mueve a `decisiones.md` y se borra de acá.

## Pendientes

### 2026-12-20 · gerente · Cargar en Tiendanube el stock real de Paso 2 BELLA monodosis
- **Qué:** Marina confirmó que las monodosis están; Bases tiene 397 en registros viejos y la tienda muestra 0. Ara cuenta el 21/12 (separando sueltas y sets x10) y se carga ese número.
- **Por qué:** vende ~118 monodosis por mes; 397 son ~$2M a precio de venta (estimación) y ~3 meses de cobertura. Sin Paso 2 también se frenó el Paso 1.
- **Cómo se revierte:** volver el stock a 0.

### 2026-12-20 · gerente · Corregir costos fijos en Bases
- **Qué:** en `fixed_costs`, sueldo de Ara de $300.000 a $350.000 y sacar el sueldo de Fran ($100.000). Retiro de Marina: $0.
- **Por qué:** lo que dijo Marina el 20/12. Los fijos pasan de $602.708 a unos $552.700 y baja el punto de equilibrio.
- **Cómo se revierte:** volver a los valores anteriores.

### 2026-12-20 · precios-margen · Precios de los rezagados (lo de Plenitude, Lashnol, Probenefit y Lashlock ya se aprobó el 20/12)
Margen con comisiones de Bases (15,56%) sin packaging. Si se aplica el mismo criterio que Marina eligió el 20/12 (con packaging del 3,5%), hay que recalcular.

| Producto | Actual | Propuesto | Margen antes → después | Ventas 30d |
|---|---|---|---|---|
| Brow Laminating Gel | $25.900 | $42.000, o dejarlo para un combo en enero (recomendado: 0 ventas desde mayo) | −11,8% → 25,1% | 0 |
| Russian Elite W 6mm 3D / 4D / 5D | $10.101 / $11.333 / $14.700 | $12.400 / $13.900 / $17.400 (igual que sus hermanas) | ~18–21% → ~30,6% | 0 |
| Pinza Chita N°53 (3 var.) / Puma N°44 (2 var.) | $29.300 / $28.200 | $32.100 / $30.800 | ~19,5% → 25,1% | 0 |

- **Compras pide además, para cuando llegue la mercadería:** tubos Bella ≥ $47.400; Supreme tubos ≥ $53.800, Discovery y monodosis x5 ≥ $29.900; Mini Film $2.400; despublicar o ajustar la variante vieja de caja Bella x10 a $30.000 (deja 15%). Detalle en `reportes/compras/2026-12-20.md`.
- **Dato a revisar:** los dos bálsamos Lashnol están al mismo precio ($40.100) con costos de $6.900 y $23.000; parece un vínculo cruzado en Bases.
- **Cómo se revierte:** volver al precio anterior en Tiendanube.

### 2026-12-20 · retargeting-crm · Mensajes de WhatsApp a 51 clientas (5 segmentos)
- **Qué:** 2 VIP dormidas, 25 frecuentes dormidas del último año, 17 avisos de Plenitude/Lashnol pendientes, 6 nuevas de oct/nov sin mensaje y 1 recurrente sin mensaje. Sin cupones. Los envía Ara con la fecha de corte que apruebes.
- **Por qué:** el aviso de Plenitude/Lashnol trajo 16 compras por $1,07M desde el 27/11 (14 de 272 dormidas contactadas compraron, contra 2 de 587 no contactadas; no es prueba controlada). Las 31 frecuentes dormidas compraban en conjunto unos $0,82M por mes (techo, no venta asegurada).
- **Ojo:** el segmento 3 empuja marcas que hoy dejan 10–16% de margen. Recomiendo mandarlo solo si aprobás la suba de precios de arriba.
- **Costo:** tiempo de Ara. **Borradores:** `reportes/crm/2026-12-20.md`.
- **Cómo se revierte:** un mensaje enviado no se revierte; si no lo aprobás, no sale.

### 2026-12-20 · gerente · Llevar el margen mínimo de Bases al 25%
- **Qué:** en `org_settings`, `profit_floor_pct` de 5 a 25 (el objetivo de 15 a 25 o más, según digas). Lo hago desde `/aprobaciones` mostrando la consulta y el antes y el después.
- **Por qué:** fijaste 25% el 16/12 y Bases sigue en 5%, así que marca en alarma una sola variante.
- **Costo:** ninguno. **Cómo se revierte:** volver los valores a 5 y 15.

### 2026-12-20 · gerente · Tope de CPA de $11.000 para la pauta de enero (estaba en `decisiones.md` como propuesta)
- **Por qué:** de julio a noviembre 2026 se gastaron $2,42M y entraron 167 clientas nuevas (CPA ~$13.300; septiembre $26.400), contra ~$2.900 en el mismo período de 2025. En diciembre, sin pauta, entraron 18 nuevas al 19 contra 17 en noviembre con pauta (pocos casos).
- **Impacto:** pone un techo de gasto por clienta nueva; con margen de contribución estimado ~37,6%, el punto de equilibrio con pauta al 9% sube de ~$1,6M a ~$2,1M de venta por mes.
- **Cómo se revierte:** se cambia el tope antes de lanzar.

### 2026-12-20 · ventas-rentabilidad · Cursos: al menos uno en febrero
- **Por qué:** de mayo a noviembre los cursos sumaron 33 inscripciones por $3,27M (8,8% de la venta, ~$468.000/mes, casi sin costo cargado). En diciembre, $0. Febrero fue el mes más flojo de 2026 ($2,53M).
- **Qué falta:** las fechas, los cursos y los precios los definís vos; y el costo de cada curso para medir el aporte real.
- **Cómo se revierte:** no se publica.

### 2026-12-20 · stock-reposicion · Ocultar 173 variantes publicadas sin stock que nunca vendieron
- **Qué:** ocultarlas en Tiendanube (lo hace Ara dentro de su tarea "Limpiar la tienda"). **Por qué:** limpia la tienda; no mueve plata. **Lista:** se saca de Bases con la consulta del agente. **Cómo se revierte:** volver a publicarlas.

### 2026-12-20 · stock-reposicion · Plan para el stock inmovilizado (sin descuentos en diciembre)
- **Dato nuevo:** $8,38M a costo en 248 variantes (antes se decía $8,1M), y está subestimado porque 61 no tienen costo. Pero $1,68M son 12 kits ocultos que quizás no están armados, $0,85M se compró hace menos de 30 días y $0,38M son filas que ya no existen en la tienda.
- **Propuesta:** diciembre: armar 8 kits Lashnol a precio lleno (libera $214.000 a costo) y que Ara cuente si los 12 kits ocultos están armados. Enero: combos con Kit One Step Lashnol ($401.000), Combo peinado ($298.000), Brow Laminating Gel ($174.000), adhesivo TLB Sublime ($151.000) y Mini Kit Color Charito ($139.000). Reemplaza la propuesta de "combos de temporada" que estaba en `decisiones.md`.
- **Cómo se revierte:** no se arma nada hasta tu sí.
