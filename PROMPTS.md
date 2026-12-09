# Registro de Prompts — Plus B (Uso Responsable de IA)

Este documento registra los prompts utilizados como apoyo puntual durante el desarrollo de la landing page de **Valhalla**, siguiendo las reglas de la prueba técnica

---

## Prompt 1: Base inicial de estilos (`:root`, reset y estilos base)

* **Objetivo:** Definir los tokens obligatorios del sistema de diseño, el reset CSS y los estilos base mobile-first sin usar frameworks ni JavaScript
* **Prompt exacto:**
  > Actúa como desarrollador frontend. Crea el bloque inicial de CSS vanilla mobile-first para la landing page de Valhalla usando exactamente estos tokens en :root: --color-bg: #0D121C, --color-surface: #1C2333, --color-footer: #1E293B, --color-accent: #D6F98A, --color-text: #FFFFFF, --color-muted: #8A93A6, --color-on-accent: #0D121C, --color-error: #FF6B6B, tipografía 'Inter', radios 999px y 24px, y --gutter. Incluye reset con box-sizing, estilos de enlaces, imágenes, botones, focus-visible y .visually-hidden. Sin JavaScript ni frameworks. Devuelve solo el bloque CSS comentado.
* **Técnica aplicada:** Rol + Contexto + Tarea + Restricciones + Formato de salida.
* **Resumen de lo que respondió la IA:** Entregó las variables en `:root`, el reset global, los estilos base de tipografía/color, `:focus-visible` y la clase `.visually-hidden`.
* **Qué conservé o cambié y por qué:** Conservé la estructura de `:root`, el reset y `.visually-hidden`, y ajusté detalles como transiciones y valores de espaciado para integrarlos con el resto de componentes de la página.

---

## Prompt 2: Imágenes, íconos y recursos visuales en el HTML/CSS

* **Objetivo:** Asegurar la correcta integración semántica y visual de la imagen de "Nosotros", los íconos de "Cómo funciona" y los avatares de "Testimonios".
* **Prompt exacto:**
  > Revisa cómo integrar en HTML y CSS las imágenes y avatares de la landing de Valhalla (imagen de desarrollador en #about, íconos de servicios en #services y avatares con nombres y cargos en #testimonials) usando rutas locales en assets/img/ y assets/icons/, textos alternativos descriptivos o alt="" en íconos decorativos, object-fit y bordes redondeados según el sistema de diseño. No uses JavaScript. Responde con una lista breve y ejemplos puntuales de código.
* **Técnica aplicada:** Contexto + Tarea + Restricciones + Formato de salida.
* **Resumen de lo que respondió la IA:** Indicó usar `alt` descriptivo en fotos y avatares, `alt=""` en íconos decorativos, `object-fit: cover` en fotografía/avatares y `object-fit: contain` en íconos.
* **Qué conservé o cambié y por qué:** Conservé el manejo de `alt`, `object-fit` y `border-radius: 50%` para avatares, y revisé manualmente que las rutas en `index.html` coincidieran con los archivos reales guardados en `assets/img/` y `assets/icons/`.

---

## Prompt 3: Correcciones finales de validación HTML y ajuste de CSS

* **Objetivo:** Resolver errores y advertencias del validador HTML y pulir errores de sintaxis/espaciado en `styles.css` antes de la entrega final.
* **Prompt exacto:**
  > Corrige en mi index.html y styles.css estos problemas detectados: IDs duplicados (faq y testimonials), etiquetas article sin encabezado, label for="menu-toggle" apuntando a un input comentado, llave faltante en .service-card y padding: 0 en .newsletter. Mantén el diseño, las variables CSS y cero JavaScript. Entrega el código corregido y un resumen de los cambios.
* **Técnica aplicada:** Contexto + Tarea + Restricciones + Formato de salida.
* **Resumen de lo que respondió la IA:** Eliminó las secciones duplicadas, ajustó las tarjetas de testimonios, habilitó el `<input id="menu-toggle">`, cerró `.service-card` y corrigió el relleno de `.newsletter`.
* **Qué conservé o cambié y por qué:** Conservé la limpieza de IDs duplicados, la asociación del `<label>` y las correcciones de sintaxis CSS, y verifiqué en el navegador y en el validador que no quedaran regresiones visuales ni de accesibilidad.

---

## Reflexión final

* **¿En qué momento la IA me dio algo incorrecto y cómo lo detecté?**
  Durante la construcción y revisión inicial, al combinar o generar fragmentos aparecieron detalles como IDs duplicados (`faq` y `testimonials`), un `<label>` referenciando un `<input>` comentado, una llave de cierre omitida en una regla CSS (`.service-card`) y `padding: 0` en `.newsletter` (dejando pegado el contenido al borde de la tarjeta). Lo detecté revisando los mensajes de error/advertencia del validador e inspeccionando el diseño en el navegador con DevTools, corrigiendo cada punto directamente en el código antes de darlo por válido.