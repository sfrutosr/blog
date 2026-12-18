# Reglas del proyecto

Cada vez que te pida crear, editar o publicar un post o cambio en este blog, sigue automáticamente este flujo sin pedirme confirmación extra:

- Ejecuta `hugo --minify` para verificar que el build no tiene errores.
- Haz `git add .`
- Haz `git commit` con un mensaje descriptivo en español (ej. `post: título del artículo`).
- Haz `git push origin main` para disparar el despliegue automático en GitHub Pages (`https://blog.sergiofrutos.es/`).
- Confírmame al final que el push se ha completado.
