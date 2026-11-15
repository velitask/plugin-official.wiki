# Pedal Dynamics Text JSON

[Back to list](User-JSON) | [Indicator page](User-PedalDynamicsTextIndicator) | [Русский](RU-User-JSON-PedalDynamicsTextIndicator)

## Purpose

This page describes the JSON template of the `pedalDynamicsText` indicator for manual editing of `.vttp`.

## Full Template

```json
{
  "name": "com.velitask.plagin.official.pedalDynamicsText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "PedalDynamics": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"PCO {pco} mm {phaseStart}°–{phaseEnd}°","vars":{"pco":"%d","phaseStart":"%d","phaseEnd":"%d","peakStart":"%d","peakEnd":"%d"}}
    }
  }
}
```

## Settings

### PedalDynamics

Selects the sensor the value is taken from; it also selects the leg (left or right).

```json
{
  "PedalDynamics": {}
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

Sets the text with the indicator values.

```json
{
  "textTemplate": {"template":"PCO {pco} mm {phaseStart}°–{phaseEnd}°","vars":{"pco":"%d","phaseStart":"%d","phaseEnd":"%d","peakStart":"%d","peakEnd":"%d"}}
}
```

| Field | Values | What it does |
|---|---|---|
| `template` | string | The resulting text with variables in curly braces. |
| `vars` | object | Variable formats: the key is the variable name without braces, the value is the format. |

#### Template variables

| Variable | Default format | What it shows |
|---|---|---|
| `{pco}` | `%d` | Platform center offset of the pedal (PCO) in millimeters, an integer. |
| `{phaseStart}` | `%d` | Power phase start angle in degrees, an integer. |
| `{phaseEnd}` | `%d` | Power phase end angle in degrees, an integer. |
| `{peakStart}` | `%d` | Peak power start angle in degrees, an integer. |
| `{peakEnd}` | `%d` | Peak power end angle in degrees, an integer. |

The format is applied to an integer: `%d`, `%3d`, `%03d` and the like are allowed. Floating-point formats (`%.1f`) do not suit: the variable will be replaced with an empty string.

The "Compact" skin replaces `template` with `{pco}`; the `vars` fields stay the same.
