# SlopeChartIndicator JSON

[Вверх](RU-Developer) | [Код](RU-SlopeChartIndicator) | [English](SlopeChartIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `slopeChart` («Высота График») в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Высота График JSON](RU-User-JSON-SlopeChartIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: содержит выбранный source/sensor, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: содержит только значения, которые можно переносить между проектами. Для `Slope` source и sensor не записываются, объект остаётся пустым `{}`; при добавлении индикатора из шаблона runtime подбирает сенсор автоматически (`SensorProperty.applyDefaultSource`).

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.slopeChart",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `slopeChart` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` runtime хранит геометрию слоя: размер, позицию и привязку к родителю. Точная форма этих `State`-полей зависит от текущего runtime, поэтому они показаны сокращённо.

```json
{
  "name": "com.velitask.plagin.official.slopeChart",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Slope": {
        "sourceId": { "value": 1 },
        "sensorId": { "value": 2 }
      },
      "geoZoom": { "value": 14 },
      "EleChartScale": { "value": 10 },
      "line": {
        "lineColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
        "thickness": { "value": 1 },
        "style": { "value": 0 },
        "dashPattern": { "value": "" }
      },
      "fillPlain": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "fillUp": { "r": 255, "g": 0, "b": 0, "a": 255 },
      "fillDown": { "r": 0, "g": 255, "b": 0, "a": 255 },
      "fillTransparency": { "value": 30 }
    }
  }
}
```

Значения `sourceId` и `sensorId` — идентификаторы из конкретного проекта.

## Состояние шаблона

В шаблоне используется `maket`, а `Slope` остаётся пустым. Целочисленные свойства, значение которых не менялось, записываются как `{}`: ключ `value` отсутствует, потому что состояние свойства не задано и при чтении используется значение по умолчанию из кода (см. таблицу ниже). Это реальный вывод `toJSON(true)` свежесозданного индикатора.

```json
{
  "name": "com.velitask.plagin.official.slopeChart",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Slope": {},
      "geoZoom": {},
      "EleChartScale": {},
      "line": {
        "lineColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
        "thickness": {},
        "style": { "value": 0 },
        "dashPattern": { "value": "" }
      },
      "fillPlain": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "fillUp": { "r": 255, "g": 0, "b": 0, "a": 255 },
      "fillDown": { "r": 0, "g": 255, "b": 0, "a": 255 },
      "fillTransparency": {}
    }
  }
}
```

Индикатор не объявляет фигур.

## Свойства

Порядок строк совпадает с `defineProperties()`.

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Slope` | `mSlope` | `SlopeAtomProperty` | Датчик уклона («Уклон»). | Пустой выбор: `{}` в шаблоне. |
| `geoZoom` | `mGeoZoom` | `GeoZoomProperty` | Горизонтальный масштаб («Масштаб карты»). | `14`, диапазон `8..19`. |
| `EleChartScale` | `mEleChartScale` | `IntegerProperty` | Вертикальное преувеличение («Масштаб высоты»). | `10`, диапазон `1..50`. |
| `line` | `mLine` | `LineProperty` | Линия профиля («Линия»). | Белая, толщина `1` (диапазон `0..50`), стиль `0` (сплошная). |
| `fillPlain` | `mFillPlain` | `ColorProperty` | Заливка равнины («Цвет заливки равнины»). | `255, 255, 255, 255`. |
| `fillUp` | `mFillUp` | `ColorProperty` | Заливка подъёма («Цвет заливки подъёма»). | `255, 0, 0, 255`. |
| `fillDown` | `mFillDown` | `ColorProperty` | Заливка спуска («Цвет заливки спуска»). | `0, 255, 0, 255`. |
| `fillTransparency` | `mFillTransparency` | `IntegerProperty` | Альфа-канал заливок («Прозрачность заливки»). | `30`, диапазон `0..255`. |

Форматы состояний:

- Цвет — плоский объект `r`, `g`, `b`, `a` (`0..255`).
- Целое — `{ "value": число }`; значения вне диапазона при чтении через `set` ограничиваются диапазоном, при загрузке из JSON напрямую диапазон не проверяется, поэтому лучше не выходить за границы.
- `line` — составное свойство из дочерних `lineColor`, `thickness`, `style`, `dashPattern`. `style` хранит индекс `LineStyle`: `0` SOLID, `1` DASH, `2` DOT, `3` DASH_DOT, `4` DASH_DOT_DOT, `5` LONG_DASH, `6` SHORT_DASH, `7` CUSTOM. Индикатор использует из `line` только цвет и толщину.
- Скин `bold` задаёт `line.lineColor` белым и `line.thickness` равным `10`. Свойства `geoZoom`, `EleChartScale`, `fillTransparency` и датчик `Slope` в скины не входят.

## Примеры

Профиль с крупным масштабом, жирной линией и более плотной заливкой:

```json
{
  "name": "com.velitask.plagin.official.slopeChart",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Slope": {},
      "geoZoom": { "value": 15 },
      "EleChartScale": { "value": 5 },
      "line": {
        "lineColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
        "thickness": { "value": 10 },
        "style": { "value": 0 },
        "dashPattern": { "value": "" }
      },
      "fillPlain": { "r": 200, "g": 200, "b": 200, "a": 255 },
      "fillUp": { "r": 255, "g": 80, "b": 0, "a": 255 },
      "fillDown": { "r": 0, "g": 200, "b": 120, "a": 255 },
      "fillTransparency": { "value": 90 }
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`slopeChart`) нельзя менять без миграции.
- Имена properties (`Slope`, `geoZoom`, `EleChartScale`, `line`, `fillPlain`, `fillUp`, `fillDown`, `fillTransparency`) нельзя переименовывать без миграции; регистр важен (`EleChartScale` пишется с заглавной буквы).
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
- Таблица плагина `slope_groups` (см. [SlopeGroupAtom](RU-SlopeGroupAtom)) не входит в JSON индикатора: она вычисляется при импорте источника и принадлежит БД плагина.
