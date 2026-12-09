# Registro de uso de IA (Plus B)

## Prompt 1: Base CSS con sistema de diseño, estilos principales y conexión de Tailwind CSS v3

- **Objetivo:** Generar la hoja de estilos `css/styles.css` aplicando los tokens obligatorios del sistema de diseño, un enfoque *mobile-first* para el encabezado, navegación sin JavaScript, sección Hero y secciones principales, además de dejar configurada la conexión por CDN de Tailwind CSS v3 sin afectar el CSS propio.
- **Prompt exacto:**
  > "Actúa como un desarrollador frontend junior experto en HTML5 semántico y CSS moderno. Estoy construyendo la landing page de Valhalla (una sola página `index.html` con `css/styles.css`) usando exclusivamente HTML y CSS sin JavaScript. Ya tengo la estructura inicial del encabezado y el Hero, pero necesito que generes los estilos en CSS vanilla *mobile-first* (desde 320 px hasta 1440 px) usando exactamente estos tokens en `:root`: `--color-bg: #0D121C`, `--color-surface: #1C2333`, `--color-footer: #1E293B`, `--color-accent: #D6F98A`, `--color-text: #FFFFFF`, `--color-muted: #8A93A6`, `--color-on-accent: #0D121C`, `--color-error: #FF6B6B`, radios `999px` y `24px`, y tipografía Inter desde Google Fonts. Además, dame el bloque de conexión por CDN oficial de Tailwind CSS `3.4.17` con `preflight: false` y los colores/tipografía extendidos para usarlo únicamente en la sección `#pricing` sin romper mis estilos base. Entrega el código separado por archivo, con comentarios breves por bloque y clases en inglés."
- **Técnica aplicada:**
  - **Rol:** Desarrollador frontend especializado en HTML semántico y CSS vanilla.
  - **Contexto:** Proyecto de aterrizaje de una sola página (`Valhalla`) con restricciones estrictas de cero JavaScript y diseño *mobile-first*.
  - **Tarea:** Generar el CSS base completo a partir del sistema de diseño y preparar la configuración aislada de Tailwind CSS v3 por CDN.
  - **Restricciones:** Cero JavaScript, uso obligatorio de variables CSS exactas, desactivación de `preflight` en Tailwind para evitar conflictos y nomenclatura de clases en inglés.
  - **Formato de salida:** Bloques de código independientes por archivo con comentarios breves por sección.
- **Resumen de lo que respondió la IA:** Entregó la estructura de `:root` con todas las variables de color y radios, el reinicio básico con `box-sizing: border-box`, el patrón de menú móvil mediante `input[type="checkbox"]` + `label` con selector `~`, los estilos *mobile-first* del Hero y su formulario tipo píldora con validación visual `:invalid`, junto con la etiqueta `<script src="https://cdn.tailwindcss.com/3.4.17">` y su objeto `tailwind.config` con `corePlugins: { preflight: false }`.
- **Qué conservé o cambié y por qué:** Conservé la arquitectura de variables en `:root`, la lógica del menú sin JavaScript y la configuración de Tailwind con `preflight: false` para que no reiniciara mis márgenes ni tipografías; ajusté manualmente los espaciados, tamaños de fuente y bordes en las siguientes secciones para que coincidieran mejor con la referencia visual del Anexo A y asegurar que pudiera explicar cada regla durante la defensa.

## Prompt 2: Íconos SVG y diseño de la sección "Cómo funciona" (`#services`)

- **Objetivo:** Obtener íconos SVG limpios en línea y una propuesta de diseño en CSS Grid para la sección `#services` ("Cómo funciona"), manteniendo todo el bloque centrado en la pantalla pero con la lectura alineada a la izquierda.
- **Prompt exacto:**
  > "Ya tengo el HTML básico de la sección `#services` con los textos de Publicación, Analítica y Acompañamiento. Necesito inspiración para darle estilo en CSS Grid: quiero que el bloque quede centrado en la página pero con los textos alineados hacia la izquierda, dividido en dos columnas en escritorio y una en móvil, siguiendo los tokens de color (`--color-accent` y `--color-muted`). Además, dame tres íconos SVG libres y sencillos en línea (estilo Lucide) para cada servicio sin usar librerías externas."
- **Técnica aplicada:**
  - **Contexto:** Estructura HTML previa de la sección `#services` dentro de una landing page sin JavaScript.
  - **Tarea:** Maquetar la distribución con CSS Grid y generar tres íconos SVG ligeros en línea.
  - **Restricciones:** Sin librerías de íconos externas, uso obligatorio de las variables CSS del sistema de diseño y diseño *mobile-first*.
- **Resumen de lo que respondió la IA:** Propuso un contenedor interno centrado (`max-width: 960px; margin: 0 auto`) con `text-align: left`, una rejilla de una columna en móvil y dos en escritorio (`1fr 1fr`), junto con tres íconos SVG en línea dentro de círculos con fondo `--color-accent` (`#D6F98A`) y ajustó la jerarquía semántica usando `<h2>` para el título de la sección y `<h3>` para cada servicio.
- **Qué conservé o cambié y por qué:** Conservé los tres SVG en línea (evitando dependencias externas y asegurando que hereden `currentColor`), la rejilla de dos columnas y la mejora semántica de los encabezados `<h2>` y `<h3>`; revisé que los atributos `aria-hidden="true"` estuvieran presentes en los íconos decorativos para mantener la accesibilidad.

## Prompt 3: Diseño visual creativo y estructura del carrusel de testimonios sin JavaScript (`#testimonials`)

