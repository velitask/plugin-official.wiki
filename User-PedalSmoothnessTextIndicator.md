# Pedal Smoothness Text

[Back to list](User) | [JSON template](User-JSON-PedalSmoothnessTextIndicator) | [Русский](RU-User-PedalSmoothnessTextIndicator)

## What it does

Shows the overall pedal smoothness in percent.

## When to use it

- The source contains the overall pedal smoothness (FIT with power-meter pedals).
- You want a compact smoothness label on a workout video.

## Settings

| Setting | What it does |
|---|---|
| Pedal smoothness | Selects the sensor the value is taken from. |
| Font | Changes the font name, style (plain, bold, italic), size, and text color. |
| Text Alignment | Sets which of the nine positions in the layer the text is placed at: top, middle, or bottom, and left, center, or right. The text is centered by default. |
| Text Template | Defines the string the values are inserted into. |

## Text template variables

The template builds a string from the current values.

| Variable | Default format | What it shows |
|---|---|---|
| `{ps}` | `%d` | Overall pedal smoothness in percent, an integer. |

Default template: `PS {ps}%`.

The "Compact" skin replaces the template with `{ps}%`.

## Tips

- If you need the smoothness of a separate leg, use the "Pedal Efficiency Text" indicator (the variable `{ps}`).
- The data is available only from power-meter pedals that record these fields (FIT).
- During a pause and outside the recording the indicator is empty.
