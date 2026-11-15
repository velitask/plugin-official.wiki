# BalanceTextIndicator JSON

[Up](Developer) | [Code](BalanceTextIndicator) | [Русский](RU-BalanceTextIndicator-JSON)

## Purpose

This page describes the persisted format of the `balanceText` indicator in a project, in Mixel and in templates. For the user instructions on manually editing `.vttp`, see the page [Balance Text JSON](User-JSON-BalanceTextIndicator).

## Two save modes

- `toJSON(false)` — the real Mixel state: it contains the selected source and sensor, the current property values, and the size and position of the layer.
- `toJSON(true)` — the template state: it contains the values that can be carried between projects. The sensor property (`PowerBalance`) is saved in a template as an empty object `{}`: the source and sensor are picked when the indicator is added to a project.

## Common indicator wrapper

The layer identifier is built from the plugin uid and the indicator name:

```json
{
  "name": "com.velitask.plagin.official.balanceText",
  "data": {
    "properties": {}
  }
}
```

| Part | Value |
|---|---|
| plugin uid | `com.velitask.plagin.official` |
| indicator name | `balanceText` |

## Real mixel state

In a real Mixel the size and position of the layer are stored next to `properties`. The exact shape of these `State` fields depends on the current runtime, so they are shown in abbreviated form. The values `sourceId.value` and `sensorId.value` are the numeric identifiers of the project source and sensor, given below as an example.

```json
{
  "name": "com.velitask.plagin.official.balanceText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "PowerBalance": {
        "sourceId": {"value": 1},
        "sensorId": {"value": 3}
      },
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"L {left}% R {right}%","vars":{"left":"%d","right":"%d"}}
    }
  }
}
```

## Template state

In a template, `maket` (here `auto`) is stored instead of the size and position, and the sensor property is empty. The property values match the default values in the code.

```json
{
  "name": "com.velitask.plagin.official.balanceText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "PowerBalance": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"L {left}% R {right}%","vars":{"left":"%d","right":"%d"}}
    }
  }
}
```

## Properties

| JSON key | Java property | SDK type | User meaning | Default |
|---|---|---|---|---|
| `PowerBalance` | `mBalance` | `PowerBalanceAtomProperty` | The selected sensor: power balance. | An empty object in a template; `sourceId`/`sensorId` in a project. |
| `font` | `mText` | `FontColorProperty` | Font and color of the text. | `name` = `Dialog`, `style` = `0`, `size` = `48`, white color `255,255,255,255`. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Position of the text inside the layer. | `4` (CENTER). |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | String template with variables. | `L {left}% R {right}%`. |

Formats of the nested values:

- `font` — a flat object: `name` (string), `style` (number: `0` plain, `1` bold, `2` italic), `size` (integer, `1..999`) and `color` (`r`, `g`, `b`, `a`, each `0..255`).
- `textAlign` — `{"value": N}`, `N` from `0` to `8` (the order is `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`). A value outside the range is treated as `CENTER_LEFT`.
- `textTemplate` — `{"template": string, "vars": {name: format}}`; the `vars` keys are variable names without braces.

Template variables (the order of the `makeText(...)` arguments: left, right):

| Variable | Default format | Meaning |
|---|---|---|
| `{left}` | `%d` | The power share of the left leg in percent, an integer (100 minus the right leg share). |
| `{right}` | `%d` | The power share of the right leg in percent, an integer. |

## Examples

A compact template, the text pressed to the right and bottom:

```json
{
  "name": "com.velitask.plagin.official.balanceText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "PowerBalance": {},
      "font": {"name":"Dialog","style":1,"size":64,"color":{"r":255,"g":80,"b":80,"a":255}},
      "textAlign": {"value":8},
      "textTemplate": {"template":"{left}/{right}","vars":{"left":"%d","right":"%d"}}
    }
  }
}
```

## Compatibility

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) must not be changed without migrating saved projects.
- `Indicator.getName()` (`balanceText`) must not be changed without a migration.
- The property names (`PowerBalance`, `font`, `textAlign`, `textTemplate`) must not be renamed without a migration: loading goes by names.
- The template variable names (`left`, `right`) are part of the `vars` format; renaming them breaks the saved formats.
- The order of the properties mostly affects the interface; renaming is more dangerous than reordering.
