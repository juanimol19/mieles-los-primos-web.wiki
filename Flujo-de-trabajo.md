# Flujo de trabajo

## Ramas

| Rama | Uso |
|---|---|
| `main` | Solo versiones entregables. |
| `dev` | Integración del sprint. No se commitea directo. |
| `feature/<n>-<descripcion>` | Funcionalidad nueva de la issue `n` (ej.: `feature/43-detalle-producto`) |
| `fix/<n>-<descripcion>` | Corrección (ej.: `fix/49-instagram-real`) |
| `docs/<n>-<descripcion>` | Documentación (ej.: `docs/12-capturas`) |

## Ciclo de una issue

1. Crear o elegir la issue en GitHub, con sus checkboxes.
2. `git checkout dev` y `git pull`.
3. `git checkout -b feature/<n>-<descripcion>`.
4. Hacer commits chicos y separados por tema, con la referencia a la issue (ver abajo).
5. `git push -u origin <rama>` y abrir un PR hacia `dev` con `gh pr create --base dev`.
6. En la descripción del PR, poner **`Closes #<n>`**: la issue se cierra sola al mergear.
7. Marcar los checkboxes cumplidos de la issue.
8. Mergear, borrar la rama local y la remota, y volver a `dev`.

Se trabaja **una sola issue a la vez**.

## Mensajes de commit

Se usa el formato convencional, en español y con la referencia a la issue:

| Tipo | Uso | Ejemplo |
|---|---|---|
| `feat:` | Funcionalidad nueva | `feat: página de detalle de producto con datos del JSON (#43)` |
| `fix:` | Corrección | `fix: corregir alt de la botella de 800 g (#8)` |
| `style:` | Cambios visuales o de CSS | `style: hero más llamativo con etiqueta, dos botones y animación de entrada (#44)` |
| `docs:` | Documentación | `docs: capturas responsive de las 7 páginas en 360, 768 y 1280 px (#12)` |

## Etiquetas de las issues

- **Área:** `html`, `css`, `datos`, `legal`, `documentacion`, `setup`
- **Prioridad:** `prioridad-alta`, `prioridad-media`

## Pautas para Claude Code

El archivo [`CLAUDE.md`](https://github.com/juanimol19/mieles-los-primos-web/blob/dev/CLAUDE.md) de la raíz del repositorio ([#53](https://github.com/juanimol19/mieles-los-primos-web/pull/53)) reúne las pautas que sigue el asistente Claude Code: alcance del sprint, reglas de la cátedra, criterios de estilo CSS y este mismo flujo de ramas e issues.

## Probar antes de mergear

- Levantar el sitio con **Live Server** (hace falta por el `fetch` de `producto.html`).
- Revisar el responsive en 360, 768 y 1280 px (ver [Pruebas responsive](Pruebas-responsive)).
- Si se toca el header o el footer, **cambiarlo en todos los `.html`**, porque están repetidos en cada página.
- Validar que `data/productos.json` siga siendo JSON válido.

← [Licencias y aspectos legales](Licencias-y-aspectos-legales) · [Inicio](Home)
