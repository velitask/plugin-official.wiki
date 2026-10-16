# LatLonTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-LatLonTextIndicator) | [English](LatLonTextIndicator-JSON)

## Назначение

Страница описывает сохранённый (persisted) формат индикатора `latLonText` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Координаты Текст JSON](RU-User-JSON-LatLonTextIndicator).

## Два режима сохранения

Слой индикатора сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: сенсор записывается как `sourceId` и `sensorId`, у слоя есть `size` и `positionInParent`.
- `toJSON(true)` — состояние шаблона: у сенсора ключи `sourceId` и `sensorId` не пишутся (объект пустой), вместо `size` и `positionInParent` записывается `maket`. При загрузке шаблона для свойства `Geo` автоматически подбирается подходящий геосенсор проекта.

Остальные свойства в обоих режимах записываются одинаково.

## Общая обёртка индикатора

```json
{
  "name": "com.velitask.plagin.official.latLonText",
  "data": {
    "properties": {}
  }
}
```

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `latLonText` |

Кроме `properties` в `data` лежат общие поля слоя (видимость, прозрачность, вложенные слои и др.); они не относятся к индикатору и здесь не описываются.

## Реальное состояние микселя

Форма `size` и `positionInParent` определяется текущим runtime, поэтому показана сокращённо. Числа `sourceId` и `sensorId` в примере условные.

```json
{
  "name": "com.velitask.plagin.official.latLonText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Geo": {
        "sourceId": { "value": 1 },
        "sensorId": { "value": 4 }
      },
      "font": { "name": "Dialog", "style": 0, "size": 48, "color": { "r": 255, "g": 255, "b": 255, "a": 255 } },
      "textAlign": { "value": 4 },
      "displayType": { "value": 0 },
      "precision": {}
    }
  }
}
```

## Состояние шаблона

```json
{
  "name": "com.velitask.plagin.official.latLonText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Geo": {},
      "font": { "name": "Dialog", "style": 0, "size": 48, "color": { "r": 255, "g": 255, "b": 255, "a": 255 } },
      "textAlign": { "value": 4 },
      "displayType": { "value": 0 },
      "precision": {}
    }
  }
}
```

Значения — начальные значения из кода. Нетронутое свойство `precision` не имеет сохранённого `value` (его возвращает `getDefault()`), поэтому при записи может дать `{}`; при чтении отсутствие ключа даёт значение 7. При записи шаблона `maket` в режиме `toJSON(true)` — предустановка `proportional` с долями `x`, `y`, `w`, `h`; при чтении допускаются также `auto` и `fill`.

## Свойства

Порядок строк совпадает с `defineProperties()`.

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Geo` | `mGeo` | `GeoSensorProperty` | Геосенсор («Геолокация»). | Пустой выбор: `{}` в шаблоне. |
| `font` | `mFont` | `FontColorProperty` | Шрифт и цвет текста. | Dialog, обычный, 48, белый. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Выравнивание текста в слое. | `{"value":4}` (`CENTER`). |
| `displayType` | `mDisplayType` | `EnumArrayProperty<DisplayType>` | Формат координат («Формат»). | `{"value":0}` (`DECIMAL`). |
| `precision` | `mPrecision` | `IntegerProperty` | Число знаков после запятой («Знаков после запятой»). | 7. |

Форматы значений:

- `Geo` — `sourceId` и `sensorId`, каждое вида `{"value": <long>}`; в шаблоне объект пустой.
- `font` — плоский объект: `name` (строка), `style` (`0` обычный, `1` жирный, `2` курсив), `size` (целое 1–999), `color` (`r`, `g`, `b`, `a` в диапазоне 0–255).
- `textAlign` — `{"value": 0..8}`: `0` `TOP_LEFT`, `1` `TOP_CENTER`, `2` `TOP_RIGHT`, `3` `CENTER_LEFT`, `4` `CENTER`, `5` `CENTER_RIGHT`, `6` `BOTTOM_LEFT`, `7` `BOTTOM_CENTER`, `8` `BOTTOM_RIGHT`. Значение вне диапазона трактуется как `CENTER_LEFT`.
- `displayType` — индекс формата:

| `value` | Формат | Пример |
|---|---|---|
| `0` | `DECIMAL` | `55.7558000, 37.6173000` |
| `1` | `DECIMAL_NSEW` | `55.7558000°N, 37.6173000°E` |
| `2` | `DMS` | `55°45'20.88"N, 37°37'02.28"E` |

- `precision` — `{"value": 0..12}`. Диапазон 0–12 применяется при установке значения свойством; значение, прочитанное из JSON, в диапазон не приводится, а при рисовании отрицательное значение заменяется нулём. В формате `DMS` не используется.

## Примеры

Координаты с буквами сторон света и четырьмя знаками:

```json
{
  "displayType": { "value": 1 },
  "precision": { "value": 4 }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`latLonText`) нельзя менять без миграции.
- Имена свойств (`Geo`, `font`, `textAlign`, `displayType`, `precision`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Порядок элементов `DisplayType` задаёт значение `displayType.value`: перестановка или вставка в середину меняет смысл уже сохранённых проектов.
- Переименование свойства опаснее смены порядка: порядок влияет в основном на интерфейс.
