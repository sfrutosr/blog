# Reglas del proyecto

Cada vez que te pida crear, editar o publicar un post o cambio en este blog, sigue automáticamente este flujo sin pedirme confirmación extra:

- Ejecuta `hugo --minify` para verificar que el build no tiene errores.
- Haz `git add .`
- Haz `git commit` con un mensaje descriptivo en español (ej. `post: título del artículo`).
- Haz `git push origin main` para disparar el despliegue automático en GitHub Pages (`https://blog.sergiofrutos.es/`).
- Confírmame al final que el push se ha completado.

## Restricciones técnicas permanentes

- Este repositorio en GitHub (`sfrutosr/blog`) utiliza el formato de hash **SHA-256**.
- En `.github/workflows/hugo.yml`, mantén siempre el checkout manual con `git init --object-format=sha256`. **No** vuelvas a sustituirlo por `actions/checkout`, ya que falla por incompatibilidad SHA-1/SHA-256.
- El tema `themes/PaperMod` está integrado como **archivos normales** dentro del repositorio (no como submódulo de Git). **No** ejecutes `git submodule add` ni intentes añadir submódulos SHA-1; para actualizar PaperMod, descarga los archivos y sustitúyelos directamente.
- Cada vez que se cree una nueva entrada en `content/posts/`, incluye siempre en el *front matter* `description` (meta descripción clara para SEO y Open Graph de ~140–155 caracteres), `tags` (etiquetas específicas en minúsculas) y `categories` (categorías amplias).
