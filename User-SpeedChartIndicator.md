# Speed Chart

[Back to list](User) | [JSON template](User-JSON-SpeedChartIndicator) | [Русский](RU-User-SpeedChartIndicator)

## What it does

Shows a speed chart along the track around the current position: a speed line, a fill under it with a smooth color transition from "min" to "max", a dashed line of the average speed and a ring marker of the current speed in the center. The chart moves past the marker as the video plays.

## When to use it

- To show where on the route you rode fast and where slowly.
- To compare the current speed with the average over the whole route.
- As a complement to the speedometer or the text speed indicators.

A source with distance and speed data is needed.

## Settings

| Setting | What it does |
|---|---|
| Distance | Chooses the source and the sensor that the distance and the speed are taken from. |
| Map zoom | The horizontal scale from 8 to 19 (14 by default). The larger the value, the more detailed and shorter the shown section of the route. |
| Speed scale | Stretching the chart vertically from 1 to 20 (1 by default). At 1 the highest speed on the screen takes almost the full height of the layer; larger values push the peaks beyond the top edge. |
| Line | A group of settings of the chart line and the marker: "Line color", "Thickness", "Line style", "Dash pattern". |
| Fill (min) | The fill color at low speed (green and semi-transparent by default). |
| Fill (max) | The fill color at the maximum speed of the visible section (red and semi-transparent by default). Intermediate speeds are colored with a smooth transition between the two colors. |
| Average speed color | The color of the dashed line of the average speed (yellow by default). |

Settings inside "Line":

| Setting | What it does |
|---|---|
| Line color | The color of the chart line and the marker (white by default). |
| Thickness | The line thickness from 0 to 50 (1 by default). The marker size grows with the thickness; at 0 the marker disappears. |
| Line style | Chooses the kind of line from a list. In this indicator it does not affect the picture: the line is always solid. |
| Dash pattern | The dash pattern for the custom line style. In this indicator it does not affect the picture. |

The transparency of the fill and of the average speed line is set by the transparency of the colors themselves, in the color picker window.

### Skins

A ready-made look, "Neon green": a green line with thickness 4, green fills and a turquoise average speed line.

## Tips

- The vertical scale adjusts to the highest speed in the visible section, so the height of the chart changes as you move.
- The average speed is calculated over the whole route (without stops), while the scale is calculated over the visible section: if all speeds in the window are below the average, the dashed line can end up above the chart and go outside the layer.
- If the peaks are cut off at the top, reduce the "Speed scale".
- A recording pause does not break the line and the fill of the chart; the average speed is calculated taking the duration of the sections into account, separately for each sensor.
