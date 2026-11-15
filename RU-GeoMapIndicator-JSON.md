# GeoMapIndicator JSON

[Вверх](RU-Developer) | [Код](RU-GeoMapIndicator) | [English](GeoMapIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `geoMap` в проекте, Mixel и шаблонах, включая вложенные фигуры карты. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Карта JSON](RU-User-JSON-GeoMapIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: содержит выбранный гео-сенсор (`sourceId`, `sensorId`), текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: содержит шаблонные значения, которые можно переносить между проектами. Для свойства `Geo` источник и сенсор не записываются (объект пустой), среда выполнения подбирает их при добавлении индикатора в проект.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.geoMap",
  "data": {
    "properties": {},
    "figures": []
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `geoMap` |

Внутри `data` рядом лежат два блока: `properties` (свойства самого индикатора, ключ — `getName()` свойства) и `figures` (массив фигур карты). Блок `figures` в `toJSON` записывается всегда — и в проекте, и в шаблоне.

## Реальное состояние микселя

В реальном Mixel рядом с `properties` и `figures` runtime хранит геометрию слоя: размер, позицию и привязку к родителю. Точная форма этих `State`-полей зависит от текущего runtime, поэтому показана сокращённая структура.

```json
{
  "name": "com.velitask.plagin.official.geoMap",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Geo": { "sourceId": { "value": 1 }, "sensorId": { "value": 3 } },
      "visible": { "value": true },
      "fitTrack": { "value": false },
      "geoZoom": { "value": 14 }
    },
    "figures": [
      { "type": "track", "props": { "Geo": { "sourceId": { "value": 1 }, "sensorId": { "value": 3 } } } }
    ]
  }
}
```

Здесь показана только часть свойств; остальные записываются так же, как в полном шаблоне ниже. Значения `sourceId` и `sensorId` — числовые идентификаторы источника и сенсора в проекте; точную форму остальных `State`-полей берите из текущего runtime.

## Состояние шаблона

В шаблоне используется `maket`, а `Geo` остаётся пустым — runtime подберёт подходящий гео-сенсор. Если блок `figures` в шаблоне отсутствует, runtime добавляет фигуры по умолчанию (`track` и `position`). Если блок задан, создаются только перечисленные в нём фигуры; пустой массив означает «без фигур».

```json
{
  "name": "com.velitask.plagin.official.geoMap",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Geo": {},
      "visible": {"value":true},
      "fitTrack": {"value":false},
      "geoZoom": {},
      "transparency": {},
      "border": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{},"style":{"value":0},"dashPattern":{"value":""},"cornerRadius":{}},
      "view3D": {"value":false},
      "tilt": {},
      "rotation": {"value":0},
      "manualBearing": {},
      "minSpeedKmh": {},
      "vehicleAnchor": {"value":0}
    },
    "figures": [
      {
        "type": "track",
        "props": {
          "Geo": {},
          "line": {"lineColor":{"r":200,"g":0,"b":0,"a":255},"thickness":{"value":5},"style":{"value":0},"dashPattern":{"value":""}},
          "passedOnly": {"value":false}
        }
      },
      {
        "type": "position",
        "props": {
          "Geo": {},
          "fillColor": {"r":0,"g":0,"b":200,"a":255},
          "borderColor": {"r":255,"g":255,"b":255,"a":255},
          "size": {}
        }
      }
    ]
  }
}
```

## Свойства

Свойства перечислены в порядке `defineProperties()`. Свойство `MapTilesProperty` (имя `mapTiles`) не является `Property` и в JSON не попадает.

| JSON key | Java property | SDK type | Пользовательский смысл | Default | Диапазон / значения |
|---|---|---|---|---|---|
| `Geo` | `mGeoSensor` | `GeoSensorProperty` | Гео-сенсор («Геолокация»). | Пустой выбор в шаблоне. | `sourceId`, `sensorId` |
| `visible` | `mShowMap` | `VisibleProperty` | Видимость тайлов («Видимость»). | `true` | `true` / `false` |
| `fitTrack` | `mFitTrack` | `FitTrackProperty` | «Уместить трек». | `false` | `true` / `false` |
| `geoZoom` | `mGeoZoom` | `GeoZoomProperty` | «Масштаб карты». | `14` | `8..19` |
| `transparency` | `mMapTransparency` | `TransparencyProperty` | «Прозрачность» тайлов. | `0` | `0..100` |
| `border` | `mBorder` | `BorderProperty` | «Рамка». | белая, 1, сплошная, радиус 0 | см. ниже |
| `view3D` | `mView3D` | `VisibleProperty` | «3D-вид». | `false` | `true` / `false` |
| `tilt` | `mTilt` | `IntegerProperty` | «Угол наклона». | `50` | `0..85` |
| `rotation` | `mRotation` | `EnumArrayProperty<RotationMode>` | «Поворот». | `0` | `0` `NORTH_UP`, `1` `HEADING_UP`, `2` `MANUAL` |
| `manualBearing` | `mManualBearing` | `IntegerProperty` | «Ручной азимут». | `0` | `0..359` |
| `minSpeedKmh` | `mMinSpeedKmh` | `IntegerProperty` | «Мин. скорость для поворота (км/ч)». | `2` | `0..50` |
| `vehicleAnchor` | `mVehicleAnchor` | `EnumArrayProperty<VehicleAnchor>` | «Положение носителя». | `0` | `0` `CENTER`, `1` `BOTTOM_THIRD` |

Формат состояний (целочисленное свойство, значение которого ещё не менялось, записывается пустым объектом `{}`: это значение по умолчанию; это касается `geoZoom`, `transparency`, `tilt`, `manualBearing`, `minSpeedKmh`, `border.thickness`, `border.cornerRadius`, а у фигур — `size`, `…Zoom`, `…Delta` и `transparency` подсветки; у `track.line.thickness` и `placeBoundary.line.thickness` значение задано в коде и пишется как `{"value":N}`):

- `VisibleProperty`, `FitTrackProperty` — `{"value": true|false}`.
- `IntegerProperty`, `GeoZoomProperty`, `TransparencyProperty` — `{"value": число}`; диапазон ограничивается только при вводе значения в панели настроек; при чтении JSON значение в диапазон не приводится, поэтому лучше не выходить за границы. Если ключ `value` отсутствует, действует значение по умолчанию.
- `EnumArrayProperty` — `{"value": индекс}`; индекс — порядковый номер константы enum, значение по умолчанию — первая константа.
- `BorderProperty` (составное) — по объекту на каждый дочерний параметр: `lineColor` (`{"r","g","b","a"}`, 0..255), `thickness` (`{"value"}`, `0..50`, по умолчанию `1`), `style` (`{"value"}`, индекс `LineStyle`: `0` сплошная, `1` пунктир, `2` точки, `3` штрих-пунктир, `4` штрих-пунктир-пунктир, `5` длинный пунктир, `6` короткий пунктир, `7` свой), `dashPattern` (`{"value": "строка"}`; паттерн вида `"12,6"`, значимый для стиля `7`), `cornerRadius` (`{"value"}`, `0..500`, по умолчанию `0`).
- `Geo` — `{"sourceId": {"value": N}, "sensorId": {"value": N}}` в проекте, `{}` в шаблоне.

Зависимости при загрузке: `fitTrack = true` блокирует `geoZoom`, `view3D = false` блокирует `tilt`, `rotation` открывает `manualBearing` (режим `2`) или `minSpeedKmh` (режим `1`). Блокировка влияет только на панель настроек; значения всё равно сохраняются и читаются.

## Фигуры

Каждая фигура — объект `{"type": <имя>, "props": {...}}`, где `props` содержит свойства фигуры по их `getName()`. Неизвестный `type` при загрузке молча пропускается; свойства, отсутствующие в `props`, сохраняют значения по умолчанию. Порядок элементов массива — порядок рисования (первая фигура рисуется самой нижней). `GeoMapIndicator` поддерживает четыре типа, по умолчанию создаются `track` и `position`.

| `type` | Класс | Пользовательское название | По умолчанию |
|---|---|---|---|
| `track` | [GeoTrackFigure](RU-GeoTrackFigure) | Трек | да |
| `position` | [GeoPositionFigure](RU-GeoPositionFigure) | Маркер позиции | да |
| `placeBoundary` | [GeoPlaceBoundaryFigure](RU-GeoPlaceBoundaryFigure) | Границы населённых пунктов | нет |
| `placeLabels` | [GeoPlaceLabelsFigure](RU-GeoPlaceLabelsFigure) | Надписи населённых пунктов | нет |

### track

| JSON key | SDK type | Смысл | Default | Диапазон |
|---|---|---|---|---|
| `Geo` | `GeoSensorProperty` | Гео-сенсор фигуры. | пусто | — |
| `line` | `LineProperty` | «Линия»: `lineColor`, `thickness`, `style`, `dashPattern`. | цвет (200, 0, 0, 255), толщина 5, сплошная | толщина `1..30` |
| `passedOnly` | `VisibleProperty` | «Только пройденный путь». | `false` | `true` / `false` |

### position

| JSON key | SDK type | Смысл | Default | Диапазон |
|---|---|---|---|---|
| `Geo` | `GeoSensorProperty` | Гео-сенсор фигуры. | пусто | — |
| `fillColor` | `ColorProperty` | «Цвет заливки». | (0, 0, 200, 255) | `0..255` по каналам |
| `borderColor` | `ColorProperty` | «Цвет обводки». | (255, 255, 255, 255) | `0..255` по каналам |
| `size` | `SizeProperty` | «Размер», диаметр в пикселях. | `30` | `4..100` |

### placeBoundary

Свойства `Geo` у фигуры нет.

| JSON key | SDK type | Смысл | Default | Диапазон |
|---|---|---|---|---|
| `mode` | `EnumArrayProperty<DisplayMode>` | «Режим отображения». | `0` | `0` активный, `1` ближайший, `2` все |
| `line` | `LineProperty` | «Линия» контура. | цвет (180, 80, 0, 255), толщина 2, сплошная | толщина `1..20` |
| `fillColor` | `ColorProperty` | «Цвет заливки». | (255, 160, 60, 60) | `0..255` по каналам |
| `showFill` | `VisibleProperty` | «Показывать заливку». | `false` | `true` / `false` |
| `showHighlight` | `VisibleProperty` | «Подсвечивать текущий». | `true` | `true` / `false` |
| `highlightColor` | `ColorProperty` | «Цвет подсветки». | (255, 210, 70, 255) | `0..255` по каналам |
| `transparency` | `TransparencyProperty` | «Прозрачность» подсветки. | `55` | `0..100` |
| `cityShow` / `cityZoom` | `VisibleProperty` / `SizeProperty` | Города: показывать / с зума. | `true` / `8` | зум `1..19` |
| `townShow` / `townZoom` | то же | Посёлки. | `true` / `10` | зум `1..19` |
| `villageShow` / `villageZoom` | то же | Сёла. | `true` / `12` | зум `1..19` |
| `hamletShow` / `hamletZoom` | то же | Деревни. | `true` / `14` | зум `1..19` |

```json
{
  "type": "placeBoundary",
  "props": {
    "mode": {"value":0},
    "line": {"lineColor":{"r":180,"g":80,"b":0,"a":255},"thickness":{"value":2},"style":{"value":0},"dashPattern":{"value":""}},
    "fillColor": {"r":255,"g":160,"b":60,"a":60},
    "showFill": {"value":false},
    "showHighlight": {"value":true},
    "highlightColor": {"r":255,"g":210,"b":70,"a":255},
    "transparency": {},
    "cityShow": {"value":true},
    "cityZoom": {},
    "townShow": {"value":true},
    "townZoom": {},
    "villageShow": {"value":true},
    "villageZoom": {},
    "hamletShow": {"value":true},
    "hamletZoom": {}
  }
}
```

### placeLabels

Свойства `Geo` у фигуры нет.

| JSON key | SDK type | Смысл | Default | Диапазон |
|---|---|---|---|---|
| `textColor` | `ColorProperty` | «Цвет текста». | (30, 30, 30, 255) | `0..255` по каналам |
| `haloColor` | `ColorProperty` | «Цвет обводки». | (255, 255, 255, 255) | `0..255` по каналам |
| `size` | `SizeProperty` | «Размер» базового шрифта. | `16` | `8..72` |
| `showMarker` | `VisibleProperty` | «Показывать маркер». | `false` | `true` / `false` |
| `cityShow` / `cityZoom` / `cityDelta` | `VisibleProperty` / `SizeProperty` / `SizeProperty` | Города: показывать / с зума / размер в процентах. | `true` / `8` / `100` | зум `1..19`, размер `10..300` |
| `townShow` / `townZoom` / `townDelta` | то же | Посёлки. | `true` / `10` / `85` | то же |
| `villageShow` / `villageZoom` / `villageDelta` | то же | Сёла. | `true` / `12` / `72` | то же |
| `hamletShow` / `hamletZoom` / `hamletDelta` | то же | Деревни. | `true` / `14` / `62` | то же |

```json
{
  "type": "placeLabels",
  "props": {
    "textColor": {"r":30,"g":30,"b":30,"a":255},
    "haloColor": {"r":255,"g":255,"b":255,"a":255},
    "size": {},
    "showMarker": {"value":false},
    "cityShow": {"value":true},
    "cityZoom": {},
    "cityDelta": {},
    "townShow": {"value":true},
    "townZoom": {},
    "townDelta": {},
    "villageShow": {"value":true},
    "villageZoom": {},
    "villageDelta": {},
    "hamletShow": {"value":true},
    "hamletZoom": {},
    "hamletDelta": {}
  }
}
```

## Примеры

Карта, повёрнутая по направлению движения, с 3D-наклоном и положением носителя в нижней трети, плюс подписи городов:

```json
{
  "name": "com.velitask.plagin.official.geoMap",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Geo": {},
      "visible": {"value":true},
      "fitTrack": {"value":false},
      "geoZoom": {"value":15},
      "transparency": {},
      "border": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{},"style":{"value":0},"dashPattern":{"value":""},"cornerRadius":{"value":16}},
      "view3D": {"value":true},
      "tilt": {"value":60},
      "rotation": {"value":1},
      "manualBearing": {},
      "minSpeedKmh": {"value":5},
      "vehicleAnchor": {"value":1}
    },
    "figures": [
      { "type": "track", "props": { "passedOnly": {"value":true} } },
      { "type": "position", "props": { "size": {"value":24} } },
      { "type": "placeLabels", "props": { "villageShow": {"value":false}, "hamletShow": {"value":false} } }
    ]
  }
}
```

Фигурам достаточно перечислить только изменяемые свойства: остальные примут значения по умолчанию.

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`geoMap`) нельзя менять без миграции.
- Имена properties индикатора (`Geo`, `visible`, `fitTrack`, `geoZoom`, `transparency`, `border`, `view3D`, `tilt`, `rotation`, `manualBearing`, `minSpeedKmh`, `vehicleAnchor`) нельзя переименовывать без миграции.
- Имена фигур (`track`, `position`, `placeBoundary`, `placeLabels`) и имена их properties — такая же часть формата: загрузка идёт по именам, а неизвестные `type` пропускаются.
- Индексы enum (`rotation`, `vehicleAnchor`, `mode`) хранятся порядковыми номерами: порядок констант `RotationMode`, `VehicleAnchor`, `DisplayMode` менять нельзя.
- Порядок properties влияет в основном на UI; переименование опаснее перестановки.
