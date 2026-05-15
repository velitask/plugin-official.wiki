# Distance Text JSON

[Back to list](User-JSON) | [Indicator page](User-DistanceTextIndicator) | [Russian](RU-User-JSON-DistanceTextIndicator)

## Purpose

This page describes the JSON template for the `distanceText` indicator for manual `.vttp` editing.

## Full Template

```json
{
  "name": "com.velitask.plagin.official.distanceText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Distance": {},
      "textAlign": {"value":0},
      "valueText": {"name":"Dialog","style":{"value":0},"size":{"value":48},"color":{"r":255,"g":255,"b":255,"a":255}},
      "unitFont": {"name":"Dialog","style":{"value":0},"size":{"value":28}},
      "measurement": {"system":{"value":0},"unit":{"value":0},"format":{"value":0}},
      "textTemplate": {"template":"{currNum} {currUnit} of {fullNum} {fullUnit}","vars":{"currNum":"%.2f","currUnit":"%s","fullNum":"%.0f","fullUnit":"%s"}}
    }
  }
}
```

## Settings

### Distance

Selects the distance sensor.

```json
{
  "Distance": {}
}
```

| Field | Values | What it does |
|---|---|---|
| sourceId | source id in the project | In a real Mixel, selects the data source. It may be omitted in a template. |
| sensorId | sensor id in the source | In a real Mixel, selects the concrete sensor. It may be omitted in a template. |

### textAlign

Aligns text inside the layer.

```json
{
  "textAlign": {"value":0}
}
```

| Field | Values | What it does |
|---|---|---|
| value or nested fields | depends on the setting type | Stores the setting value. |

### valueText

Changes the number font.

```json
{
  "valueText": {"name":"Dialog","style":{"value":0},"size":{"value":48},"color":{"r":255,"g":255,"b":255,"a":255}}
}
```

| Field | Values | What it does |
|---|---|---|
| value or nested fields | depends on the setting type | Stores the setting value. |

### unitFont

Changes the measurement unit font.

```json
{
  "unitFont": {"name":"Dialog","style":{"value":0},"size":{"value":28}}
}
```

| Field | Values | What it does |
|---|---|---|
| value or nested fields | depends on the setting type | Stores the setting value. |

### measurement

Selects measurement system, unit, and unit label format.

```json
{
  "measurement": {"system":{"value":0},"unit":{"value":0},"format":{"value":0}}
}
```

| Field | Values | What it does |
|---|---|---|
| value or nested fields | depends on the setting type | Stores the setting value. |

### textTemplate

Defines the distance text. The template can show current distance, total distance, and their measurement units.

```json
{
  "textTemplate": {"template":"{currNum} {currUnit} of {fullNum} {fullUnit}","vars":{"currNum":"%.2f","currUnit":"%s","fullNum":"%.0f","fullUnit":"%s"}}
}
```

| Field | Values | What it does |
|---|---|---|
| template | string with variables in curly braces | Final text. |
| vars | object with variable formats | Formats variable values. |

#### Template Variables

| Variable | Default format | What it shows |
|---|---|---|
| `{currNum}` | `%.2f` | Current distance from the start of the track to the current moment. |
| `{currUnit}` | `%s` | Measurement unit for `{currNum}`. |
| `{fullNum}` | `%.0f` | Total track distance from the last distance sensor atom. |
| `{fullUnit}` | `%s` | Measurement unit for `{fullNum}`. |

