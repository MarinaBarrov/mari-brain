---
name: finanzas
description: Calcula margen real, profit y ROAS break-even de una marca o de un producto, con los costos por transacción de Argentina. Usar cuando Marina pida el análisis financiero, el margen, la rentabilidad, el break-even o a partir de qué ROAS una campaña deja plata.
argument-hint: "[producto o marca]"
---

# Análisis financiero

Cuánto queda limpio por venta y a partir de qué ROAS una campaña deja de perder plata.

Leé `metodo-gotica.md` de la raíz de la agencia antes de calcular. Ahí están las fórmulas, la tabla de margen a break-even y los costos por transacción de Argentina.

## Datos que necesitás

1. **Precio de venta final** al público, el que efectivamente cobra. No el sugerido: si redondea para arriba, el margen real es otro.
2. **Costo de mercadería:** precio al proveedor más flete, nacionalización y todo costo directo del stock.
3. **Condición fiscal:** monotributo o responsable inscripto. El monotributista no cobra IVA aparte ni lo puede descontar. Por eso el costo del producto se calcula con IVA incluido. El responsable inscripto calcula costo y precio sin IVA.
4. **Si vende en cuotas** y en cuántas. Es el costo más pesado de la lista cuando aplica.
5. **Por qué canal se vende** lo que estás analizando: web propia, MercadoLibre, local. Las comisiones no son las mismas.

Los últimos tres se preguntan **siempre**, aunque la marca ya tenga análisis previos. Son los tres que más seguido están mal cargados.

## Antes de calcular, verificá el pricing

Si la marca te pasa su planilla o su regla de precios, revisá que el porcentaje que dice sea el que la fórmula produce. **Multiplicar el costo por 1,30 no da 30% de margen: da 23,1%.** Es el error más común y arrastra todo el break-even.

Si encontrás esa diferencia, decilo antes de seguir, con los dos números al lado.

Revisá también que no se estén cargando a la web comisiones de otro canal. Una comisión de marketplace metida en el precio de la tienda propia hace que el margen real sea mayor al calculado, y que estés dejando pasar campañas que sí eran rentables.

## Qué calcular

Por producto o por variante, nunca un promedio de todo el catálogo: el margen cambia por variante y el promedio esconde las que pierden.

Una tabla con: precio de venta, costo base, mark-up, margen, cada costo por transacción que aplique, ganancia neta y ROAS break-even.

Después:

- **ROAS break-even**, el mínimo para no perder
- Si es responsable inscripto, pasá las ventas a sin IVA antes de comparar el ROAS real con el break-even
- **ROAS objetivo**, el doble del break-even
- Si hay datos de pauta, el **ROAS real** al lado, y cuánto está ganando o perdiendo cada campaña

## Entregable

Guardalo en `reportes/AAAA-MM-DD_finanzas.md` de la marca de la carpeta actual.

1. **En una frase:** el margen real y el ROAS break-even
2. **Tabla por variante**
3. **Break-even y objetivo**, y la comparación con el ROAS real si lo hay
4. **Errores de pricing encontrados**, con el número correcto al lado
5. **Qué haría**, hasta 3 acciones: qué pausar, qué escalar, qué producto repricear
6. **Qué datos faltaron**

Si el margen o los topes de costo cambian respecto de `numeros.md`, actualizalo y avisá.

Al pie, las definiciones de mark-up, margen, ganancia neta, ROAS objetivo y ROAS break-even, por si el informe se comparte con el dueño.

Terminá diciéndole a Marina en 3 líneas lo más importante.
