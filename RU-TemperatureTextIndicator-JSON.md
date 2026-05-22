# TemperatureTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-TemperatureTextIndicator) | [English](TemperatureTextIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `temperatureText` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Текст температуры JSON](RU-User-JSON-TemperatureTextIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: содержит выбранный source/sensor, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: содержит только шаблонные значения, которые можно переносить между проектами. Для sensor-свойства source/sensor обычно не фиксируются.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.temperatureText",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `temperatureText` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` runtime хранит геометрию слоя: размер, позицию и привязку к родителю. Точная форма `State`-полей зависит от текущего runtime, поэтому ниже показана сокращённая структура.

```json
{
  "name": "com.velitask.plagin.official.temperatureText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Temperature": {
        "sourceId": { "...": "source id state" },
        "sensorId": { "...": "sensor id state" }
      },
      "font": { "...": "font and color state" },
      "textAlign": { "...": "alignment state" },
      "measurement": { "...": "temperature unit state" },
      "textTemplate": { "...": "template state" }
    }
  }
}
```

## Состояние шаблона

В шаблоне используется `maket`, а sensor-свойство может оставаться пустым, чтобы runtime подобрал подходящий temperature-сенсор при добавлении индикатора в проект.

```json
{
  "name": "com.velitask.plagin.official.temperatureText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Temperature": {},
      "font": {"name":"Dialog","style":{"value":0},"size":{"value":48},"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":0},
      "measurement": {"system":{"value":0},"format":{"value":1},"temperature":{"value":0}},
      "textTemplate": {"template":"{currNum} {currUnit}","vars":{"currNum":"%.1f","currUnit":"%s","celsius":"%.1f"}}
    }
  }
}
```

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Temperature` | `mTemperature` | `TemperatureAtomProperty` | Выбранный temperature-сенсор. | Пустой выбор в шаблоне. |
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет текста. | Dialog, 48, белый. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Выравнивание текста внутри слоя. | Значение по умолчанию property. |
| `measurement` | `mUnits` | `MeasurementProperty` | Система измерения, шкала температуры и формат единицы. | Inherit, normal, Celsius. |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Текстовый шаблон с переменными температуры. | `{currNum} {currUnit}`. |

## Примеры

Компактный template-state:

```json
{
  "name": "com.velitask.plagin.official.temperatureText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Temperature": {},
      "font": {"name":"Dialog","style":{"value":0},"size":{"value":48},"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":0},
      "measurement": {"system":{"value":4},"format":{"value":3},"temperature":{"value":1}},
      "textTemplate": {"template":"{currNum}{currUnit}","vars":{"currNum":"%.1f","currUnit":"%s","celsius":"%.1f"}}
    }
  }
}
```

Здесь `system.value = 4` переводит measurement в mixed-режим, `temperature.value = 1` выбирает Fahrenheit, а `format.value = 3` использует symbol-подпись (`°F`).

## Совместимость

- `Plagin.UID` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`temperatureText`) нельзя менять без миграции.
- Имена properties (`Temperature`, `font`, `textAlign`, `measurement`, `textTemplate`) нельзя переименовывать без миграции.
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
