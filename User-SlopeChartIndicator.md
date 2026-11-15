# Elevation Chart

[Back to list](User) | [JSON template](User-JSON-SlopeChartIndicator) | [Русский](RU-User-SlopeChartIndicator)

## What it does

Shows the elevation profile of the track around the current position: an elevation line, a colored fill under it (a separate color for climbs, descents and flat sections) and a ring marker of the current point. The marker stays in the center, and the profile moves past it as the video plays.

## When to use it

- For cycling, running, trekking and other routes with a noticeable elevation gain.
- So that viewers can see what climb or descent is ahead.
- Together with the "Slope Text" and "Slope and Speed" indicators.

A source with slope and elevation data is needed.

## Settings

| Setting | What it does |
|---|---|
| Slope | Chooses the source and the slope sensor that the elevation and the distance are taken from. |
| Map zoom | The horizontal scale from 8 to 19 (14 by default). The larger the value, the more detailed and shorter the shown section of the route. |
| Elevation scale | The vertical exaggeration of elevations from 1 to 50 (10 by default). The larger the value, the steeper the climbs look. |
| Line | A group of settings of the profile line and the marker: "Line color", "Thickness", "Line style", "Dash pattern". |
| Plain fill color | The fill color under flat sections (white by default). |
| Uphill fill color | The fill color under climbs (red by default). |
| Downhill fill color | The fill color under descents (green by default). |
| Fill transparency | How noticeable the fill is: from 0 (not visible) to 255 (opaque), 30 by default. It acts on all three colors at once. |

Settings inside "Line":

| Setting | What it does |
|---|---|
| Line color | The color of the profile line and the marker (white by default). |
| Thickness | The line thickness from 0 to 50 (1 by default). The marker size grows with the thickness; at 0 the marker disappears. |
| Line style | Chooses the kind of line from a list. In this indicator it does not affect the picture: the line is always solid. |
| Dash pattern | The dash pattern for the custom line style. In this indicator it does not affect the picture. |

### Skins

A ready-made look, "Bold": a white line with thickness 10. The skin does not change the other settings.

## Tips

- If the fill is not visible, check "Fill transparency": at 0 it is fully transparent.
- The alpha channel of the fill colors themselves is not taken into account: the transparency is set only by "Fill transparency".
- The fill appears only for sources that were imported with slope data; if it is missing while the line is there, try adding the source to the project again.
- For flat routes raise the "Elevation scale", for mountain ones lower it.
- During a recording pause the chart and the marker stay at the last point before the pause; the pause does not break the line and the fill.
