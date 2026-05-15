# Ellipse JSON

[Back to list](User-JSON) | [Indicator page](User-EllipseIndicator) | [Russian](RU-User-JSON-EllipseIndicator)

## Purpose

This page describes the JSON template for the `ellipse` indicator for manual `.vttp` editing.

## Full Template

```json
{
  "name": "com.velitask.plagin.official.ellipse",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "fillColor": {"r":0,"g":0,"b":0,"a":128},
      "borderColor": {"r":255,"g":255,"b":255,"a":255},
      "borderWidth": {"value":0}
    }
  }
}
```

## Settings

### fillColor

Changes fill color and transparency.

```json
{
  "fillColor": {"r":0,"g":0,"b":0,"a":128}
}
```

| Field | Values | What it does |
|---|---|---|
| r | 0..255 | Red channel. |
| g | 0..255 | Green channel. |
| b | 0..255 | Blue channel. |
| a | 0..255 | Alpha: 0 is transparent, 255 is opaque. |

### borderColor

Changes outline color.

```json
{
  "borderColor": {"r":255,"g":255,"b":255,"a":255}
}
```

| Field | Values | What it does |
|---|---|---|
| r | 0..255 | Red channel. |
| g | 0..255 | Green channel. |
| b | 0..255 | Blue channel. |
| a | 0..255 | Alpha: 0 is transparent, 255 is opaque. |

### borderWidth

Sets outline thickness.

```json
{
  "borderWidth": {"value":0}
}
```

| Field | Values | What it does |
|---|---|---|
| r | 0..255 | Red channel. |
| g | 0..255 | Green channel. |
| b | 0..255 | Blue channel. |
| a | 0..255 | Alpha: 0 is transparent, 255 is opaque. |










