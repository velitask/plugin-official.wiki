# Slope and Speed

[Back to list](User) | [JSON template](User-JSON-SlopeSpeedIndicator) | [Русский](RU-User-SlopeSpeedIndicator)

## What it does

Shows two lines of text: on top, the slope with an arrow and a percentage (the color depends on whether it is an uphill, a downhill or a flat section), below it, the current speed in km/h.

## When to use it

- As a compact "slope and speed" panel in a corner of the frame.
- When text is enough and no chart is needed.
- For sports and travel videos with a route profile.

Sources with slope and distance (speed) data are required. If one of them is missing, only the available line is shown.

## Settings

| Setting | What it does |
|---|---|
| Slope | Selects the slope source and sensor. |
| Distance | Selects the source and sensor from which the speed is taken. |
| Font | Changes the font of both lines: "Font Name", "Font Style" (plain, bold, italic), "Font Size" (48 by default). |
| Slope color (uphill) | Color of the slope line on an uphill section (reddish by default). |
| Slope color (downhill) | Color of the slope line on a downhill section (greenish by default). |
| Slope color (flat) | Color of the slope line on a flat section (gray by default). |
| Speed color | Color of the speed line (white by default). |
| Text Alignment | Position of both lines within their half of the layer: one of nine (centered by default). |

### Skins

A ready-made look, "Neutral": all four colors become white.

## Tips

- The top line looks like `▲ 5.3%`, `▼ -4.1%` or `— 0.0%`; on a downhill the percentage is negative.
- Speed is shown in the format "number km/h" and does not depend on the project's units setting.
- The layer is split into two equal halves by height: with a large font the lines may not fit, so reduce the font size or enlarge the layer.
