# Mi Día RPG

App para organizar el día como si fuera un juego: tareas con los puntos que tú decides, el día dividido en bloques (trabajo, descanso, labores…), fichaje de turnos sin penalización y premios que se compran con monedas. Está pensada para ayudar con el TDAH: una sola cosa a la vez, recompensa inmediata y sin castigos.

Es una **PWA** (aplicación web instalable): se publica gratis en GitHub Pages, se instala en el móvil como una app, abre sin conexión y no necesita cuenta.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app entera (HTML, CSS y JavaScript en un solo archivo) |
| `manifest.webmanifest` | Nombre, colores e iconos para instalarla como app |
| `sw.js` | Service worker: guarda la app en el móvil para que funcione sin internet |
| `icons/` | Iconos de la app (192, 512, maskable y el de iPhone) |
| `.nojekyll` | Le dice a GitHub Pages que sirva los archivos tal cual |

## Publicarla en GitHub Pages

1. Crea un repositorio nuevo en GitHub, por ejemplo `mi-dia-rpg` (puede ser público).
2. Sube **todos** los archivos de esta carpeta a la raíz del repositorio, incluidos `icons/` y `.nojekyll`. Puedes usar *Add file → Upload files* o, desde la terminal:
   ```bash
   git init && git add . && git commit -m "Mi Día RPG"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/mi-dia-rpg.git
   git push -u origin main
   ```
3. En el repositorio, ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
4. Al minuto la app está en `https://TU_USUARIO.github.io/mi-dia-rpg/`.

## Instalarla en el móvil

- **Android (Chrome):** abre el enlace, menú ⋮ → **Instalar aplicación** (o *Añadir a pantalla de inicio*).
- **iPhone (Safari):** abre el enlace, botón Compartir → **Añadir a pantalla de inicio**.

Se abre a pantalla completa con su icono, como cualquier app.

## Dónde se guardan los datos

En el propio móvil (`localStorage`). No hay servidor ni cuenta.

- Hay que usar siempre la app instalada (o el mismo navegador), no el modo incógnito.
- Para pasar los datos a otro móvil o desde la versión anterior: pestaña **Yo → Copia de seguridad → Copiar**, y en el otro sitio pegarla y pulsar **Restaurar lo pegado**.

## Actualizarla

1. Cambia `index.html`.
2. En `sw.js`, sube la versión: `const VERSION = 'mi-dia-v2';`
3. Sube los cambios a GitHub. Los móviles reciben la versión nueva la próxima vez que abran la app con internet (a veces hace falta cerrarla y abrirla dos veces).

Los datos del usuario no se pierden al actualizar.
