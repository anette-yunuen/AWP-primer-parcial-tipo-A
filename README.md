# ACTIVIDAD 3

## Introducción
Implementé un App Shell funcional como **PWA** con:
- Estructura: encabezado, menú principal, pie de página y una vista dinámica de productos.
- **Service Worker** que cachea el App Shell y permite funcionamiento sin conexión.
- **Archivo de manifiesto** con íconos, nombre, colores y orientación.
- **Contenido dinámico** simulado con una lista de productos (`products.json`) y la opción de agregar productos persistentes con **localStorage** (offline).

---

## Utilicé:
- **React + Vite**
- **Service Worker** manual (`public/service-worker.js`) con estrategias de:
  - Precarga del App Shell y JSON base.
  - Stale-While-Revalidate para assets (JS, CSS, imágenes).
  - Network-First para JSON (con fallback offline).
- **localStorage** para persistir productos agregados por el usuario.
- **Manifest.json** para instalación PWA con íconos y colores.

---

## Configuración
- **Service Worker**:
  - Precarga del App Shell (`index.html`, manifest, íconos, products.json).
  - Fallback a `index.html` para navegación offline.
- **Manifest**:
  - `name`: `PWA App Shell Demo`
  - `short_name`: `AppShell`
  - `theme_color`: `#0ea5e9`
  - `background_color`: `#ffffff`
  - `orientation`: `portrait`

### Modo desarrollo (sin Service Worker)
npm install
npm run dev

### Prueba sin conexión

- Abre la app con npm run preview.

- Navega a la vista Productos y agrega uno o más productos.

- En DevTools → pestaña Application → Service Workers, activa la casilla Offline.

- Recarga la página:

    - El App Shell (header, menú, footer) sigue cargando.

    - Productos base (del JSON) se sirven desde el caché.

    - Productos agregados se mantienen gracias a localStorage.



### Arquitectura

- App Shell: App.jsx (header, menú, footer, navegación).

- Contenido dinámico:

- Productos base: public/data/products.json.

- Productos de usuario: almacenados en localStorage vía src/lib/storage.js.

- Service Worker: public/service-worker.js, con estrategias de caché manuales.

- Manifest: public/manifest.json con configuración PWA e íconos.