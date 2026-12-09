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