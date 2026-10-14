# Catálogo de productos (`data/productos.json`)

El archivo es un array de objetos, uno por producto. Lo lee `js/productos.js` con `fetch` + `async/await`, y con esos datos se arman las tarjetas del catálogo y del inicio, el detalle de producto y el carrito.

## Campos

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `id` | número | ✅ | Identificador único. Es el que usa la URL: `producto.html?id=1` |
| `nombre` | texto | ✅ | Nombre para mostrar |
| `descripcion` | texto | ✅ | Descripción del producto |
| `precio_simulado` | número | ✅ | Precio en pesos, sin símbolo ni puntos (ej.: `8850`). Vale `0` si el precio está a confirmar |
| `imagen_ia_url` | texto | ✅ | Ruta de la imagen generada con IA (ej.: `img/botella-miel-800.webp`) |
| `categoria` | texto | ✅ | `miel`, `panal` o `polen` |
| `imagen_alt` | texto | extra | Texto alternativo de la imagen (accesibilidad) |
| `precio_mayorista` | número o `null` | extra | Precio por mayor; `null` si no hay |
| `precio_a_confirmar` | booleano | extra | `true` si todavía no hay precio: el detalle muestra "Precio a confirmar" y solo ofrece consultar por WhatsApp |
| `presentacion` | texto | extra | Peso o formato (ej.: `800 g`) |
| `resumen` | texto | extra | Bajada corta de la tarjeta del inicio (ej.: `Miel multifloral`) |

Los campos extra se pueden agregar, pero **nunca se quitan los obligatorios** (regla de la cátedra).

## Productos

| id | Producto | Presentación | Categoría | Precio simulado | Precio mayorista |
|---|---|---|---|---|---|
| 1 | Botella de miel | 800 g | miel | $8.850 | $5.900 |
| 2 | Botella de miel | 400 g | miel | $6.600 | $4.400 |
| 3 | Frasco de polen | 100 g | polen | $9.000 | $6.000 |
| 4 | Panal de miel | 100 g | panal | $6.000 | — |
| 5 | Caja de madera con 6 botellas | 6 botellas (800 g o 400 g) | miel | A confirmar | — |

**Proyección futura (todavía no implementada):** Miel Orgánica Certificada.

## Ejemplo

```json
{
  "id": 1,
  "nombre": "Botella de miel 800 g",
  "descripcion": "Miel pura multifloral del Impenetrable, cosechada del monte nativo chaqueño: algarrobo, chañar, garabato, entre otras flores.",
  "precio_simulado": 8850,
  "precio_mayorista": 5900,
  "precio_a_confirmar": false,
  "imagen_ia_url": "img/botella-miel-800.webp",
  "imagen_alt": "Botella de 800 g de miel multifloral dorada",
  "categoria": "miel",
  "presentacion": "800 g"
}
```

## Imágenes

| Archivo | Tamaño | Peso aprox. |
|---|---|---|
| `img/botella-miel-800.webp` | 600 × 800 | 45 KB |
| `img/botella-miel-400.webp` | 600 × 900 | 57 KB |
| `img/frasco-polen-100.webp` | 600 × 900 | 62 KB |
| `img/panal-miel-100.webp` | 600 × 800 | 66 KB |
| `img/caja-madera-6-botellas.webp` | 600 × 400 | 43 KB |
| `img/hero-colmenas.webp` | 1600 px de ancho | 166 KB |

Todas se generaron con IA y se convirtieron a **WebP real** (calidad 80).

← [Guía de estilos](Guía-de-estilos) · [Inicio](Home) · [Pruebas responsive](Pruebas-responsive) →
