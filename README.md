# valhalla-landing-Nicolas-Alzate
Prueba técnica de desarrollo frontend, construida 100 % con HTML5 semántico y CSS3 responsive, optimizada para accesibilidad y desplegada en GitHub Pages.

# Valhalla — Landing Page de Auditoría de Software

Proyecto desarrollado para la prueba técnica de Frontend Coder Junior (100% HTML5 y CSS vanilla, sin JavaScript ni frameworks en el core)

## Información del estudiante
* **Nombre completo:** Nicolas Alzate Estrada
* **Clan:** Tesla
* **Cohorte:** Cohorte 8`

## Enlaces del proyecto
* **Repositorio en GitHub:** 
* **Sitio en GitHub Pages:** `
## Capturas de pantalla y validación

### Vista móvil (375 px)


### Vista escritorio (1440 px)


### Validador W3C
![alt text](image.png)

## Decisiones técnicas

1. **Etiquetas semánticas y accesibilidad:** Se estructuró el documento con `<header>`, `<nav>`, `<main>`, `<section>`, `<details>`/`<summary>` para las preguntas frecuentes y `<footer>`, acompañados de `aria-labelledby`, `aria-label` y `:focus-visible`. En las tarjetas de testimonios se emplearon `<div>` con `<figure>` y `<blockquote>` para evitar advertencias del validador por encabezados omitidos y mantener la jerarquía semántica correcta.
2. **Grid y Flexbox según la dirección del layout:** Se usó CSS Grid para estructuras bidimensionales o secciones compuestas (`about`, `services`, `faq` y la cabecera de `testimonials` con indicadores), y Flexbox para componentes unidimensionales o de alineación en fila/columna (`site-header`, formularios tipo píldora, tarjetas de servicio, `testimonial-list` con desplazamiento horizontal y `site-footer`).
3. **Menú y carrusel sin JavaScript:** El menú móvil funciona mediante un `<input type="checkbox">` oculto de forma accesible (`.visually-hidden`) vinculado a su `<label>` y al selector hermano `.menu-toggle:checked ~ .nav-list`, mientras que los indicadores de testimonios (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`) usan enlaces ancla y el selector `:target` para resaltar el estado activo sin scripts.

## Plus realizados

* **Plus B (IA - `PROMPTS.md`):** Realizado. Documentado en [`./PROMPTS.md`](./PROMPTS.md).

## Declaración de uso de IA
* **¿Se usó IA?** Si
* **En qué se usó:** Apoyo puntual en validación de errores de marcado/CSS, estructura base de estilos mobile-first y redacción estructurada de documentación.
* **Dónde está documentado:** En el archivo [`PROMPTS.md`](./PROMPTS.md) en la raíz del repositorio.

## Retos encontrados y cómo los resolviste
* **IDs duplicados y etiquetas sin control asociado en HTML:** Al unir secciones de prueba con la estructura definitiva aparecieron IDs repetidos (`faq`, `testimonials`) y un `<label for="menu-toggle">` apuntando a un input comentado; se limpiaron los duplicados y se habilitó el control correspondiente.
* **Cierre de reglas CSS y espaciado en contenedores:** Una llave faltante en `.service-card` y `padding: 0` en `.newsletter` afectaban el flujo visual; se corrigió la sintaxis y se aplicó relleno interno coherente con los tokens del sistema de diseño.
* **Adaptación responsive sin desbordamientos:** Se aplicó enfoque mobile-first con variables CSS (`--gutter`), `clamp()` en tipografía y breakpoints en `768px` y `1024px` verificando el comportamiento desde `375px` hasta `1440px`.