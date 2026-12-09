# Valhalla — Landing Page de Auditoría de Calidad y Seguridad de Software

Landing page desarrollada para **Valhalla**, una startup de Medellín especializada en auditar la calidad y la seguridad del software de pymes latinoamericanas. El proyecto está construido 100% con **HTML5 semántico y CSS**, sin JavaScript ni herramientas de compilación, aplicando un enfoque *mobile-first* desde `320 px` hasta `1440 px` o más.

- **Coder:** Camilo Galeano De La Ossa
- **Clan y Cohorte:** Clan Nakamoto — Cohorte 8 (Riwi)
- **Repositorio en GitHub:** `https://github.com/eugeocode/valhalla-landing-camilo-galeano`
- **Sitio publicado en GitHub Pages:** `https://eugeocode.github.io/valhalla-landing-Camilo-Galeano/#home`

---

## Capturas de pantalla

> - **Vista móvil (`375 px`):** `![Vista móvil 375px](assets/img/Valhalla-375.png)`
> - **Vista escritorio (`1440 px`):** `![Vista escritorio 1440px](assets/img/valhalla-1445.png)`
> - **Validación W3C Markup Validation Service:** `![Validación W3C](assets/img/captura-w3c.png)`

---

## Decisiones técnicas

1. **HTML5 semántico y jerarquía de encabezados:**
   Cada bloque de la página utiliza la etiqueta que corresponde a su significado (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<blockquote>` y `<footer>`) en lugar de contenedores `<div>` genéricos. Se mantuvo un único `<h1>` en el Hero (empleando un `<span>` interno para diferenciar el texto en color acento del texto blanco) y una jerarquía ordenada de `<h2>` para los encabezados principales de cada sección y `<h3>` para sus elementos internos (servicios, preguntas frecuentes, testimonios y planes), garantizando accesibilidad y validez W3C.

2. **Uso combinado de CSS Grid y Flexbox (*mobile-first*):**
   Se utilizó **Flexbox** para alineaciones unidimensionales como la barra de navegación, los formularios tipo píldora y el pie de página, y **CSS Grid** para rejillas bidimensionales que escalan de 1 columna en móvil a 2 o 3 columnas en tablet y escritorio (como la sección dividida de `#about`, la distribución de `#services` y la cuadrícula de `#testimonials`). Todos los colores, tipografías y radios de borde se centralizaron mediante variables CSS en `:root`.

3. **Menú móvil y carrusel de 9 testimonios sin JavaScript:**
   - **Menú móvil:** Se implementó mediante un `<input type="checkbox" id="menu-toggle">` oculto visualmente y asociado a un `<label for="menu-toggle">`. En CSS, el combinador de hermanos generales (`#menu-toggle:checked ~ .nav`) despliega u oculta la navegación en pantallas pequeñas sin usar JavaScript.
   - **Carrusel de testimonios:** Se organizaron 9 testimonios en 3 grupos de 3 tarjetas precedidos por tres anclas fijas (`#testimonial-1`, `#testimonial-2` y `#testimonial-3`). Mediante la pseudo-clase `:target` y el selector `~`, al pulsar cada indicador circular se alterna qué grupo tiene `display: grid` y cuáles `display: none`, evitando saltos verticales y mostrando siempre 3 tarjetas distintas por vista.

---

## Plus realizados

- **Plus A — Sección `#pricing` con Tailwind CSS v3.4.17 (CDN):**
  Se eligió **Tailwind CSS v3** cargado desde su CDN oficial con versión fija (`https://cdn.tailwindcss.com/3.4.17`) para maquetar la sección de precios mediante clases utilitarias (`grid`, `sm:`, `md:`, `lg:`, `hover:`, `focus-visible:`). Para evitar que el reset interno de Tailwind alterara el CSS vanilla del resto del sitio, se desactivó `preflight` en `tailwind.config` (`corePlugins: { preflight: false }`) y se extendieron los tokens de color y fuente en `theme.extend`. Las 3 tarjetas (Básico $40, Pro $70 destacado y Empresa $110) aplican un contraste invertido con tonos progresivos de verde, texto y botones oscuros (`on-accent`), estrellas decorativas por nivel y enlaces directos hacia `#faq`.

- **Plus B — Documentación responsable de IA (`PROMPTS.md`):**
  Se documentaron los 5 prompts principales utilizados durante el desarrollo en [`PROMPTS.md`](./PROMPTS.md), especificando objetivo, prompt exacto, técnicas aplicadas, resumen de respuesta, decisiones de conservación o cambio y una reflexión crítica sobre los errores detectados en la primera iteración del carrusel.

---

## Declaración de uso de IA

- **¿Se utilizó IA?:** Sí, como asistente puntual de apoyo técnico durante la maquetación y depuración.
- **¿En qué se utilizó?:** Para estructurar los tokens CSS en `:root`, generar íconos SVG ligeros en línea para `#services`, depurar la mecánica del carrusel sin JavaScript mediante `:target`, y maquetar la sección `#pricing` con Tailwind CSS v3.4.17.
- **¿Dónde está documentado?:** Todo el proceso, incluyendo los prompts exactos, ajustes realizados y errores corregidos, se encuentra detallado en [`PROMPTS.md`](./PROMPTS.md).

---

## Retos encontrados y cómo se resolvieron

1. **Desfase en el carrusel horizontal con `overflow-x`:** Al implementar inicialmente el carrusel de 9 testimonios con desplazamiento horizontal y `scroll-snap`, los botones `1`, `2` y `3` mostraban combinaciones desfasadas de tarjetas según el orden en que se pulsaban y desplazaban verticalmente la ventana. Se resolvió sustituyendo el scroll horizontal por tres listas de 3 tarjetas controladas mediante anclas fijas y la pseudo-clase `:target` en CSS puro.
2. **Aislamiento de Tailwind CSS v3 frente al CSS propio:** Al incorporar Tailwind por CDN para el Plus A, su hoja base (`preflight`) podía modificar márgenes y estilos de tipografía de las secciones ya construidas. Se solucionó desactivando `preflight` en `tailwind.config` y declarando los tokens de color y tipografía dentro de `theme.extend`.
3. **Validación visual de formularios sin JavaScript:** Para mostrar el borde de error (`--color-error: #FF6B6B`) únicamente cuando el usuario escribe un correo inválido y no desde la carga inicial, se combinó `:not(:placeholder-shown):invalid` con `:has(...)` en el contenedor tipo píldora.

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