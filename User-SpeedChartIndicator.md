# Speed Chart

[Back to list](User) | [JSON template](User-JSON-SpeedChartIndicator) | [Русский](RU-User-SpeedChartIndicator)

## What it does

Shows a speed chart along the track around the current position: the speed line, the fill under it with a smooth color transition from "min" to "max", a dashed average speed line, and a ring marker for the current speed in the center. The chart moves past the marker as playback advances.

## When to use it

- To show where on the route you rode fast and where slowly.
- To compare the current speed with the average over the whole route.
- As a complement to the speedometer or the text speed indicators.

The source must contain distance and speed data.

## Settings

| Setting | What it does |
|---|---|
| Distance | Selects the source and sensor that distance and speed are taken from. |
| Map zoom | Horizontal scale from 8 to 19 (14 by default). The higher the value, the more detailed and shorter the shown section of the route. |
| Speed scale | Vertical stretch of the chart from 1 to 20 (1 by default). At 1, the highest speed on screen takes up almost the whole height of the layer; larger values push the peaks beyond the top edge. |
| Line | A group of settings for the chart line and marker: "Line color", "Thickness", "Line style", "Dash pattern". |
| Fill (min) | Fill color at low speed (green and semi-transparent by default). |
| Fill (max) | Fill color at the maximum speed of the visible section (red and semi-transparent by default). Intermediate speeds are colored with a smooth transition between the two colors. |
| Average speed color | Color of the dashed average speed line (yellow by default). |

Settings inside "Line":

| Setting | What it does |
|---|---|
| Line color | Color of the chart line and marker (white by default). |
| Thickness | Line thickness from 0 to 50 (1 by default). The marker size grows with the thickness; at 0 the marker disappears. |
| Line style | Selects the line type from a list. In this indicator it does not affect the picture: the line is always solid. |
| Dash pattern | Dash pattern for the custom line style. It does not affect the picture in this indicator. |

The transparency of the fill and of the average speed line is set by the transparency of the colors themselves, in the color picker.

### Skins

A ready-made look, "Neon green": a green line of thickness 4, green fills, and a turquoise average speed line.

## Tips

- The vertical scale adapts to the highest speed in the visible section, so the chart height changes as you move along.
- The average speed is calculated over the whole route (without stops), while the scale is based on the visible section: if all speeds in the window are below the average, the dashed line may end up above the chart and go beyond the layer.
- If the peaks are cut off at the top, reduce "Speed scale".
