# Cadence Text

[Back to list](User) | [JSON template](User-JSON-CadenceTextIndicator) | [Русский](RU-User-CadenceTextIndicator)

## What it does

Shows the current cadence (pedal revolutions per minute) from the selected cadence sensor: the number and the "rpm" label.

## When to use it

- The source contains cadence data (FIT, TCX with cadence data).
- You want to show the pedalling rate on a cycling workout video.

## Settings

| Setting | What it does |
|---|---|
| Cadence | Selects the cadence sensor the value is taken from. |
| Font | Changes the font name, style (plain, bold, italic), size, and text color. |
| Text Alignment | Sets which of the nine positions in the layer the text is placed at: top, middle, or bottom, and left, center, or right. The text is centered by default. |
| Text Template | Defines the string the values are inserted into. |

## Text template variables

The template builds a string from the current cadence.

| Variable | Default format | What it shows |
|---|---|---|
| `{currNum}` | `%.0f` | Current cadence (pedal revolutions per minute), rounded to a whole number. |
| `{currUnit}` | `%s` | Cadence unit label ("rpm"); it is set by the interface language and cannot be configured separately. |

Default template: `{currNum} {currUnit}`.

The "Compact" skin replaces the template with `{currNum}{currUnit}` — the number and the unit without a space.

## Tips

- If the cadence is not shown, check that the selected source contains a cadence sensor.
- For a fractional value, change the `{currNum}` format to `%.1f`.
