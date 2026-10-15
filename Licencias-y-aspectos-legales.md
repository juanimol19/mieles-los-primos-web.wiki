# Licencias y aspectos legales

Corresponde a la materia Legislación Informática. Los textos legales los redactó la autora del proyecto; en el sitio se maquetaron sin cambiar su contenido.

## Esquema de licenciamiento por componentes

La decisión está justificada en el informe *Justificación del Modelo de Licenciamiento* ([#20](https://github.com/juanimol19/mieles-los-primos-web/issues/20)) y se implementó en [#47](https://github.com/juanimol19/mieles-los-primos-web/pull/47).

| Componente | Licencia | Qué permite |
|---|---|---|
| Código fuente (HTML, CSS, JavaScript y estructura de `productos.json`) | **GNU GPL v3.0** ([`LICENSE`](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/LICENSE)) | Usar, estudiar, modificar y redistribuir. Las versiones modificadas que se distribuyan tienen que mantener la misma licencia. |
| Textos del sitio, fotografías e imágenes generadas con IA | **Creative Commons BY-NC-ND 4.0** | Compartir citando la fuente, sin fines comerciales y sin modificar. |
| Nombre "Mieles Los Primos", logotipo e identidad visual | **Todos los derechos reservados** | Nada: quedan fuera de toda licencia abierta (Ley N.° 22.362 de Marcas). |

El **logotipo** (una abeja formada por celdas de panal) lo diseñó el hermano de la autora, que es el dueño de la marca y de los productos. El sitio lo usa con su autorización.

### Dónde aparece la licencia

- Archivo `LICENSE` en la raíz del repositorio, con el texto completo de la GPL v3.0.
- Sección "Licencia" del `README.md`.
- Footer de todas las páginas: link a la licencia y el aviso *"© 2026 Mieles Los Primos. Código bajo licencia GPL v3.0 · Contenidos bajo CC BY-NC-ND 4.0 · Marca y logotipo: todos los derechos reservados."*

### Historia

En el Sprint 2 la primera licencia fue MIT ([#14](https://github.com/juanimol19/mieles-los-primos-web/issues/14)). Cuando se terminó el informe de licenciamiento, se eligió la GPL v3.0 para el código y CC BY-NC-ND para los contenidos, y el repositorio se alineó con esa decisión.

## Política de Privacidad (Ley 25.326)

La página [`privacidad.html`](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/privacidad.html) ([#13](https://github.com/juanimol19/mieles-los-primos-web/issues/13)) se basa en el art. 43 de la Constitución Nacional (Habeas Data), la Ley N.° 25.326 de Protección de los Datos Personales y el Decreto N.° 1558/2001.

Tiene 13 secciones:

1. Responsable del tratamiento de los datos
2. Objeto y ámbito de aplicación
3. Datos personales que se recolectan
4. Finalidad del tratamiento
5. Consentimiento del titular
6. Mecanismos de protección implementados del lado del cliente
7. Confidencialidad y cesión de datos
8. Plazo de conservación
9. Derechos del titular de los datos (**derechos ARCO**: acceso, rectificación, cancelación y oposición)
10. Menores de edad
11. Inscripción de la base de datos
12. Modificaciones de la política
13. Órgano de control

### Implementación en el sitio

- **Checkout:** la casilla "Acepto los Términos y Condiciones y la Política de Privacidad" (Anexo B, ítem 2; issue #62) es **obligatoria y no viene marcada**: `js/checkout.js` no deja confirmar la compra si no está tildada, porque el consentimiento tiene que ser una acción expresa. La casilla de promociones es opcional y tampoco viene marcada.
- **Footer:** leyenda de protección de datos con el link a la política y el email para ejercer los derechos ARCO.
- **Datos mínimos:** la provincia y la localidad solo se piden si se elige envío a domicilio.

## Botón de Arrepentimiento (Ley 24.240)

Implementa los ítems 3, 4 y 5 del Anexo B de los Términos y Condiciones (art. 34 de la Ley 24.240 y Res. SCI 424/2020). Issue [#61](https://github.com/juanimol19/mieles-los-primos-web/issues/61).

- **Dónde está:** página propia `arrepentimiento.html`, con un aviso destacado arriba del hero del inicio y un link en el footer de todas las páginas.
- **Sin registro:** el formulario pide solo nombre, correo, N.º de pedido (formato `LP-000123`) y producto ("Todos los productos del pedido" o uno del catálogo, leído de `productos.json`). La validación es la nativa del navegador (`required`, `type="email"`).
- **Código simulado:** al enviar se muestra un código `ARR-AAAAMMDD-XXXX` (fecha + 4 caracteres al azar, sin 0/O ni 1/I) y el aviso de que se enviará dentro de las 24 horas por el mismo medio (el correo ingresado). Nada se envía ni se guarda: es una simulación académica (`js/arrepentimiento.js`).
- **Checkout:** el resumen muestra la leyenda de los 10 días corridos para arrepentirse, con el link a la página en una pestaña nueva. La leyenda también aparece en la confirmación de compra ([#62](https://github.com/juanimol19/mieles-los-primos-web/issues/62)).

## Datos de contacto

- **Instagram:** [@losprimos.miel](https://www.instagram.com/losprimos.miel/) (real).
- **WhatsApp:** el número del sitio todavía es **de ejemplo** (está marcado con el comentario `DATOS DE EJEMPLO` en el HTML y en `js/producto.js`).

← [Pruebas responsive](Pruebas-responsive) · [Inicio](Home) · [Flujo de trabajo](Flujo-de-trabajo) →
