# Pedal Efficiency Text

[Back to list](User) | [JSON template](User-JSON-PedalEfficiencyTextIndicator) | [Русский](RU-User-PedalEfficiencyTextIndicator)

## What it does

Shows the pedalling efficiency of one leg: the torque effectiveness and the pedal smoothness in percent.

## When to use it

- The source contains pedalling data (FIT with power-meter pedals).
- You want to show the efficiency and smoothness of the left or right leg.

## Settings

| Setting | What it does |
|---|---|
| Pedal efficiency | Selects the sensor the value is taken from (it also selects the leg). |
| Font | Changes the font name, style (plain, bold, italic), size, and text color. |
| Text Alignment | Sets which of the nine positions in the layer the text is placed at: top, middle, or bottom, and left, center, or right. The text is centered by default. |
| Text Template | Defines the string the values are inserted into. |

## Text template variables

The template builds a string from the current values.

| Variable | Default format | What it shows |
|---|---|---|
| `{te}` | `%d` | Torque effectiveness of the selected leg in percent, an integer. |
| `{ps}` | `%d` | Pedal smoothness of the selected leg in percent, an integer. |

Default template: `TE {te}% PS {ps}%`.

The "Compact" skin replaces the template with `{te}/{ps}`.

## Tips

- The leg (left or right) is chosen by selecting the sensor in the indicator setting: each leg has its own sensor. To show both legs, add two indicators.
- The data is available only from power-meter pedals that record these fields (FIT).
- During a pause and outside the recording the indicator is empty.
