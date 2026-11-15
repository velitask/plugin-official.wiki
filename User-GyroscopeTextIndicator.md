# Gyroscope Text

[Back to list](User) | [JSON template](User-JSON-GyroscopeTextIndicator) | [Русский](RU-User-GyroscopeTextIndicator)

## What it does

Shows how fast the camera rotates around the three axes (X, Y, Z) and the overall rotation speed, the vector magnitude, in degrees per second.

## When to use it

- The source contains a gyroscope recording (for example, GoPro video with telemetry).
- You want to show the rotation and turns of the camera as numbers.

## Settings

| Setting | What it does |
|---|---|
| Gyroscope | Selects the sensor the values are taken from. |
| Font | Changes the font name, style (plain, bold, italic), size, and text color. |
| Text Alignment | Sets which of the nine positions in the layer the text is placed at: top, middle, or bottom, and left, center, or right. The text is centered by default. |
| Text Template | Defines the string the values are inserted into. |

## Text template variables

The template builds a string from the current gyroscope values.

| Variable | Default format | What it shows |
|---|---|---|
| `{total}` | `%.1f` | Overall angular velocity, the vector magnitude over the three axes, in degrees per second. |
| `{x}` | `%.1f` | Rotation speed around the camera X axis, in degrees per second; the sign shows the direction. |
| `{y}` | `%.1f` | Rotation speed around the camera Y axis, in degrees per second; the sign shows the direction. |
| `{z}` | `%.1f` | Rotation speed around the camera Z axis, in degrees per second; the sign shows the direction. |
| `{unit}` | `%s` | Unit label ("°/s"); it is set by the interface language and cannot be configured separately. |

Default template: `{total} {unit}`.

The "Compact" skin replaces the template with `{total}`.

## Tips

- The rotation speed is shown, not the rotation angle: for angles use the "Orientation Text" indicator.
- During a pause the indicator shows the last value before the pause; outside the recording it is empty.
