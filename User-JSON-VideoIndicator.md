# Video JSON

[Back to list](User-JSON) | [Indicator page](User-VideoIndicator) | [Russian](RU-User-JSON-VideoIndicator)

## Purpose

This page describes the JSON template for the `video` indicator for manual `.vttp` editing.

## Full Template

```json
{
  "name": "com.velitask.plagin.official.video",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "videoSource": {},
      "border": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""}}
    }
  }
}
```

## Settings

### videoSource

Selects the video file or video stream for the overlay.

```json
{
  "videoSource": {}
}
```

| Field | Values | What it does |
|---|---|---|
| sourceId | source id in the project | In a real Mixel, selects the data source. It may be omitted in a template. |
| sensorId | sensor id in the source | In a real Mixel, selects the concrete sensor. It may be omitted in a template. |

### border

Controls border color, thickness, line style, and dash pattern.

```json
{
  "border": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""}}
}
```

| Field | Values | What it does |
|---|---|---|
| r | 0..255 | Red channel. |
| g | 0..255 | Green channel. |
| b | 0..255 | Blue channel. |
| a | 0..255 | Alpha: 0 is transparent, 255 is opaque. |










