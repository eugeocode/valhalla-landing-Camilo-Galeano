# Documentación de uso de IA (Plus B) — Valhalla Landing Page

Este documento registra los 5 prompts principales utilizados como apoyo puntual durante el desarrollo de la landing page de **Valhalla**, aplicando técnicas estructuradas de *prompting* y validando cada resultado antes de integrarlo al repositorio.

---

## Prompt 1: Base CSS con sistema de diseño, menú sin JavaScript y conexión de Tailwind CSS v3

- **Objetivo:** Establecer las variables obligatorias del sistema de diseño en `css/styles.css`, construir el menú móvil sin JavaScript y preparar la carga aislada de Tailwind CSS v3 por CDN.
- **Prompt exacto:**
  > "Actúa como un desarrollador frontend junior experto en HTML5 semántico y CSS moderno. Estoy construyendo la landing page de Valhalla (una sola página `index.html` con `css/styles.css`) usando exclusivamente HTML y CSS sin JavaScript. Ya tengo la estructura inicial del encabezado y el Hero, pero necesito que generes los estilos en CSS vanilla *mobile-first* (desde 320 px hasta 1440 px) usando exactamente estos tokens en `:root`: `--color-bg: #0D121C`, `--color-surface: #1C2333`, `--color-footer: #1E293B`, `--color-accent: #D6F98A`, `--color-text: #FFFFFF`, `--color-muted: #8A93A6`, `--color-on-accent: #0D121C`, `--color-error: #FF6B6B`, radios `999px` y `24px`, y tipografía Inter desde Google Fonts. Además, dame el bloque de conexión por CDN oficial de Tailwind CSS `3.4.17` con `preflight: false` y los colores/tipografía extendidos para usarlo únicamente en la sección `#pricing` sin romper mis estilos base. Entrega el código separado por archivo, con comentarios breves por bloque y clases en inglés."
- **Técnica aplicada:**
  - **Rol:** Desarrollador frontend especializado en HTML5 semántico y CSS vanilla.
  - **Contexto:** Landing page de una sola página (`Valhalla`) con restricción de cero JavaScript y diseño *mobile-first*.
  - **Tarea:** Generar el sistema de tokens en `:root`, la navegación adaptable y la configuración de Tailwind CSS v3.4.17.
  - **Restricciones:** Cero JavaScript, uso exacto de los tokens entregados, `preflight: false` en Tailwind y clases en inglés.
  - **Formato de salida:** Bloques de código separados por archivo con comentarios breves.
- **Resumen de lo que respondió la IA:** Entregó el bloque `:root` con todas las variables obligatorias, el patrón de menú hamburguesa mediante `<input type="checkbox">` + `<label>` con el selector de hermanos `~`, los estilos del Hero con formulario tipo píldora y estado `:invalid`, y el script de configuración de Tailwind CSS `3.4.17` con `preflight: false`.
- **Qué conservé o cambié y por qué:** Conservé la definición de variables en `:root`, la lógica del checkbox oculto para el menú móvil y la configuración aislada de Tailwind; revisé y corregí manualmente errores iniciales en mi propio archivo como el selector universal (`*` en lugar de `-`) y el uso de un único `<h1>` con `<span>` interno para mantener la semántica.

---

## Prompt 2: Íconos SVG en línea y maquetación de la sección "Cómo funciona" (`#services`)

- **Objetivo:** Obtener tres íconos SVG ligeros en línea y estructurar la sección `#services` con CSS Grid para mantener el bloque centrado en pantalla pero con lectura alineada a la izquierda.
- **Prompt exacto:**
  > "Ya tengo el HTML básico de la sección `#services` con los textos de Publicación, Analítica y Acompañamiento. Necesito inspiración para darle estilo en CSS Grid: quiero que el bloque quede centrado en la página pero con los textos alineados hacia la izquierda, dividido en dos columnas en escritorio y una en móvil, siguiendo los tokens de color (`--color-accent` y `--color-muted`). Además, dame tres íconos SVG libres y sencillos en línea (estilo Lucide) para cada servicio sin usar librerías externas."
- **Técnica aplicada:**
  - **Contexto:** Estructura HTML previa de la sección `#services` dentro de una landing page sin JavaScript.
  - **Tarea:** Maquetar la distribución con CSS Grid y generar tres íconos SVG en línea.
  - **Restricciones:** Sin librerías externas de íconos, uso obligatorio de variables CSS y enfoque *mobile-first*.
