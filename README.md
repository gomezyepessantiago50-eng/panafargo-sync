# Panafargo Sync

Extensión de Chrome que consulta productos de **Shopify por SKU** y prepara la carga en **Rappi Mi Tienda**. Permite validar lotes de hasta 10 productos, generar el Excel y las imágenes por SKU, y cargar ambos archivos desde una sesión de Mi Tienda ya iniciada. La asociación final se confirma en el portal.

## Instalación local

1. Clona este repositorio o descárgalo y extrae el ZIP.
2. Copia [`shopify/config.example.js`](shopify/config.example.js) a `shopify/config.js`. Completa la copia local con los datos de una app de Shopify autorizada para la tienda. Los detalles están en la [guía de operación](docs/operacion.md#credenciales-de-shopify).
3. En Chrome, abre `chrome://extensions`, activa **Modo desarrollador** y pulsa **Cargar descomprimida**. Selecciona la carpeta que contiene [`manifest.json`](manifest.json).
4. Abre **Panafargo Sync** desde el menú de extensiones. Para probar la consulta, busca primero un SKU conocido.

## Flujo de trabajo

1. **Consultar y validar.** Busca un SKU o procesa hasta diez, uno por línea. La matriz indica los bloqueos de cada producto.
2. **Preparar el lote.** En **Preparar Rappi**, carga los productos validados y selecciona los que vas a procesar. Puedes descargar el Excel como respaldo.
3. **Cargar en Mi Tienda.** Con sesión iniciada, usa **Subir directamente a Rappi (Mi Tienda)**. La extensión prepara la carga y se detiene en la etapa de asociación. Revisa y confirma esa asociación desde el portal.

La [guía de operación](docs/operacion.md) detalla las etapas, las reglas de precio en COP y cómo continuar si el portal cambia o la carga se interrumpe.

## Mapa del código

| Ruta | Función |
| --- | --- |
| [`manifest.json`](manifest.json) y [`background.js`](background.js) | Configuración de la extensión y apertura de la interfaz. |
| [`popup/`](popup/) | Interfaz y flujo de validación y preparación. |
| [`shopify/`](shopify/) y [`utils/model.js`](utils/model.js) | Consulta de catálogo y normalización por SKU, incluido el cálculo de precio. |
| [`rappi/`](rappi/) | Validación, categorías, plantillas de Excel, ZIP de imágenes y asistencia en Mi Tienda. |
| [`storage/`](storage/) y [`images/`](images/) | Almacenamiento local y manejo de imágenes. |

## Pruebas locales

Desde la raíz, con Node.js 24:

```bash
node --test tests/precios-rappi.test.mjs
```

Las pruebas verifican el precio normal de Shopify, los tramos del descuento, el redondeo y el Excel de asociación usando datos locales.
