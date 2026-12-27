# Animated-card-1

Open [index.html](index.html) for the standalone CSS demo.

## Trace the static zero separately from moving parts

The SVG `#zero` group in [index.html](index.html) has a transform origin and transform box in [main.css](main.css), but no animation declaration. The `swing` and `swinghair` keyframes are assigned to other groups. To animate the zero itself, define its own explicit transform or animation; changing the swing keyframes alone will not move it.
