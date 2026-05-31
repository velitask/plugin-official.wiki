# Карта JSON

[К списку](RU-User-JSON) | [Описание индикатора](RU-User-GeoMapIndicator) | [English](User-JSON-GeoMapIndicator)

## Назначение

Эта страница описывает JSON-шаблон индикатора `geoMap` для ручного редактирования `.vttp`.

## Полный шаблон

```json
{
  "name": "com.velitask.plagin.official.geoMap",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Geo": {},
      "mapTiles": {},
      "visible": {"value":true},
      "fitTrack": {"value":true},
      "geoZoom": {"value":15},
      "transparency": {"value":0},
      "border": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""},"cornerRadius":{"value":0}},
      "view3D": {"value":false},
      "tilt": {"value":50},
      "rotation": {"value":0},
      "manualBearing": {"value":0},
      "minSpeedKmh": {"value":2},
      "vehicleAnchor": {"value":0}
    },
    "figures": [
      {"name":"placeBoundary","properties":{"mode":{"value":0},"line":{"lineColor":{"r":180,"g":80,"b":0,"a":255},"thickness":{"value":2},"style":{"value":0},"dashPattern":{"value":""}},"fillColor":{"r":255,"g":160,"b":60,"a":60},"showFill":{"value":false},"showHighlight":{"value":true},"highlightColor":{"r":255,"g":210,"b":70,"a":255},"transparency":{"value":55},"cityShow":{"value":true},"cityZoom":{"value":8},"townShow":{"value":true},"townZoom":{"value":10},"villageShow":{"value":true},"villageZoom":{"value":12},"hamletShow":{"value":true},"hamletZoom":{"value":14}}},
      {"name":"track","properties":{"Geo":{},"line":{"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""}}}},
      {"name":"position","properties":{"Geo":{},"fillColor":{"r":0,"g":0,"b":200,"a":255},"borderColor":{"r":255,"g":255,"b":255,"a":255},"size":{"value":30}}},
      {"name":"placeLabels","properties":{"textColor":{"r":30,"g":30,"b":30,"a":255},"haloColor":{"r":255,"g":255,"b":255,"a":255},"size":{"value":16},"showMarker":{"value":false},"cityShow":{"value":true},"cityZoom":{"value":8},"cityDelta":{"value":100},"townShow":{"value":true},"townZoom":{"value":10},"townDelta":{"value":85},"villageShow":{"value":true},"villageZoom":{"value":12},"villageDelta":{"value":72},"hamletShow":{"value":true},"hamletZoom":{"value":14},"hamletDelta":{"value":62}}}
    ]
  }
}
```

## Настройки

### Geo

Выбирает GPS-датчик.

