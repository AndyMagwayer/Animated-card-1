# Illustrated 404 page

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Track SVG gradient IDs when embedding more than once

The inline SVG uses named gradient definitions such as `paint0_linear` and references them via `fill="url(#paint0_linear)"`. If duplicating the illustration in one HTML document, unchanged IDs can collide and point a shape at another instance's gradient. Namespace the IDs and their references together; inspect both illustrations before changing any color values.
