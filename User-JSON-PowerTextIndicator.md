# Power Text JSON

[Back to list](User-JSON) | [Indicator page](User-PowerTextIndicator) | [Русский](RU-User-JSON-PowerTextIndicator)

## Purpose

This page describes the JSON template of the `powerText` indicator for editing `.vttp` by hand.

## Full Template

```json
{
  "name": "com.velitask.plagin.official.powerText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "CyclingPower": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"{currNum} {currUnit}","vars":{"currNum":"%d","currUnit":"%s"}}
    }
  }
}
```

## Settings

### CyclingPower

Chooses the power sensor. The key in JSON is `CyclingPower`.

```json
{
  "CyclingPower": {}
}
```

| Field | Values | What it does |
|---|---|---|
| `sourceId` | `{"value": number}` | The source identifier in the project. Absent in a template. |
| `sensorId` | `{"value": number}` | The sensor identifier in the source. Absent in a template. |

In a template, leave an empty object `{}`: the source and sensor are picked when the indicator is added to a project.

### font

Changes the font, style, size and color of the text.

```json
{
  "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}}
}
```

| Field | Values | What it does |
|---|---|---|
| `name` | a string, the font name; `Dialog` by default | The font family. |
| `style` | `0`, `1`, `2` | The style: `0` plain, `1` bold, `2` italic. |
| `size` | an integer `1..999`; `48` by default | The font size; it is recalculated proportionally when the layer is scaled. |
| `color` | an object `r`, `g`, `b`, `a` | The text color, see below. |

#### color

| Field | Values | What it does |
|---|---|---|
| `r` | `0..255` | Red channel. |
| `g` | `0..255` | Green channel. |
| `b` | `0..255` | Blue channel. |
| `a` | `0..255` | Transparency: `0` fully transparent, `255` opaque. |

### textAlign

Chooses the position of the text inside the layer.

```json
{
  "textAlign": {"value":4}
}
```

| Field | Values | What it does |
|---|---|---|
| `value` | an integer `0..8`; `4` by default | The number of the text position. |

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

A value outside `0..8` is treated as `3` (vertically centered, left).

### textTemplate

Sets the text of the current power: the number of watts and the unit label.

```json
{
  "textTemplate": {"template":"{currNum} {currUnit}","vars":{"currNum":"%d","currUnit":"%s"}}
}
```

| Field | Values | What it does |
|---|---|---|
| `template` | a string | The resulting text with variables in curly braces. |
| `vars` | an object | The variable formats: the key is the variable name without braces, the value is the format. |

#### Template variables

| Variable | Default format | What it shows |
|---|---|---|
| `{currNum}` | `%d` | The current power in watts, an integer. |
| `{currUnit}` | `%s` | The power unit label ("W"); it is set by the interface language and is not configured separately. |

The format is applied to an integer: `%d`, `%4d`, `%04d` and the like are allowed. Floating-point formats do not suit power: the variable will be replaced with an empty string.

The "Compact" skin replaces `template` with `{currNum}{currUnit}`; the `vars` fields stay as they were.
