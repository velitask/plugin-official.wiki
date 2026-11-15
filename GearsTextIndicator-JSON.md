# GearsTextIndicator JSON

[Up](Developer) | [Code](GearsTextIndicator) | [Русский](RU-GearsTextIndicator-JSON)

## Purpose

This page describes the persisted format of the `gearsText` indicator in a project, in Mixel and in templates. For the user instructions on manually editing `.vttp`, see the page [Gears Text JSON](User-JSON-GearsTextIndicator).

## Two save modes

- `toJSON(false)` — the real Mixel state: it contains the selected source and sensor, the current property values, and the size and position of the layer.
- `toJSON(true)` — the template state: it contains the values that can be carried between projects. The sensor property (`Gears`) is saved in a template as an empty object `{}`: the source and sensor are picked when the indicator is added to a project.

## Common indicator wrapper

The layer identifier is built from the plugin uid and the indicator name:

```json
{
  "name": "com.velitask.plagin.official.gearsText",
  "data": {
    "properties": {}
  }
}
```

| Part | Value |
|---|---|
| plugin uid | `com.velitask.plagin.official` |
| indicator name | `gearsText` |

## Real mixel state

In a real Mixel the size and position of the layer are stored next to `properties`. The exact shape of these `State` fields depends on the current runtime, so they are shown in abbreviated form. The values `sourceId.value` and `sensorId.value` are the numeric identifiers of the project source and sensor, given below as an example.

```json
{
  "name": "com.velitask.plagin.official.gearsText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Gears": {
        "sourceId": {"value": 1},
        "sensorId": {"value": 3}
      },
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"{frontTeeth}x{rearTeeth}","vars":{"front":"%d","rear":"%d","frontTeeth":"%d","rearTeeth":"%d","ratio":"%.2f"}}
    }
  }
}
```

## Template state

In a template, `maket` (here `auto`) is stored instead of the size and position, and the sensor property is empty. The property values match the default values in the code.

```json
{
  "name": "com.velitask.plagin.official.gearsText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Gears": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"{frontTeeth}x{rearTeeth}","vars":{"front":"%d","rear":"%d","frontTeeth":"%d","rearTeeth":"%d","ratio":"%.2f"}}
    }
  }
}
```

## Properties

| JSON key | Java property | SDK type | User meaning | Default |
|---|---|---|---|---|
| `Gears` | `mGears` | `GearsAtomProperty` | The selected sensor: gears. | An empty object in a template; `sourceId`/`sensorId` in a project. |
| `font` | `mText` | `FontColorProperty` | Font and color of the text. | `name` = `Dialog`, `style` = `0`, `size` = `48`, white color `255,255,255,255`. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Position of the text inside the layer. | `4` (CENTER). |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | String template with variables. | `{frontTeeth}x{rearTeeth}`. |

Formats of the nested values:

- `font` — a flat object: `name` (string), `style` (number: `0` plain, `1` bold, `2` italic), `size` (integer, `1..999`) and `color` (`r`, `g`, `b`, `a`, each `0..255`).
- `textAlign` — `{"value": N}`, `N` from `0` to `8` (the order is `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`). A value outside the range is treated as `CENTER_LEFT`.
- `textTemplate` — `{"template": string, "vars": {name: format}}`; the `vars` keys are variable names without braces.

Template variables (the order of the `makeText(...)` arguments: front, rear, frontTeeth, rearTeeth, ratio):

| Variable | Default format | Meaning |
|---|---|---|
| `{front}` | `%d` | The front sprocket (gear) number, as reported by the device. |
| `{rear}` | `%d` | The rear sprocket (gear) number, as reported by the device. |
| `{frontTeeth}` | `%d` | The number of teeth on the front sprocket. |
| `{rearTeeth}` | `%d` | The number of teeth on the rear sprocket. |
| `{ratio}` | `%.2f` | The gear ratio: the front sprocket teeth divided by the rear sprocket teeth (0 if there are no rear teeth). |

## Examples

A compact template, the text pressed to the right and bottom:

```json
{
  "name": "com.velitask.plagin.official.gearsText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Gears": {},
      "font": {"name":"Dialog","style":1,"size":64,"color":{"r":255,"g":80,"b":80,"a":255}},
      "textAlign": {"value":8},
      "textTemplate": {"template":"{front}-{rear}","vars":{"front":"%d","rear":"%d","frontTeeth":"%d","rearTeeth":"%d","ratio":"%.2f"}}
    }
  }
}
```

## Compatibility

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) must not be changed without migrating saved projects.
- `Indicator.getName()` (`gearsText`) must not be changed without a migration.
- The property names (`Gears`, `font`, `textAlign`, `textTemplate`) must not be renamed without a migration: loading goes by names.
- The template variable names (`front`, `rear`, `frontTeeth`, `rearTeeth`, `ratio`) are part of the `vars` format; renaming them breaks the saved formats.
- The order of the properties mostly affects the interface; renaming is more dangerous than reordering.
