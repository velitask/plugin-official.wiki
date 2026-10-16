# Lap Text

[Back to list](User) | [JSON template](User-JSON-LapTextIndicator) | [Русский](RU-User-LapTextIndicator)

## What it does

Shows the number of the current lap. You can add the total number of laps and how many are left to the template.

## When to use it

- The source has recorded laps (FIT, TCX) or they were found from geodata.
- You need a "Lap N of M" caption on a video of a circuit.

## Settings

| Setting | What it does |
|---|---|
| Lap | Selects the lap sensor that the lap number is taken from. |
| Font | Changes the font name, style (plain, bold, italic), size, and color of the text. |
| Text Alignment | Defines which of the nine places in the layer the text is placed at: top, center, or bottom, and left, center, or right. The text is centered by default. |
| Text Template | Sets the string that the values are substituted into. |

## Text template variables

The template builds a string from the lap number, the total number of laps, and the remainder. All values are integers.

| Variable | Default format | What it shows |
|---|---|---|
| `{lap}` | `%d` | Number of the current lap. |
| `{total}` | `%d` | Total number of laps. |
| `{left}` | `%d` | How many laps are left after the current one. |

Default template: `{lap}`.

The "Lap N of M" skin replaces the template with `Lap {lap} of {total}`.

## Tips

- If the caption is not shown, check that the selected source has a lap sensor.
- Lap numbers follow the data as recorded; the first lap may have number 0.
