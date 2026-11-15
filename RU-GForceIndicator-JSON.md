# GForceIndicator JSON

[Вверх](RU-Developer) | [Код](RU-GForceIndicator) | [English](GForceIndicator-JSON)

## Назначение

Страница описывает persisted-формат индикатора `gforce` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Перегрузка JSON](RU-User-JSON-GForceIndicator).

## Два режима сохранения

- `toJSON(false)` — реальное состояние Mixel: содержит выбранные источник и сенсор, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — состояние шаблона: содержит значения, которые можно переносить между проектами. Свойство сенсора (`GForce`) в шаблоне сохраняется пустым объектом `{}`: источник и сенсор подбираются при добавлении индикатора в проект.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.gforce",
  "data": {
    "properties": {}
  }
}
```

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `gforce` |

Кроме `properties` в `data` лежат общие поля слоя (видимость, прозрачность, вложенные слои и др.); они не относятся к индикатору и здесь не описываются. Индикатор не объявляет и не сохраняет фигуры.

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма этих `State`-полей зависит от текущего runtime, поэтому они показаны сокращённо. Значения `sourceId.value` и `sensorId.value` — числовые идентификаторы источника и сенсора проекта, ниже указаны для примера.

```json
{
  "name": "com.velitask.plagin.official.gforce",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "GForce": {"sourceId":{"value":1},"sensorId":{"value":4}},
      "measurement": {"system":{"value":0},"format":{"value":0},"acceleration":{"value":0}},
      "scale": {"value":1},
      "direction": {"value":0},
      "trailSec": {"value":2},
      "pause": {"value":0},
      "showPeak": {"value":false},
      "fractionDigits": {"value":2},
      "background": {"color":{"r":0,"g":0,"b":0,"a":255},"transparency":{}},
      "rings": {"color":{"r":167,"g":171,"b":179,"a":255},"transparency":{}},
      "point": {"r":74,"g":144,"b":226,"a":255},
      "trail": {"r":74,"g":144,"b":226,"a":255},
      "peak": {"r":245,"g":194,"b":66,"a":255},
      "font": {"name":"Dialog","style":0,"size":30,"color":{"r":230,"g":231,"b":234,"a":255}}
    }
  }
}
```

## Состояние шаблона

В шаблоне вместо размера и положения хранится `maket` (здесь `auto`), а свойство сенсора пустое. Значения свойств совпадают с кодовыми значениями по умолчанию. Незаданная прозрачность `transparency` пишется пустым объектом `{}` и при чтении даёт значение по умолчанию (65 для `background`, 55 для `rings`).

```json
{
  "name": "com.velitask.plagin.official.gforce",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "GForce": {},
      "measurement": {"system":{"value":0},"format":{"value":0},"acceleration":{"value":0}},
      "scale": {"value":1},
      "direction": {"value":0},
      "trailSec": {"value":2},
      "pause": {"value":0},
      "showPeak": {"value":false},
      "fractionDigits": {"value":2},
      "background": {"color":{"r":0,"g":0,"b":0,"a":255},"transparency":{}},
      "rings": {"color":{"r":167,"g":171,"b":179,"a":255},"transparency":{}},
      "point": {"r":74,"g":144,"b":226,"a":255},
      "trail": {"r":74,"g":144,"b":226,"a":255},
      "peak": {"r":245,"g":194,"b":66,"a":255},
      "font": {"name":"Dialog","style":0,"size":30,"color":{"r":230,"g":231,"b":234,"a":255}}
    }
  }
}
```

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `GForce` | `mGForce` | `GForceAtomProperty` | Выбранный сенсор перегрузки. | Пустой объект в шаблоне; в проекте `sourceId`/`sensorId`. |
| `measurement` | `mUnits` | `MeasurementProperty` | Система измерений, формат подписи и единица ускорения. | `system` 0, `format` 0, `acceleration` 0 (`g`). |
| `scale` | `mScale` | `EnumArrayProperty<Scale>` | Предел круга. | `1` (`G1_5`, 1,5 g). |
| `direction` | `mDirection` | `EnumArrayProperty<Direction>` | Направление точки. | `0` (`FELT`, ощущаемая сила). |
| `trailSec` | `mTrailSec` | `IntegerSliderProperty` | Длина следа, секунды. | `2`, диапазон `0..10`. |
| `pause` | `mPause` | `EnumArrayProperty<GForcePause>` | Поведение в паузе записи. | `0` (`CENTER`). |
| `showPeak` | `mShowPeak` | `BooleanProperty` | Показывать метку пика. | `false`. |
| `fractionDigits` | `mFractionDigits` | `IntegerSliderProperty` | Знаков после запятой в подписях. | `2`, диапазон `0..3`. |
| `background` | `mBackground` | `TransparentColorProperty` | Цвет круга и его прозрачность. | Цвет `0, 0, 0, 255`, прозрачность 65. |
| `rings` | `mRings` | `TransparentColorProperty` | Цвет колец, осей и подписей и прозрачность линий. | Цвет `167, 171, 179, 255`, прозрачность 55. |
| `point` | `mPoint` | `ColorProperty` | Цвет точки. | `74, 144, 226, 255`. |
| `trail` | `mTrail` | `ColorProperty` | Цвет следа. | `74, 144, 226, 255`. |
| `peak` | `mPeak` | `ColorProperty` | Цвет метки пика. | `245, 194, 66, 255`. |
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет подписей. | `name` = `Dialog`, `style` = `0`, `size` = `30`, цвет `230,231,234,255`. |

Форматы вложенных значений:

- `scale`, `direction`, `pause` — `{"value": N}`, где `N` — порядковый номер (ordinal) константы enum: `Scale` — `0` `G1` (1 g), `1` `G1_5` (1,5 g), `2` `G2` (2 g), `3` `G3` (3 g); `Direction` — `0` `FELT`, `1` `ACCELERATION`; `GForcePause` — `0` `CENTER`, `1` `LAST` (см. [GForcePause](RU-GForcePause)). Начальный индекс списка у `scale` и `pause` — тот, что показан выше; `direction` не задаёт начальное значение и берёт индекс `0`.
- `trailSec`, `fractionDigits` — `{"value": N}`; диапазон `setRange` ограничивает значение только при вводе в панели настроек; при чтении JSON значение в диапазон не приводится, поэтому лучше не выходить за границы.
- `showPeak` — `{"value": true|false}`.
- `background`, `rings` — составное свойство: вложенные `color` (объект `r`, `g`, `b`, `a`) и `transparency` (`{"value": 0..100}`; 0 — непрозрачно, 100 — полностью прозрачно). Непрозрачность при рисовании: `(100 - transparency) / 100`; к `color.a` она применяется множителем.
- `point`, `trail`, `peak` — плоский объект `r`, `g`, `b`, `a`, каждый `0..255` (без вложенного `color`).
- `font` — плоский объект: `name` (строка), `style` (число: `0` обычный, `1` жирный, `2` курсив), `size` (целое, `1..999`) и `color` (`r`, `g`, `b`, `a`, каждый `0..255`).
- `measurement` — составное свойство без ключа `unit`. Дочерние ключи по порядку: `system`, `format`, `acceleration`.

| Ключ | Тип | Значения |
|---|---|---|
| `system` | `{"value": int}` | `0` из глобальных настроек, `1` метрическая, `2` имперская, `3` морская, `4` смешанная |
| `format` | `{"value": int}` | `0` полный, `1` обычный, `2` короткий, `3` символ |
| `acceleration` | `{"value": int}` | порядковый номер `AccelerationSystem`: `0` — `G` (g), `1` — `MPS2` (м/с²) |

  Пока `system` равен `0`, `acceleration` не используется: единица берётся из общих настроек приложения. Выбор `system` от 1 до 3 подставляет единицу по умолчанию (`G`); если сохранённая единица отличается от неё, система автоматически переключается на «смешанную» (`4`).

Индикатор не использует шаблон текста и скины.

## Примеры

Предел 3 g, режим «Ускорение», след 5 секунд, метка пика, без дробной части, жёлтая точка:

```json
{
  "name": "com.velitask.plagin.official.gforce",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "GForce": {},
      "measurement": {"system":{"value":0},"format":{"value":0},"acceleration":{"value":0}},
      "scale": {"value":3},
      "direction": {"value":1},
      "trailSec": {"value":5},
      "pause": {"value":1},
      "showPeak": {"value":true},
      "fractionDigits": {"value":0},
      "background": {"color":{"r":0,"g":0,"b":0,"a":255},"transparency":{"value":40}},
      "rings": {"color":{"r":167,"g":171,"b":179,"a":255},"transparency":{}},
      "point": {"r":255,"g":214,"b":10,"a":255},
      "trail": {"r":74,"g":144,"b":226,"a":255},
      "peak": {"r":245,"g":194,"b":66,"a":255},
      "font": {"name":"Dialog","style":0,"size":30,"color":{"r":230,"g":231,"b":234,"a":255}}
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`gforce`) нельзя менять без миграции.
- Имена properties (`GForce`, `measurement`, `scale`, `direction`, `trailSec`, `pause`, `showPeak`, `fractionDigits`, `background`, `rings`, `point`, `trail`, `peak`, `font`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Порядок констант `Scale`, `Direction` и `GForcePause` определяет сохранённые индексы: переставлять или вставлять константы в середину нельзя без миграции.
- Порядок properties влияет в основном на UI; переименование опаснее перестановки.
