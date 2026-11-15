# GearsTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-GearsTextIndicator) | [English](GearsTextIndicator-JSON)

## Назначение

Страница описывает persisted-формат индикатора `gearsText` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Передачи Текст JSON](RU-User-JSON-GearsTextIndicator).

## Два режима сохранения

- `toJSON(false)` — реальное состояние Mixel: содержит выбранные источник и сенсор, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — состояние шаблона: содержит значения, которые можно переносить между проектами. Свойство сенсора (`Gears`) в шаблоне сохраняется пустым объектом `{}`: источник и сенсор подбираются при добавлении индикатора в проект.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.gearsText",
  "data": {
    "properties": {}
  }
}
```

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `gearsText` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма этих `State`-полей зависит от текущего runtime, поэтому они показаны сокращённо. Значения `sourceId.value` и `sensorId.value` — числовые идентификаторы источника и сенсора проекта, ниже указаны для примера.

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

## Состояние шаблона

В шаблоне вместо размера и положения хранится `maket` (здесь `auto`), а свойство сенсора пустое. Значения свойств совпадают с кодовыми значениями по умолчанию.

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

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Gears` | `mGears` | `GearsAtomProperty` | Выбранный сенсор: передачи. | Пустой объект в шаблоне; в проекте `sourceId`/`sensorId`. |
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет текста. | `name` = `Dialog`, `style` = `0`, `size` = `48`, цвет белый `255,255,255,255`. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Положение текста внутри слоя. | `4` (CENTER). |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Шаблон строки с переменными. | `{frontTeeth}x{rearTeeth}`. |

Форматы вложенных значений:

- `font` — плоский объект: `name` (строка), `style` (число: `0` обычный, `1` жирный, `2` курсив), `size` (целое, `1..999`) и `color` (`r`, `g`, `b`, `a`, каждый `0..255`).
- `textAlign` — `{"value": N}`, `N` от `0` до `8` (порядок `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`). Значение вне диапазона трактуется как `CENTER_LEFT`.
- `textTemplate` — `{"template": строка, "vars": {имя: формат}}`; ключи `vars` — имена переменных без скобок.

Переменные шаблона (порядок аргументов `makeText(...)`: front, rear, frontTeeth, rearTeeth, ratio):

| Переменная | Формат по умолчанию | Значение |
|---|---|---|
| `{front}` | `%d` | Номер передней звезды (передачи), как его сообщает прибор. |
| `{rear}` | `%d` | Номер задней звезды (передачи), как его сообщает прибор. |
| `{frontTeeth}` | `%d` | Число зубьев передней звезды. |
| `{rearTeeth}` | `%d` | Число зубьев задней звезды. |
| `{ratio}` | `%.2f` | Передаточное число: зубья передней звезды, делённые на зубья задней (0, если зубьев задней нет). |

## Примеры

Компактный шаблон, текст прижат вправо и вниз:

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

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`gearsText`) нельзя менять без миграции.
- Имена properties (`Gears`, `font`, `textAlign`, `textTemplate`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Имена переменных шаблона (`front`, `rear`, `frontTeeth`, `rearTeeth`, `ratio`) входят в формат `vars`; переименование ломает сохранённые форматы.
- Порядок properties влияет в основном на UI; переименование опаснее перестановки.
