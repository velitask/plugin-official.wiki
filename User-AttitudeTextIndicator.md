# Attitude Text

[Back to list](User) | [JSON template](User-JSON-AttitudeTextIndicator) | [Русский](RU-User-AttitudeTextIndicator)

## What it does

Shows the orientation angles of the aircraft or gimbal of a drone: yaw, pitch and roll, in degrees.

## When to use it

- The source contains attitude angles (for example, the `.SRT` file of a DJI drone with telemetry).
- You want to show the tilt and rotation of a drone or of its camera gimbal as numbers.

## Settings

| Setting | What it does |
|---|---|
| Attitude | Selects the sensor and its channel the values are taken from: the drone aircraft or the camera gimbal. The aircraft is selected by default. |
| Font | Changes the font name, style (plain, bold, italic), size, and text color. |
| Text Alignment | Sets which of the nine positions in the layer the text is placed at: top, middle, or bottom, and left, center, or right. The text is centered by default. |
| Text Template | Defines the string the values are inserted into. |

## Text template variables

The template builds a string from the current angles of the selected channel. Each angle is shown in the range from −180° to 180°.

| Variable | Default format | What it shows |
|---|---|---|
| `{yaw}` | `%.1f` | Yaw, the rotation around the vertical axis, in degrees. |
| `{pitch}` | `%.1f` | Pitch, the tilt up or down, in degrees. |
| `{roll}` | `%.1f` | Roll, the sideways tilt, in degrees. |
| `{unit}` | `%s` | Unit label ("°"); it is set by the interface language and cannot be configured separately. |

Default template: `Yaw {yaw} Pitch {pitch} Roll {roll} {unit}`.

The "Compact" skin replaces the template with `{yaw}`.

## Tips

- To show the gimbal angles rather than the aircraft ones, select the gimbal channel in the sensor list of the indicator settings.
- For the position of a GoPro camera use the "Orientation Text" indicator, for the rotation speed the "Gyroscope Text" one.
- The compact look shows only the yaw.
- During a pause the indicator shows the last value before the pause; outside the recording it is empty.