```json
{
  "Geo": {}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| sourceId | id источника в проекте | В реальном Mixel выбирает источник данных. В шаблоне может отсутствовать. |
| sensorId | id сенсора в источнике | В реальном Mixel выбирает конкретный сенсор. В шаблоне может отсутствовать. |

### mapTiles

Определяет источник и кэш тайлов карты.

```json
{
  "mapTiles": {}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### visible

Включает или скрывает фоновую карту.

```json
{
  "visible": {"value":true}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value | `true`, `false` | Показывать фоновую карту. |

### fitTrack

Автоматически подбирает масштаб так, чтобы трек помещался в слой.

```json
{
  "fitTrack": {"value":true}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value | `true`, `false` | При `true` масштаб подбирается автоматически, ручной `geoZoom` игнорируется. |

При `true` поворот, 3D-вид и положение носителя не применяются.

### geoZoom

Задаёт масштаб карты, если автоподбор выключен.

```json
{
  "geoZoom": {"value":15}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value | число из допустимого диапазона настройки | Значение масштаба. |

### transparency

Делает фоновую карту прозрачнее.

```json
{
  "transparency": {"value":0}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value | `0..100` | Прозрачность тайлов: `0` непрозрачно, `100` полностью прозрачно. |

### border

Рамка слоя: цвет, толщина, стиль и скругление углов.

```json
{
  "border": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""},"cornerRadius":{"value":0}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| lineColor | объект цвета | Цвет рамки. |
| thickness | `0..50` | Толщина рамки; `0` скрывает рамку. |
| style | `0`, `1`, … | Стиль линии. |
| dashPattern | строка | Шаблон пунктира. |
| cornerRadius | `0..500` | Скругление углов; `0` — прямые углы. |

#### lineColor

```json
{
  "lineColor": {"r":255,"g":255,"b":255,"a":255}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| `r` | `0..255` | Красный канал. |
| `g` | `0..255` | Зелёный канал. |
| `b` | `0..255` | Синий канал. |
| `a` | `0..255` | Прозрачность: `0` полностью прозрачно, `255` непрозрачно. |

### view3D

Включает объёмный наклонённый вид карты.

```json
{
  "view3D": {"value":false}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value | `true`, `false` | Включить 3D-вид. |

### tilt

Сила наклона камеры в 3D-виде. Работает только при `view3D: true`.

```json
{
  "tilt": {"value":50}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value | `0..80` | Угол наклона в градусах. |

### rotation

Как ориентирована карта.

```json
{
  "rotation": {"value":0}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value | `0`, `1`, `2` | Индекс режима поворота. |

| Значение | Режим |
|---|---|
| `0` | Север сверху. |
| `1` | По направлению движения. |
| `2` | Вручную. |

### manualBearing

Фиксированный азимут карты. Применяется в режиме `rotation: 2` (вручную).

```json
{
  "manualBearing": {"value":0}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value | `0..359` | Угол поворота карты в градусах. |

### minSpeedKmh

Минимальная скорость для разворота карты по курсу. Применяется в режиме `rotation: 1` (по направлению движения).

```json
{
  "minSpeedKmh": {"value":2}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value | `0..50` | Ниже этой скорости (км/ч) карта удерживает прежний курс. |

### vehicleAnchor

Где держать текущую позицию в кадре.

```json
{
  "vehicleAnchor": {"value":0}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value | `0`, `1` | Индекс положения носителя. |

| Значение | Положение |
|---|---|
| `0` | По центру. |
| `1` | В нижней трети кадра. |

### figures

Фигуры карты: контуры населённых пунктов, трек, маркер позиции и надписи. По умолчанию включены все четыре.

```json
{
  "figures": [
    {"name":"placeBoundary","properties":{ ... }},
    {"name":"track","properties":{ ... }},
    {"name":"position","properties":{ ... }},
    {"name":"placeLabels","properties":{ ... }}
  ]
}
```

| Поле | Значения | Что делает |
|---|---|---|
| name | `placeBoundary`, `track`, `position`, `placeLabels` | Выбирает фигуру карты. |
| properties | объект настроек фигуры | Хранит настройки выбранной фигуры. |

#### placeBoundary

Рисует контуры населённых пунктов из OpenStreetMap. Точечные пункты без полигона заменяются кругом-радиусом.

```json
{
  "name":"placeBoundary",
  "properties":{
    "mode":{"value":0},
    "line":{"lineColor":{"r":180,"g":80,"b":0,"a":255},"thickness":{"value":2},"style":{"value":0},"dashPattern":{"value":""}},
    "fillColor":{"r":255,"g":160,"b":60,"a":60},
    "showFill":{"value":false},
    "showHighlight":{"value":true},
    "highlightColor":{"r":255,"g":210,"b":70,"a":255},
    "transparency":{"value":55},
    "cityShow":{"value":true},"cityZoom":{"value":8},
    "townShow":{"value":true},"townZoom":{"value":10},
    "villageShow":{"value":true},"villageZoom":{"value":12},
    "hamletShow":{"value":true},"hamletZoom":{"value":14}
  }
}
```

| Поле | Значения | Что делает |
|---|---|---|
| mode | `0`, `1`, `2` | Режим: `0` только активный, `1` ближайший, `2` все полигоны. |
| line | объект линии | Цвет и толщина контура. |
| fillColor | объект цвета | Цвет заливки контура. |
| showFill | `true`, `false` | Заполнять контур цветом. |
| showHighlight | `true`, `false` | Подсвечивать пункт, в котором вы находитесь. |
| highlightColor | объект цвета | Цвет подсветки текущего пункта. |
| transparency | `0..100` | Прозрачность подсветки. |
| cityShow / townShow / villageShow / hamletShow | `true`, `false` | Показывать контуры городов / посёлков / сёл / деревень. |
| cityZoom / townZoom / villageZoom / hamletZoom | `1..19` | С какого масштаба показывать контуры данного типа. |

#### track

Линия GPS-трека.

```json
{
  "name":"track",
  "properties":{"Geo":{},"line":{"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""}}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| Geo | объект датчика | Источник геоданных трека. |
| line | объект линии | Цвет, толщина и стиль линии трека. |

#### position

Маркер текущей позиции.

```json
{
  "name":"position",
  "properties":{"Geo":{},"fillColor":{"r":0,"g":0,"b":200,"a":255},"borderColor":{"r":255,"g":255,"b":255,"a":255},"size":{"value":30}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| Geo | объект датчика | Источник геоданных позиции. |
| fillColor | объект цвета | Цвет заливки маркера. |
| borderColor | объект цвета | Цвет обводки маркера. |
| size | число | Размер маркера. |

#### placeLabels

Названия населённых пунктов из OpenStreetMap. В 3D-виде дальние названия уменьшаются (эффект глубины).

```json
{
  "name":"placeLabels",
  "properties":{
    "textColor":{"r":30,"g":30,"b":30,"a":255},
    "haloColor":{"r":255,"g":255,"b":255,"a":255},
    "size":{"value":16},
    "showMarker":{"value":false},
    "cityShow":{"value":true},"cityZoom":{"value":8},"cityDelta":{"value":100},
    "townShow":{"value":true},"townZoom":{"value":10},"townDelta":{"value":85},
    "villageShow":{"value":true},"villageZoom":{"value":12},"villageDelta":{"value":72},
    "hamletShow":{"value":true},"hamletZoom":{"value":14},"hamletDelta":{"value":62}
  }
}
```

| Поле | Значения | Что делает |
|---|---|---|
| textColor | объект цвета | Цвет названий. |
| haloColor | объект цвета | Цвет ореола вокруг текста. |
| size | `8..72` | Базовый размер шрифта. |
| showMarker | `true`, `false` | Рисовать точку у названия. |
| cityShow / townShow / villageShow / hamletShow | `true`, `false` | Показывать названия городов / посёлков / сёл / деревень. |
| cityZoom / townZoom / villageZoom / hamletZoom | `1..19` | С какого масштаба показывать названия данного типа. |
| cityDelta / townDelta / villageDelta / hamletDelta | `10..300` | Относительный размер названий данного типа, %. |
