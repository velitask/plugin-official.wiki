# Lap Text JSON

[Back to list](User-JSON) | [Indicator page](User-LapTextIndicator) | [Русский](RU-User-JSON-LapTextIndicator)

## Purpose

This page describes the JSON template of the `lapText` indicator for manual editing of `.vttp`.

## Full Template

```json
{
  "name": "com.velitask.plagin.official.lapText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Lap": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"{lap}","vars":{"lap":"%d","total":"%d","left":"%d"}}
    }
  }
}
```

## Settings

### Lap

Chooses the lap sensor.

```json
{
  "Lap": {}
}
```

| Field | Values | What it does |
|---|---|---|
| `sourceId` | `{"value": number}` | The source identifier in the project. Absent in a template. |
| `sensorId` | `{"value": number}` | The sensor identifier in the source. Absent in a template. |

In a template leave an empty object `{}`: the source and the sensor are picked when the indicator is added to a project.

### font

Changes the font, style, size and color of the text.

```json
{
  "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}}
}
```

| Field | Values | What it does |
|---|---|---|
| `name` | string, the font name; `Dialog` by default | The font family. |
| `style` | `0`, `1`, `2` | Style: `0` plain, `1` bold, `2` italic. |
| `size` | integer `1..999`; `48` by default | The font size; it is recalculated proportionally when the layer is scaled. |
| `color` | object `r`, `g`, `b`, `a` | The text color, see below. |

#### color

| Field | Values | What it does |
|---|---|---|
| `r` | `0..255` | Red channel. |
| `g` | `0..255` | Green channel. |
| `b` | `0..255` | Blue channel. |
| `a` | `0..255` | Transparency: `0` is fully transparent, `255` is opaque. |

### textAlign

Chooses the position of the text inside the layer.

```json
{
  "textAlign": {"value":4}
}
```

| Field | Values | What it does |
|---|---|---|
| `value` | integer `0..8`; `4` by default | The text position number. |

| `value` | Text position |
|---|---|
| `0` | top left |
| `1` | top center |
| `2` | top right |
| `3` | vertically centered, left |
| `4` | center (default) |
| `5` | vertically centered, right |
| `6` | bottom left |
| `7` | bottom center |
| `8` | bottom right |

A value outside the range `0..8` is treated as `3` (vertically centered, left).

### textTemplate

Sets the text with the lap number, the total number of laps and the remainder.

```json
{
  "textTemplate": {"template":"{lap}","vars":{"lap":"%d","total":"%d","left":"%d"}}
}
```

| Field | Values | What it does |
|---|---|---|
| `template` | string | The resulting text with variables in curly braces. |
| `vars` | object | The variable formats: the key is the variable name without braces, the value is the format. |

#### Template variables

| Variable | Default format | What it shows |
|---|---|---|
| `{lap}` | `%d` | The current lap number. |
| `{total}` | `%d` | The total number of laps. |
| `{left}` | `%d` | How many laps are left after the current one. |

The formats apply to integers: `%d`, `%02d` and the like are allowed. Floating-point formats are not suitable for laps: the variable will be replaced with an empty string.

The "Lap N of M" skin replaces `template` with `Lap {lap} of {total}`; the `vars` fields stay the same.
