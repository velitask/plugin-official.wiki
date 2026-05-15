# Elevation Chart JSON

[Back to list](User-JSON) | [Indicator page](User-SlopeChartIndicator) | [Russian](RU-User-JSON-SlopeChartIndicator)

## Purpose

This page describes the JSON template for the `slopeChart` indicator for manual `.vttp` editing.

## Full Template

```json
{
  "name": "com.velitask.plagin.official.slopeChart",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Slope": {},
      "geoZoom": {"value":15},
      "EleChartScale": {"value":1},
      "line": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""}}
    }
  }
}
```

## Settings

### Slope

Selects the slope/elevation sensor.

```json
{
  "Slope": {}
}
```

| Field | Values | What it does |
|---|---|---|
| sourceId | source id in the project | In a real Mixel, selects the data source. It may be omitted in a template. |
| sensorId | sensor id in the source | In a real Mixel, selects the concrete sensor. It may be omitted in a template. |

### geoZoom

Controls the horizontal chart scale.

```json
{
  "geoZoom": {"value":15}
}
```

| Field | Values | What it does |
|---|---|---|
| value | number from the setting range | Setting value. |

### EleChartScale

Changes the vertical elevation sensitivity.

```json
{
  "EleChartScale": {"value":1}
}
```

| Field | Values | What it does |
|---|---|---|
| value | number from the setting range | Setting value. |

### line

Controls chart line color, thickness, and style.

```json
{
  "line": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""}}
}
```

| Field | Values | What it does |
|---|---|---|
| value or nested fields | depends on the setting type | Stores the setting value. |