- **Resumen de lo que respondió la IA:** Propuso un contenedor interno centrado (`max-width: 960px; margin: 0 auto`) con `text-align: left`, una rejilla de 1 columna en móvil y 2 en escritorio (`1fr 1fr`), tres íconos SVG en línea dentro de círculos `--color-accent`, y ajustó los encabezados usando `<h2>` para el título de sección y `<h3>` para cada servicio.
- **Qué conservé o cambié y por qué:** Conservé los tres SVG en línea (evitando dependencias externas y asegurando herencia con `currentColor`), la rejilla de dos columnas y la jerarquía semántica de encabezados `<h2>` y `<h3>`, verificando que cada ícono decorativo llevara `aria-hidden="true"`.

---

## Prompt 3: Diseño visual de tarjetas y estructura inicial del carrusel de testimonios (`#testimonials`)

- **Objetivo:** Diseñar la sección `#testimonials` con tarjetas estilizadas (avatar circular con anillo en color acento sobresaliendo en la esquina superior izquierda) y plantear un carrusel de 9 testimonios en grupos de 3 controlados con los enlaces `#testimonial-1`, `#testimonial-2` y `#testimonial-3` sin JavaScript.
- **Prompt exacto:**
  > "Quiero darle un toque más creativo a la sección `#testimonials` de Valhalla sin salir de HTML5 semántico y CSS puro. La idea es crear tarjetas oscuras (`--color-surface`) con borde redondeado (`24px`) donde la fotografía circular de cada cliente sobresalga parcialmente en la esquina superior izquierda con un anillo verde lima (`--color-accent`), y al pasar el cursor la tarjeta cambie a fondo lima con texto oscuro. Además, necesito que funcione como un carrusel real en escritorio mostrando 3 tarjetas a la vez de un total de 9 testimonios (3 grupos de 3), navegables mediante los 3 botones circulares `#testimonial-1`, `#testimonial-2` y `#testimonial-3` exigidos en el documento, manteniendo los 3 testimonios oficiales en el primer grupo y añadiendo 6 testimonios únicos para los otros dos bloques."
- **Técnica aplicada:**
  - **Rol y contexto:** Maquetación creativa en HTML5 semántico y CSS puro respetando los textos oficiales y las restricciones de la prueba.
  - **Tarea:** Diseñar las tarjetas con avatares superpuestos y construir la lógica de navegación entre 3 grupos de 3 testimonios.
  - **Restricciones:** Cero JavaScript, uso obligatorio de `#testimonial-1`, `#testimonial-2` y `#testimonial-3`, textos únicos sin duplicados y diseño responsive.
  - **Formato de salida:** Código separado para HTML y CSS con explicación técnica paso a paso.
- **Resumen de lo que respondió la IA:** Generó las tarjetas semánticas con `<article>` y `<blockquote>`, aplicando `position: relative` en el contenedor de cada testimonio y `position: absolute; top: -2rem` en el avatar circular para hacerlo sobresalir. Como primera mecánica de carrusel propuso una pista horizontal con `overflow-x: auto`, `grid-auto-flow: column` y `scroll-snap-type: x mandatory`.
- **Qué conservé o cambié y por qué:** Conservé el diseño visual de las tarjetas y el cambio de color al interactuar con `:hover`; sin embargo, tras probar la navegación horizontal en el navegador detecté un comportamiento inconsistente al alternar entre botones y replanteé el mecanismo en el siguiente prompt.

---

## Prompt 4: Depuración y solución determinista del carrusel por grupos mediante `:target`

- **Objetivo:** Corregir el desfase de desplazamiento horizontal que mostraba tarjetas mezcladas (como `[2, 3, 4]` o `[6, 7, 8]`) al pulsar los botones `1`, `2` y `3` en distinto orden, y eliminar los saltos verticales de la pantalla.
- **Prompt exacto:**
  > "Al probar el carrusel horizontal con `overflow-x` y `scroll-snap`, los botones `1`, `2` y `3` no muestran exactamente los bloques de 3 tarjetas esperados (`[1, 2, 3]`, `[4, 5, 6]` y `[7, 8, 9]`): dependiendo de qué botón toque primero, el navegador frena en el borde y muestra tarjetas mezcladas como `2, 3, 4` o `6, 7, 8`, y además mueve el scroll vertical de la página. Necesito replantear la mecánica en CSS puro para que cada botón muestre de forma exacta y predecible su grupo de 3 tarjetas sin importar el orden en que se pulsen y sin saltos verticales."
- **Técnica aplicada:**
  - **Contexto de depuración:** Diagnóstico real del motor de desplazamiento nativo del navegador sobre la primera versión del carrusel.
  - **Tarea:** Reemplazar el scroll horizontal por un cambio de estado determinista en CSS puro.
  - **Restricciones:** Mantener los enlaces `#testimonial-1`, `#testimonial-2` y `#testimonial-3`, cero JavaScript y transición suave entre grupos.
