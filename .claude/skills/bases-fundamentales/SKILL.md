---
name: bases-fundamentales
description: Calcula CPA, LTV, frecuencia de compra y tasa de recompra de una marca a partir de un export de ventas, y dice si está en condiciones de escalar. Usar cuando Marina pida el diagnóstico de base de una marca o de un prospecto, o pregunte si conviene escalar la pauta.
argument-hint: "[ruta del export de ventas]"
---

# Bases fundamentales

Diagnóstico de base de una marca: si la pauta puede escalar o si antes hay que ajustar el negocio.

Leé `metodo-gotica.md` de la raíz de la agencia antes de calcular. Ahí están las fórmulas, las tres condiciones para escalar y los benchmarks por rubro.

## Datos que necesitás

1. **Export de ventas** del período, de Tiendanube, Shopify o la plataforma que use. Mínimo 6 meses; 12 es mejor.
2. **Inversión publicitaria** del mismo período, de Meta y de cualquier otro canal. Sin esto no hay CPA ni ROAS.
3. **Visitas o sesiones** del mismo período, para la tasa de conversión. Es el único opcional: si no está, calculá el resto y decí que falta.

Si falta alguno de los dos primeros, pedilo y no sigas. No lo estimes ni lo completes con el promedio del rubro.

## Al leer el export

- Probá `latin1` si falla la lectura por encoding. Los exports de Tiendanube no vienen en UTF-8.
- Tiendanube repite la fila del pedido una vez por producto. Antes de contar órdenes, agrupá por número de orden y completá hacia adelante y hacia atrás las columnas del pedido, que vienen vacías en las filas de los ítems siguientes. Si contás filas, la cantidad de ventas te va a dar inflada.
- Trabajá solo con pedidos pagados. Descartá cancelados y pendientes, y decí cuántos descartaste.
- Identificá al cliente por mail, no por nombre: el mismo nombre escrito distinto rompe el conteo de recurrentes.

## Qué calcular

Sobre el período completo y también por semestre, para ver la tendencia:

- CPA, LTV y la relación LTV/CPA
- Frecuencia de compra y tasa de recompra
- Clientes nuevos y recurrentes, y qué porcentaje de la facturación aporta cada grupo
- Ticket promedio y, si tenés visitas, tasa de conversión

## Veredicto

Comparalo contra el rubro de la marca y respondé una sola pregunta: **¿cumple las tres condiciones para escalar?**

Si no las cumple, decí cuál falla y **por cuánto**. "La recompra está en 18% contra un piso de 25% del rubro" sirve; "no está lista" no.

Si la tendencia entre semestres es negativa, distinguí si el problema es de **adquisición** (caen los clientes nuevos) o de **retención** (caen los recurrentes). Son dos problemas distintos y se arreglan con cosas distintas.

## Entregable

Guardalo en `reportes/AAAA-MM-DD_bases-fundamentales.md` de la marca de la carpeta actual.

1. **En una frase:** si puede escalar o qué hay que ajustar antes
2. **Las cuatro métricas** con su valor, el benchmark del rubro y si cumple
3. **Tendencia entre semestres**, con el diagnóstico de adquisición o retención
4. **Qué haría primero**, hasta 3 acciones en orden de impacto
5. **Qué datos faltaron** y dónde los consigue

Si los números cambian algo de `numeros.md`, actualizalo y avisá.

Terminá diciéndole a Marina en 3 líneas lo más importante.
