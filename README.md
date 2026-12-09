# Valhalla — Landing Page de Auditoría de Calidad y Seguridad de Software

Landing page desarrollada para **Valhalla**, una startup de Medellín especializada en auditar la calidad y la seguridad del software de pymes latinoamericanas. El proyecto está construido 100% con **HTML5 semántico y CSS**, sin JavaScript ni herramientas de compilación, aplicando un enfoque *mobile-first* desde `320 px` hasta `1440 px` o más.

- **Coder:** Camilo Galeano De La Ossa
- **Clan y Cohorte:** Clan Nakamoto — Cohorte 8 (Riwi)
- **Repositorio en GitHub:** `https://github.com/eugeocode/valhalla-landing-camilo-galeano`
- **Sitio publicado en GitHub Pages:** `https://eugeocode.github.io/valhalla-landing-Camilo-Galeano/`

---

## Capturas de pantalla

> **Nota antes de entregar:** Toma estas 3 capturas reales y guárdalas en tu repositorio (por ejemplo en `assets/img/` o una carpeta `docs/`) antes del último commit en `main`:
> - **Vista móvil (`375 px`):** `![Vista móvil 375px](ruta-de-tu-captura-movil.png)`
> - **Vista escritorio (`1440 px`):** `![Vista escritorio 1440px](ruta-de-tu-captura-escritorio.png)`
> - **Validación W3C Markup Validation Service:** `![Validación W3C](ruta-de-tu-captura-w3c.png)`

---

## Decisiones técnicas

1. **HTML5 semántico y jerarquía de encabezados:**
   Cada bloque de la página utiliza la etiqueta que corresponde a su función (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<blockquote>` y `<footer>`) en lugar de contenedores `<div>` genéricos. Se mantuvo un único `<h1>` en el Hero (usando un `<span>` interno para diferenciar el texto en color acento del texto blanco) y una progresión lógica de `<h2>` para títulos de sección y `<h3>` para ítems internos (servicios, preguntas frecuentes, testimonios y planes), facilitando tanto la lectura por tecnologías asistivas como la validación W3C.

2. **Uso combinado de CSS Grid y Flexbox (*mobile-first*):**
   Se empleó **Flexbox** para alineaciones unidimensionales como la barra de navegación, los formularios tipo píldora y la distribución del pie de página, y **CSS Grid** para estructuras bidimensionales que cambian de 1 columna en móvil a 2 o 3 columnas en tablet y escritorio (como la tarjeta dividida de `#about`, la lista de `#services` y la rejilla de `#testimonials`). Todo el sistema de diseño se centralizó mediante variables CSS en `:root`.

3. **Menú móvil y carrusel de 9 testimonios sin JavaScript:**
   - **Menú móvil:** Se resolvió mediante un `<input type="checkbox" id="menu-toggle">` oculto visualmente y vinculado a un `<label for="menu-toggle">`. En CSS, el combinador de hermanos generales (`#menu-toggle:checked ~ .nav`) despliega u oculta la lista de navegación en pantallas pequeñas sin usar JavaScript.
   - **Carrusel de testimonios:** Se organizaron 9 testimonios en 3 grupos de 3 tarjetas precedidos por tres anclas fijas (`#testimonial-1`, `#testimonial-2` y `#testimonial-3`). Mediante la pseudo-clase `:target` y el selector `~`, al pulsar cada indicador circular se alterna qué grupo tiene `display: grid` y cuáles `display: none`, evitando saltos verticales y mostrando siempre 3 tarjetas distintas por vista.

---

## Plus realizados

- **Plus A — Sección `#pricing` con Tailwind CSS v3.4.17 (CDN):**
  Se eligió **Tailwind CSS v3** cargado desde su CDN oficial con versión fija (`https://cdn.tailwindcss.com/3.4.17`) porque permite maquetar rápidamente tarjetas responsivas y estados interactivos (`hover:`, `focus-visible:`) directamente mediante clases utilitarias. Para evitar que el reset interno de Tailwind alterara el CSS vanilla del resto de la landing page, se desactivó `preflight` en `tailwind.config` (`corePlugins: { preflight: false }`) y se extendieron los colores y la tipografía `Inter` del sistema de diseño dentro de `theme.extend`.

- **Plus B — Documentación responsable de IA (`PROMPTS.md`):**
  Se documentaron los prompts principales empleados durante el desarrollo en el archivo [`PROMPTS.md`](./PROMPTS.md), detallando objetivo, prompt exacto, técnicas aplicadas, resultados obtenidos, ajustes manuales y reflexión crítica sobre los errores detectados durante las pruebas.

---

## Declaración de uso de IA

- **¿Se utilizó IA?:** Sí, como asistente puntual de apoyo técnico durante la maquetación y depuración.
- **¿En qué se utilizó?:** Para estructurar los tokens CSS en `:root`, generar íconos SVG ligeros en línea para la sección `#services`, depurar el comportamiento del carrusel sin JavaScript mediante `:target` y configurar de forma aislada el CDN de Tailwind CSS v3.4.17 para la sección `#pricing`.
- **¿Dónde está documentado?:** Todo el proceso, incluyendo los prompts exactos y las correcciones realizadas manualmente, está documentado en [`PROMPTS.md`](./PROMPTS.md).

---

## Retos encontrados y cómo se resolvieron

1. **Desfase en el carrusel horizontal con `overflow-x`:** Al implementar inicialmente el carrusel de 9 testimonios con desplazamiento horizontal y `scroll-snap`, los botones `1`, `2` y `3` mostraban combinaciones desfasadas de tarjetas según el orden en que se pulsaban y desplazaban verticalmente la pantalla. Se resolvió sustituyendo el scroll horizontal por tres bloques de tarjetas controlados mediante anclas fijas y la pseudo-clase `:target` en CSS puro.
2. **Aislamiento de Tailwind CSS v3 frente al CSS propio:** Al incorporar Tailwind por CDN para el Plus A, su hoja base (`preflight`) podía modificar márgenes y estilos de tipografía de las secciones ya construidas. Se solucionó desactivando `preflight` en `tailwind.config` y declarando los tokens de color y fuente dentro de `theme.extend`.
3. **Validación visual de formularios sin JavaScript:** Para mostrar el borde de error (`--color-error: #FF6B6B`) únicamente cuando el usuario escribe un correo inválido y no desde que carga la página, se combinó la pseudo-clase `:not(:placeholder-shown):invalid` con `:has(...)` en el contenedor tipo píldora.

---

## Estructura del proyecto

```text
valhalla-landing-camilo-galeano/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/
│   └── icons/
├── README.md
└── PROMPTS.md