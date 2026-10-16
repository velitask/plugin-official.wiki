# Heart Text

[Back to list](User) | [JSON template](User-JSON-HeartTextIndicator) | [Русский](RU-User-HeartTextIndicator)

## What it does

Shows the current heart rate from the selected heart-rate sensor: a number and the "bpm" label.

## When to use it

- The source contains heart rate data (FIT, TCX, GPX with heart rate).
- You need a compact heart rate caption on a workout video.

## Settings

| Setting | What it does |
|---|---|
| Heart rate | Selects the heart-rate sensor the value is taken from. |
| Font | Changes the font name, style (plain, bold, italic), size and text color. |
| Text Alignment | Sets which of the nine places in the layer the text sits in: top, center or bottom, and left, center or right. By default the text is centered. |
| Text Template | Sets the string into which the values are substituted. |

## Text template variables

The template builds a string from the current heart rate.

| Variable | Default format | What it shows |
|---|---|---|
| `{currNum}` | `%d` | Current heart rate, an integer. |
| `{currUnit}` | `%s` | Heart rate unit label ("bpm"); it is set by the interface language and cannot be configured separately. |

Default template: `{currNum} {currUnit}`.

The "Compact" skin replaces the template with `{currNum}{currUnit}` — the number and the unit without a space.

## Tips

- If the heart rate is not shown, check that the selected source has a heart-rate sensor.
- To show only the number, leave `{currNum}` in the template.
