# PedalDynamicsTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-PedalDynamicsTextIndicator) | [English](PedalDynamicsTextIndicator-JSON)

## Назначение

Страница описывает persisted-формат индикатора `pedalDynamicsText` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Динамика педалирования Текст JSON](RU-User-JSON-PedalDynamicsTextIndicator).

## Два режима сохранения

- `toJSON(false)` — реальное состояние Mixel: содержит выбранные источник и сенсор, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — состояние шаблона: содержит значения, которые можно переносить между проектами. Свойство сенсора (`PedalDynamics`) в шаблоне сохраняется пустым объектом `{}`: источник и сенсор подбираются при добавлении индикатора в проект.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.pedalDynamicsText",
  "data": {
    "properties": {}
  }
}
```

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `pedalDynamicsText` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма этих `State`-полей зависит от текущего runtime, поэтому они показаны сокращённо. Значения `sourceId.value` и `sensorId.value` — числовые идентификаторы источника и сенсора проекта, ниже указаны для примера.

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
      "textTemplate": {"template":"PCO {pco} мм {phaseStart}°–{phaseEnd}°","vars":{"pco":"%d","phaseStart":"%d","phaseEnd":"%d","peakStart":"%d","peakEnd":"%d"}}
    }
  }
}
```

## Состояние шаблона

В шаблоне вместо размера и положения хранится `maket` (здесь `auto`), а свойство сенсора пустое. Значения свойств совпадают с кодовыми значениями по умолчанию.

```json
{
  "name": "com.velitask.plagin.official.pedalDynamicsText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "PedalDynamics": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":4},
      "textTemplate": {"template":"PCO {pco} мм {phaseStart}°–{phaseEnd}°","vars":{"pco":"%d","phaseStart":"%d","phaseEnd":"%d","peakStart":"%d","peakEnd":"%d"}}
    }
  }
}
```

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `PedalDynamics` | `mDynamics` | `PedalDynamicsAtomProperty` | Выбранный сенсор: динамика педалирования. | Пустой объект в шаблоне; в проекте `sourceId`/`sensorId`. |
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет текста. | `name` = `Dialog`, `style` = `0`, `size` = `48`, цвет белый `255,255,255,255`. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Положение текста внутри слоя. | `4` (CENTER). |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Шаблон строки с переменными. | `PCO {pco} мм {phaseStart}°–{phaseEnd}°`. |

Форматы вложенных значений:

- `font` — плоский объект: `name` (строка), `style` (число: `0` обычный, `1` жирный, `2` курсив), `size` (целое, `1..999`) и `color` (`r`, `g`, `b`, `a`, каждый `0..255`).
- `textAlign` — `{"value": N}`, `N` от `0` до `8` (порядок `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`). Значение вне диапазона трактуется как `CENTER_LEFT`.
- `textTemplate` — `{"template": строка, "vars": {имя: формат}}`; ключи `vars` — имена переменных без скобок.

Переменные шаблона (порядок аргументов `makeText(...)`: pco, phaseStart, phaseEnd, peakStart, peakEnd):

| Переменная | Формат по умолчанию | Значение |
|---|---|---|
| `{pco}` | `%d` | Смещение точки давления на платформе педали (PCO) в миллиметрах, целое число. |
| `{phaseStart}` | `%d` | Угол начала фазы мощности в градусах, целое число. |
| `{phaseEnd}` | `%d` | Угол конца фазы мощности в градусах, целое число. |
| `{peakStart}` | `%d` | Угол начала пика мощности в градусах, целое число. |
| `{peakEnd}` | `%d` | Угол конца пика мощности в градусах, целое число. |

## Примеры

Компактный шаблон, текст прижат вправо и вниз:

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

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`pedalDynamicsText`) нельзя менять без миграции.
- Имена properties (`PedalDynamics`, `font`, `textAlign`, `textTemplate`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Имена переменных шаблона (`pco`, `phaseStart`, `phaseEnd`, `peakStart`, `peakEnd`) входят в формат `vars`; переименование ломает сохранённые форматы.
- Порядок properties влияет в основном на UI; переименование опаснее перестановки.
