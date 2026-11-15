# Slope and Speed

[Back to list](User) | [JSON template](User-JSON-SlopeSpeedIndicator) | [Русский](RU-User-SlopeSpeedIndicator)

## What it does

Shows two lines of text: on top the slope with an arrow and a percentage (the color depends on whether it is a climb, a descent or a flat section), below it the current speed in km/h.

## When to use it

- As a compact "slope and speed" panel in the corner of the frame.
- When text is enough and a chart is not needed.
- For sports and travel videos with a route profile.

Sources with slope and distance (speed) data are needed. If one of them is missing, only the available line is shown.

## Settings

| Setting | What it does |
|---|---|
| Slope | Chooses the source and the sensor of the slope. |
| Distance | Chooses the source and the sensor the speed is taken from. |
| Font | Changes the font of both lines: "Font Name", "Font Style" (plain, bold, italic), "Font Size" (48 by default). |
| Slope color (uphill) | The color of the slope line on a climb (reddish by default). |
| Slope color (downhill) | The color of the slope line on a descent (greenish by default). |
| Slope color (flat) | The color of the slope line on a flat section (gray by default). |
| Speed color | The color of the speed line (white by default). |
| Text alignment | The position of both lines in their half of the layer: one of nine (centered by default). |

### Skins

A ready-made look, "Neutral": all four colors become white.

## Tips

- The top line looks like `▲ 5.3%`, `▼ -4.1%` or `— 0.0%`; on a descent the percentage is negative.
- The speed is shown in the "number km/h" format and does not depend on the project's units setting.
- The layer is split into two equal halves by height: with a large font the lines may not fit, so reduce the font size or enlarge the layer.
- During a recording pause the slope stays as it was and the speed is shown as zero; outside the recording the layer is empty.
