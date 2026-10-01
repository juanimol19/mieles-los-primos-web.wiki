# Sprint 2 — Diseño, datos y aspectos legales

**Período:** 14/09/2026 al 02/10/2026 · **Entrega del portafolio:** 02/10/2026

## Alcance (reglas de la cátedra)

1. CSS externo en `css/styles.css`, sin estilos inline ni `<style>`.
2. **Flexbox y CSS Grid** para el Home, el catálogo y el formulario.
3. **Responsive** con enfoque mobile-first y media queries.
4. **Sin plantillas ni frameworks** (nada de Bootstrap, Tailwind, etc.): todo el CSS está escrito a mano.
5. `data/productos.json` con el catálogo completo (ver [Catálogo de productos](Catálogo-de-productos)).
6. Política de Privacidad (Ley 25.326) y licencia del software publicadas en el sitio.

Fuera de alcance: Vue.js, backend, base de datos y Mercado Pago (Sprint 3).

## Cronograma

| Semana | Entregables |
|---|---|
| 4 (14 al 18/09) | Primer commit CSS, Gantt base, Matriz de Riesgos inicial |
| 5 (21 al 25/09) | `productos.json`, boceto responsive verificado, borradores de privacidad |
| 6 (28/09 al 02/10) | Entrega del portafolio: CSS y JSON finales, Kanban, carpeta técnica con informes, privacidad y licencia en el sitio |

## Issues y Pull Requests

