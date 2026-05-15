# Distance Text

[Back to list](User) | [JSON template](User-JSON-DistanceTextIndicator) | [Russian](RU-User-DistanceTextIndicator)

## What it does

Shows current and total track distance as editable text.

## When to use

Useful for routes, workouts, and rides where the viewer should see traveled distance.

## Settings

| Setting | What it does |
|---|---|
| Distance source | Selects the distance sensor. |
| Alignment | Aligns text inside the layer. |
| Value font | Changes the number font. |
| Unit font | Changes the measurement unit font. |
| Units | Selects measurement system, unit, and unit label format. |
| Text template | Defines the text string with distance variables. |
## Text Template Variables

The text template builds a line from current distance and total track distance. Values are already converted to the selected measurement units.

| Variable | Default format | What it shows |
|---|---|---|
| `{currNum}` | `%.2f` | Current distance from the start of the track to the current moment. |
| `{currUnit}` | `%s` | Measurement unit for `{currNum}`. |
| `{fullNum}` | `%.0f` | Total track distance from the last distance sensor atom. |
| `{fullUnit}` | `%s` | Measurement unit for `{fullNum}`. |

Default template: `{currNum} {currUnit} of {fullNum} {fullUnit}`.

