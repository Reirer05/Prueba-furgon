# Furgón escolar (prototipo web)

- **Versión simple** (raíz): rastreo en vivo real del conductor, ruta recomendada y niños.
- **Versión completa** (`/completa/`): incluye pagos, perfiles con PIN y más, con datos de ejemplo.

La ubicación compartida viaja cifrada a través de ntfy.sh (servicio público de mensajes).

App web instalable (PWA) para el conductor de un furgón escolar y los apoderados.
Todos los datos son de ejemplo y se guardan solo en el navegador de cada teléfono.

## Publicar gratis en GitHub Pages (sin instalar nada)

1. Entra a github.com y crea una cuenta si no tienes.
2. Toca **New repository**. Nombre: `furgon-escolar`. Déjalo **Public** y toca **Create repository**.
3. En el repositorio nuevo toca **uploading an existing file** (o **Add file → Upload files**).
4. Arrastra **todo el contenido** de esta carpeta (index.html, manifest.webmanifest, sw.js, la carpeta icons y este README) y toca **Commit changes**.
5. Ve a **Settings → Pages**. En *Branch* elige `main` y carpeta `/ (root)`, y toca **Save**.
6. Espera uno o dos minutos. La dirección será `https://TU-USUARIO.github.io/furgon-escolar/`.

## Instalar en el teléfono

- **iPhone:** abre la dirección en **Safari**, toca **Compartir** y luego **Agregar a inicio**.
- **Android:** abre la dirección en **Chrome** y toca **Instalar** (o menú ⋮ → **Agregar a la pantalla principal**).

## Publicar cambios

Sube el `index.html` nuevo y, en `sw.js`, cambia `furgon-v1` por `furgon-v2` (y así sucesivamente)
para que los teléfonos descarguen la versión nueva.