El estado de cada tarea se sigue en el [tablero Kanban](https://github.com/users/juanimol19/projects/7), con las columnas Por hacer, En curso, En revisión y Hecho, y el campo **Materia**.

### Desarrollo del sitio

| Issue | Tarea | PR | Estado |
|---|---|---|---|
| [#1](https://github.com/juanimol19/mieles-los-primos-web/issues/1) | Estructura del proyecto | [#22](https://github.com/juanimol19/mieles-los-primos-web/pull/22), [#58](https://github.com/juanimol19/mieles-los-primos-web/pull/58) | ✅ (con el [Lienzo de Modelo de Negocios](https://github.com/juanimol19/mieles-los-primos-web/blob/dev/docs/Lienzo_de_Modelo_de_Negocios.png)) |
| [#2](https://github.com/juanimol19/mieles-los-primos-web/issues/2) | CSS base: variables, tipografías y reset | [#23](https://github.com/juanimol19/mieles-los-primos-web/pull/23) | ✅ |
| [#3](https://github.com/juanimol19/mieles-los-primos-web/issues/3) | Catálogo de datos en `productos.json` | [#26](https://github.com/juanimol19/mieles-los-primos-web/pull/26) | ✅ |
| [#4](https://github.com/juanimol19/mieles-los-primos-web/issues/4) | Header y footer | [#25](https://github.com/juanimol19/mieles-los-primos-web/pull/25) | ✅ |
| [#5](https://github.com/juanimol19/mieles-los-primos-web/issues/5) | Hero y franja de beneficios | [#27](https://github.com/juanimol19/mieles-los-primos-web/pull/27) | ✅ |
| [#6](https://github.com/juanimol19/mieles-los-primos-web/issues/6) | Home: "Nuestros productos" | [#28](https://github.com/juanimol19/mieles-los-primos-web/pull/28) | ✅ |
| [#7](https://github.com/juanimol19/mieles-los-primos-web/issues/7) | Catálogo: categorías y grilla | [#29](https://github.com/juanimol19/mieles-los-primos-web/pull/29) | ✅ |
| [#8](https://github.com/juanimol19/mieles-los-primos-web/issues/8) | Imágenes de productos generadas con IA | [#41](https://github.com/juanimol19/mieles-los-primos-web/pull/41), [#42](https://github.com/juanimol19/mieles-los-primos-web/pull/42) | ✅ |
| [#9](https://github.com/juanimol19/mieles-los-primos-web/issues/9) | Carrito de compras | [#30](https://github.com/juanimol19/mieles-los-primos-web/pull/30) | ✅ |
| [#10](https://github.com/juanimol19/mieles-los-primos-web/issues/10) | Checkout: formulario de compra | [#31](https://github.com/juanimol19/mieles-los-primos-web/pull/31) | ✅ |
| [#11](https://github.com/juanimol19/mieles-los-primos-web/issues/11) | Sección "Origen" | [#35](https://github.com/juanimol19/mieles-los-primos-web/pull/35) | ✅ |
| [#12](https://github.com/juanimol19/mieles-los-primos-web/issues/12) | Ajustes responsive y pruebas | [#36](https://github.com/juanimol19/mieles-los-primos-web/pull/36), [#48](https://github.com/juanimol19/mieles-los-primos-web/pull/48) | ✅ |
| [#13](https://github.com/juanimol19/mieles-los-primos-web/issues/13) | Página de Política de Privacidad | [#32](https://github.com/juanimol19/mieles-los-primos-web/pull/32) | ✅ |
| [#14](https://github.com/juanimol19/mieles-los-primos-web/issues/14) | Licencia del software | [#33](https://github.com/juanimol19/mieles-los-primos-web/pull/33) | ✅ (reemplazada por GPL en #47) |
| [#24](https://github.com/juanimol19/mieles-los-primos-web/issues/24) | Footer: redes, WhatsApp flotante y links legales | [#34](https://github.com/juanimol19/mieles-los-primos-web/pull/34) | ✅ |
| [#37](https://github.com/juanimol19/mieles-los-primos-web/issues/37) | Logo con forma de celda de panal | [#39](https://github.com/juanimol19/mieles-los-primos-web/pull/39) | ✅ |
| [#38](https://github.com/juanimol19/mieles-los-primos-web/issues/38) | Separar el sitio en páginas independientes | [#40](https://github.com/juanimol19/mieles-los-primos-web/pull/40) | ✅ |
| [#43](https://github.com/juanimol19/mieles-los-primos-web/issues/43) | Catálogo en el inicio y página de detalle de producto | [#45](https://github.com/juanimol19/mieles-los-primos-web/pull/45) | ✅ |
| [#44](https://github.com/juanimol19/mieles-los-primos-web/issues/44) | Mejoras visuales del diseño | [#46](https://github.com/juanimol19/mieles-los-primos-web/pull/46) | ✅ |
| [#49](https://github.com/juanimol19/mieles-los-primos-web/issues/49) | Instagram real en el footer | [#50](https://github.com/juanimol19/mieles-los-primos-web/pull/50) | ✅ |
| [#54](https://github.com/juanimol19/mieles-los-primos-web/issues/54) | Favicon con el logo de la abeja | [#55](https://github.com/juanimol19/mieles-los-primos-web/pull/55) | ✅ |
| [#56](https://github.com/juanimol19/mieles-los-primos-web/issues/56) | Carrito funcional con JavaScript (contador y página del carrito) | [#57](https://github.com/juanimol19/mieles-los-primos-web/pull/57) | ✅ |

### Documentación e informes

| Issue | Informe | Materia | Estado |
|---|---|---|---|
| [#15](https://github.com/juanimol19/mieles-los-primos-web/issues/15) | Diagrama de Gantt y control de desvíos | Dirección y Gestión de Proyectos | ✅ |
| [#16](https://github.com/juanimol19/mieles-los-primos-web/issues/16) | Matriz y registro de riesgos | Dirección y Gestión de Proyectos | ✅ |
| [#17](https://github.com/juanimol19/mieles-los-primos-web/issues/17) | Startup vs. Empresa Tradicional | El Emprendedor Digital y el Contexto | ✅ |
| [#18](https://github.com/juanimol19/mieles-los-primos-web/issues/18) | Estrategia de canales y embudo de conversión | El Emprendedor Digital y el Contexto | ✅ |
| [#19](https://github.com/juanimol19/mieles-los-primos-web/issues/19) | Política de Privacidad | Legislación Informática | ✅ |
| [#20](https://github.com/juanimol19/mieles-los-primos-web/issues/20) | Justificación del modelo de licenciamiento | Legislación Informática | ✅ (implementada en [#47](https://github.com/juanimol19/mieles-los-primos-web/pull/47)) |
| [#21](https://github.com/juanimol19/mieles-los-primos-web/issues/21) | Portafolio del Sprint 2 | Todas | ✅ Entregado el 01/10/2026 ([#51](https://github.com/juanimol19/mieles-los-primos-web/pull/51), [#52](https://github.com/juanimol19/mieles-los-primos-web/pull/52)) |

Los informes se redactaron en Word y tienen formato **APA 7**: portada, doble espacio, sangría de 1,27 cm, tablas y figuras numeradas, y referencias con sangría francesa.

Los informes y la carátula con el índice del portafolio están en la carpeta [`docs/Sprint 2/`](https://github.com/juanimol19/mieles-los-primos-web/tree/dev/docs/Sprint%202) del repositorio ([#51](https://github.com/juanimol19/mieles-los-primos-web/pull/51)) y se entregaron en la carpeta de Google Drive de la cátedra. La carátula incluye los links al sitio publicado, al repositorio y al tablero Kanban ([#52](https://github.com/juanimol19/mieles-los-primos-web/pull/52)).

## Páginas del sitio al cierre del sprint

| Página | Contenido | Técnica principal |
|---|---|---|
| `index.html` | Hero, los 5 productos y beneficios | Flexbox (hero) y Grid `auto-fit` (tarjetas y beneficios) |
| `catalogo.html` | Barra de categorías y grilla de productos | Grid con `grid-template-areas` |
| `producto.html` | Detalle de un producto (`?id=`) | JavaScript puro + `fetch` del JSON |
| `origen.html` | Historia del emprendimiento | Grid de dos columnas y tarjetas |
| `carrito.html` | Tabla de productos y resumen | Tabla responsive, Grid `2fr 1fr` y JavaScript puro (`localStorage`) |
| `checkout.html` | Formulario de compra y resumen del carrito | Grid con sub-grillas de campos y `fieldset` |
| `privacidad.html` | Política de Privacidad (Ley 25.326) | Maquetación de texto legal |

← [Sprint 1](Sprint-1) · [Inicio](Home) · [Decisiones técnicas](Decisiones-técnicas) →
