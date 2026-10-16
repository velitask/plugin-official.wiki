# TimeTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-TimeTextIndicator) | [English](TimeTextIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `timeText` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Время Текст JSON](RU-User-JSON-TimeTextIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: содержит выбранный опорный источник (`sourceId`), текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: содержит `maket` вместо `size` и `positionInParent`; опорный источник не фиксируется (`referenceSource` пишется пустым объектом).

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.timeText",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `timeText` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма `State`-полей зависит от текущего runtime, поэтому для них показана сокращённая структура; `properties` показаны в той форме, которую пишет код свойств.

```json
{
  "name": "com.velitask.plagin.official.timeText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "referenceSource": {
        "sourceId": { "value": 3 }
      },
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "timeZone": {"value":""},
      "timeFormat": {"value":"dd.MM.yyyy HH:mm:ss"},
      "durationFormat": {"value":"HH:mm:ss"},
      "textTemplate": {"template":"Время {curr} / прошло {passed}","vars":{"curr":"%s","tzid":"%s","passed":"%s","left":"%s"}}
    }
  }
}
```

## Состояние шаблона

В шаблоне используется `maket`, а `referenceSource` остаётся пустым объектом: при добавлении индикатора в проект runtime подберёт источник с наибольшей длительностью (`LongestDurationStrategy`).

```json
{
  "name": "com.velitask.plagin.official.timeText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "referenceSource": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "timeZone": {"value":""},
      "timeFormat": {"value":"dd.MM.yyyy HH:mm:ss"},
      "durationFormat": {"value":"HH:mm:ss"},
      "textTemplate": {"template":"Время {curr} / прошло {passed}","vars":{"curr":"%s","tzid":"%s","passed":"%s","left":"%s"}}
    }
  }
}
```

Пустое значение `timeZone` (`""`) означает системный часовой пояс; в реальном состоянии обычно записан идентификатор зоны.

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `referenceSource` | `mReferenceSource` | `SourceProperty` | Источник, по началу и концу которого считаются `{passed}` и `{left}`. | Источник с наибольшей длительностью; без выбора — период проекта. |
| `font` | `mFont` | `FontColorProperty` | Шрифт и цвет текста. | `Dialog`, стиль `0`, размер 48, белый. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Выравнивание текста в слое. | `4` (по центру). Допустимо `0..8`. |
| `timeZone` | `mTimeZone` | `TimeZoneProperty` | Часовой пояс для `{curr}`. | Системный часовой пояс. |
| `timeFormat` | `mTimeFormat` | `StringProperty` | Формат даты и времени (`DateTimeFormatter`). | `dd.MM.yyyy HH:mm:ss`. |
| `durationFormat` | `mDurationFormat` | `StringProperty` | Формат длительности (`Duration.format`). | `HH:mm:ss`. |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Текст с переменными `curr`, `tzid`, `passed`, `left`. | Локализованный `Время {curr} / прошло {passed}`. |

Формат состояний:

- `referenceSource` в реальном состоянии: `{"sourceId":{"value":<id>}}`; в шаблоне `{}`. При чтении ключ `sourceId` необязателен: без него привязка не меняется.
- `font`: плоский объект `name` (строка), `style` (число: `0` обычный, `1` жирный, `2` курсив), `size` (число 1..999) и `color` (`r`, `g`, `b`, `a`).
- `textAlign`: `{"value":N}`, индексы `0` TOP_LEFT, `1` TOP_CENTER, `2` TOP_RIGHT, `3` CENTER_LEFT, `4` CENTER, `5` CENTER_RIGHT, `6` BOTTOM_LEFT, `7` BOTTOM_CENTER, `8` BOTTOM_RIGHT. Значение вне диапазона читается как `CENTER_LEFT`.
- `timeZone`, `timeFormat`, `durationFormat`: `{"value":"<строка>"}`. Пустая строка и отсутствие `value` означают значение по умолчанию. Неизвестный идентификатор зоны заменяется системной зоной.
- `textTemplate`: `template` — строка с переменными в фигурных скобках, `vars` — объект «имя переменной → формат». Все четыре формата — `%s`, потому что значения передаются строками.

Скины индикатора (`compact`, `withZone`) подставляют только `textTemplate.template`: `{curr}` и `{curr} ({tzid})`.

## Примеры

Компактная подпись «осталось времени» в формате с днями, время в UTC:

```json
{
  "name": "com.velitask.plagin.official.timeText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "referenceSource": {},
      "font": {"name":"Dialog","style":1,"size":64,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "timeZone": {"value":"UTC"},
      "timeFormat": {"value":"HH:mm"},
      "durationFormat": {"value":"d 'д' HH:mm:ss"},
      "textTemplate": {"template":"{curr} UTC / осталось {left}","vars":{"curr":"%s","tzid":"%s","passed":"%s","left":"%s"}}
    }
  }
}
```

Токены `Duration.format`: `d`, `H`, `m`, `s` (удвоенный токен добавляет ведущий нуль); литералы — в одинарных кавычках; отрицательные значения считаются нулём. Токен `H` отдаёт час внутри суток (0–23), сутки выводятся токеном `d`.

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`timeText`) нельзя менять без миграции.
- Имена properties (`referenceSource`, `font`, `textAlign`, `timeZone`, `timeFormat`, `durationFormat`, `textTemplate`) нельзя переименовывать без миграции.
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
- Имена переменных шаблона (`curr`, `tzid`, `passed`, `left`) используются в сохранённых `template` — их тоже нельзя переименовывать.
