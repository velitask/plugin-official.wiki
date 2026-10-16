# Line

[Back to list](User) | [JSON template](User-JSON-LineIndicator) | [Русский](RU-User-LineIndicator)

## What it does

Draws a straight line: horizontal, vertical, or diagonal. You can change the color, the thickness, and the kind of the line (solid, dashed, and others). It does not use data from sources.

## When to use it

- A divider between blocks of indicators.
- An underline or a line frame under a heading.
- Decorative diagonals.

## Settings

| Setting | What it does |
|---|---|
| Line | A group of line settings (see below). |
| Direction | Selects the direction: "Horizontal", "Vertical", "Diagonal ↘", or "Diagonal ↗". Horizontal by default. |

Line settings:

| Setting | What it does |
|---|---|
| Line color | The color of the line. White by default. |
| Thickness | Line thickness from 0 to 50. 1 by default; the line is never thinner than one pixel. |
| Line style | The kind of line: "Solid", "Dash", "Dot", "Dash-dot", "Dash-dot-dot", "Long dash", "Short dash", or "Custom". |
| Dash pattern | The alternation of dashes and gaps: numbers separated by commas, for example `12,6`. It is filled in automatically for the ready-made styles; when typed by hand, the style becomes "Custom". |

Ready-made looks: the "Dashed" skin and the "Bold" skin.

## Tips

- Horizontal and vertical lines run through the middle of the layer, diagonals run from corner to corner. For a thin line, make the layer narrow.
- If the dash pattern is written with an error, the line is drawn solid.
