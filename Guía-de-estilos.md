# Guía de estilos

Todos los valores salen de las variables de `:root` en `css/styles.css`. Para cambiar algo del diseño, conviene tocar la variable y no cada regla por separado.

## Paleta de colores

La paleta sale del logo nuevo (CR-07, noviembre 2026). Las variables conservan sus nombres anteriores para no tener que tocar el resto del CSS.

| Variable | Color | Uso |
|---|---|---|
| `--color-amber` | `#C9973A` | Dorado miel: fondo de botones, bordes y decoración. **No usar para texto sobre blanco.** |
| `--color-amber-hover` | `#A97A26` | Botones al pasar el mouse |
| `--color-amber-texto` | `#85601C` | **Texto** dorado sobre claro (contraste 5.7:1 sobre blanco) |
| `--color-cream` | `#F4EEE0` | Beige del logo: **fondo general** del sitio |
| `--color-arena` | `#EAE2CF` | Superficies destacadas: avisos, paneles y seguimiento del pedido |
| `--color-brown` | `#2B1F1A` | Marrón de "LOS PRIMOS": texto principal |
| `--color-brown-oscuro` | `#1F3A2B` | Verde oscuro del logo: sección "Del monte a tu mesa" y footer |
| `--color-verde` | `#24402F` | Verde del arco del logo |
| `--color-ladrillo` | `#B5442B` | Rojo ladrillo de las etiquetas (solo acentos) |
| `--color-dorado-claro` | `#E2B85C` | Texto dorado sobre el verde oscuro (contraste 6.6:1) |
| `--color-texto-claro` | `#D8D2BF` | Texto secundario sobre el verde oscuro |
| `--color-text-muted` | `#6E5C48` | Texto secundario sobre claro |
| `--color-border` | `#E3DAC6` | Bordes de tarjetas y separadores |
| `--color-white` | `#FFFFFF` | Fondo de tarjetas, campos y botón del carrito |

Efecto vidrio (glassmorphism) en la escena del inicio: clases `.vidrio` (sobre fondo oscuro) y `.vidrio-claro` (sobre fondo beige), en `css/efectos.css`.

El botón flotante de WhatsApp usa `#128C7E`, el verde de la marca WhatsApp.

## Tipografías

Las fuentes vienen de Google Fonts.

| Variable | Fuente | Uso |
|---|---|---|
| `--font-heading` | **Barlow Condensed** (500, 600 y 700), con Arial Narrow de respaldo | Títulos (h1 y h2 en mayúsculas, como el logo) y nombre de la marca |
| `--font-body` | **Barlow** (400, 500, 600 y 700), con la fuente del sistema de respaldo | Texto, menú, botones y formularios |

## Espaciados

| Variable | Valor |
|---|---|
| `--space-1` | 0.25rem |
| `--space-2` | 0.5rem |
| `--space-3` | 1rem |
| `--space-4` | 1.5rem |
| `--space-5` | 2rem |
| `--space-6` | 3rem |

## Bordes, sombras y transiciones

| Variable | Valor | Uso |
|---|---|---|
| `--radius` | 0.75rem | Imágenes chicas, campos y avisos |
| `--radius-grande` | 1.75rem | Tarjetas y bloques grandes |
| `--radius-full` | 999px | Botones, etiquetas y contador (forma de "píldora") |
| `--shadow-suave` | `0 1px 3px` marrón al 10 % | Tarjetas y botón del carrito en reposo |
| `--shadow-elevada` | `0 1.75rem 3.5rem` marrón al 16 % | Tarjetas al pasar el mouse |
| `--shadow-miel` | `0 0.5rem 1.5rem` ámbar al 35 % | Resplandor de los botones ámbar |
| `--transicion` | `0.25s ease` | Transiciones cortas (botones, links) |
| `--curva` | `cubic-bezier(0.2, 0.7, 0.2, 1)` | Animaciones de entrada y de las tarjetas: arranca rápido y frena suave |

## Breakpoints

| Rango | Media query | Cambios principales |
|---|---|---|
| Celular (base) | — | Todo en una columna, y el menú en su propia fila |
| Tablet | `@media (min-width: 768px)` | Header en una fila, footer en columnas, detalle de producto en 2 columnas y catálogo con barra lateral |
| Escritorio | `@media (min-width: 1024px)` | Beneficios en 4 columnas, y carrito y checkout con resumen lateral (`2fr 1fr`) |

## Componentes reutilizables

| Clase | Qué es |
|---|---|
| `.boton` | Botón principal: ámbar con texto marrón. Se eleva al pasar el mouse. |
| `.boton-secundario` | Botón blanco con borde ámbar (ej.: "Ver catálogo completo" y "Consultar por WhatsApp"). |
| `.boton-linea` | Botón transparente con borde marrón fino (hero). |
| `.boton-crema` | Botón crema sobre la caja ámbar de contacto. |
| `.boton-agregar` | Botón redondo "+" de las tarjetas del inicio: gira y se vuelve ámbar al pasar el mouse. |
| `.seccion-encabezado` | Antetítulo chico en mayúsculas + título grande (inicio). |
| `.aviso-flotante` | Aviso abajo al centro al agregar un producto (lo crea `js/carrito.js`). |
| `.tarjeta` | Contenedor con borde, esquinas redondeadas y sombra suave. |
| `.tarjeta-link` | Tarjeta clickeable: link estirado, elevación y zoom de la foto al pasar el mouse. |
| `.titulo-decorado` | Título centrado con líneas ámbar a los costados (pseudo-elementos). |
| `.cantidad` | Selector − [1] + (carrito y detalle de producto). |
| `.subtitulo` | Texto secundario centrado debajo de un título. |

## Organización de `styles.css`

1. Variables · 2. Reset · 3. Base · 4. Header · 5. Hero y destacados · 6. Catálogo · 6.b Detalle de producto · 7. Origen · 8. Carrito · 9. Checkout · 10. Footer · 11. Páginas legales · 12. Media queries, animación de scroll y `prefers-reduced-motion`

← [Decisiones técnicas](Decisiones-técnicas) · [Inicio](Home) · [Catálogo de productos](Catálogo-de-productos) →