- **Resumen de lo que respondió la IA:** Explicó que el desplazamiento nativo por anclas (`scroll-into-view`) calcula el movimiento de forma relativa a la posición previa, causando el desfase según el orden de clic. Propuso dividir los 9 testimonios en tres listas (`group-1`, `group-2` y `group-3`) precedidas por tres anclas ocultas fijas (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`) posicionadas de forma absoluta arriba del contenedor, usando la pseudo-clase `:target` y el combinador de hermanos generales (`~`) para alternar `display: grid` y `display: none` con una animación suave (`@keyframes fadeInSlide`).
- **Qué conservé o cambié y por qué:** Implementé esta arquitectura completa y comprobé en el navegador que pulsar `1`, `2` y `3` en cualquier orden muestra siempre los bloques exactos `[1, 2, 3]`, `[4, 5, 6]` y `[7, 8, 9]` sin saltos verticales.

---

## Prompt 5: Diseño visual invertido y progresivo para la sección de Precios (`#pricing` con Tailwind CSS v3)

- **Objetivo:** Construir y estilizar la sección `#pricing` (Plus A) utilizando exclusivamente clases utilitarias de Tailwind CSS v3.4.17, invirtiendo el contraste de las tarjetas (fondos verdes progresivos con tipografía y botones en color oscuro `--color-on-accent`) y añadiendo detalles decorativos por nivel de plan.
- **Prompt exacto:**
  > "Para cerrar la sección `#pricing` usando únicamente clases de Tailwind CSS v3.4.17, quiero invertir los colores de las tarjetas: en lugar de tarjetas oscuras, quiero que las 3 tarjetas (Básico $40, Pro $70 destacado y Empresa $110) tengan fondos en tonos verdes y el texto y los botones en negro (`text-on-accent` / `bg-on-accent`), aplicando una progresión hacia un verde mucho más claro para el plan más caro, y añadiendo detalles decorativos con estrellitas según cada nivel de plan, manteniendo los 3 beneficios por plan y los enlaces hacia `#faq`."
- **Técnica aplicada:**
  - **Contexto:** Implementación del Plus A dentro de `index.html` con Tailwind CSS v3.4.17 previamente configurado con `preflight: false` y los tokens del sistema de diseño.
  - **Tarea:** Maquetar una rejilla responsiva de 3 planes con escala progresiva de verde, contraste invertido y elementos decorativos de jerarquía visual.
  - **Restricciones:** Uso exclusivo de clases utilitarias de Tailwind CSS v3 (incluyendo prefijos `sm:`, `md:`, `lg:`, `hover:` y `focus-visible:`), cero JavaScript y enlaces funcionales a `#faq`.
  - **Formato de salida:** Bloque HTML semántico completo para `#pricing`.
- **Resumen de lo que respondió la IA:** Generó la sección `#pricing` con una cuadrícula adaptable (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3`), asignando tonos progresivos mediante valores arbitrarios y tokens extendidos (`bg-[#C4F06B]` para Básico, `bg-accent` `#D6F98A` con etiqueta *"Más popular"* para Pro y `bg-[#EBFFC2]` para Empresa), texto y botones oscuros (`text-on-accent` y `bg-on-accent`) para asegurar alto contraste, y estrellas decorativas (`★` y `✦` con `aria-hidden="true"` y `pointer-events-none`) escaladas por plan.
- **Qué conservé o cambié y por qué:** Conservé la estructura completa y el contraste invertido porque resalta visualmente la sección de planes frente al fondo oscuro general (`#0D121C`) sin salir de las clases nativas de Tailwind CSS v3 ni afectar el CSS vanilla de las demás secciones.

---

## Reflexión: ¿En qué momento la IA dio algo incorrecto y cómo lo detecté?

Durante el desarrollo de la sección **Testimonios (`#testimonials`)**, la primera solución propuesta por la IA para el carrusel de 9 tarjetas utilizó `overflow-x: auto` combinado con `scroll-snap-align` y anclas dentro de las tarjetas. Aunque visualmente parecía funcionar en la primera carga, **al probar manualmente en el navegador los botones `1`, `2` y `3` en distinto orden** (`1 -> 2` y luego `3 -> 2`), detecté dos fallos importantes:

1. El navegador mostraba grupos desplazados (`2, 3, 4` o `6, 7, 8`) en lugar de bloques exactos de tres testimonios sin repetir (`1-2-3`, `4-5-6`, `7-8-9`).
2. Cada clic en un botón empujaba el desplazamiento vertical de toda la ventana hacia arriba o hacia abajo.

Al identificar el problema en las pruebas visuales y reportarlo con precisión, pudimos migrar hacia una solución determinista basada en **anclas fijas + `:target` + selector de hermanos generales (`~`)**, eliminando ambos errores sin utilizar JavaScript.