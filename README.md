# Mi Agenda Universitaria

Dashboard universitario personal, preparado como sitio estático instalable en iPad.

## Publicar con GitHub + Vercel

1. Subir **todo el contenido de esta carpeta** al repositorio de GitHub, conservando `icons/`, `manifest.webmanifest`, `sw.js` y `vercel.json` junto a `index.html`.
2. En Vercel, importar el repositorio.
3. Elegir **Other** como Framework Preset, dejar Build Command vacío y usar `.` como Output Directory.
4. Publicar el proyecto.
5. Agregar el dominio final de Vercel en Firebase Authentication → Settings → Authorized domains.
6. Confirmar que las reglas de Firestore permitan guardar el documento del usuario autenticado y que Storage permita sus PDFs en `users/{uid}/pdfs/`.

No requiere variables de entorno ni proceso de build. Después de cada actualización, un nuevo push a la rama conectada genera un deployment automático.

## Instalar en iPad

Abrir la URL publicada con Safari, tocar **Compartir** y elegir **Agregar a pantalla de inicio**.
