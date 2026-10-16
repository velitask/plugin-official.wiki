# TemperatureTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-TemperatureTextIndicator) | [English](TemperatureTextIndicator-JSON)

## Назначение

Страница описывает persisted-формат индикатора `temperatureText` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Температура Текст JSON](RU-User-JSON-TemperatureTextIndicator).

## Два режима сохранения

- `toJSON(false)` — реальное состояние Mixel: содержит выбранные источник и сенсор, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — состояние шаблона: содержит значения, которые можно переносить между проектами. Свойство сенсора (`Temperature`) в шаблоне сохраняется пустым объектом `{}`: источник и сенсор подбираются при добавлении индикатора в проект.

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

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `temperatureText` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма этих `State`-полей зависит от текущего runtime, поэтому они показаны сокращённо. Значения `sourceId.value` и `sensorId.value` — числовые идентификаторы источника и сенсора проекта, ниже указаны для примера.

```json
{
  "name": "com.velitask.plagin.official.temperatureText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Temperature": {
        "sourceId": {"value": 1},
        "sensorId": {"value": 3}
      },
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "measurement": {"system":{"value":0},"format":{"value":0},"temperature":{"value":0}},
      "textTemplate": {"template":"{currNum} {currUnit}","vars":{"currNum":"%.1f","currUnit":"%s","celsius":"%.1f"}}
    }
  }
}
```

## Состояние шаблона

В шаблоне вместо размера и положения хранится `maket` (здесь `auto`), а свойство сенсора пустое. Значения свойств совпадают с кодовыми значениями по умолчанию.

```json
{
  "name": "com.velitask.plagin.official.temperatureText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Temperature": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "measurement": {"system":{"value":0},"format":{"value":0},"temperature":{"value":0}},
      "textTemplate": {"template":"{currNum} {currUnit}","vars":{"currNum":"%.1f","currUnit":"%s","celsius":"%.1f"}}
    }
  }
}
```

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Temperature` | `mTemperature` | `TemperatureAtomProperty` | Выбранный температурный сенсор. | Пустой объект в шаблоне; в проекте `sourceId`/`sensorId`. |
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет текста. | `name` = `Dialog`, `style` = `0`, `size` = `48`, цвет белый `255,255,255,255`. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Положение текста внутри слоя. | `4` (CENTER). |
| `measurement` | `mUnits` | `MeasurementProperty` | Система измерений, формат подписи единицы и шкала температуры. | `system` = `0`, `format` = `0`, `temperature` = `0`. |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Шаблон строки с переменными. | `{currNum} {currUnit}`. |

Форматы вложенных значений:

- `font` — плоский объект: `name` (строка), `style` (число: `0` обычный, `1` жирный, `2` курсив), `size` (целое, `1..999`) и `color` (`r`, `g`, `b`, `a`, каждый `0..255`).
- `textAlign` — `{"value": N}`, `N` от `0` до `8` (порядок `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`). Значение вне диапазона трактуется как `CENTER_LEFT`.
- `textTemplate` — `{"template": строка, "vars": {имя: формат}}`; ключи `vars` — имена переменных без скобок.
- `measurement` — три вложенных объекта `{"value": N}`: `system` (`0` из глобальных настроек, `1` метрическая, `2` имперская, `3` морская, `4` смешанная), `format` (`0` полный, `1` обычный, `2` короткий, `3` символ), `temperature` (`0` Цельсий, `1` Фаренгейт, `2` Кельвин).

Переменные шаблона (порядок аргументов `makeText(...)`):

| Переменная | Формат по умолчанию | Значение |
|---|---|---|
| `{currNum}` | `%.1f` | Температура в выбранной шкале (`curr.value()`), число с плавающей точкой. |
| `{currUnit}` | `%s` | Подпись единицы для `{currNum}` (`curr.unit()`). |
| `{celsius}` | `%.1f` | Температура в градусах Цельсия независимо от выбранной шкалы. |

## Примеры

Шаблон с шкалой Фаренгейта, подписью-символом и компактным текстом:

```json
{
  "name": "com.velitask.plagin.official.temperatureText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Temperature": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "measurement": {"system":{"value":4},"format":{"value":3},"temperature":{"value":1}},
      "textTemplate": {"template":"{currNum}{currUnit}","vars":{"currNum":"%.1f","currUnit":"%s","celsius":"%.1f"}}
    }
  }
}
```

Здесь `system.value = 4` — смешанная система, `temperature.value = 1` — Фаренгейт, `format.value = 3` — подпись-символ (`°F`).

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`temperatureText`) нельзя менять без миграции.
- Имена properties (`Temperature`, `font`, `textAlign`, `measurement`, `textTemplate`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Имена переменных шаблона (`currNum`, `currUnit`, `celsius`) входят в формат `vars`; переименование ломает сохранённые форматы.
- Порядок properties влияет в основном на UI; переименование опаснее перестановки.
