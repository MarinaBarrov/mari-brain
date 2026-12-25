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

Para diagnosticar una marca o un prospecto:

- `/auditoria-ecommerce` mira la tienda desde afuera, como un cliente
- `/bases-fundamentales` calcula CPA, LTV, frecuencia y recompra, y dice si puede escalar
- `/finanzas` calcula margen real, profit y ROAS break-even
- `/buyer-persona` arma el cuestionario para el dueño y procesa las respuestas

Las cuatro se apoyan en `metodo-gotica.md`, el marco de referencia de la agencia.

Para un cliente nuevo, el orden es: auditoría, bases, finanzas, buyer persona. Recién después, web y creativos.

Abrí una sesión nueva por tarea. El contexto está en los archivos.

## Sumar una marca
Copiá `marcas/_plantilla` con el nombre de la marca, abrí Claude Code ahí y corré `/buyer-persona` para generar el formulario de relevamiento.

## Permisos
`.claude/settings.json` hace que Claude pida confirmación antes de usar cualquier conector, incluido el de Meta Ads. No elijas "no volver a preguntar" en acciones que editan campañas.
