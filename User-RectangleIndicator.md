# Rectangle

[Back to list](User) | [JSON template](User-JSON-RectangleIndicator) | [Русский](RU-User-RectangleIndicator)

## What it does

Draws a rectangle with a fill, a border and rounded corners. It does not use data from any sources.

## When to use it

- A semi-transparent backdrop under text indicators.
- A frame or panel around a group of readings.
- Decorative blocks with rounded corners.

## Settings

| Setting | What it does |
|---|---|
| Fill color | Sets the fill color. The transparency of the fill is not taken from this color; a separate setting controls it. |
| Fill transparency | Sets the fill opacity from 0 to 255: 0 means the fill is invisible, 255 means solid. The default is 128. |
| Border | A group of border settings (see below). |

Border settings:

| Setting | What it does |
|---|---|
| Line color | The border color. |
| Thickness | The border thickness from 0 to 50. The default is 1; 0 removes the border. |
| Line style | Chooses the line style: solid, dash, dot and others. The rectangle border is always drawn solid, so this setting has no effect on it. |
| Dash pattern | A custom dash pattern. The rectangle border does not use it. |
| Corner Radius | Corner rounding from 0 to 500. The default is 0, which means square corners. |

Ready-made looks: the "Outline" skin and the "Rounded" skin.

## Tips

- To get a border without a fill, set "Fill transparency" to 0.
- To remove the border, set the thickness to 0.
- Skins change the color and border parameters; skins do not touch "Fill transparency".
