# CompassIndicator JSON

[Вверх](RU-Developer) | [Код](RU-CompassIndicator) | [English](CompassIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `compass` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Компас JSON](RU-User-JSON-CompassIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: содержит выбранный source/sensor, цвета, размер и положение слоя.
- `toJSON(true)` — template state: содержит `maket` вместо `size` и `positionInParent`; для sensor-свойства `Geo` source/sensor не фиксируются (пустой объект).

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.compass",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `compass` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма `State`-полей зависит от текущего runtime, поэтому для них показана сокращённая структура.

```json
{
  "name": "com.velitask.plagin.official.compass",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Geo": {
        "sourceId": { "value": 2 },
        "sensorId": { "value": 4 }
      },
      "bodyColor": {"r":34,"g":51,"b":68,"a":255},
      "ringColor": {"r":255,"g":255,"b":255,"a":255},
      "needleNorthColor": {"r":204,"g":51,"b":51,"a":255},
      "needleSouthColor": {"r":221,"g":221,"b":221,"a":255}
    }
  }
}
```

## Состояние шаблона

В шаблоне используется `maket`, а sensor-свойство остаётся пустым, чтобы runtime подобрал GPS-сенсор при добавлении индикатора в проект.

```json
{
  "name": "com.velitask.plagin.official.compass",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Geo": {},
      "bodyColor": {"r":34,"g":51,"b":68,"a":255},
      "ringColor": {"r":255,"g":255,"b":255,"a":255},
      "needleNorthColor": {"r":204,"g":51,"b":51,"a":255},
      "needleSouthColor": {"r":221,"g":221,"b":221,"a":255}
    }
  }
}
```

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Geo` | `mGeoSensor` | `GeoSensorProperty` | GPS-сенсор («Геолокация»), из которого считается азимут. | Пустой выбор в шаблоне. |
| `bodyColor` | `mBodyColor` | `ColorProperty` | Цвет корпуса. | `223344` (`34,51,68`). |
| `ringColor` | `mRingColor` | `ColorProperty` | Цвет кольца и делений. | Белый. |
| `needleNorthColor` | `mNeedleNorthColor` | `ColorProperty` | Северная часть стрелки. | `CC3333` (`204,51,51`). |
| `needleSouthColor` | `mNeedleSouthColor` | `ColorProperty` | Южная часть стрелки. | `DDDDDD` (`221,221,221`). |

Цвет сохраняется плоским объектом `r`, `g`, `b`, `a` (каждое `0..255`). SVG-свойство `CompassSvg` не входит в `defineProperties()` и в JSON не записывается.

Скины индикатора задают сразу все четыре цвета: `dark` (`1A1A1A`, `CCCCCC`, `FF4444`, `AAAAAA`) и `brass` (`8B6F3A`, `D4A75F`, `6B2B1C`, `E8D9B0`).

## Примеры

Скин «Латунь» в виде template-state:

```json
{
  "name": "com.velitask.plagin.official.compass",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Geo": {},
      "bodyColor": {"r":139,"g":111,"b":58,"a":255},
      "ringColor": {"r":212,"g":167,"b":95,"a":255},
      "needleNorthColor": {"r":107,"g":43,"b":28,"a":255},
      "needleSouthColor": {"r":232,"g":217,"b":176,"a":255}
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`compass`) нельзя менять без миграции.
- Имена properties (`Geo`, `bodyColor`, `ringColor`, `needleNorthColor`, `needleSouthColor`) нельзя переименовывать без миграции.
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
