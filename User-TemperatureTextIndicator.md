# Temperature Text

[Back to list](User) | [JSON template](User-JSON-TemperatureTextIndicator) | [Russian](RU-User-TemperatureTextIndicator)

## What it does

Shows the current temperature from the selected temperature sensor as editable text. Units can be selected separately: Celsius, Fahrenheit, or Kelvin.

## When to use

Use it for GPX tracks and telemetry that contain air temperature or an external temperature sensor. It works well as a compact label near a map, elevation chart, or time display.

## Settings

| Setting | What it does |
|---|---|
| Temperature source | Selects the temperature sensor. |
| Font | Changes the text font and color. |
| Alignment | Aligns text inside the layer. |
| Units | Selects measurement system, temperature scale, and unit label format. |
| Text template | Defines the text string with temperature variables. |

## Text Template Variables

The text template builds a line from current temperature. `{currNum}` is already converted to the selected measurement units.

| Variable | Default format | What it shows |
|---|---|---|
| `{currNum}` | `%.1f` | Current temperature in the selected scale. |
| `{currUnit}` | `%s` | Measurement unit for `{currNum}`. |
| `{celsius}` | `%.1f` | Current temperature in Celsius, regardless of the selected scale. |

Default template: `{currNum} {currUnit}`.

## Tips

If temperature is not displayed, check that the source actually has a temperature sensor. For GPX, it appears only when track points contain temperature data, for example `gpxtpx:atemp`.
