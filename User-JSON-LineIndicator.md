# Line JSON

[Back to list](User-JSON) | [Indicator page](User-LineIndicator) | [Russian](RU-User-JSON-LineIndicator)

## Purpose

This page describes the JSON template for the `line` indicator for manual `.vttp` editing.

## Full Template

```json
{
  "name": "com.velitask.plagin.official.line",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "line": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""}},
      "direction": {"value":0}
    }
  }
}
```

## Settings

### line

Controls line color, thickness, style, and dash pattern.

```json
{
  "line": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""}}
}
```

| Field | Values | What it does |
|---|---|---|
| value or nested fields | depends on the setting type | Stores the setting value. |

### direction

Selects horizontal, vertical, or diagonal direction.

```json
{
  "direction": {"value":0}
}
```

| Field | Values | What it does |
|---|---|---|
| value or nested fields | depends on the setting type | Stores the setting value. |










