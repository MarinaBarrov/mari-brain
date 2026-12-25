# Cómo usar esta carpeta

## Una sola vez
1. Descomprimila donde guardás tus proyectos. Las carpetas `.claude` están ocultas: en Mac se ven con Cmd + Shift + punto.
2. En la terminal, dentro de `agencia/`:

       git init
       git add .
       git commit -m "Base de la agencia"

   Este paso es necesario: Claude Code busca las skills y los agentes hasta la raíz del repositorio.
3. Para usarla en más de una computadora, subila a un repositorio **privado** de GitHub. Contiene datos confidenciales de clientes.
4. Copiá los informes que ya tenés en `marcas/club-vicla/reportes/`.

## Todos los días

    cd marcas/club-vicla
    claude

Para los anillos de Mati, la carpeta es `marcas/anillos-mati`. Para Lashup, `marcas/lashup` (ahí además están `/parte-diario`, `/revision-semanal` y `/aprobaciones`).

La rutina de trabajo:

- `/inicio` al empezar
- `/anuncios` para crear piezas
- `/informe-semanal` para analizar resultados
- `/cierre` antes de terminar

Abrí una sesión nueva por tarea. El contexto está en los archivos.

## Sumar una marca

Se corre desde la raíz de la agencia, no desde una carpeta de marca.

1. Mandale al cliente `formularios/relevamiento-nuevos-clientes.md`. Sin el formulario completo no se arranca.
2. `/onboarding-marca [nombre] [link del formulario]` crea la carpeta desde la plantilla y la completa.
3. Los cuatro diagnósticos, en este orden:

   - `/auditoria-ecommerce` mira la tienda desde afuera, como un cliente. Solo si tiene tienda online.
   - `/bases-fundamentales` calcula CPA, LTV, frecuencia y recompra, y dice si puede escalar. Necesita el export de ventas y la inversión del período.
   - `/finanzas` calcula margen real, profit y ROAS break-even. Necesita costos y condición fiscal.
   - `/buyer-persona` arma el avatar partiendo de la sección 4 del formulario, y pide solo lo que falte.

4. Recién ahí, web y creativos.

Las cuatro se apoyan en `metodo-gotica.md`, el marco de referencia de la agencia: fórmulas, benchmarks por rubro y plantillas.

## Permisos
`.claude/settings.json` hace que Claude pida confirmación antes de usar cualquier conector, incluido el de Meta Ads. No elijas "no volver a preguntar" en acciones que editan campañas.
