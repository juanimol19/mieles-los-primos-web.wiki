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
| [#66](https://github.com/juanimol19/mieles-los-primos-web/issues/66) | Página de Términos y Condiciones (`terminos.html`) | [#68](https://github.com/juanimol19/mieles-los-primos-web/pull/68) | ✅ |
| [#69](https://github.com/juanimol19/mieles-los-primos-web/issues/69) | Plan de Casos de Prueba (63 casos ejecutados) | [#76](https://github.com/juanimol19/mieles-los-primos-web/pull/76) | ✅ |
| [#77](https://github.com/juanimol19/mieles-los-primos-web/issues/77) | Corrección de los 3 defectos del plan de pruebas y re-ejecución | [#78](https://github.com/juanimol19/mieles-los-primos-web/pull/78), [#79](https://github.com/juanimol19/mieles-los-primos-web/pull/79) | ✅ |
| [#75](https://github.com/juanimol19/mieles-los-primos-web/issues/75) | Change Request: rediseño visual moderno con animaciones | [#80](https://github.com/juanimol19/mieles-los-primos-web/pull/80) | ✅ |
| [#73](https://github.com/juanimol19/mieles-los-primos-web/issues/73) | Panel de métricas de conversión (KPIs) | [#81](https://github.com/juanimol19/mieles-los-primos-web/pull/81) | ✅ |
| [#71](https://github.com/juanimol19/mieles-los-primos-web/issues/71) | Kanban y registro de Change Requests (registro subido en #81; faltan las capturas del tablero) | [#81](https://github.com/juanimol19/mieles-los-primos-web/pull/81) | En curso |

## Validación del checkout y confirmación simulada (#62)

- `js/checkout.js` captura el `submit` y valida con JS. Los errores aparecen debajo de cada campo, con `aria-invalid` y `aria-describedby`, y el foco va al primer error. Si el JS no carga, valida el navegador con `required` y `pattern` (`formulario.noValidate` se activa desde JS).
- La dirección solo es obligatoria con "Envío a domicilio".
- La confirmación muestra el N.º de pedido `LP-000000` (el mismo formato que pide el Botón de Arrepentimiento), el detalle, los totales, la fecha, los datos de entrega y de pago y la leyenda de los 10 días. Después vacía el carrito.
- `js/carrito.js` exporta `cargarItems`, `calcularTotal`, `crearFilaResumen` y `vaciarCarrito` para no repetir código.

## Rediseño visual (#75, Change Request)

Pedida el 20/10 y aprobada para el Sprint 4. Se adelantó al Sprint 3 (22/10) por decisión de la Project Manager, porque el Sprint 4 queda solo para la presentación.

- **Todas las páginas:** fondo crema, botones de 44 px, tarjetas con esquinas de 1.75rem, header translúcido (`backdrop-filter`) con ícono SVG del carrito y footer marrón oscuro.
- **Inicio:** hero en dos columnas (foto en arco, hexágono que gira, etiquetas flotantes), cinta animada con las flores del monte (marquesina con la lista repetida dos veces), tarjetas con botón "+", sección "Del monte a tu mesa" en 3 pasos (numerados con contadores CSS) y bloque de contacto.
- **JS:** `mostrarAviso()` en `js/carrito.js` (aviso flotante con `role="status"`) y rebote del contador al sumar productos.
- **Accesibilidad:** `prefers-reduced-motion` frena todas las animaciones y el foco visible pasó a ámbar oscuro (contraste mayor a 3:1).
- **Pruebas:** el plan se re-ejecutó completo y dio 62 aprobados y 1 pendiente, sin regresiones.

## Documentos del Sprint 3 (`docs/Sprint 3/`)

| Documento | Tarea |
|---|---|
| `Plan_de_Casos_de_Prueba_Sprint3_Los_Primos.docx` | 3.4: 63 casos ejecutados, con re-ejecuciones del 20/10 y del 22/10 |
| `Control_de_Cambios_Sprint3_Los_Primos.docx` | 3.3: registro de Change Requests CR-01 a CR-05 |
| `Panel_de_KPIs_Sprint3_Los_Primos.docx` | 3.6: CTR, conversión simulada, CAC teórico y 4 indicadores más |
| `Terminos_y_Condiciones_Los_Primos.docx` | 3.7 y 3.8: contrato de adhesión, vigente desde el 20/10 (igual que `terminos.html`) |

← [Sprint 2](Sprint-2) · [Inicio](Home) · [Decisiones técnicas](Decisiones-técnicas) →
