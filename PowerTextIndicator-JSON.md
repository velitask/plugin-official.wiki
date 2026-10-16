# PowerTextIndicator JSON

[Up](Developer) | [Code](PowerTextIndicator) | [Русский](RU-PowerTextIndicator-JSON)

## Purpose

This page describes the persisted format of the `powerText` indicator in a project, a Mixel, and templates. For the user guide to editing `.vttp` by hand, see [Power Text JSON](User-JSON-PowerTextIndicator).

## Two save modes

- `toJSON(false)` — the real Mixel state: contains the selected source and sensor, the current property values, and the size and position of the layer.
- `toJSON(true)` — the template state: contains the values that can be carried between projects. The sensor property (`CyclingPower`) is saved in a template as an empty object `{}`: the source and sensor are picked when the indicator is added to a project.

## Common indicator wrapper

The layer identifier is built from the plugin uid and the indicator name:

```json
{
  "name": "com.velitask.plagin.official.powerText",
  "data": {
    "properties": {}
  }
}
```

| Part | Value |
|---|---|
| plugin uid | `com.velitask.plagin.official` |
| indicator name | `powerText` |

## Real mixel state

In a real Mixel, the size and position of the layer are stored next to `properties`. The exact shape of these `State` fields depends on the current runtime, so they are shown in abbreviated form. The values `sourceId.value` and `sensorId.value` are numeric identifiers of the project source and sensor, given below as an example.

```json
{
  "name": "com.velitask.plagin.official.powerText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "CyclingPower": {
        "sourceId": {"value": 1},
        "sensorId": {"value": 3}
      },
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"{currNum} {currUnit}","vars":{"currNum":"%d","currUnit":"%s"}}
    }
  }
}
```

## Template state

A template stores `maket` (here `auto`) instead of the size and position, and the sensor property is empty. The property values match the default values in the code.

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

## Properties

| JSON key | Java property | SDK type | Meaning for the user | Default |
|---|---|---|---|---|
| `CyclingPower` | `mPower` | `CyclingPowerAtomProperty` | The selected power sensor. | Empty object in a template; `sourceId`/`sensorId` in a project. |
| `font` | `mText` | `FontColorProperty` | Font and text color. | `name` = `Dialog`, `style` = `0`, `size` = `48`, white color `255,255,255,255`. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Position of the text inside the layer. | `4` (CENTER). |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | String template with variables. | `{currNum} {currUnit}`. |

Formats of the nested values:

- `font` — a flat object: `name` (string), `style` (number: `0` plain, `1` bold, `2` italic), `size` (integer, `1..999`), and `color` (`r`, `g`, `b`, `a`, each `0..255`).
- `textAlign` — `{"value": N}`, `N` from `0` to `8` (order `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`). A value out of range is treated as `CENTER_LEFT`.
- `textTemplate` — `{"template": string, "vars": {name: format}}`; the `vars` keys are variable names without braces.

Template variables (order of the `makeText(...)` arguments):

| Variable | Default format | Meaning |
|---|---|---|
| `{currNum}` | `%d` | Power in watts (integer), `int power`. |
| `{currUnit}` | `%s` | Unit label from the plugin localization (`Вт` / `W`). |

## Examples

A template without the unit label:

```json
{
  "name": "com.velitask.plagin.official.powerText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "CyclingPower": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"{currNum} W","vars":{"currNum":"%d","currUnit":"%s"}}
    }
  }
}
```

## Compatibility

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) must not be changed without migrating saved projects.
- `Indicator.getName()` (`powerText`) must not be changed without a migration.
- Property names (`CyclingPower`, `font`, `textAlign`, `textTemplate`) must not be renamed without a migration: loading goes by name.
- Template variable names (`currNum`, `currUnit`) are part of the `vars` format; renaming them breaks saved formats.
- The order of properties mostly affects the UI; renaming is more dangerous than reordering.
