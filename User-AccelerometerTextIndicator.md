# Accelerometer Text

[Back to list](User) | [JSON template](User-JSON-AccelerometerTextIndicator) | [Русский](RU-User-AccelerometerTextIndicator)

## What it does

Shows the camera acceleration along the three axes (X, Y, Z) and the overall acceleration, the vector magnitude, in g or m/s².

## When to use it

- The source contains an accelerometer recording (for example, GoPro video with telemetry).
- You want to show the loads and jerks of the camera as numbers.

## Settings

| Setting | What it does |
|---|---|
| Accelerometer | Selects the sensor the values are taken from. |
| Font | Changes the font name, style (plain, bold, italic), size, and text color. |
| Text Alignment | Sets which of the nine positions in the layer the text is placed at: top, middle, or bottom, and left, center, or right. The text is centered by default. |
| Units | Measurement system, unit label format, and acceleration unit (g or m/s²). |
| Text Template | Defines the string the values are inserted into. |

## Text template variables

The template builds a string from the current accelerometer values. All numbers are already converted to the selected acceleration unit.

| Variable | Default format | What it shows |
|---|---|---|
| `{total}` | `%.2f` | Magnitude of the acceleration vector (the overall value over the three axes) in the selected unit. |
| `{x}` | `%.2f` | Acceleration along the camera X axis in the selected unit; it can be negative. |
| `{y}` | `%.2f` | Acceleration along the camera Y axis in the selected unit; it can be negative. |
| `{z}` | `%.2f` | Acceleration along the camera Z axis in the selected unit; it can be negative. |
| `{unit}` | `%s` | Acceleration unit label (g or m/s²); it depends on the "Units" settings. |

Default template: `{total} {unit}`.

The "Compact" skin replaces the template with `{total}`.

## Tips

- The axes are tied to the camera, not to the direction of movement: for the longitudinal and lateral G-force along the direction of movement use the "G-force Text" indicator.
- The values include gravity: for a stationary camera the vector magnitude is about 1 g.
- Change the acceleration unit (g or m/s²) and the format of its label in the "Units" setting.
- During a pause the indicator shows the last value before the pause; outside the recording it is empty.
