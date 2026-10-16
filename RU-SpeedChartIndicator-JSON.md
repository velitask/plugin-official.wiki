# SpeedChartIndicator JSON

[Вверх](RU-Developer) | [Код](RU-SpeedChartIndicator) | [English](SpeedChartIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `speedChart` («Скорость График») в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Скорость График JSON](RU-User-JSON-SpeedChartIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: содержит выбранный source/sensor, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: содержит только значения, которые можно переносить между проектами. Для `Distance` source и sensor не записываются, объект остаётся пустым `{}`; при добавлении индикатора из шаблона runtime подбирает сенсор автоматически.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.speedChart",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `speedChart` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` runtime хранит геометрию слоя: размер, позицию и привязку к родителю. Точная форма этих `State`-полей зависит от текущего runtime, поэтому они показаны сокращённо.

```json
{
  "name": "com.velitask.plagin.official.speedChart",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Distance": {
        "sourceId": { "value": 1 },
        "sensorId": { "value": 3 }
      },
      "geoZoom": { "value": 14 },
      "SpeedScale": { "value": 1 },
      "line": {
        "lineColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
        "thickness": { "value": 1 },
        "style": { "value": 0 },
        "dashPattern": { "value": "" }
      },
      "fillColorLow": { "r": 0, "g": 200, "b": 0, "a": 60 },
      "fillColorHigh": { "r": 200, "g": 0, "b": 0, "a": 60 },
      "avgColor": { "r": 255, "g": 255, "b": 0, "a": 180 }
    }
  }
}
```

Значения `sourceId` и `sensorId` — идентификаторы из конкретного проекта.

## Состояние шаблона

В шаблоне используется `maket`, а `Distance` остаётся пустым. Целочисленные свойства, значение которых не менялось, записываются как `{}`: состояние не задано, и при чтении используется значение по умолчанию из кода (см. таблицу ниже). Это реальный вывод `toJSON(true)` свежесозданного индикатора.

```json
{
  "name": "com.velitask.plagin.official.speedChart",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Distance": {},
      "geoZoom": {},
      "SpeedScale": {},
      "line": {
        "lineColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
        "thickness": {},
        "style": { "value": 0 },
        "dashPattern": { "value": "" }
      },
      "fillColorLow": { "r": 0, "g": 200, "b": 0, "a": 60 },
      "fillColorHigh": { "r": 200, "g": 0, "b": 0, "a": 60 },
      "avgColor": { "r": 255, "g": 255, "b": 0, "a": 180 }
    }
  }
}
```

Индикатор не объявляет фигур.

## Свойства

Порядок строк совпадает с `defineProperties()`.

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Distance` | `mDistance` | `DistanceSensorProperty` | Датчик дистанции и скорости («Дистанция»). | Пустой выбор: `{}` в шаблоне. |
| `geoZoom` | `mGeoZoom` | `GeoZoomProperty` | Горизонтальный масштаб («Масштаб карты»). | `14`, диапазон `8..19`. |
| `SpeedScale` | `mSpeedScale` | `IntegerProperty` | Вертикальный масштаб скорости («Масштаб скорости»). | `1`, диапазон `1..20`. |
| `line` | `mLine` | `LineProperty` | Линия графика («Линия»). | Белая, толщина `1` (диапазон `0..50`), стиль `0` (сплошная). |
| `fillColorLow` | `mFillColorLow` | `ColorProperty` | Заливка при малой скорости («Заливка (мин)»). | `0, 200, 0, 60`. |
| `fillColorHigh` | `mFillColorHigh` | `ColorProperty` | Заливка при максимальной скорости окна («Заливка (макс)»). | `200, 0, 0, 60`. |
| `avgColor` | `mAvgColor` | `ColorProperty` | Линия средней скорости («Цвет средней скорости»). | `255, 255, 0, 180`. |

Форматы состояний:

- Цвет — плоский объект `r`, `g`, `b`, `a` (`0..255`); здесь альфа-канал значим для всех трёх цветов, `fillColorLow` и `fillColorHigh` смешиваются в том числе по альфе.
- Целое — `{ "value": число }`.
- `line` — составное свойство из дочерних `lineColor`, `thickness`, `style`, `dashPattern`; `style` хранит индекс `LineStyle` (`0` сплошная … `7` свой). Индикатор использует только цвет и толщину.
- Скин `neon` («Неоновый зелёный») задаёт `line.lineColor` = `0, 255, 100`, `line.thickness` = `4`, `fillColorLow` = `0, 100, 0, 40`, `fillColorHigh` = `0, 255, 0, 80`, `avgColor` = `0, 200, 200, 150`. `Distance`, `geoZoom`, `SpeedScale` в скины не входят.

## Примеры

Крупный масштаб, растянутая по вертикали шкала и неоновые цвета:

```json
{
  "name": "com.velitask.plagin.official.speedChart",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Distance": {},
      "geoZoom": { "value": 13 },
      "SpeedScale": { "value": 2 },
      "line": {
        "lineColor": { "r": 0, "g": 255, "b": 100, "a": 255 },
        "thickness": { "value": 4 },
        "style": { "value": 0 },
        "dashPattern": { "value": "" }
      },
      "fillColorLow": { "r": 0, "g": 100, "b": 0, "a": 40 },
      "fillColorHigh": { "r": 0, "g": 255, "b": 0, "a": 80 },
      "avgColor": { "r": 0, "g": 200, "b": 200, "a": 150 }
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`speedChart`) нельзя менять без миграции.
- Имена properties (`Distance`, `geoZoom`, `SpeedScale`, `line`, `fillColorLow`, `fillColorHigh`, `avgColor`) нельзя переименовывать без миграции; регистр важен (`SpeedScale`, `Distance` с заглавной).
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