- **Objetivo:** Diseñar la sección `#testimonials` con un estilo visual moderno (avatar circular con borde en color acento sobresaliendo en la esquina superior izquierda de cada tarjeta) e implementar un carrusel de 9 testimonios dividido en 3 grupos de 3 tarjetas controlados mediante los 3 indicadores circulares (`#testimonial-1`, `#testimonial-2` y `#testimonial-3`) sin JavaScript.
- **Prompt exacto:**
  > "Quiero darle un toque más creativo a la sección `#testimonials` de Valhalla sin salir de HTML5 semántico y CSS puro. La idea es crear tarjetas oscuras (`--color-surface`) con borde redondeado (`24px`) donde la fotografía circular de cada cliente sobresalga parcialmente en la esquina superior izquierda con un anillo verde lima (`--color-accent`), y al pasar el cursor la tarjeta cambie a fondo lima con texto oscuro. Además, necesito que funcione como un carrusel real en escritorio mostrando 3 tarjetas a la vez de un total de 9 testimonios (3 grupos de 3), navegables mediante los 3 botones circulares `#testimonial-1`, `#testimonial-2` y `#testimonial-3` exigidos en el documento, manteniendo los 3 testimonios oficiales en el primer grupo y añadiendo 6 testimonios únicos para los otros dos bloques."
- **Técnica aplicada:**
  - **Rol y contexto:** Maquetación creativa dentro de una landing page estática con restricciones de cero JavaScript y cumplimiento estricto de los textos oficiales del documento.
  - **Tarea:** Combinar posicionamiento relativo/absoluto para los avatares superpuestos con una arquitectura de carrusel en CSS puro para 9 tarjetas.
  - **Restricciones:** Cero JavaScript, uso obligatorio de los 3 enlaces `#testimonial-1`, `#testimonial-2` y `#testimonial-3`, textos únicos sin repeticiones y diseño adaptable desde móvil hasta escritorio.
  - **Formato de salida:** Código separado para HTML y CSS con explicación técnica paso a paso.
- **Resumen de lo que respondió la IA:** Generó la estructura semántica de las tarjetas usando `<article>`, `<blockquote>` y clases descriptivas en inglés, aplicando `position: relative` en el contenedor de cada ítem y `position: absolute; top: -2rem` en el avatar circular para lograr el efecto superpuesto. Inicialmente propuso un carrusel horizontal basado en `overflow-x: auto`, `grid-auto-flow: column` y `scroll-snap-type: x mandatory`, ubicando los identificadores en los elementos de la lista.
- **Qué conservé o cambié y por qué:** Conservé por completo la estética de las tarjetas con el avatar sobresaliente y el efecto `:hover` en verde lima; sin embargo, al probar el desplazamiento horizontal en el navegador detecté un fallo de navegación entre grupos y tuve que iterar en un siguiente prompt para corregir la mecánica del carrusel.

---

## Prompt 4: Depuración y solución definitiva del carrusel por grupos mediante `:target`

- **Objetivo:** Corregir el desfase de desplazamiento horizontal que mostraba combinaciones incorrectas de tarjetas (como `[2, 3, 4]` o `[6, 7, 8]`) al pulsar los botones `1`, `2` y `3` en distinto orden, además de eliminar los saltos verticales bruscos de la pantalla.
- **Prompt exacto:**
  > "Al probar el carrusel horizontal con `overflow-x` y `scroll-snap`, los botones `1`, `2` y `3` no muestran exactamente los bloques de 3 tarjetas esperados (`[1, 2, 3]`, `[4, 5, 6]` y `[7, 8, 9]`): dependiendo de qué botón toque primero, el navegador frena en el borde y muestra tarjetas mezcladas como `2, 3, 4` o `6, 7, 8`, y además mueve el scroll vertical de la página. Necesito replantear la mecánica en CSS puro para que cada botón muestre de forma exacta y predecible su grupo de 3 tarjetas sin importar el orden en que se pulsen y sin saltos verticales."
- **Técnica aplicada:**
  - **Contexto de depuración:** Diagnóstico de un comportamiento real del motor de renderizado del navegador (`scroll-into-view` relativo a la dirección de origen) sobre el código generado en el paso anterior.
  - **Tarea:** Sustituir el desplazamiento horizontal dependiente de `overflow-x` por un sistema determinista por estados en CSS puro.
  - **Restricciones:** Mantener intactos los enlaces `#testimonial-1`, `#testimonial-2` y `#testimonial-3`, cero JavaScript y transiciones visuales suaves entre grupos.
- **Resumen de lo que respondió la IA:** Explicó que el desplazamiento nativo por anclas depende de la posición previa del scroll (`nearest`), lo que provocaba el desfase según el orden de clic. Propuso dividir los 9 testimonios en tres listas (`group-1`, `group-2` y `group-3`) precedidas por tres anclas ocultas fijas (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`) posicionadas de forma absoluta arriba del contenedor, utilizando la pseudo-clase `:target` y el selector de hermanos generales (`~`) para alternar `display: none` y `display: grid` con una animación `@keyframes fadeInSlide`.
- **Qué conservé o cambié y por qué:** Implementé esta arquitectura completa y verifiqué en el navegador que pulsar `1`, `2` y `3` en cualquier secuencia muestra siempre los bloques exactos `[1, 2, 3]`, `[4, 5, 6]` y `[7, 8, 9]` sin saltos verticales inesperados. Esta iteración me permitió dominar el funcionamiento de `:target` combinado con `~` para poder defenderlo técnicamente.