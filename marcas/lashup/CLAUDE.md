# Lashup

Tienda online de insumos profesionales para pestañas y cejas (lashup.com.ar, en Tiendanube). Está en Villa Carlos Paz, Córdoba, y vende a profesionales de todo el país. Es distribuidora oficial de Maxymova en Argentina. La dueña es Marina, así que acá Marina es la agencia y también la clienta.

## Lo esencial
- **Objetivo:** que la tienda vuelva a ganar plata. Desde 2026 vende, pero no deja ganancia y no está claro por qué. Antes de vender más hay que encontrar dónde se pierde la plata.
- **Margen mínimo:** 25% de ganancia por producto, sin importar lo que haga la competencia. No se resigna margen para igualar precios (lo decidió Marina en dic 2026).
- **Producto estrella:** la línea Bella Collection de Maxymova. Es la más elegida por la novedad, por los tiempos de exposición y por ser Maxymova. La importación nueva llega en enero de 2027.
- **Recorrido de venta:** Meta, grupos de Facebook, comunidad de WhatsApp o una recompra → tienda → pago (Mercado Pago o transferencia con 5% off) → Ara arma y despacha.
- **Qué convence:** que es una colega que trabaja en cabina y forma profesionales, no un depósito. Delivery en el día en Carlos Paz y envíos a todo el país.
- **Duda más frecuente:** cuál producto le conviene según su técnica y cómo se usa.

## Reglas de la marca
- Se le habla a la profesional (lashista, laminadora, cejista), nunca a la clienta final.
- Voz en plural ("nosotras"), cercana, de colega a colega. La firma va en primera persona, como voz de la fundadora.
- Sin emojis en piezas de marca. Sin palabras como "criterio". Nada de referencias religiosas.
- No prometer "tenemos todo": el catálogo no está completo siempre en stock.
- No usar la originalidad del producto como dolor ni como promesa: a esta audiencia no le preocupa.
- No mencionar ni comparar con Browlash como marca competidora en la comunicación.
- Maxymova Paso 1 Original ya no se vende: no va en piezas ni en análisis.
- El logo de Maxymova va en bronce sobre fondo claro o en blanco sobre fondo oscuro. Nunca se cambia de color.
- No se venden insumos de uñas.

## Cómo trabajamos en Lashup
- Los números salen de Bases (Supabase): ver `datos.md`. Calculá con consultas o con código, nunca de memoria.
- Los especialistas están en `.claude/agents/`. El gerente general sos vos, la sesión principal: delegás en ellos, cruzás lo que devuelven y decidís qué se le propone a Marina.
- Las tareas del equipo van a la tabla `tasks` de Bases, con el responsable en el título ("[Ara] …"). Hay que sostener pocas abiertas: como máximo 12 en total y 5 por persona. Si se llega al tope, no se cargan tareas nuevas: se señala cuál está trabada.
- En diciembre no hay cupones ni descuentos. En enero y febrero sí se pueden proponer.

## Qué requiere el sí de Marina, cada vez
Además de lo que dice el `CLAUDE.md` de la agencia: cambiar precios, stock o publicaciones en Tiendanube; crear cupones; escribirles a clientas o a proveedores; y cualquier cambio en Bases que no sea cargar o actualizar tareas.

## Antes de trabajar
Leé siempre `estado.md` y las últimas entradas de `decisiones.md`. Además:
- Precios, márgenes, proveedores o stock: `proveedores.md`, `numeros.md` y `datos.md`
- Anuncios, contenido, públicos o retargeting: `marca.md` y `aprendizajes.md`
- Lo que pasó en los últimos días: el último archivo de `reportes/diarios/`
