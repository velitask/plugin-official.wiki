# Device Grade Text

[Back to list](User) | [JSON template](User-JSON-GradeTextIndicator) | [Русский](RU-User-GradeTextIndicator)

## What it does

Shows the grade recorded by the device itself (for example, a bike computer), in percent. This is not the grade the program calculates from elevation and distance.

## When to use it

- The source contains the device grade (FIT).
- You need to show the grade the way the athlete saw it on the device screen.

## Settings

| Setting | What it does |
|---|---|
| Device grade | Chooses the sensor the value is taken from. |
| Font | Changes the font name, style (plain, bold, italic), size and color of the text. |
| Text Alignment | Defines which of the nine places in the layer the text is in: top, center or bottom, and left, center or right. By default the text is centered. |
| Text Template | Sets the string the values are substituted into. |

## Text template variables

The template builds a string from the current values.

| Variable | Default format | What it shows |
|---|---|---|
| `{currNum}` | `%.1f` | The grade shown by the device, in percent, with one decimal place. |
| `{currUnit}` | `%s` | The unit caption ("%"); it is set by the interface language and is not configured separately. |

The default template is `{currNum} {currUnit}`.

The "Compact" skin replaces the template with `{currNum}{currUnit}`.

## Tips

- For the grade calculated by the program from elevation and distance, use the "Slope Text" indicator.
- During a pause the indicator shows the last value before the pause; outside the recording it is empty.
