# Animated-card-1

Open [index.html](index.html) for the standalone browser demo.

## Document the grid classes as unused styling hooks

[index.html](index.html) wraps the inline SVG in elements with `container`, `row`, `col-sm-12`, `col-md-12`, `mt-5` and `mb-5` classes. The head loads only [main.css](main.css), which has no corresponding grid or spacing definitions. If embedding the page, implement the responsive wrapper and spacing directly or intentionally provide a stylesheet that defines those classes. Do not assume the current markup activates a framework grid.

Source-level review; browser behavior not tested.
