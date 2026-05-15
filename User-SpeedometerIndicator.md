# Speedometer

[Back to list](User) | [JSON template](User-JSON-SpeedometerIndicator) | [Russian](RU-User-SpeedometerIndicator)

## What it does

Shows current speed with a classic round gauge, needle, and numeric value.

## When to use

Useful for sports videos, rides, bike tracks, and any Mixel where speed matters.

## Settings

| Setting | What it does |
|---|---|
| Distance source | Reads speed from the distance sensor. |
| Scale | Selects the gauge maximum: 40, 80, 160, or 320. |
| Value font | Changes the size, style, and color of the speed number. |
| Text template | Controls the number format in the center of the gauge. |
| Scale color | Changes the color of scale ticks and numbers. |
| Needle fill | Changes the needle fill color. |
| Needle stroke | Changes the needle outline color. |
| Tail color | Changes the color of the arc behind the needle. |
| Background | Changes the color and transparency of the round background. |
## Text Template Variables

The text template controls the number in the center of the speedometer. You can use the variable below in curly braces.

| Variable | Default format | What it shows |
|---|---|---|
| `{curr}` | `%.0f` | Current speed calculated from the distance sensor and shown on the gauge. |

The `float` skin changes `{curr}` to `%.1f`, so speed is shown with one decimal place.

