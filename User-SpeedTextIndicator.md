# Speed Text

[Back to list](User) | [JSON template](User-JSON-SpeedTextIndicator) | [Русский](RU-User-SpeedTextIndicator)

## What it does

Shows the current speed as a number with a unit of measurement from the selected speed sensor.

## When to use it

- For a simple text caption of speed.
- When you need not kilometers per hour but, for example, knots or miles per hour.

## Settings

| Setting | What it does |
|---|---|
| Speed | Chooses the speed sensor. |
| Distance | A fallback sensor: if no speed sensor is selected, the speed is taken from the distance sensor. |
| Font | The name, style, size and color of the text. The default is size 48, white. |
| Text Alignment | The position of the text inside the layer: one of nine (centered by default). |
| Units | The measurement system, the format of the unit caption and the speed unit. |
| Text Template | A string with speed variables. |

The "Compact" skin replaces the template with `{currNum}{currUnit}`: the number and the unit are written without a space.

## Text template variables

The `{currNum}` value is already converted to the selected speed unit.

| Variable | Default format | What it shows |
|---|---|---|
| `{currNum}` | `%.1f` | The current speed in the selected unit. |
| `{currUnit}` | `%s` | The caption of the speed unit for `{currNum}`. |

The default template is `{currNum} {currUnit}`.

## Tips

- Speed units: km/h, m/s, mph, knots, ft/s. Which of them are available depends on the selected measurement system.
- To show the speed as a whole number, change the format of the `{currNum}` variable to `%.0f`.
- If the text did not appear, check that the source has a speed (or distance) sensor and that it is selected in the "Speed" (or "Distance") setting.
- During a recording pause (a stop, a device auto-pause) a zero speed is shown; outside the recording the text is empty.
