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

- `/inicio` al empezar
- `/anuncios` para crear piezas
- `/informe-semanal` para analizar resultados
- `/cierre` antes de terminar

Abrí una sesión nueva por tarea. El contexto está en los archivos.

## Sumar una marca
Copiá `marcas/_plantilla` con el nombre de la marca, abrí Claude Code ahí y pasale el formulario de relevamiento para que complete los archivos.

## Permisos
`.claude/settings.json` hace que Claude pida confirmación antes de usar cualquier conector, incluido el de Meta Ads. No elijas "no volver a preguntar" en acciones que editan campañas.
