# Serena Criss — wordpress-velas-carrito

Tienda-catálogo en terracota, con carrito (variante A). Copia fija del sitio WordPress local, publicada en GitHub Pages:
https://hdquimbiulco.github.io/wordpress-velas-carrito/

## Qué funciona y qué no

GitHub Pages sólo entrega archivos (HTML, CSS, JavaScript, imágenes y videos); no ejecuta PHP ni
base de datos. En esta copia funcionan las páginas, los productos, los videos y el menú. No
funcionan el carrito, el pago, la cuenta ni el orden de productos: esas partes necesitan el
WordPress real. Los precios son de prueba.

## Cómo actualizarla

El contenido no se edita aquí. Se cambia en el WordPress local (repositorio
`sitio-wordpress-cliente`, puerto 8081) y se vuelve a exportar desde la raíz de ese repositorio:

```bash
scripts/velas/exportar-estatico.sh http://localhost:8081 \
  https://hdquimbiulco.github.io/wordpress-velas-carrito wordpress-velas-carrito/sitio
```

Después, un commit y un push a `main` en esta carpeta: el flujo
`.github/workflows/pages.yml` publica la carpeta `sitio/`.
