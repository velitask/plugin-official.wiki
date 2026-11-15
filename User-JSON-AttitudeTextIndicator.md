# Attitude Text JSON

[Back to list](User-JSON) | [Indicator page](User-AttitudeTextIndicator) | [Русский](RU-User-JSON-AttitudeTextIndicator)

## Purpose

This page describes the JSON template of the `attitudeText` indicator for manual editing of `.vttp`.

## Full Template

```json
{
  "name": "com.velitask.plagin.official.attitudeText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Attitude": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"Yaw {yaw} Pitch {pitch} Roll {roll} {unit}","vars":{"yaw":"%.1f","pitch":"%.1f","roll":"%.1f","unit":"%s"}}
    }
  }
}
```

## Settings

### Attitude

Selects the attitude sensor and its channel (aircraft or gimbal) the values are taken from.

```json
{
  "Attitude": {}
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

### textTemplate

Sets the text with the orientation angles: yaw, pitch, roll and the unit label. The default template depends on the interface language; the example shows the English one.

```json
{
  "textTemplate": {"template":"Yaw {yaw} Pitch {pitch} Roll {roll} {unit}","vars":{"yaw":"%.1f","pitch":"%.1f","roll":"%.1f","unit":"%s"}}
}
```

| Field | Values | What it does |
|---|---|---|
| `template` | string | The resulting text with variables in curly braces. |
| `vars` | object | Variable formats: the key is the variable name without braces, the value is the format. |

#### Template variables

| Variable | Default format | What it shows |
|---|---|---|
| `{yaw}` | `%.1f` | Yaw, the rotation around the vertical axis, in degrees, from −180° to 180°. |
| `{pitch}` | `%.1f` | Pitch, the tilt up or down, in degrees, from −180° to 180°. |
| `{roll}` | `%.1f` | Roll, the sideways tilt, in degrees, from −180° to 180°. |
| `{unit}` | `%s` | Unit label ("°"); it is set by the interface language and cannot be configured separately. |

For numeric variables the format is applied to a floating-point number: `%.1f`, `%.0f`, `%.2f` and the like are allowed. The format `%d` does not suit them: the variable will be replaced with an empty string. For `{unit}` use `%s`.

The "Compact" skin replaces `template` with `{yaw}`; the `vars` fields stay the same.
