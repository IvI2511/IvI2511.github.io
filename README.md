# Portfolio de Iván Castaño

**https://ivi2511.github.io/**

Portfolio personal hecho para la asignatura Desarrollo Web y de Apps (Universidad Europea de Madrid, curso 2026-27). HTML5 semántico y accesible con una sola hoja de estilos, `css/style.css`, todavía sin JavaScript.

## Páginas

- **index.html**: presentación, habilidades, formación, proyectos destacados y disponibilidad.
- **proyectos.html**: los 11 proyectos en cuatro categorías (web, aplicaciones de gestión, juegos e inteligencia artificial, datos), cómo trabajo y una tabla resumen.
- **contacto.html**: formulario de contacto con validación nativa y accesible.
- **sobre-mi.html**: trayectoria, línea de tiempo, vídeo, preguntas frecuentes y nivel en tres tecnologías.

## Estilos

Una sola hoja, `css/style.css`, ordenada en cinco secciones: variables, base, maquetación, componentes y responsive. Todos los colores están en variables de `:root`; el modo oscuro solo las redefine.

### Paleta

Contraste medido con la fórmula de WCAG 2.1 (la misma que usa WebAIM Contrast Checker). AA pide 4,5:1 para texto normal.

| Variable | Claro | Oscuro | Contraste (claro / oscuro) |
|---|---|---|---|
| `--color-fondo` | `#f8fafc` | `#0f172a` | fondo de la página |
| `--color-superficie` | `#ffffff` | `#1e293b` | tarjetas, cabecera, pie y formulario |
| `--color-texto` | `#1e293b` | `#e2e8f0` | 13,98:1 / 14,48:1 sobre el fondo |
| `--color-texto-suave` | `#475569` | `#cbd5e1` | 7,24:1 / 12,02:1 sobre el fondo |
| `--color-primario` (enlaces) | `#1d4ed8` | `#93c5fd` | 6,41:1 / 9,90:1 sobre el fondo; 6,70:1 / 8,11:1 sobre las tarjetas |
| `--color-primario-hover` | `#1e3a8a` | `#bfdbfe` | 9,90:1 / 12,56:1 sobre el fondo |
| `--color-sobre-primario` (texto del botón) | `#ffffff` | `#0f172a` | 6,70:1 / 9,90:1 sobre el botón |
| `--color-acento` | `#f59e0b` | `#fbbf24` | solo de adorno en claro (2,05:1): bordes y fondo de la insignia |
| `--color-sobre-acento` (texto de la insignia) | `#1e293b` | `#0f172a` | 6,81:1 / 10,69:1 sobre el acento |
| `--color-error` | `#b91c1c` | `#fca5a5` | marca de error y asterisco de obligatorio |

### Fuente

Nunito (Google Fonts, pesos 400 y 700) con la pila de respaldo `"Segoe UI", Arial, sans-serif` e interlineado 1.6. Escala en `rem`: `h2` 1,75 rem (2 rem desde la tableta), `h3` 1,375 rem, `h4` 1,125 rem y párrafos de 1 rem con un ancho máximo de 65ch. El `h1` usa `clamp(1.75rem, 1.25rem + 2.5vw, 2.75rem)`.

### Breakpoints

Mobile first, siempre con `min-width`:

- **Base (móvil):** una columna; el menú es una fila que salta de línea.
- **48rem (768 px):** cabecera fija con `position: sticky`, foto de la portada al lado del texto, proyecto destacado en dos columnas y la página Sobre mí en dos columnas con `grid-template-areas`.
- **64rem (1024 px):** en Sobre mí, las preguntas frecuentes y el nivel se ponen lado a lado.

La rejilla de proyectos usa `repeat(auto-fit, minmax(min(100%, 20rem), 1fr))`: 1 columna a 360 px, 2 a 768 px y 3 a 1280 px. Las transiciones solo se activan con `prefers-reduced-motion: no-preference`, y el modo oscuro sigue `prefers-color-scheme: dark`.

## Multimedia

- "Una pequeña invasión": corto en stop motion propio, hecho con Maty en 2019 para la certificación de medios audiovisuales de la UTN (https://www.youtube.com/watch?v=8EGpiQykGAg).
- "Gwen Stacey Motivational Speech - Amazing Spider-Man 2", subido por The Zen Circle a YouTube (https://www.youtube.com/watch?v=FE8O0Kii5W4). Escena de *The Amazing Spider-Man 2* (Sony Pictures, 2014), incrustada desde YouTube.

## Imágenes

Todas las capturas de proyectos son propias. Cada foto tiene su versión WebP y un JPG de respaldo, y ninguna pesa más de 300 KB. Iconos de GitHub y LinkedIn: Simple Icons (CC0). Icono de correo: Lucide (ISC).
