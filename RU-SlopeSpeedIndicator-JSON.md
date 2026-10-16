# SlopeSpeedIndicator JSON

[Вверх](RU-Developer) | [Код](RU-SlopeSpeedIndicator) | [English](SlopeSpeedIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `slopeSpeed` («Уклон и скорость») в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Уклон и скорость JSON](RU-User-JSON-SlopeSpeedIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: содержит выбранные source/sensor, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: содержит только значения, которые можно переносить между проектами. Для `Slope` и `Distance` source и sensor не записываются, объекты остаются пустыми `{}`; при добавлении индикатора из шаблона runtime подбирает сенсоры автоматически.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.slopeSpeed",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `slopeSpeed` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` runtime хранит геометрию слоя: размер, позицию и привязку к родителю. Точная форма этих `State`-полей зависит от текущего runtime, поэтому они показаны сокращённо.

```json
{
  "name": "com.velitask.plagin.official.slopeSpeed",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Slope": {
        "sourceId": { "value": 1 },
        "sensorId": { "value": 2 }
      },
      "Distance": {
        "sourceId": { "value": 1 },
        "sensorId": { "value": 3 }
      },
      "Font": { "name": "Dialog", "style": 0, "size": 48 },
      "slopeColorUp": { "r": 220, "g": 80, "b": 80, "a": 255 },
      "slopeColorDown": { "r": 80, "g": 220, "b": 80, "a": 255 },
      "slopeColorPlain": { "r": 128, "g": 128, "b": 128, "a": 255 },
      "speedColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "TextAlign": { "value": 4 }
    }
  }
}
```

Значения `sourceId` и `sensorId` — идентификаторы из конкретного проекта.

## Состояние шаблона

В шаблоне используется `maket`, а оба датчика остаются пустыми. Это реальный вывод `toJSON(true)` свежесозданного индикатора.

```json
{
  "name": "com.velitask.plagin.official.slopeSpeed",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Slope": {},
      "Distance": {},
      "Font": { "name": "Dialog", "style": 0, "size": 48 },
      "slopeColorUp": { "r": 220, "g": 80, "b": 80, "a": 255 },
      "slopeColorDown": { "r": 80, "g": 220, "b": 80, "a": 255 },
      "slopeColorPlain": { "r": 128, "g": 128, "b": 128, "a": 255 },
      "speedColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "TextAlign": { "value": 4 }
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
| `Distance` | `mDistance` | `DistanceSensorProperty` | Датчик дистанции и скорости («Дистанция»). | Пустой выбор: `{}` в шаблоне. |
| `Font` | `mFont` | `FontProperty` | Шрифт обеих строк («Шрифт»). | `Dialog`, стиль `0`, размер `48`. |
| `slopeColorUp` | `mSlopeColorUp` | `ColorProperty` | Цвет уклона на подъёме («Цвет уклона (подъём)»). | `220, 80, 80, 255`. |
| `slopeColorDown` | `mSlopeColorDown` | `ColorProperty` | Цвет уклона на спуске («Цвет уклона (спуск)»). | `80, 220, 80, 255`. |
| `slopeColorPlain` | `mSlopeColorPlain` | `ColorProperty` | Цвет уклона на равнине («Цвет уклона (равнина)»). | `128, 128, 128, 255`. |
| `speedColor` | `mSpeedColor` | `ColorProperty` | Цвет скорости («Цвет скорости»). | `255, 255, 255, 255`. |
| `TextAlign` | `mTextAlign` | `TextAlignProperty` | Выравнивание строк («Выравнивание текста»). | `4` (по центру), диапазон `0..8`. |

Форматы состояний:

- `Font` — плоский объект `name`, `style` (`0` обычный, `1` жирный, `2` курсив), `size` (`1..999`). В отличие от `FontColorProperty`, вложенного `color` нет: цвета строк заданы отдельными свойствами.
- Цвет — плоский объект `r`, `g`, `b`, `a` (`0..255`).
- `TextAlign` — `{ "value": 0..8 }`, как в других индикаторах (`4` по центру).
- Имена `Font` и `TextAlign` написаны с заглавной буквы (переопределены в индикаторе) — не путать со стандартными `font` и `textAlign` других индикаторов.
- Скин `neutral` («Нейтральный») делает белыми четыре цвета: `slopeColorUp`, `slopeColorDown`, `slopeColorPlain`, `speedColor`.

## Примеры

Нейтральное оформление, текст в правом верхнем углу слоя:

```json
{
  "name": "com.velitask.plagin.official.slopeSpeed",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Slope": {},
      "Distance": {},
      "Font": { "name": "Dialog", "style": 1, "size": 40 },
      "slopeColorUp": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "slopeColorDown": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "slopeColorPlain": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "speedColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "TextAlign": { "value": 2 }
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`slopeSpeed`) нельзя менять без миграции.
- Имена properties (`Slope`, `Distance`, `Font`, `slopeColorUp`, `slopeColorDown`, `slopeColorPlain`, `speedColor`, `TextAlign`) нельзя переименовывать без миграции; регистр важен.
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
