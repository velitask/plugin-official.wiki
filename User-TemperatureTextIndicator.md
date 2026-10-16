# Temperature Text

[Back to list](User) | [JSON template](User-JSON-TemperatureTextIndicator) | [Русский](RU-User-TemperatureTextIndicator)

## What it does

Shows the current temperature from the selected temperature sensor as text. You can choose the scale: Celsius, Fahrenheit, or Kelvin.

## When to use it

- The source data contains air temperature or an external sensor.
- You need a small caption next to the map, a chart, or the time.

## Settings

| Setting | What it does |
|---|---|
| Temperature | Selects the temperature sensor that the value is taken from. |
| Font | Changes the font name, style (plain, bold, italic), size, and color of the text. |
| Text Alignment | Defines which of the nine places in the layer the text is placed at: top, center, or bottom, and left, center, or right. The text is centered by default. |
| Units | Selects the measurement system, the unit label format, and the temperature scale. |
| Text Template | Sets the string that the values are substituted into. |

Inside the "Units" setting:

| Field | What it does |
|---|---|
| System | "From global settings", "Metric", "Imperial", "Nautical", or "Mixed". With "From global settings" the scale is taken from the program's general unit settings. |
| Format | "Full", "Normal", "Short", or "Symbol": how the unit is written next to the number. |
| Temperature | "Celsius", "Fahrenheit", or "Kelvin". The field is available when the system is not "From global settings". |

The metric and nautical systems select Celsius, the imperial one selects Fahrenheit. If you select the scale manually, the system automatically becomes "Mixed".

## Text template variables

The template builds a string from the current temperature. The `{currNum}` value is already converted to the selected scale.

| Variable | Default format | What it shows |
|---|---|---|
| `{currNum}` | `%.1f` | Current temperature in the selected scale (the value is already converted to the selected units). |
| `{currUnit}` | `%s` | Unit label for `{currNum}`: for example, "Celsius", `C`, or `°C` depending on the unit format. |
| `{celsius}` | `%.1f` | Current temperature in degrees Celsius regardless of the selected scale. |

Default template: `{currNum} {currUnit}`.

The "Compact" skin replaces the template with `{currNum}{currUnit}`: the number and the unit without a space.

## Tips

- If the temperature is not displayed, check that the selected source has a temperature sensor.
- For a label like `21.5°C`, select the "Symbol" unit format and the template `{currNum}{currUnit}`.
