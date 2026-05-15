# Speedometer JSON

[Back to list](User-JSON) | [Indicator page](User-SpeedometerIndicator) | [Russian](RU-User-JSON-SpeedometerIndicator)

## Purpose

This page describes the JSON template for the `speedometer` indicator for manual `.vttp` editing.

## Full Template

```json
{
  "name": "com.velitask.plagin.official.speedometer",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Distance": {},
      "speedScale": {"value":2},
      "font": {"name":"Dialog","style":{"value":0},"size":{"value":120},"color":{"r":255,"g":255,"b":255,"a":255}},
      "textTemplate": {"template":"{curr}","vars":{"curr":"%.0f"}},
      "scaleColor": {"r":255,"g":255,"b":255,"a":255},
      "arrowFillColor": {"r":204,"g":88,"b":84,"a":255},
      "arrowStrokeColor": {"r":255,"g":255,"b":255,"a":255},
      "tailColor": {"r":103,"g":136,"b":166,"a":178},
      "background": {"color":{"r":204,"g":204,"b":204,"a":255},"transparency":{"value":80}}
    }
  }
}
```

## Settings

### Distance

Reads speed from the distance sensor.

```json
{
  "Distance": {}
}
```

| Field | Values | What it does |
|---|---|---|
| sourceId | source id in the project | In a real Mixel, selects the data source. It may be omitted in a template. |
| sensorId | sensor id in the source | In a real Mixel, selects the concrete sensor. It may be omitted in a template. |

### speedScale

Selects the gauge maximum: 40, 80, 160, or 320.

```json
{
  "speedScale": {"value":2}
}
```

| Field | Values | What it does |
|---|---|---|
| value | number from the setting range | Setting value. |

### font

Changes the size, style, and color of the speed number.

```json
{
  "font": {"name":"Dialog","style":{"value":0},"size":{"value":120},"color":{"r":255,"g":255,"b":255,"a":255}}
}
```

| Field | Values | What it does |
|---|---|---|
| value or nested fields | depends on the setting type | Stores the setting value. |

### textTemplate

Defines the text in the center of the speedometer. The main variable is current speed `{curr}`.

```json
{
  "textTemplate": {"template":"{curr}","vars":{"curr":"%.0f"}}
}
```

| Field | Values | What it does |
|---|---|---|
| template | string with variables in curly braces | Final text. |
| vars | object with variable formats | Formats variable values. |

#### Template Variables

| Variable | Default format | What it shows |
|---|---|---|
| `{curr}` | `%.0f` | Current speed calculated from the distance sensor and shown on the gauge. |

The `float` skin changes `{curr}` to `%.1f`.

### scaleColor

Changes the color of scale ticks and numbers.

```json
{
  "scaleColor": {"r":255,"g":255,"b":255,"a":255}
}
```

| Field | Values | What it does |
|---|---|---|
| r | 0..255 | Red channel. |
| g | 0..255 | Green channel. |
| b | 0..255 | Blue channel. |
| a | 0..255 | Alpha: 0 is transparent, 255 is opaque. |

### arrowFillColor

Changes the needle fill color.

```json
{
  "arrowFillColor": {"r":204,"g":88,"b":84,"a":255}
}
```

| Field | Values | What it does |
|---|---|---|
| r | 0..255 | Red channel. |
| g | 0..255 | Green channel. |
| b | 0..255 | Blue channel. |
| a | 0..255 | Alpha: 0 is transparent, 255 is opaque. |

### arrowStrokeColor

Changes the needle outline color.

```json
{
  "arrowStrokeColor": {"r":255,"g":255,"b":255,"a":255}
}
```

| Field | Values | What it does |
|---|---|---|
| r | 0..255 | Red channel. |
| g | 0..255 | Green channel. |
| b | 0..255 | Blue channel. |
| a | 0..255 | Alpha: 0 is transparent, 255 is opaque. |

### tailColor

Changes the color of the arc behind the needle.

```json
{
  "tailColor": {"r":103,"g":136,"b":166,"a":178}
}
```

| Field | Values | What it does |
|---|---|---|
| r | 0..255 | Red channel. |
| g | 0..255 | Green channel. |
| b | 0..255 | Blue channel. |
| a | 0..255 | Alpha: 0 is transparent, 255 is opaque. |

### background

Changes the color and transparency of the round background.

```json
{
  "background": {"color":{"r":204,"g":204,"b":204,"a":255},"transparency":{"value":80}}
}
```

| Field | Values | What it does |
|---|---|---|
| r | 0..255 | Red channel. |
| g | 0..255 | Green channel. |
| b | 0..255 | Blue channel. |
| a | 0..255 | Alpha: 0 is transparent, 255 is opaque. |

