# Animated-card-1

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Preserve the viewBox during responsive scaling

The illustration in [index.html](index.html) is inline SVG with `viewBox="0 0 636 324"` and width `100%`. Treat 636 by 324 as its internal drawing coordinate system. Alter the outer container width for a smaller embed rather than editing the viewBox to match viewport pixels, which could crop the drawing. Suggested check: compare full artwork at two container widths.

Source-level review; browser behavior not tested.
