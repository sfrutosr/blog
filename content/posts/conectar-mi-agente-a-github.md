---
title: "Estaba malo y mi web se salía por la derecha: así le di las llaves de mi GitHub a mi agente"
date: 2026-12-29T06:45:00+01:00
draft: false
description: "Cómo pasé de usar la IA como un chat que responde a darle acceso a mi repositorio de GitHub para arreglar mi web, con permiso caso a caso y verificación en vivo."
tags:
  - github
  - inteligencia-artificial
  - agentes
  - tecnologia-cotidiana
  - privacidad
categories:
  - Tecnología
summary: "Un domingo por la noche, con catarro, mi web se desbordaba en el móvil. En vez de abrir el portátil, conecté mi agente a GitHub y le dije «arréglalo tú». Esto es lo que pasó y dónde pongo los límites."
---

Domingo por la noche, con un catarro de los de estas fechas y sin entrenos en toda la semana. Revisando mi web desde el iPhone me di cuenta de que en la versión móvil las tarjetas de «Proyectos y herramientas» se salían por la derecha y el texto se cortaba.

Lo normal habría sido abrir el portátil, ponerme a pelear con el CSS y perder una hora. No me apetecía nada. Así que hice otra cosa: le conecté mi GitHub a mi agente personal y le pregunté si podía arreglarlo él.

Esto viene de lejos: [monté mi web y este blog](https://blog.sergiofrutos.es/posts/como-monte-mi-web-y-este-blog/) apoyándome en herramientas de IA, y escribo los borradores en [Obsidian](https://blog.sergiofrutos.es/posts/primeros-pasos-con-obsidian/). Pero hasta ese domingo la IA era un chat que responde. Darle acceso a mi repositorio es otra cosa.

## Mi intento fallido primero

Antes de delegar, lo intenté yo. Añadí manualmente un bloque CSS a mi `index.html` y no funcionó. Editar el `index.html` desde la aplicación de GitHub para móvil… no es lo más recomendable.

La causa de fondo era más interesante: mis rejillas usan `grid-template-columns: repeat(2, 1fr)` y en móvil pasan a una columna `1fr`. El problema es que una columna `1fr` no baja del ancho mínimo de su contenido, y el título largo de mi último artículo, con `white-space: nowrap`, empujaba la tarjeta fuera de la pantalla.

## «Arréglalo tú, por favor»

No sin miedo, para qué nos vamos a engañar, empecé a barajar la opción de que «alguien» lo hiciera por mí. Así que mi agente me entregó primero el bloque CSS corregido listo para pegar, y también el `index.html` entero corregido como archivo. Podría haberlo subido yo. Pero estaba malo, era domingo por la noche y le dije que lo hiciera él: «Arréglalo tú, por favor».

Aplicó el cambio directamente en mi repositorio, con mi aprobación en la escritura: reglas con `minmax(0, 1fr)` en las rejillas, `min-width: 0` y `max-width: 100%` en las tarjetas, una sola columna bajo 640 px. Después verificó en vivo que el CSS nuevo ya se servía en mi web. Sin que yo abriera el portátil.

## Y luego, el segundo arreglo

Le pasé otra captura: el desbordamiento estaba resuelto, pero la tarjeta del blog se veía fea porque la dirección `blog.sergiofrutos.es` ocupaba mucho y la columna de la descripción quedaba muy estrecha. En el ordenador no pasaba.

La causa: en `.featured-main` conviven el icono, la descripción y la pastilla con la dirección en `white-space: nowrap` y `flex-shrink: 0`, que robaba ancho a la descripción. El segundo arreglo, solo para móvil: que la pastilla baje a su propia línea bajo la descripción. En escritorio no cambia nada. Aplicado y verificado en vivo igual que el primero.

## Dónde pongo los límites

Esto no es «la IA mantiene mi web». Es más concreto y más aburrido, que es como me gustan las cosas:

- **El permiso es caso a caso.** No es un permiso general para publicar cambios sin mi revisión. Le pido un arreglo concreto, apruebo la escritura y se verifica en vivo.
- **Yo sigo construyendo y escribiendo.** Mi agente verifica, señala lo que falta y pule lo que le traigo. No sustituye mi voz ni decide qué se toca.
- **La privacidad no se negocia.** Es el mismo criterio que apliqué al montar la web con 0 cookies y 0 trackers: la herramienta se adapta a mis reglas, no al revés.

## Lo que me llevo

La frontera no fue técnica, fue de confianza. Pasar de «la IA me responde» a «la IA toca mi repositorio» me llevó meses de usarla a diario para cosas pequeñas: resumirme una newsletter, prepararme una publicación, revisar mi semana de entrenamiento. Y poco a poco, la confianza se va generando.

No sé si esto será lo normal dentro de unos meses. Probablemente sí. Pero contarlo ahora, con la captura del móvil y el catarro incluidos, es contarlo cuando todavía es una decisión y no una rutina. Quizá en otro artículo toque hablar del agente en cuestión, pero eso será otro día.
