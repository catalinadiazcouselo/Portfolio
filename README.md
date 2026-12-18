# Catalina Díaz Couselo — Portfolio 2026

Sitio estático. El archivo `index.html` es el acceso principal; las páginas de proyecto son independientes del motor 3D. No contiene memorias académicas, vídeos originales, CV privado ni modelos de origen pesados. Los recursos WebP son derivados de los originales incluidos en el kit.

## Vista previa local

1. Descomprimir el ZIP conservando las carpetas.
2. Abrir una terminal dentro de la carpeta que contiene `index.html`.
3. Ejecutar `python -m http.server 8000` (en Windows también `py -m http.server 8000`).
4. Abrir `http://localhost:8000` en el navegador.

No se necesita instalar npm para publicar. La escena intenta cargar primero una copia local opcional de Three.js y luego Three.js 0.170.0 vía jsDelivr. Si la carga falla o no hay WebGL, mantiene una proyección interactiva Canvas 2D de la misma geometría; además hay menú HTML. Para servir Three.js localmente, ejecutar `npm install` y `npm run vendor` antes de subir los archivos; se generará `vendor/` con la dependencia y licencia. No subir `node_modules/`. No se ha podido ejecutar esa instalación en el entorno de creación.

## GitHub Pages

- Crear un repositorio público (o usar el existente). Subir **el contenido** del ZIP a la raíz del repositorio, de manera que `index.html`, `css/`, `js/` y `assets/` estén al mismo nivel. Incluir `.nojekyll`.
- En GitHub: Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save.
- Abrir la URL que muestra Pages después del despliegue. Las rutas son relativas; no requieren Vite, backend ni GitHub Actions. Verificar el funcionamiento del CDN, Adobe Fonts y navegación publicada.

## Estructura y edición

- `index.html`: interfaz, menús, accesibilidad, filtros y carga.
- `js/house.js`: geometría paramétrica de papel, contenidos miniatura, cámara y dos renderizadores. No depende de imágenes de referencia generadas. Para modificar arquitectura editar las llamadas `room`, `roof`, `box`, `poly` y demás helpers.
- `js/rooms.js`: nombres, destinos, disciplinas e introducciones.
- `js/common.js`: diálogos, transiciones y ampliación de imágenes.
- `css/style.css`: identidad editorial y responsive.
- HTML individuales: editar textos y orden de las obras directamente; agregar imágenes a `assets/` y replicar los elementos `figure` correspondientes.

## Verificación y límites

- Revisión estática: sintaxis JS con Node; enlaces locales HTML y archivos WebP comprobados.
- Chromium: render aislado con recursos locales incrustados a 1440 × 900 y 768 × 1024, selección de sala de música, reset, noche, menú y anchura de la página Brutal. Las políticas del navegador impiden navegar a direcciones HTTP locales y externas, así que no es prueba de despliegue ni navegación completa. El motor Three.js y Adobe Fonts no se pudieron descargar ni ejecutar.
- La casa es una interpretación geométrica funcional, más sencilla que las referencias de diorama artesanal; no se ha alcanzado su acabado visual. Las figuras son siluetas de papel estilizadas, no retratos 3D fieles. La animación de Teo, las sombras de contacto avanzadas, los reveals editoriales y el montaje de carga basado en todas las piezas reales no están completos.
- No se asignaron los vídeos de YouTube porque el kit no confirma su correspondencia. Se muestran fotogramas originales. No se incluye CV descargable sin aprobación; la sección Sobre mí incluye la trayectoria documentada.
- Antes de publicar, confirmar permisos de las obras grupales y fotografías, privacidad de las capturas UX, selección final de galerías, créditos pendientes, URLs de prototipos y familia exacta de Adobe Fonts. Revisar la interfaz en dispositivos móviles reales y con WebGL.
