# Prototipo de tienda online - Maison Aurore

## Alcance

Prototipo responsive de tres páginas enlazadas: Home, catálogo y detalle de producto. La marca y los productos son ejemplos visuales para presentar la experiencia de una tienda francesa.

## Tecnologías

- HTML5 semántico y Tailwind CSS cargado desde CDN.
- JavaScript vanilla únicamente para búsqueda, filtros, selección de productos, tallas y cantidades, y contador de bolsa.
- Sin React, otros frameworks ni herramientas de compilación.

## Vistas

### Home (`index.html`)

- Navegación con marca, búsqueda, acceso a cuenta y contador de bolsa.
- Hero de campaña y enlaces a la colección.
- Secciones de nuevos lanzamientos y más vendidos con tarjetas enlazadas al detalle de producto.
- Pie de página con categorías, información legal y contacto.

### Catálogo (`catalogo.html`)

- Filtros por categoría y talla, búsqueda por nombre y acción para limpiar filtros.
- Grid inicial de 20 productos: cinco productos por cada categoría de camisas, pantalones, calzado y accesorios.
- Diseño adaptable de dos a cuatro columnas según el ancho de pantalla.

### Detalle (`producto.html`)

- Presentación en dos columnas en pantallas grandes; imagen y contenido apilados en móvil.
- Tres productos de ejemplo seleccionables, con referencia, precio, tallas, materiales y usos.
- Selector de talla y cantidad, acción de añadir a la bolsa y contador guardado en `localStorage`.

## Criterios de calidad

- Navegación y pie de página coherentes entre las tres páginas.
- HTML semántico, títulos y descripciones SEO, etiquetas accesibles y textos alternativos.
- Diseño responsive para móvil, tablet y escritorio.
- Filtros y búsquedas actualizan el catálogo sin dependencias externas de JavaScript.

## Límites del prototipo

- No incluye páginas independientes de carrito, cuenta, contacto ni proceso de pago.
- La bolsa es solo un contador local; no hay backend, inventario ni transacciones.
- Tailwind y las imágenes de ejemplo requieren conexión a Internet para cargarse desde sus CDN.