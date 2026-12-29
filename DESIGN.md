# Omniboard board: design decisions

Warm paper, one ink, clay for what is running. Serif for titles and big numbers, the system face for controls. No libraries, no external requests.

## Stats tab (soft style, 0.10.0)

- Round and borderless: cards with a 30px radius and a soft shadow, pill controls.
- The project filter is a row of pills with a search box; several projects can be picked.
- A ring with round-ended arcs shows each project's share; its legend also filters.
- The days are stacked waves that reshape when the filter changes. The hovered or arrowed day is written above the drawing: nothing floats over it.
- The first five projects in scope get a colour, the rest are one grey "more".
- Motion: 0.55s ease on shapes, off with `prefers-reduced-motion`.
