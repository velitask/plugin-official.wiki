# FileExtensionIndicator JSON

[Вверх](RU-Developer) | [Код](RU-FileExtensionIndicator) | [English](FileExtensionIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `fileExtension` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Расширение файла JSON](RU-User-JSON-FileExtensionIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: содержит выбранный файловый источник (`sourceId`), текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: содержит `maket` вместо `size` и `positionInParent`; `fileSource` пишется пустым объектом, источник подбирается при загрузке шаблона.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.fileExtension",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `fileExtension` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма `State`-полей зависит от текущего runtime, поэтому для них показана сокращённая структура.

```json
{
  "name": "com.velitask.plagin.official.fileExtension",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "fileSource": {
        "sourceId": { "value": 7 }
      },
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":224,"g":224,"b":224,"a":255}},
      "padding": {"value":12}
    }
  }
}
```

## Состояние шаблона

Шаблон растягивается на весь холст (`preset: fill`) и не фиксирует источник: при применении шаблона `fileSource` привяжется к источнику плеера (см. `PlayerSourceStrategy`). Так используется шаблон `thumbnail-undefined.vttp`.

```json
{
  "name": "com.velitask.plagin.official.fileExtension",
  "data": {
    "maket": { "preset": "fill" },
    "properties": {
      "fileSource": {},
      "font": {"name":"Dialog","style":0,"size":48,"color":{"r":224,"g":224,"b":224,"a":255}},
      "padding": {"value":12}
    }
  }
}
```

Допустим и минимальный файл с одним `maket`, как в поставляемом шаблоне: отсутствующие свойства берут значения по умолчанию.

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `fileSource` | `mSource` | `FileSourceProperty` | Файловый источник, расширение которого рисуется. | Источник плеера, иначе первый подходящий по времени. |
| `font` | `mFont` | `FontColorProperty` | Название, стиль и цвет шрифта; размер подбирается автоматически. | `Dialog`, стиль `0`, цвет `E0E0E0` (`224,224,224`). |
| `padding` | `mPadding` | `IntegerSliderProperty` | Отступ от краёв слоя в процентах от меньшей стороны. | `12`. Диапазон `0..40`. |

Формат состояний:

- `fileSource` в реальном состоянии: `{"sourceId":{"value":<id>}}`; в шаблоне `{}`.
- `font`: плоский объект `name`, `style` (`0` обычный, `1` жирный, `2` курсив), `size` (1..999; в рисовании не участвует) и `color` (`r`, `g`, `b`, `a`). Значение размера 48 по умолчанию записывается всегда, но подгонка перекрывает его.
- `padding`: `{"value":N}`, диапазон `0..40` ограничивает только ввод в панели: при чтении из JSON значение не проверяется, поэтому слишком большой отступ (область под текст исчезает) приведёт к пустому слою.

## Примеры

Крупная надпись со светлым цветом и небольшим отступом:

```json
{
  "name": "com.velitask.plagin.official.fileExtension",
  "data": {
    "maket": { "preset": "fill" },
    "properties": {
      "fileSource": {},
      "font": {"name":"Dialog","style":1,"size":48,"color":{"r":255,"g":255,"b":255,"a":255}},
      "padding": {"value":5}
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов и шаблонов превью.
- `Indicator.getName()` (`fileExtension`) нельзя менять без миграции: на него ссылается поставляемый шаблон `thumbnail-undefined.vttp`.
- Имена properties (`fileSource`, `font`, `padding`) нельзя переименовывать без миграции.
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
