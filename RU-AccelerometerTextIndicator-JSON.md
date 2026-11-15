# AccelerometerTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-AccelerometerTextIndicator) | [English](AccelerometerTextIndicator-JSON)

## Назначение

Страница описывает persisted-формат индикатора `accelerometerText` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Акселерометр Текст JSON](RU-User-JSON-AccelerometerTextIndicator).

## Два режима сохранения

- `toJSON(false)` — реальное состояние Mixel: содержит выбранные источник и сенсор, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — состояние шаблона: содержит значения, которые можно переносить между проектами. Свойство сенсора (`Accelerometer`) в шаблоне сохраняется пустым объектом `{}`: источник и сенсор подбираются при добавлении индикатора в проект.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.accelerometerText",
  "data": {
    "properties": {}
  }
}
```

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `accelerometerText` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма этих `State`-полей зависит от текущего runtime, поэтому они показаны сокращённо. Значения `sourceId.value` и `sensorId.value` — числовые идентификаторы источника и сенсора проекта, ниже указаны для примера.

```json
{
  "name": "com.velitask.plagin.official.accelerometerText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Accelerometer": {"sourceId":{"value":1},"sensorId":{"value":3}},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "measurement": {"system":{"value":0},"format":{"value":0},"acceleration":{"value":0}},
      "textTemplate": {"template":"{total} {unit}","vars":{"total":"%.2f","x":"%.2f","y":"%.2f","z":"%.2f","unit":"%s"}}
    }
  }
}
```

## Состояние шаблона

В шаблоне вместо размера и положения хранится `maket` (здесь `auto`), а свойство сенсора пустое. Значения свойств совпадают с кодовыми значениями по умолчанию.

```json
{
  "name": "com.velitask.plagin.official.accelerometerText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Accelerometer": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "measurement": {"system":{"value":0},"format":{"value":0},"acceleration":{"value":0}},
      "textTemplate": {"template":"{total} {unit}","vars":{"total":"%.2f","x":"%.2f","y":"%.2f","z":"%.2f","unit":"%s"}}
    }
  }
}
```

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Accelerometer` | `mAccelerometer` | `AccelerometerAtomProperty` | Выбранный сенсор: акселерометр. | Пустой объект в шаблоне; в проекте `sourceId`/`sensorId`. |
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет текста. | `name` = `Dialog`, `style` = `0`, `size` = `48`, цвет белый `255,255,255,255`. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Положение текста внутри слоя. | `4` (CENTER). |
| `measurement` | `mUnits` | `MeasurementProperty` | Система измерений, формат подписи и единица ускорения. | `system` 0, `format` 0, `acceleration` 0 (`g`). |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Шаблон строки с переменными. | `{total} {unit}`. |

Форматы вложенных значений:

- `font` — плоский объект: `name` (строка), `style` (число: `0` обычный, `1` жирный, `2` курсив), `size` (целое, `1..999`) и `color` (`r`, `g`, `b`, `a`, каждый `0..255`).
- `textAlign` — `{"value": N}`, `N` от `0` до `8` (порядок `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`). Значение вне диапазона трактуется как `CENTER_LEFT`.
- `measurement` — составное свойство без ключа `unit`. Дочерние ключи по порядку: `system`, `format`, `acceleration`.

| Ключ | Тип | Значения |
|---|---|---|
| `system` | `{"value": int}` | `0` из глобальных настроек, `1` метрическая, `2` имперская, `3` морская, `4` смешанная |
| `format` | `{"value": int}` | `0` полный, `1` обычный, `2` короткий, `3` символ |
| `acceleration` | `{"value": int}` | порядковый номер `AccelerationSystem`: `0` — `G` (g), `1` — `MPS2` (м/с²) |

  Пока `system` равен `0`, `acceleration` не используется: единица берётся из общих настроек приложения. Выбор `system` от 1 до 3 подставляет единицу по умолчанию (`G`); если сохранённая единица отличается от неё, система автоматически переключается на «смешанную» (`4`).

  Начальное состояние `format` — индекс 0 (полный формат), хотя `getDefault()` свойства возвращает «обычный» (`NORMAL`); так же устроен `SpeedTextIndicator`.
- `textTemplate` — `{"template": строка, "vars": {имя: формат}}`; ключи `vars` — имена переменных без скобок.

Переменные шаблона (порядок аргументов `makeText(...)`: total, x, y, z, unit):

| Переменная | Формат по умолчанию | Что показывает |
|---|---|---|
| `{total}` | `%.2f` | Модуль вектора ускорения в выбранной единице. |
| `{x}` | `%.2f` | Ускорение по оси X в выбранной единице. |
| `{y}` | `%.2f` | Ускорение по оси Y в выбранной единице. |
| `{z}` | `%.2f` | Ускорение по оси Z в выбранной единице. |
| `{unit}` | `%s` | Подпись единицы ускорения (g или м/с²) в выбранном формате. |

## Примеры

Компактный шаблон, жирный красный текст прижат вправо и вниз:

```json
{
  "name": "com.velitask.plagin.official.accelerometerText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Accelerometer": {},
      "font": {"name":"Dialog","style":1,"size":64,"color":{"r":255,"g":80,"b":80,"a":255}},
      "textAlign": {"value":8},
      "measurement": {"system":{"value":0},"format":{"value":0},"acceleration":{"value":0}},
      "textTemplate": {"template":"{total}","vars":{"total":"%.2f","x":"%.2f","y":"%.2f","z":"%.2f","unit":"%s"}}
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`accelerometerText`) нельзя менять без миграции.
- Имена properties (`Accelerometer`, `font`, `textAlign`, `measurement`, `textTemplate`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Имена переменных шаблона (`total`, `x`, `y`, `z`, `unit`) входят в формат `vars`; переименование ломает сохранённые форматы.
- Порядок properties влияет в основном на UI; переименование опаснее перестановки.
