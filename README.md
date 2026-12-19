# Animated-card-1

## Place the pivot on the animated part

The SVG animation in [main.css](main.css) uses `transform-box: fill-box`. `#handboy` pivots near its lower right, `#girllight` near its lower left, and `#hairgirl` near the top of its own box. If a replaced shape swings from its center instead, inspect the element’s bounding box and origin rather than just reducing the rotation.
