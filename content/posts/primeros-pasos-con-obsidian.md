---
title: "Mis primeros pasos con Obsidian: texto plano, plantillas y menos fricción al escribir"
date: 2026-12-27T12:48:38+01:00
draft: false
description: Primeras impresiones usando Obsidian en local como editor Markdown para gestionar borradores y publicar en un blog estático con Hugo.
tags:
  - hugo
  - productividad
  - privacidad
  - obsidian
  - markdown
categories:
  - Tecnología
summary: "Cómo empecé a usar Obsidian sin complicarme con decenas de plugins: archivos locales, una plantilla YAML sencilla y un flujo directo hacia Hugo."
---

Cuando decidí montar este blog sobre **Hugo y PaperMod**, me di cuenta bastante rápido de una cosa: escribir directamente en el navegador o ir pegando trozos de texto de un sitio a otro es un engorro. Necesitaba un editor Markdown cómodo, rápido y que no me atase a ninguna plataforma cerrada.

Así es como acabé dándole una oportunidad a **Obsidian**, justo después de [montar mi web y este blog](https://blog.sergiofrutos.es/posts/como-monte-mi-web-y-este-blog/) con Hugo y GitHub Pages. Y de momento, sin caer en la trampa de intentar construir un «segundo cerebro» supercomplejo desde el primer día.

Eso sí, tuve que ver algún vídeo en **YouTube** sobre **Obsidian** y **Markdown** para arrancar. Venía de cero: no sabía ni enlazar una nota con otra, y la primera tarde fue más de aprender el editor que de escribir.

## Por qué Obsidian y no otra cosa

Más allá de que todo el mundo hable de él en círculos *tech*, hay tres razones muy prácticas que encajan con cómo me gusta organizar mis cosas:

1. **Son archivos `.md` normales en local.** Si mañana Obsidian desaparece o me apetece cambiar de editor, mis notas siguen siendo archivos de texto plano en una carpeta. Cero dependencia. Sé que esta es la excusa por excelencia, pero realmente hasta que no comienzas a trabajar con este tipo de notas no te das cuenta de la libertad que tienes.
2. **Privacidad y cero suscripciones obligatorias.** Todo vive en mi equipo y la bóveda se sincroniza entre Mac y iPhone con iCloud Drive, sin pagar Obsidian Sync ni crear cuentas de terceros.
3. **Vista previa real mientras escribes.** Poder ver los encabezados, listas, negritas y bloques de código formateados en tiempo real (*Live Preview*) hace que revisar un borrador sea mucho más natural.

## Mi configuración actual: lo mínimo para empezar

Es muy fácil perder una tarde entera viendo vídeos de plugins, grafos de nodos y paneles que no necesitas. En mi caso, preferí ir justo al revés y empezar con lo básico:

* **Una carpeta de plantillas (`04 Plantillas`).** Donde guardo la estructura base (`entrada-blog`) para no tener que acordarme de memoria de qué campos necesita Hugo.
* **La cabecera YAML automatizada.** Al crear una nota nueva con la plantilla, ya me rellena la fecha y hora automáticamente y deja listos los campos `title`, `description`, `tags`, `categories`, `summary` y `draft: true`.
* **La imagen social resuelta de serie.** Inicialmente incluí el bloque `cover:` apuntando a la imagen por defecto del sitio (oculta dentro del post y del listado), para que cada vez que comparta un artículo en Mastodon o X salga siempre con tarjeta completa sin tener que acordarme de añadirlo a mano. Pero en cuanto empecé a escribir artículos y a publicarlos en las redes sociales me di cuenta de que no era una buena solución. He eliminado el campo de la plantilla y la imagen se genera automáticamente para cada post.

De hecho, el primer día me preparé también una plantilla para la nota diaria, con sus apartados de hoy, mañana e ideas. Duró poco: la borré porque no quiero arrancar encorsetado en una plantilla. La del blog sí se quedó, porque esa no estructura cómo pienso, solo me ahorra teclear la cabecera.

```yaml
---
title: ""
date: {{date:YYYY-MM-DD}}T{{time:HH:mm:ss}}+01:00
draft: true
description: ""
tags: []
categories: []
summary: ""
---
```

## El flujo de trabajo que me está funcionando

La rutina ahora es bastante simple y me quita mucha pereza a la hora de empezar a escribir:

1. Abro una nota nueva en Obsidian y aplico la plantilla `entrada-blog`.
2. Escribo sin preocuparme del diseño, con `draft: true`.
3. Cuando el texto me convence, lo paso al repositorio del blog en Hugo, reviso cómo queda si hace falta (`hugo server -D`), cambio `draft: false` y subo el cambio para que la GitHub Action haga el resto.

## Primeras impresiones (sin *hype*)

De momento, lo que más valoro es la **falta de fricción**. Abrir una app ligera, escribir en texto plano y saber que ese archivo sirve exactamente igual para mis notas personales que para publicarse en `blog.sergiofrutos.es` es una sensación muy limpia.

Ahora mismo la estructura es extremadamente básica:

- **00 Bandeja de entrada:** todo lo que entra sin clasificar, para procesarlo después.
- **01 Notas:** notas sueltas que quiero conservar.
- **02 Blog:** borradores de artículos, con la plantilla de cabecera.
- **03 Diario:** una nota por día, sin plantilla ni estructura impuesta.
- **04 Plantillas:** la de entrada de blog y poco más.
- **05 Proyectos:** notas de proyectos en marcha.

![Imagen de mi bóveda de Obsidian](/images/obsidian-boveda.png)

De momento no he instalado ningún plugin de la comunidad, y apenas he empezado a enlazar notas entre sí con `[[...]]`, que es justo lo que todo el mundo vende de Obsidian. El grafo lo abrí una vez, cerré el panel sin querer y tuve que preguntar cómo volver a abrirlo; es bonito, pero hoy no me sirve para nada. Si la bóveda crece y las carpetas se quedan cortas, ya lo resolveré entonces, sin anticipar problemas.

Seguramente con el tiempo iré puliendo la organización de carpetas o probando algún plugin puntual si veo que realmente me ahorra tiempo. Por ahora, con poder escribir a gusto y tener las notas bajo control, me doy por satisfecho.

Y si mañana Obsidian desaparece, no pasa nada: mis notas seguirán siendo archivos de texto en una carpeta, esperando al siguiente editor.
