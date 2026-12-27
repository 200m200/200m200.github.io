MI MANDALA DE HÁBITOS — PWA

CONTENIDO
- index.html: aplicación
- styles.css: diseño adaptable a móvil y ordenador
- app.js: hábitos, rueda, guardado local y exportaciones
- manifest.webmanifest: configuración instalable
- sw.js: funcionamiento sin conexión
- icons/: iconos de aplicación

CÓMO PUBLICARLA E INSTALARLA
1. Descomprime la carpeta.
2. Sube TODO el contenido de la carpeta a un alojamiento web con HTTPS.
   Opciones sencillas: GitHub Pages, Netlify o Cloudflare Pages.
3. Abre la dirección HTTPS desde Chrome o Safari en el móvil.
4. Android/Chrome: menú ⋮ > Instalar aplicación o Añadir a pantalla de inicio.
   iPhone/Safari: Compartir > Añadir a pantalla de inicio.
5. Una vez cargada por primera vez, la app puede abrirse sin conexión.

IMPORTANTE
- Los datos se guardan en el almacenamiento local del navegador/dispositivo.
- Usa «Copia de seguridad» para guardar un JSON y «Restaurar copia» para recuperarlo.
- No hay cuenta ni sincronización automática entre dispositivos.
- Para actualizar la app tras modificar archivos, cambia el nombre CACHE en sw.js.

La app debe servirse desde HTTPS (o localhost durante pruebas); abrir index.html directamente
no activa las funciones PWA ni el service worker.
