# Balance Text

[Back to list](User) | [JSON template](User-JSON-BalanceTextIndicator) | [Русский](RU-User-BalanceTextIndicator)

## What it does

Shows the power balance: what share of the power is produced by the left leg and what share by the right leg, in percent.

## When to use it

- The source contains power balance (FIT with power-meter pedals that report balance).
- You need a left/right balance caption on a training video.

## Settings

| Setting | What it does |
|---|---|
| Power balance | Chooses the sensor the value is taken from. |
| Font | Changes the font name, style (plain, bold, italic), size and color of the text. |
| Text Alignment | Defines which of the nine places in the layer the text is in: top, center or bottom, and left, center or right. By default the text is centered. |
| Text Template | Sets the string the values are substituted into. |

## Text template variables

The template builds a string from the current values.

| Variable | Default format | What it shows |
|---|---|---|
| `{left}` | `%d` | The power share of the left leg in percent, an integer (100 minus the right leg share). |
| `{right}` | `%d` | The power share of the right leg in percent, an integer. |

The default template is `L {left}% R {right}%`.

The "Compact" skin replaces the template with `{left}/{right}`.

## Tips

- Balance is available only from power meters that report it. If it is not shown, check that the selected source has a power balance sensor.
- The left leg share is always 100 minus the right leg share.
- During a pause and outside the recording the indicator is empty.
