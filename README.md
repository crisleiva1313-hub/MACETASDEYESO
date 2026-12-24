# Macetitas de Yeso

Catálogo web de maceteros artesanales de yeso y fondue de yeso hechos a mano.
Los pedidos se envían por WhatsApp (+56 9 8289 4143).

Es un sitio estático (un solo `index.html` + fotos): no necesita instalar nada ni base de datos.

## Ver la página en tu computador
Abre `index.html` con doble clic, o con un servidor local:

    python3 -m http.server 8000
    # luego abre http://localhost:8000

## Publicar gratis con GitHub Pages
1. Sube estos archivos a un repositorio de GitHub.
2. En el repositorio: **Settings → Pages**.
3. En *Build and deployment*, elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
4. En un par de minutos tendrás el link: `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`

## Cómo editar
Todo está en `index.html`, en la parte de abajo (`<script>`):

- **Número de WhatsApp:** `WHATSAPP_NUMBER`.
- **Productos:** lista `products`. Para agregar uno, copia un bloque, cambia nombre, descripción y fotos, y sube las imágenes a la carpeta `products/`.
- **Categorías:** lista `categories` (hoy: *Minimalista Yeso* y *Fondue*). Un producto de Fondue lleva `category: 'fondue'`; si no tiene categoría, queda en Minimalista Yeso.
- **Tamaño:** todos dicen "Figura de 10 a 12 cm aprox."; para uno distinto, agrega `size: '15 a 18 cm'` al producto.
- **Precio:** `PRICE` ($1.000) o `price:` dentro de cada producto.

## Estructura
    index.html      página completa (diseño, catálogo, carrito y pedido por WhatsApp)
    products/       fotos de los productos
    .nojekyll       evita el procesamiento Jekyll de GitHub Pages
