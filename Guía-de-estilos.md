# Guía de estilos

Todos los valores salen de las variables de `:root` en `css/styles.css`. Para cambiar algo del diseño, conviene tocar la variable y no cada regla por separado.

## Paleta de colores

La paleta está inspirada en la miel y en el monte chaqueño.

| Variable | Color | Uso |
|---|---|---|
| `--color-amber` | `#E0A023` | Fondo de botones, bordes, subrayados y decoración. **No usar para texto sobre blanco.** |
| `--color-amber-hover` | `#C4861A` | Botones al pasar el mouse e íconos |
| `--color-amber-texto` | `#A0680F` | **Texto** en ámbar sobre blanco (contraste 4.7:1): precios, links y link activo |
| `--color-cream` | `#FBF8F1` | **Fondo general** del sitio (desde el rediseño, #75) |
| `--color-arena` | `#F3EBDD` | Superficies destacadas sobre el crema: avisos, paneles, beneficios y fondo de las fotos |
| `--color-brown` | `#3B2A1A` | Texto principal, texto de los botones ámbar y franja del Botón de Arrepentimiento |
| `--color-brown-oscuro` | `#2E2014` | Fondo de la sección "Del monte a tu mesa" y del footer |
| `--color-dorado-claro` | `#F6C35A` | Texto dorado y links sobre fondo oscuro (contraste 9.6:1) |
| `--color-texto-claro` | `#D9CBB4` | Texto secundario sobre fondo oscuro (contraste 9.9:1) |
| `--color-text-muted` | `#6E5C48` | Texto secundario (contraste 5.2:1 sobre arena y 6:1 sobre blanco) |
| `--color-border` | `#EDE6DA` | Bordes de tarjetas y separadores |
| `--color-white` | `#FFFFFF` | Fondo de tarjetas, campos y botón del carrito |

El botón flotante de WhatsApp usa `#128C7E`, el verde de la marca WhatsApp.

## Tipografías

Las fuentes vienen de Google Fonts.

| Variable | Fuente | Uso |
|---|---|---|
| `--font-heading` | **Lora** (500, 600 y 700, más itálica 500 y 600), con Georgia de respaldo | Títulos, nombre de la marca y precio del detalle |
| `--font-body` | **Inter** (400, 500, 600 y 700), con la fuente del sistema de respaldo | Texto, menú, botones y formularios |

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
