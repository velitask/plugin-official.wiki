# LapTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-LapTextIndicator) | [English](LapTextIndicator-JSON)

## Назначение

Страница описывает persisted-формат индикатора `lapText` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Круг Текст JSON](RU-User-JSON-LapTextIndicator).

## Два режима сохранения

- `toJSON(false)` — реальное состояние Mixel: содержит выбранные источник и сенсор, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — состояние шаблона: содержит значения, которые можно переносить между проектами. Свойство сенсора (`Lap`) в шаблоне сохраняется пустым объектом `{}`: источник и сенсор подбираются при добавлении индикатора в проект.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.lapText",
  "data": {
    "properties": {}
  }
}
```

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `lapText` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма этих `State`-полей зависит от текущего runtime, поэтому они показаны сокращённо. Значения `sourceId.value` и `sensorId.value` — числовые идентификаторы источника и сенсора проекта, ниже указаны для примера.

```json
{
  "name": "com.velitask.plagin.official.lapText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Lap": {
        "sourceId": {"value": 1},
        "sensorId": {"value": 3}
      },
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"{lap}","vars":{"lap":"%d","total":"%d","left":"%d"}}
    }
  }
}
```

## Состояние шаблона

В шаблоне вместо размера и положения хранится `maket` (здесь `auto`), а свойство сенсора пустое. Значения свойств совпадают с кодовыми значениями по умолчанию.

```json
{
  "name": "com.velitask.plagin.official.lapText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Lap": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"{lap}","vars":{"lap":"%d","total":"%d","left":"%d"}}
    }
  }
}
```

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Lap` | `mLap` | `LapAtomProperty` | Выбранный датчик кругов. | Пустой объект в шаблоне; в проекте `sourceId`/`sensorId`. |
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет текста. | `name` = `Dialog`, `style` = `0`, `size` = `48`, цвет белый `255,255,255,255`. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Положение текста внутри слоя. | `4` (CENTER). |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Шаблон строки с переменными. | `{lap}`. |

Форматы вложенных значений:

- `font` — плоский объект: `name` (строка), `style` (число: `0` обычный, `1` жирный, `2` курсив), `size` (целое, `1..999`) и `color` (`r`, `g`, `b`, `a`, каждый `0..255`).
- `textAlign` — `{"value": N}`, `N` от `0` до `8` (порядок `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`). Значение вне диапазона трактуется как `CENTER_LEFT`.
- `textTemplate` — `{"template": строка, "vars": {имя: формат}}`; ключи `vars` — имена переменных без скобок.

Переменные шаблона (порядок аргументов `makeText(...)`):

| Переменная | Формат по умолчанию | Значение |
|---|---|---|
| `{lap}` | `%d` | Индекс текущего круга `atom.lapIndex` (как записан в датчике). |
| `{total}` | `%d` | Всего кругов: индекс последнего круга плюс один. |
| `{left}` | `%d` | Сколько кругов осталось: индекс последнего круга минус индекс текущего, не меньше нуля. |

## Примеры

Шаблон «Круг N из M»:

```json
{
  "name": "com.velitask.plagin.official.lapText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Lap": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"Круг {lap} из {total}","vars":{"lap":"%d","total":"%d","left":"%d"}}
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`lapText`) нельзя менять без миграции.
- Имена properties (`Lap`, `font`, `textAlign`, `textTemplate`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Имена переменных шаблона (`lap`, `total`, `left`) входят в формат `vars`; переименование ломает сохранённые форматы.
- Порядок properties влияет в основном на UI; переименование опаснее перестановки.
