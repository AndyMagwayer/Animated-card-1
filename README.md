# Animated-card-1

Browser prototype. Open [index.html](index.html) to inspect the demo.

## Make the illustration usable with reduced motion

Three SVG parts in [main.css](main.css) animate continuously and alternate every 1.3 seconds. When embedding the error page, add a `prefers-reduced-motion: reduce` override for `#handboy`, `#girllight`, and `#hairgirl`. Confirm the artwork still reads with motion disabled and the rest of [index.html](index.html) remains visible.
