# Decisiones técnicas

Estas son las decisiones que se tomaron durante el desarrollo y por qué se tomaron.

## HTML y estructura

| Decisión | Motivo |
|---|---|
| **HTML5 semántico** (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`) | Accesibilidad para lectores de pantalla y estructura clara, heredada del Sprint 1. |
| **Una página por sección** ([#38](https://github.com/juanimol19/mieles-los-primos-web/issues/38)) | Cada página tiene su URL y su `<title>`, y el menú marca la página actual con `aria-current="page"`. Como contrapartida, el header y el footer están **repetidos en todos los `.html`**: si se cambian, hay que cambiarlos en todos los archivos. |
| **`aria-current` en lugar de una clase** para el link activo | El mismo atributo sirve para la accesibilidad y como selector de CSS. |

## CSS

| Decisión | Motivo |
|---|---|
| **CSS escrito a mano, sin frameworks** | Es una regla de la cátedra, y además cada línea se puede explicar. |
| **Mobile-first** con `min-width: 768px` y `min-width: 1024px` | Los estilos base son para el celular, que es el dispositivo principal de los clientes que llegan desde Instagram y WhatsApp. |
| **Variables en `:root`** para colores, tipografías, espaciados, sombras y transiciones | Hay una sola fuente de verdad: cambiar la paleta es tocar un solo lugar. |
| **Grid `repeat(auto-fit, minmax(...))`** en las grillas de tarjetas | Las columnas se adaptan solas al ancho disponible, sin media queries. |
| **Flexbox** en el header, el nav, las tarjetas y los botones | Alineación en una dimensión y orden visual con `order`. |
| **Unidades relativas** (`rem`, `%`, `fr`) | El sitio respeta el tamaño de letra que elige cada persona. |
| **Hoja organizada en bloques comentados** (1. Variables … 12. Media queries) | Se puede navegar y defender por secciones. |

## Imágenes

| Decisión | Motivo |
|---|---|
| **WebP real** (no PNG renombrado), productos a 600 px de ancho y hero a 1600 px | Cada imagen pesa entre 43 y 166 KB. Los PNG originales pesaban hasta 2,5 MB. |
| **`object-fit: contain`** con alto fijo en las tarjetas del inicio | La foto se ve entera, sin recortes, y todas las tarjetas miden lo mismo. |
| **`alt` descriptivos** (y `imagen_alt` en el JSON) | Accesibilidad. El texto describe lo que se ve realmente en la foto. |

## JavaScript

| Decisión | Motivo |
|---|---|
| **JavaScript puro, sin frameworks** | Vue.js queda fuera del proyecto. Una sola página de detalle (`producto.html?id=N`) sirve para todos los productos. |
| **ES modules** (`<script type="module">`, `import` / `export`) ([#59](https://github.com/juanimol19/mieles-los-primos-web/issues/59)) | Cada archivo declara qué usa de los otros, sin funciones globales. `utilidades.js` (crear elementos, formatear precios), `productos.js` (lectura del JSON), `catalogo.js` (tarjetas y filtro), `carrito.js` y `producto.js`. |
| **`async/await` con `try/catch`** | `productos.js` es el único que hace `fetch` y revisa `respuesta.ok` (un 404 no hace fallar a `fetch`). Quien lo llama atrapa el error y muestra un mensaje. |
| **Tarjetas generadas desde el JSON** ([#59](https://github.com/juanimol19/mieles-los-primos-web/issues/59)) | El catálogo y el inicio no tienen productos escritos a mano. Los botones de filtro se crean con las categorías que hay en el JSON. |
| **Delegación de eventos** en "Agregar al carrito" | El clic se escucha en el documento y se revisa si vino de un botón `data-agregar`: así funcionan los botones de tarjetas creadas después de cargar la página. |
| **Evento `pageshow`** | Al volver con "Atrás", el navegador puede mostrar la página guardada en memoria (bfcache) sin ejecutar el JS: `pageshow` vuelve a leer el carrito para que el contador no quede viejo. |
| **`fetch` de `data/productos.json`** | El JSON es la única fuente de datos del detalle: no se repiten precios ni descripciones. Como contrapartida, hace falta un servidor local (Live Server). |
| **`createElement` + `textContent`** en lugar de `innerHTML` | Ningún texto del JSON se interpreta como HTML. |
| **Mensajes de error** (id inexistente o JSON que no carga) | La página nunca queda en blanco: siempre ofrece volver al catálogo. |
| **Carrito en `localStorage`** ([#56](https://github.com/juanimol19/mieles-los-primos-web/issues/56)) | Sin backend todavía, el navegador guarda el carrito y no se pierde al cambiar de página. Solo se guardan el `id` y la cantidad: nombre, precio e imagen se leen siempre del JSON, así un cambio de precio se ve enseguida. En el Sprint 3 el carrito pasa al backend (Laravel + MySQL). |
| **`js/carrito.js` en todas las páginas** | El contador del header está en todas las páginas. |
| **Evento `storage`** ([#60](https://github.com/juanimol19/mieles-los-primos-web/issues/60)) | Si el carrito cambia en otra pestaña, el navegador avisa a las demás y se actualizan el contador, la tabla y el total sin recargar. |
| **`Intl.NumberFormat` con moneda ARS** | Formato estándar de pesos argentinos (`$ 8.850`), con punto de miles y sin decimales. Un solo lugar (`formatearPrecio`) para todo el sitio. |

## Interacción y animaciones

| Decisión | Motivo |
|---|---|
| **Tarjeta clickeable con "link estirado"** (`::after` con `position: absolute; inset: 0`) | Toda la tarjeta es clickeable sin meter elementos dentro de un `<a>`, y el foco se ve en toda la tarjeta con `:focus-within`. |
| **Transiciones con `transform`** (elevar tarjetas y botones, zoom de fotos) | Es la propiedad más fluida de animar, porque no recalcula el layout. |
| **Aparición al hacer scroll con `animation-timeline: view()`** dentro de `@supports` | Solo con CSS. Es una mejora progresiva: en los navegadores que no la soportan, el contenido se ve igual, sin animación. |
| **`prefers-reduced-motion: reduce`** | Si la persona pidió reducir el movimiento en su sistema, se desactivan todas las animaciones y transiciones. |

## Accesibilidad

- **Contraste:** el texto ámbar sobre blanco usa `--color-amber-texto` (#A0680F, 4.7:1). El ámbar claro solo se usa en fondos y bordes. El contador del carrito es marrón sobre ámbar (6:1), porque el blanco daba 2.3:1.
- **Foco visible** con `:focus-visible` en todo el sitio.
- **No se depende solo del color:** el link activo tiene subrayado y los estados tienen texto.
- **Íconos SVG decorativos** con `aria-hidden="true"`, porque el texto ya transmite la información.

← [Sprint 2](Sprint-2) · [Inicio](Home) · [Guía de estilos](Guía-de-estilos) →
