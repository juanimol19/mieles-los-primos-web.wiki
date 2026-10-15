# Sprint 3 — Interactividad web, asincronismo y contratos

**Período:** 05/10/2026 al 23/10/2026 (semanas 7 a 9)

## Alcance de código (Desarrollo de Sitios Web)

- **Tarea 3.1:** consumir `data/productos.json` con `fetch` + `async/await` y generar las tarjetas en el DOM, sin contenido hardcodeado.
- **Tarea 3.2:** lógica del carrito (agregar, eliminar, contador en tiempo real, total simulado) y validación del checkout antes de simular la confirmación.
- **Requisitos legales en el sitio** (Términos y Condiciones, Anexo B): Botón de Arrepentimiento, leyenda de los 10 días, aceptación expresa y compra simulada.

Reglas: JavaScript puro con **ES modules**, sin frameworks ni librerías de terceros.

## Issues y Pull Requests

| Issue | Tarea | PR | Estado |
|---|---|---|---|
| [#59](https://github.com/juanimol19/mieles-los-primos-web/issues/59) | Catálogo dinámico desde `productos.json` con `fetch` y filtro por categoría | [#63](https://github.com/juanimol19/mieles-los-primos-web/pull/63) | ✅ |
| [#60](https://github.com/juanimol19/mieles-los-primos-web/issues/60) | Carrito con ES modules: agregar, eliminar, cantidades, contador y total | [#64](https://github.com/juanimol19/mieles-los-primos-web/pull/64) | ✅ |
| [#61](https://github.com/juanimol19/mieles-los-primos-web/issues/61) | Botón de Arrepentimiento (Ley 24.240) y leyenda en el checkout | [#65](https://github.com/juanimol19/mieles-los-primos-web/pull/65) | ✅ |
| [#62](https://github.com/juanimol19/mieles-los-primos-web/issues/62) | Validación del checkout y confirmación simulada de la orden | [#67](https://github.com/juanimol19/mieles-los-primos-web/pull/67) | ✅ |
| [#66](https://github.com/juanimol19/mieles-los-primos-web/issues/66) | Página de Términos y Condiciones (`terminos.html`) | — | En curso |

## Validación del checkout y confirmación simulada (#62)

- `js/checkout.js` captura el `submit` y valida con JS. Los errores aparecen debajo de cada campo, con `aria-invalid` y `aria-describedby`, y el foco va al primer error. Si el JS no carga, valida el navegador con `required` y `pattern` (`formulario.noValidate` se activa desde JS).
- La dirección solo es obligatoria con "Envío a domicilio".
- La confirmación muestra el N.º de pedido `LP-000000` (el mismo formato que pide el Botón de Arrepentimiento), el detalle, los totales, la fecha, los datos de entrega y de pago y la leyenda de los 10 días. Después vacía el carrito.
- `js/carrito.js` exporta `cargarItems`, `calcularTotal`, `crearFilaResumen` y `vaciarCarrito` para no repetir código.

← [Sprint 2](Sprint-2) · [Inicio](Home) · [Decisiones técnicas](Decisiones-técnicas) →
