# Pedal Dynamics Text

[Back to list](User) | [JSON template](User-JSON-PedalDynamicsTextIndicator) | [Русский](RU-User-PedalDynamicsTextIndicator)

## What it does

Shows the pedalling dynamics of one leg: the platform center offset of the pedal (PCO), the start and end angles of the power phase and the angles of its peak.

## When to use it

- The source contains pedalling dynamics (FIT with power-meter pedals).
- You want to show where the pressure falls on the pedal and in which sector of the revolution the power is produced.

## Settings

| Setting | What it does |
|---|---|
| Pedal dynamics | Selects the sensor the value is taken from (it also selects the leg). |
| Font | Changes the font name, style (plain, bold, italic), size, and text color. |
| Text Alignment | Sets which of the nine positions in the layer the text is placed at: top, middle, or bottom, and left, center, or right. The text is centered by default. |
| Text Template | Defines the string the values are inserted into. |

## Text template variables

The template builds a string from the current values.

| Variable | Default format | What it shows |
|---|---|---|
| `{pco}` | `%d` | Platform center offset of the pedal (PCO) in millimeters, an integer. |
| `{phaseStart}` | `%d` | Power phase start angle in degrees, an integer. |
| `{phaseEnd}` | `%d` | Power phase end angle in degrees, an integer. |
| `{peakStart}` | `%d` | Peak power start angle in degrees, an integer. |
| `{peakEnd}` | `%d` | Peak power end angle in degrees, an integer. |

Default template: `PCO {pco} mm {phaseStart}°–{phaseEnd}°`.

The "Compact" skin replaces the template with `{pco}`.

## Tips

- The leg (left or right) is chosen by selecting the sensor in the indicator setting: each leg has its own sensor. To show both legs, add two indicators.
- The data is available only from power-meter pedals that record these fields (FIT).
- To show only the offset, leave `{pco}` in the template or select the "Compact" skin.
- During a pause and outside the recording the indicator is empty.
