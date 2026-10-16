# SubtitlesIndicator JSON

[Вверх](RU-Developer) | [Код](RU-SubtitlesIndicator) | [English](SubtitlesIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `subtitles` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Субтитры JSON](RU-User-JSON-SubtitlesIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: содержит выбранный source/sensor, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: содержит `maket` вместо `size` и `positionInParent`; для sensor-свойства `Subtitle` source/sensor не фиксируются (пустой объект).

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.subtitles",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `subtitles` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма `State`-полей зависит от текущего runtime, поэтому для них показана сокращённая структура.

```json
{
  "name": "com.velitask.plagin.official.subtitles",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Subtitle": {
        "sourceId": { "value": 5 },
        "sensorId": { "value": 12 }
      },
      "mode": {"value":0},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "highlight": {"r":245,"g":194,"b":66,"a":255},
      "bg": {"color":{"r":0,"g":0,"b":0,"a":255},"transparency":{"value":45}},
      "textAlign": {"value":7},
      "detail": {"value":1}
    }
  }
}
```

## Состояние шаблона

В шаблоне используется `maket`, а sensor-свойство остаётся пустым, чтобы runtime подобрал сенсор субтитров при добавлении индикатора в проект.

```json
{
  "name": "com.velitask.plagin.official.subtitles",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Subtitle": {},
      "mode": {"value":0},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "highlight": {"r":245,"g":194,"b":66,"a":255},
      "bg": {"color":{"r":0,"g":0,"b":0,"a":255},"transparency":{}},
      "textAlign": {"value":7},
      "detail": {"value":1}
    }
  }
}
```

Именно так числовое поле `bg.transparency` записывает рантайм в шаблон. Пустой объект `{}` означает значение по умолчанию 45; чтобы задать своё — `{"value": N}`.

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Subtitle` | `mSensor` | `SubtitleSensorProperty` | Сенсор субтитров. | Пустой выбор в шаблоне. |
| `mode` | `mMode` | `DisplayModeProperty` (`EnumArrayProperty<DisplayMode>`) | Метод отображения реплики. | `0` (`BLOCK`). |
| `font` | `mFont` | `FontColorProperty` | Шрифт и цвет текста. | `Dialog`, стиль `0`, размер 48, белый. |
| `highlight` | `mHighlight` | `ColorProperty` | Цвет подсветки для караоке. | `F5C242` (`245,194,66`). |
| `bg` | `mBackground` | `TransparentColorProperty` | Подложка под текстом. | Чёрный, прозрачность 45. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Выравнивание текста. | `7` (`BOTTOM_CENTER`). Допустимо `0..8`. |
| `detail` | `mDetail` | `DetailLevelProperty` (`EnumArrayProperty<DetailLevel>`) | Детальность. | `1` (`STANDARD`). |

Формат состояний:

- `Subtitle`: `{"sourceId":{"value":<id>},"sensorId":{"value":<id>}}` в реальном состоянии, `{}` в шаблоне.
- `mode`: `{"value":N}`, индексы по порядку `DisplayMode`: `0` `BLOCK`, `1` `REVEAL_WORDS`, `2` `REVEAL_CHARS`, `3` `KARAOKE`. Индекс вне диапазона читается как `0`.
- `detail`: `{"value":N}`, индексы по порядку `DetailLevel`: `0` `COMPACT`, `1` `STANDARD`, `2` `FULL`.
- `font`: плоский объект `name`, `style` (`0` обычный, `1` жирный, `2` курсив), `size` (1..999) и `color`.
- `highlight`: плоский цвет `r`, `g`, `b`, `a`.
- `bg`: составное свойство с дочерними `color` (плоский цвет) и `transparency` (`{"value":0..100}`; видимость подложки `alpha = (100 − transparency) / 100`, цвет — только `r`, `g`, `b`, его `a` не используется).
- `textAlign`: `{"value":0..8}` в порядке `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `CENTER_LEFT`, `CENTER`, `CENTER_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER`, `BOTTOM_RIGHT`.

Если в сохранённом состоянии у числового значения нет ключа `value`, при чтении применяется значение по умолчанию свойства.

## Примеры

Караоке с жёлтой подсветкой и без подложки:

```json
{
  "name": "com.velitask.plagin.official.subtitles",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Subtitle": {},
      "mode": {"value":3},
      "font": {"name":"Dialog","style":1,"size":56,"color":{"r":255,"g":255,"b":255,"a":255}},
      "highlight": {"r":255,"g":214,"b":0,"a":255},
      "bg": {"color":{"r":0,"g":0,"b":0,"a":255},"transparency":{"value":100}},
      "textAlign": {"value":7},
      "detail": {"value":0}
    }
  }
}
```

Здесь `mode.value = 3` включает караоке, `bg.transparency.value = 100` делает подложку полностью прозрачной (она не рисуется), а `detail.value = 0` переводит многострочные реплики в одну строку.

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`subtitles`) нельзя менять без миграции.
- Имена properties (`Subtitle`, `mode`, `font`, `highlight`, `bg`, `textAlign`, `detail`) и дочерних полей `bg` (`color`, `transparency`) нельзя переименовывать без миграции.
- Порядок констант `DisplayMode` и `DetailLevel` определяет сохранённые индексы: переставлять константы нельзя.
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
