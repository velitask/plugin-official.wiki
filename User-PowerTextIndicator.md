# Power Text

[Back to list](User) | [JSON template](User-JSON-PowerTextIndicator) | [Русский](RU-User-PowerTextIndicator)

## What it does

Shows the rider's current power from the selected power sensor: a number and the "W" label.

## When to use it

- The source records power (FIT, TCX with power data).
- You want to show the cyclist's effort in the video.

## Settings

| Setting | What it does |
|---|---|
| Power | Chooses the power sensor the value is taken from. |
| Font | Changes the font name, style (plain, bold, italic), size and text color. |
| Text Alignment | Sets which of the nine places in the layer the text sits in: top, middle or bottom, and left, center or right. By default the text is centered. |
| Text Template | Sets the string into which the values are substituted. |

## Text template variables

The template builds a string from the current power.

| Variable | Default format | What it shows |
|---|---|---|
| `{currNum}` | `%d` | The current power in watts, an integer. |
| `{currUnit}` | `%s` | The power unit label ("W"); it is set by the interface language and cannot be configured separately. |

The default template is `{currNum} {currUnit}`.

The "Compact" skin replaces the template with `{currNum}{currUnit}` — the number and the unit with no space.

## Tips

- If the power is not shown, check that the selected source has a power sensor.
- To show only the number, leave `{currNum}` in the template.
