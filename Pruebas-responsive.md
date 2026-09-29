# Pruebas responsive

Las capturas están en [`docs/pruebas/`](https://github.com/juanimol19/mieles-los-primos-web/tree/HEAD/docs/pruebas) ([#12](https://github.com/juanimol19/mieles-los-primos-web/issues/12), [#48](https://github.com/juanimol19/mieles-los-primos-web/pull/48)).

## Método

- **Anchos probados:** 360 px (celular), 768 px (tablet) y 1280 px (escritorio).
- **Herramienta:** Microsoft Edge simulando cada ancho (el mismo motor que el modo dispositivo de las DevTools).
- **Criterio principal:** que no haya scroll horizontal. Se comprobó midiendo que el ancho del documento (`scrollWidth`) no supere el de la ventana.
- **Capturas de página completa**, tomadas con `prefers-reduced-motion: reduce` para que las secciones con animación de scroll salgan visibles.

## Resultados (29/09/2026)

| Página | 360 px | 768 px | 1280 px |
|---|---|---|---|
| Inicio | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/index-360.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/index-768.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/index-1280.jpg) |
| Catálogo | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/catalogo-360.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/catalogo-768.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/catalogo-1280.jpg) |
| Detalle de producto | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/producto-360.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/producto-768.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/producto-1280.jpg) |
| Origen | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/origen-360.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/origen-768.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/origen-1280.jpg) |
| Carrito | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/carrito-360.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/carrito-768.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/carrito-1280.jpg) |
| Checkout | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/checkout-360.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/checkout-768.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/checkout-1280.jpg) |
| Privacidad | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/privacidad-360.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/privacidad-768.jpg) | ✅ [ver](https://github.com/juanimol19/mieles-los-primos-web/blob/HEAD/docs/pruebas/privacidad-1280.jpg) |

✅ = sin scroll horizontal.

## Cómo repetir la prueba a mano

1. Abrir el sitio con Live Server.
2. F12 → modo dispositivo (Ctrl + Shift + M).
3. Poner el ancho en 360, 768 y 1280 px y recorrer cada página hasta el final.
4. Verificar que no aparezca la barra de scroll horizontal y que no se corte ningún texto ni imagen.

← [Catálogo de productos](Catálogo-de-productos) · [Inicio](Home) · [Licencias y aspectos legales](Licencias-y-aspectos-legales) →
