# PedalDynamicsTextIndicator JSON

[Up](Developer) | [Code](PedalDynamicsTextIndicator) | [Русский](RU-PedalDynamicsTextIndicator-JSON)

## Purpose

This page describes the persisted format of the `pedalDynamicsText` indicator in a project, in a Mixel and in templates. For the user instruction on manual editing of `.vttp` see the page [Pedal Dynamics Text JSON](User-JSON-PedalDynamicsTextIndicator).

## Two save modes

- `toJSON(false)` is the real state of a Mixel: it contains the selected source and sensor, the current property values, and the size and position of the layer.
- `toJSON(true)` is the template state: it contains values that can be carried between projects. The sensor property (`PedalDynamics`) is saved in a template as an empty object `{}`: the source and the sensor are picked when the indicator is added to a project.

## Common indicator wrapper

The layer identifier is built from the plugin uid and the indicator name:

```json
{
  "name": "com.velitask.plagin.official.pedalDynamicsText",
  "data": {
    "properties": {}
  }
}
```

| Part | Value |
|---|---|
| plugin uid | `com.velitask.plagin.official` |
| indicator name | `pedalDynamicsText` |

## Real mixel state

In a real Mixel the size and position of the layer are stored next to `properties`. The exact form of these `State` fields depends on the current runtime, so they are shown in abbreviated form. The values `sourceId.value` and `sensorId.value` are numeric identifiers of the project source and sensor, given below as an example.

```json
{
  "name": "com.velitask.plagin.official.pedalDynamicsText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "PedalDynamics": {
        "sourceId": {"value": 1},
        "sensorId": {"value": 3}
      },
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"PCO {pco} mm {phaseStart}°–{phaseEnd}°","vars":{"pco":"%d","phaseStart":"%d","phaseEnd":"%d","peakStart":"%d","peakEnd":"%d"}}
    }
  }
}
```

## Template state

In a template, `maket` (here `auto`) is stored instead of the size and position, and the sensor property is empty. The property values match the default values in the code.

```json
{
  "name": "com.velitask.plagin.official.pedalDynamicsText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "PedalDynamics": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"PCO {pco} mm {phaseStart}°–{phaseEnd}°","vars":{"pco":"%d","phaseStart":"%d","phaseEnd":"%d","peakStart":"%d","peakEnd":"%d"}}
    }
  }
}
```

## Properties

| JSON key | Java property | SDK type | Meaning for the user | Default |
|---|---|---|---|---|
| `PedalDynamics` | `mDynamics` | `PedalDynamicsAtomProperty` | The selected sensor: pedal dynamics. | An empty object in a template; `sourceId`/`sensorId` in a project. |
| `font` | `mText` | `FontColorProperty` | Font and text color. | `name` = `Dialog`, `style` = `0`, `size` = `48`, white color `255,255,255,255`. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Position of the text inside the layer. | `4` (CENTER). |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | String template with variables. | `PCO {pco} mm {phaseStart}°–{phaseEnd}°`. |

Formats of the nested values:

- `font` is a flat object: `name` (string), `style` (number: `0` plain, `1` bold, `2` italic), `size` (integer, `1..999`) and `color` (`r`, `g`, `b`, `a`, each `0..255`).
- `textAlign` is `{"value": N}`, `N` from `0` to `8` (order `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`). A value out of range is treated as `CENTER_LEFT`.
- `textTemplate` is `{"template": string, "vars": {name: format}}`; the `vars` keys are variable names without braces.

Template variables (order of the `makeText(...)` arguments: pco, phaseStart, phaseEnd, peakStart, peakEnd):

| Variable | Default format | Meaning |
|---|---|---|
| `{pco}` | `%d` | Platform center offset of the pedal (PCO) in millimeters, an integer. |
| `{phaseStart}` | `%d` | Power phase start angle in degrees, an integer. |
| `{phaseEnd}` | `%d` | Power phase end angle in degrees, an integer. |
| `{peakStart}` | `%d` | Peak power start angle in degrees, an integer. |
| `{peakEnd}` | `%d` | Peak power end angle in degrees, an integer. |

## Examples

Compact template, text pressed to the right and bottom:

```json
{
  "name": "com.velitask.plagin.official.pedalDynamicsText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "PedalDynamics": {},
      "font": {"name":"Dialog","style":1,"size":64,"color":{"r":255,"g":80,"b":80,"a":255}},
      "textAlign": {"value":8},
      "textTemplate": {"template":"{pco}","vars":{"pco":"%d","phaseStart":"%d","phaseEnd":"%d","peakStart":"%d","peakEnd":"%d"}}
    }
  }
}
```

## Compatibility

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) must not be changed without a migration of saved projects.
- `Indicator.getName()` (`pedalDynamicsText`) must not be changed without a migration.
- The names of the properties (`PedalDynamics`, `font`, `textAlign`, `textTemplate`) must not be renamed without a migration: loading goes by names.
- The names of the template variables (`pco`, `phaseStart`, `phaseEnd`, `peakStart`, `peakEnd`) are part of the `vars` format; renaming breaks the saved formats.
- The order of properties mostly affects the UI; renaming is more dangerous than reordering.
