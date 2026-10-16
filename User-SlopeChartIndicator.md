# Elevation Chart

[Back to list](User) | [JSON template](User-JSON-SlopeChartIndicator) | [Русский](RU-User-SlopeChartIndicator)

## What it does

Shows the elevation profile of the track around the current position: the elevation line, a colored fill under it (a separate color for uphills, downhills and flat sections) and a ring marker of the current point. The marker stays in the center, and the profile moves past it as playback goes on.

## When to use it

- For cycling, running, trekking and other routes with a noticeable climb.
- To let viewers see which climb or descent is coming up.
- Together with the "Slope Text" and "Slope and Speed" indicators.

A source with slope and elevation data is required.

## Settings

| Setting | What it does |
|---|---|
| Slope | Selects the source and the slope sensor that elevation and distance are taken from. |
| Map zoom | Horizontal scale from 8 to 19 (14 by default). The higher the value, the more detailed and shorter the shown part of the route. |
| Elevation scale | Vertical exaggeration of elevations from 1 to 50 (10 by default). The higher the value, the steeper the climbs look. |
| Line | A group of settings for the profile line and the marker: "Line color", "Thickness", "Line style", "Dash pattern". |
| Plain fill color | Fill color under flat sections (white by default). |
| Uphill fill color | Fill color under uphills (red by default). |
| Downhill fill color | Fill color under downhills (green by default). |
| Fill transparency | How visible the fill is: from 0 (invisible) to 255 (opaque), 30 by default. Applies to all three colors at once. |

Settings inside "Line":

| Setting | What it does |
|---|---|
| Line color | Color of the profile line and the marker (white by default). |
| Thickness | Line thickness from 0 to 50 (1 by default). The marker size grows together with the thickness; at 0 the marker disappears. |
| Line style | Selects the kind of line from a list. In this indicator it does not affect the picture: the line is always solid. |
| Dash pattern | Dash pattern for the custom line style. In this indicator it does not affect the picture. |

### Skins

The ready-made "Bold" look: a white line with a thickness of 10. The skin does not change the other settings.

## Tips

- If the fill is not visible, check "Fill transparency": at 0 it is fully transparent.
- The alpha channel of the fill colors themselves is ignored: transparency is set only by "Fill transparency".
- The fill appears only for sources that were imported with slope data; if the fill is missing but the line is there, try adding the source to the project again.
- For flat routes raise "Elevation scale", for mountain routes lower it.
