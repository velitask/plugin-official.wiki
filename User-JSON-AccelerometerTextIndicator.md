# Accelerometer Text JSON

[Back to list](User-JSON) | [Indicator page](User-AccelerometerTextIndicator) | [Русский](RU-User-JSON-AccelerometerTextIndicator)

## Purpose

This page describes the JSON template of the `accelerometerText` indicator for manual editing of `.vttp`.

## Full Template

```json
{
  "name": "com.velitask.plagin.official.accelerometerText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Accelerometer": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "measurement": {"system":{"value":0},"format":{"value":0},"acceleration":{"value":0}},
      "textTemplate": {"template":"{total} {unit}","vars":{"total":"%.2f","x":"%.2f","y":"%.2f","z":"%.2f","unit":"%s"}}
    }
  }
}
```

## Settings

### Accelerometer

Selects the sensor the values are taken from.

```json
{
  "Accelerometer": {}
}
```

| Field | Values | What it does |
|---|---|---|
| `sourceId` | `{"value": number}` | Identifier of the source in the project. Absent in the template. |
| `sensorId` | `{"value": number}` | Identifier of the sensor in the source. Absent in the template. |

In a template, leave an empty object `{}`: the source and the sensor will be selected when the indicator is added to the project.

### font

Changes the font, style, size and color of the text.

```json
{
  "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}}
}
```

| Field | Values | What it does |
|---|---|---|
| `name` | string, the font name; `Dialog` by default | Font family. |
| `style` | `0`, `1`, `2` | Style: `0` plain, `1` bold, `2` italic. |
| `size` | integer `1..999`; `48` by default | Font size; it is recalculated proportionally when the layer is scaled. |
| `color` | object `r`, `g`, `b`, `a` | Text color, see below. |

#### color

| Field | Values | What it does |
|---|---|---|
| `r` | `0..255` | Red channel. |
| `g` | `0..255` | Green channel. |
| `b` | `0..255` | Blue channel. |
| `a` | `0..255` | Transparency: `0` fully transparent, `255` opaque. |

### textAlign

Selects the position of the text inside the layer.

```json
{
  "textAlign": {"value":4}
}
```

| Field | Values | What it does |
|---|---|---|
| `value` | integer `0..8`; `4` by default | Number of the text position. |

| `value` | Text position |
|---|---|
| `0` | top left |
| `1` | top center |
| `2` | top right |
| `3` | vertically centered, left |
| `4` | centered (default) |
| `5` | vertically centered, right |
| `6` | bottom left |
| `7` | bottom center |
| `8` | bottom right |

A value outside the range `0..8` is treated as `3` (vertically centered, left).

### measurement

Measurement system, unit label format and acceleration unit ("Units").

```json
{
  "measurement": {"system":{"value":0},"format":{"value":0},"acceleration":{"value":0}}
}
```

| Field | Values | What it does |
|---|---|---|
| `system.value` | `0..4` | Measurement system. |
| `format.value` | `0..3` | Unit label format. |
| `acceleration.value` | `0`, `1` | Acceleration unit. |

| `system.value` | System |
|---|---|
| `0` | From global settings (default) |
| `1` | Metric |
| `2` | Imperial |
| `3` | Nautical |
| `4` | Mixed |

| `format.value` | Label format |
|---|---|
| `0` | Full |
| `1` | Normal |
| `2` | Short |
| `3` | Symbol |

| `acceleration.value` | Unit |
|---|---|
| `0` | g |
| `1` | m/s² |

With system `0` the `acceleration` field is not used: the unit is taken from the application's global settings. If you set system `1`–`3`, leave `acceleration` equal to `0` (g): with another value the system switches to "Mixed".

### textTemplate

Sets the text with the acceleration: the vector magnitude, the values along the X, Y, Z axes and the unit label.

```json
{
  "textTemplate": {"template":"{total} {unit}","vars":{"total":"%.2f","x":"%.2f","y":"%.2f","z":"%.2f","unit":"%s"}}
}
```

| Field | Values | What it does |
|---|---|---|
| `template` | string | The resulting text with variables in curly braces. |
| `vars` | object | Variable formats: the key is the variable name without braces, the value is the format. |

#### Template variables

| Variable | Default format | What it shows |
|---|---|---|
| `{total}` | `%.2f` | Magnitude of the acceleration vector (the overall value over the three axes) in the selected unit. |
| `{x}` | `%.2f` | Acceleration along the camera X axis in the selected unit; it can be negative. |
| `{y}` | `%.2f` | Acceleration along the camera Y axis in the selected unit; it can be negative. |
| `{z}` | `%.2f` | Acceleration along the camera Z axis in the selected unit; it can be negative. |
| `{unit}` | `%s` | Acceleration unit label (g or m/s²); it depends on the "Units" settings. |

For numeric variables the format is applied to a floating-point number: `%.1f`, `%.0f`, `%.2f` and the like are allowed. The format `%d` does not suit them: the variable will be replaced with an empty string. For `{unit}` use `%s`.

The "Compact" skin replaces `template` with `{total}`; the `vars` fields stay the same.
