---
title: "Cómo monté mi web y este blog con 0 cookies, 0 trackers y 0 servidores"
date: 2026-12-19T06:55:00+01:00
draft: false
description: "Cómo construí sergiofrutos.es y este blog con HTML puro, Hugo, PaperMod y GitHub Pages: privacidad real, 0 cookies, coste mínimo y cero servidores."
categories: ["Tecnología", "Web"]
tags: ["tecnologia", "privacidad", "hugo", "github-pages"]
summary: "Por qué construí sergiofrutos.es y blog.sergiofrutos.es con HTML puro, Hugo y GitHub Pages: privacidad real, coste mínimo y cero mantenimiento."
cover:
  image: "https://sergiofrutos.es/og-image.jpeg"
  hiddenInSingle: true
  hiddenInList: true
---

Primera publicación del blog y, como no podía ser de otra forma, hay que hablar de la construcción de este sitio.

Todo comenzó con la creación de mi cuenta en GitHub, la publicación de mi página personal, mi página profesional… y a partir de ahí, todo lo demás. La experiencia de navegación hoy en día deja mucho que desear —páginas llenas de publicidad, banners de cookies que aceptar, etcétera—, así que decidí hacer algo totalmente opuesto: volver a la esencia, simple y minimalista.

La premisa era muy sencilla: **si lo único que quiero es mostrar quién soy, enlazar mis perfiles, compartir pequeñas utilidades y escribir de vez en cuando, no necesito un servidor**.

Todo este proceso —desde plantear la estructura y escribir el código hasta depurar errores y automatizar el despliegue— ha sido posible gracias a **Antigravity** y **Gemini**, que me han guiado paso a paso durante todo el camino. Y por qué negarlo: también me he apoyado en Grok y, últimamente y en menor medida, en Muse. Había oído tantas cosas buenas que necesitaba probarlo.

Este es el resumen de cómo está montado todo lo que ves en `sergiofrutos.es` y en este blog (`blog.sergiofrutos.es`).

## 1. La web principal: HTML, CSS y JavaScript puro

La portada de [`sergiofrutos.es`](https://sergiofrutos.es/) y sus subpáginas (`/pro/`, `/now/`, `/uses/`) no usan ningún *framework* pesado ni gestor de contenidos. Son archivos estáticos escritos a mano en HTML y CSS, con un poco de JavaScript puro para detalles puntuales como el selector de tema oscuro/claro o la paleta de comandos `Cmd + K`.

Alojada gratis en **GitHub Pages**, el resultado es una página que carga prácticamente al instante, pesa muy poco y no depende de terceros.

## 2. Un blog estático con Hugo + PaperMod

Para este blog necesitaba escribir en texto plano (**Markdown**) desde el Mac o incluso desde el iPhone sin complicarme la vida, manteniendo la misma velocidad y limpieza visual.

La elección fue **Hugo** con el tema **PaperMod**:

* Compila todo el sitio en milisegundos.
* Incluye modo oscuro/claro, buscador local, archivo, etiquetas y **RSS** nativo.
* Cero cookies y cero rastreadores.

Cada vez que subo una nueva entrada a la rama `main` del repositorio en GitHub, una **GitHub Action** compila el sitio automáticamente y lo publica en `blog.sergiofrutos.es` en menos de un minuto.

![Flujo de despliegue automatizado de blog.sergiofrutos.es con GitHub Actions y Hugo](/images/flujo-despliegue-github-actions.jpeg)
## 3. El pequeño tropiezo del primer día: SHA-256 vs SHA-1

No todo sale a la primera. Cuando configuré el repositorio del blog en GitHub y lancé la primera compilación automática, la GitHub Action falló en el paso de *checkout* con un error bastante específico:

```text
fatal: mismatched algorithms: client sha1; server sha256
```

El repositorio en GitHub había sido creado con el formato de hash **SHA-256**, mientras que la acción estándar `actions/checkout@v4` inicializaba el repositorio temporal en el *runner* con **SHA-1**. Además, Git tampoco deja mezclar un submódulo en SHA-1 (como el repositorio oficial de PaperMod) dentro de un repositorio SHA-256.

Con la ayuda de **Gemini** y **Antigravity**, la solución fue doble y bastante limpia:

1. Integrar `themes/PaperMod` como **archivos normales** dentro del propio repositorio, en lugar de usar un submódulo.
2. Sustituir el paso de `actions/checkout@v4` en `.github/workflows/hugo.yml` por un checkout manual con `git init --object-format=sha256`.

Con esos dos ajustes, el despliegue pasó a verde y dejó de depender de repositorios externos en cada compilación.

## 4. El coste real: menos de un café al mes

Toda esta infraestructura —web principal, subpáginas, herramientas en local como `/pace/` y `/cryptocom-fiscal-es/`, este blog y el correo con dominio propio— funciona con:

* **Dominio propio** en cdmon: **30,07 € por 3 años** (unos **10,02 € al año**).
* **Alojamiento y despliegue:** **0 €** con GitHub Pages y GitHub Actions.
* **Correo con dominio propio:** **0 € extra** usando iCloud+ (que ya tenía contratado).

En total, unos 84 céntimos al mes por tener casa propia en internet.

## Qué encontrarás por aquí

No tengo un calendario editorial ni intención de escribir por escribir. Este espacio servirá como cuaderno público para ir dejando notas sobre las cosas que me interesan y pruebo en el día a día: tecnología cotidiana, privacidad, herramientas *open source*, operaciones, running (camino al Maratón de Madrid 2027) y movilidad eléctrica.

Si te resulta útil o simplemente prefieres leer sin algoritmos de por medio, tienes el **RSS** disponible en la cabecera.

¡Nos leemos!
