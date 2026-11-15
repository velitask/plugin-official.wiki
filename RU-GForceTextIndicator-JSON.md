# GForceTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-GForceTextIndicator) | [English](GForceTextIndicator-JSON)

## Назначение

Страница описывает persisted-формат индикатора `gforceText` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Перегрузка Текст JSON](RU-User-JSON-GForceTextIndicator).

## Два режима сохранения

- `toJSON(false)` — реальное состояние Mixel: содержит выбранные источник и сенсор, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — состояние шаблона: содержит значения, которые можно переносить между проектами. Свойство сенсора (`GForce`) в шаблоне сохраняется пустым объектом `{}`: источник и сенсор подбираются при добавлении индикатора в проект.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.gforceText",
  "data": {
    "properties": {}
  }
}
```

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `gforceText` |

Кроме `properties` в `data` лежат общие поля слоя (видимость, прозрачность, вложенные слои и др.); они не относятся к индикатору и здесь не описываются. Индикатор не объявляет и не сохраняет фигуры.

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма этих `State`-полей зависит от текущего runtime, поэтому они показаны сокращённо. Значения `sourceId.value` и `sensorId.value` — числовые идентификаторы источника и сенсора проекта, ниже указаны для примера.

```json
{
  "name": "com.velitask.plagin.official.gforceText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "GForce": {"sourceId":{"value":1},"sensorId":{"value":4}},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "measurement": {"system":{"value":0},"format":{"value":0},"acceleration":{"value":0}},
      "textTemplate": {"template":"{total} {unit}","vars":{"total":"%.2f","longitudinal":"%.2f","lateral":"%.2f","peak":"%.2f","unit":"%s"}},
      "pause": {"value":0}
    }
  }
}
```

## Состояние шаблона

В шаблоне вместо размера и положения хранится `maket` (здесь `auto`), а свойство сенсора пустое. Значения свойств совпадают с кодовыми значениями по умолчанию.

```json
{
  "name": "com.velitask.plagin.official.gforceText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "GForce": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "measurement": {"system":{"value":0},"format":{"value":0},"acceleration":{"value":0}},
      "textTemplate": {"template":"{total} {unit}","vars":{"total":"%.2f","longitudinal":"%.2f","lateral":"%.2f","peak":"%.2f","unit":"%s"}},
      "pause": {"value":0}
    }
  }
}
```

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `GForce` | `mGForce` | `GForceAtomProperty` | Выбранный сенсор перегрузки. | Пустой объект в шаблоне; в проекте `sourceId`/`sensorId`. |
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет текста. | `name` = `Dialog`, `style` = `0`, `size` = `48`, цвет белый `255,255,255,255`. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Положение текста внутри слоя. | `4` (CENTER). |
| `measurement` | `mUnits` | `MeasurementProperty` | Система измерений, формат подписи и единица ускорения. | `system` 0, `format` 0, `acceleration` 0 (`g`). |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Шаблон строки с переменными. | `{total} {unit}`. |
| `pause` | `mPause` | `EnumArrayProperty<GForcePause>` | Поведение в паузе записи. | `0` (`CENTER`). |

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
- `textTemplate` — `{"template": строка, "vars": {имя: формат}}`; ключи `vars` — имена переменных без скобок.
- `pause` — `{"value": N}`, `N` — порядковый номер константы `GForcePause`: `0` `CENTER` (вместо текста выводится `—`), `1` `LAST` (значения перед паузой). См. [GForcePause](RU-GForcePause).

Переменные шаблона (порядок аргументов `makeText(...)`: total, longitudinal, lateral, peak, unit):

| Переменная | Формат по умолчанию | Что показывает |
|---|---|---|
| `{total}` | `%.2f` | Полная перегрузка (модуль по продольной, поперечной и вертикальной составляющим) в выбранной единице. |
| `{longitudinal}` | `%.2f` | Продольная составляющая в выбранной единице; может быть отрицательной. |
| `{lateral}` | `%.2f` | Поперечная составляющая в выбранной единице; может быть отрицательной. |
| `{peak}` | `%.2f` | Наибольшая перегрузка по продольной и поперечной составляющим с начала записи до текущего кадра, в выбранной единице. |
| `{unit}` | `%s` | Подпись единицы ускорения (g или м/с²) в выбранном формате. |

Скин `compact` — единственный: заменяет `template` на `{total}`, `vars` остаются прежними.

## Примеры

Компактный шаблон с составляющими и пиком, жирный красный текст прижат вправо и вниз:

```json
{
  "name": "com.velitask.plagin.official.gforceText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "GForce": {},
      "font": {"name":"Dialog","style":1,"size":40,"color":{"r":255,"g":80,"b":80,"a":255}},
      "textAlign": {"value":8},
      "measurement": {"system":{"value":0},"format":{"value":0},"acceleration":{"value":0}},
      "textTemplate": {"template":"{total} {unit} ({longitudinal} / {lateral}), max {peak}","vars":{"total":"%.2f","longitudinal":"%.1f","lateral":"%.1f","peak":"%.1f","unit":"%s"}},
      "pause": {"value":1}
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`gforceText`) нельзя менять без миграции.
- Имена properties (`GForce`, `font`, `textAlign`, `measurement`, `textTemplate`, `pause`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Имена переменных шаблона (`total`, `longitudinal`, `lateral`, `peak`, `unit`) входят в формат `vars`; переименование ломает сохранённые форматы.
- Порядок констант `GForcePause` определяет сохранённый индекс `pause`: переставлять константы нельзя без миграции.
- Порядок properties влияет в основном на UI; переименование опаснее перестановки.
