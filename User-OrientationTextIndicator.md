# Orientation Text

[Back to list](User) | [JSON template](User-JSON-OrientationTextIndicator) | [Русский](RU-User-OrientationTextIndicator)

## What it does

Shows the position of the camera in space by three angles: roll, pitch and yaw, in degrees.

## When to use it

- The source contains an orientation recording (for example, GoPro video with telemetry).
- You want to show the tilt and rotation of the camera as numbers.

## Settings

| Setting | What it does |
|---|---|
| Orientation | Selects the sensor the values are taken from. |
| Font | Changes the font name, style (plain, bold, italic), size, and text color. |
| Text Alignment | Sets which of the nine positions in the layer the text is placed at: top, middle, or bottom, and left, center, or right. The text is centered by default. |
| Text Template | Defines the string the values are inserted into. |

## Text template variables

The template builds a string from the current camera angles.

| Variable | Default format | What it shows |
|---|---|---|
| `{roll}` | `%.1f` | Roll, the sideways tilt of the camera, in degrees. |
| `{pitch}` | `%.1f` | Pitch, the camera tilt up or down, in degrees. |
| `{yaw}` | `%.1f` | Yaw, the rotation of the camera around the vertical axis, in degrees. |
| `{unit}` | `%s` | Unit label ("°"); it is set by the interface language and cannot be configured separately. |

Default template: `{roll} {unit}`.

The "Compact" skin replaces the template with `{roll}`.

## Tips

- If you need the rotation speed rather than the angle, use the "Gyroscope Text" indicator.
- By default only the roll is shown: to see the pitch and yaw, add `{pitch}` and `{yaw}` to the template.
- During a pause the indicator shows the last value before the pause; outside the recording it is empty.
