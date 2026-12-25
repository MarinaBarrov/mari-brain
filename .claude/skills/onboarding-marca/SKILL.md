---
name: onboarding-marca
description: Da de alta una marca nueva en la agencia. Crea su carpeta desde la plantilla y la completa con el formulario de relevamiento, las redes y la web. Usar cuando Marina diga que entró un cliente o una marca nueva.
argument-hint: "[nombre de la marca] [link del formulario o archivo]"
disable-model-invocation: true
---

# Onboarding de una marca nueva

Datos recibidos: $ARGUMENTS

Trabajá desde la raíz de la agencia, la carpeta que tiene `marcas/`. Si no estás ahí, avisá y frená.

## 1. Lo mínimo para arrancar
Si falta alguno de estos datos, preguntalos todos juntos en un solo mensaje:
- Nombre de la marca
- Formulario de relevamiento completado (link de Google Drive o archivo)

Si el cliente todavía no completó el formulario, no sigas. Ofrecé la versión en blanco de `formularios/relevamiento-nuevos-clientes.md` y un mensaje corto para mandársela.
- Contacto del cliente y su rol
- Servicios contratados y fee acordado

## 2. Crear la carpeta
1. Armá un nombre corto, en minúsculas y con guiones: `estudio-juridico-perez`.
2. Si ya existe una carpeta con ese nombre, frená y preguntá.
3. Copiá `marcas/_plantilla` con ese nombre.

## 3. Juntar la información
- **Formulario:** leelo completo, con el conector de Google Drive o el archivo. Compará contra `formularios/relevamiento-nuevos-clientes.md` y anotá qué preguntas quedaron vacías, respondidas con "no sé" o sin datos concretos.
- **Redes y web:** si figuran, revisalas por encima y anotá qué comunican y con qué frecuencia publican.
- **Meta y Tiendanube:** solo lectura y solo si el cliente ya dio acceso. Si no, anotá en `estado.md` qué accesos faltan.

No escribas teléfonos, mails, contraseñas ni datos de clientes del negocio. Usá solo la información de la marca.

## 4. Completar los archivos
Seguí las reglas del `CLAUDE.md` de la agencia: cada dato con su fuente y su fecha, y separando dato, estimación e hipótesis.
- `CLAUDE.md`: resumen, objetivo, servicio principal, recorrido de venta, palabras prohibidas y tono.
- `marca.md`: origen, diferencial, servicios y precios, públicos, objeciones, competencia, equipo, canales y cuentas.
- `numeros.md`: facturación, ticket, costos, capacidad, objetivo, presupuesto y una propuesta de topes de costo, marcada como pendiente de aprobación.
- `estado.md`: situación, próximos pasos y preguntas abiertas para el cliente.
- `decisiones.md`: lo que ya esté acordado, como servicios, fee y fecha de inicio. Tus recomendaciones van en "Propuestas pendientes".
- `aprendizajes.md`: solo hipótesis, porque todavía no hay resultados.

## 5. Revisar
- Marcá las contradicciones. Ejemplo: "dice que responde en 30 minutos, pero no tiene a nadie asignado a WhatsApp".
- Calculá si el objetivo es alcanzable con el presupuesto y la capacidad informados. Si no lo es, decilo.

## 6. Cierre
1. Definí el tipo de cliente, tienda online o servicio por WhatsApp, y anotalo en el `CLAUDE.md` de la marca.
2. Según `flujo-alta.md`, listá los pasos que corresponden antes de la reunión de propuesta y ofrecé correrlos.
3. Agregá a `estado.md` la condición para lanzar el primer anuncio, con lo que ya está y lo que falta.
4. Guardá en git: `git add marcas/[carpeta] && git commit -m "Alta de [marca]"`.
5. Respondele a Marina en menos de 15 líneas:
   - La marca en dos frases y su tipo
   - Lo más urgente
   - Las 3 primeras acciones
   - Qué falta pedirle al cliente, listo para copiar en un mensaje. Como máximo 4 preguntas, empezando por las que bloquean la pauta: precios, costos, presupuesto y accesos. El resto queda para la reunión
   - Cómo abrirla: `cd marcas/[carpeta] && claude`
