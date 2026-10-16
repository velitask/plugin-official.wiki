# Speed Text

[Back to list](User) | [JSON template](User-JSON-SpeedTextIndicator) | [Русский](RU-User-SpeedTextIndicator)

## What it does

Shows the current speed as a number with a unit of measurement from the selected speed sensor.

## When to use it

- For a simple text caption of speed.
- When you need something other than kilometers per hour, for example knots or miles per hour.

## Settings

| Setting | What it does |
|---|---|
| Speed | Selects the speed sensor. |
| Font | Name, style, size and color of the text. By default the size is 48 and the color is white. |
| Text Alignment | Position of the text inside the layer: one of nine (centered by default). |
| Units | Measurement system, unit label format and speed unit. |
| Text Template | A string with speed variables. |

The "Compact" skin replaces the template with `{currNum}{currUnit}`: the number and the unit are written without a space.

## Text template variables

The `{currNum}` value is already converted to the selected speed unit.

| Variable | Default format | What it shows |
|---|---|---|
| `{currNum}` | `%.1f` | Current speed in the selected unit. |
| `{currUnit}` | `%s` | Label of the speed unit for `{currNum}`. |

Default template: `{currNum} {currUnit}`.

## Tips

- Speed units: km/h, m/s, mph, knots, ft/s. Which of them are available depends on the selected measurement system.
- To show speed as a whole number, change the format of the `{currNum}` variable to `%.0f`.
- If the text did not appear, check that the source has a speed sensor and that it is selected in the "Speed" setting.
