# DistanceTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-DistanceTextIndicator) | [English](DistanceTextIndicator-JSON)

## Назначение

Страница описывает сохранённый (persisted) формат индикатора `distanceText` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Дистанция Текст JSON](RU-User-JSON-DistanceTextIndicator).

## Два режима сохранения

Слой индикатора сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: сенсор записывается как `sourceId` и `sensorId`, у слоя есть `size` и `positionInParent`.
- `toJSON(true)` — состояние шаблона: у сенсора ключи `sourceId` и `sensorId` не пишутся (объект пустой), вместо `size` и `positionInParent` записывается `maket`. При загрузке шаблона для свойства `Distance` автоматически подбирается подходящий сенсор проекта.

Остальные свойства в обоих режимах записываются одинаково.

## Общая обёртка индикатора

```json
{
  "name": "com.velitask.plagin.official.distanceText",
  "data": {
    "properties": {}
  }
}
```

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `distanceText` |

Кроме `properties` в `data` лежат общие поля слоя (видимость, прозрачность, вложенные слои и др.); они не относятся к индикатору и здесь не описываются.

## Реальное состояние микселя

Форма `size` и `positionInParent` определяется текущим runtime, поэтому показана сокращённо. Числа `sourceId` и `sensorId` в примере условные.

```json
{
  "name": "com.velitask.plagin.official.distanceText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Distance": {
        "sourceId": { "value": 1 },
        "sensorId": { "value": 2 }
      },
      "valueText": { "name": "Dialog", "style": 0, "size": 48, "color": { "r": 255, "g": 255, "b": 255, "a": 255 } },
      "unitFont": { "name": "Dialog", "style": 0, "size": 28 },
      "textAlign": { "value": 4 },
      "measurement": { "system": { "value": 0 }, "format": { "value": 0 }, "distance": { "value": "MM" } },
      "textTemplate": {
        "template": "{currNum} {currUnit} из {fullNum} {fullUnit}",
        "vars": { "currNum": "%.2f", "currUnit": "%s", "fullNum": "%.0f", "fullUnit": "%s" }
      }
    }
  }
}
```

## Состояние шаблона

```json
{
  "name": "com.velitask.plagin.official.distanceText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Distance": {},
      "valueText": { "name": "Dialog", "style": 0, "size": 48, "color": { "r": 255, "g": 255, "b": 255, "a": 255 } },
      "unitFont": { "name": "Dialog", "style": 0, "size": 28 },
      "textAlign": { "value": 4 },
      "measurement": { "system": { "value": 0 }, "format": { "value": 0 }, "distance": { "value": "MM" } },
      "textTemplate": {
        "template": "{currNum} {currUnit} из {fullNum} {fullUnit}",
        "vars": { "currNum": "%.2f", "currUnit": "%s", "fullNum": "%.0f", "fullUnit": "%s" }
      }
    }
  }
}
```

Значения — начальные значения из кода. Строка `template` по умолчанию берётся из локализации плагина, поэтому зависит от языка интерфейса (в русской локали «из», в английской `of`). При записи шаблона `maket` в режиме `toJSON(true)` — предустановка `proportional` с долями `x`, `y`, `w`, `h`; при чтении допускаются также `auto` и `fill`.

## Свойства

Порядок строк совпадает с `defineProperties()`.

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Distance` | `mDistanceSensor` | `DistanceSensorProperty` | Сенсор дистанции. | Пустой выбор: `{}` в шаблоне. |
| `valueText` | `mValueText` | `FontColorProperty` | Шрифт и цвет текста («Шрифт значения»). | Dialog, обычный, 48, белый. |
| `unitFont` | `mUnitFont` | `FontProperty` | Шрифт единицы («Шрифт единицы»); в `render()` не используется. | Dialog, обычный, 28. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Выравнивание текста в слое. | `{"value":4}` (`CENTER`). |
| `measurement` | `mUnits` | `MeasurementProperty` | Система измерений, формат и единица дистанции. | `system` 0, `format` 0, `distance` `"MM"`. |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Шаблон строки с четырьмя переменными. | `{currNum} {currUnit} из {fullNum} {fullUnit}`. |

Форматы значений:

- `Distance` — `sourceId` и `sensorId`, каждое вида `{"value": <long>}`; в шаблоне объект пустой.
- `valueText` и `unitFont` — плоский объект шрифта: `name` (строка), `style` (`0` обычный, `1` жирный, `2` курсив), `size` (целое 1–999); у `valueText` дополнительно `color` (`r`, `g`, `b`, `a` в диапазоне 0–255).
- `textAlign` — `{"value": 0..8}`: `0` `TOP_LEFT`, `1` `TOP_CENTER`, `2` `TOP_RIGHT`, `3` `CENTER_LEFT`, `4` `CENTER`, `5` `CENTER_RIGHT`, `6` `BOTTOM_LEFT`, `7` `BOTTOM_CENTER`, `8` `BOTTOM_RIGHT`. Значение вне диапазона трактуется как `CENTER_LEFT`.
- `measurement` — составное свойство без ключа `unit`. Дочерние ключи по порядку: `system`, `format`, `distance`.

| Ключ | Тип | Значения |
|---|---|---|
| `system` | `{"value": int}` | `0` из глобальных настроек, `1` метрическая, `2` имперская, `3` морская, `4` смешанная |
| `format` | `{"value": int}` | `0` полный, `1` обычный, `2` короткий, `3` символ |
| `distance` | `{"value": string}` | имя `DistanceUnit`: `MM`, `CM`, `M`, `KM`, `IN`, `FT`, `YD`, `MI`, `NM` |

  Допустимые единицы зависят от `system`: для метрической — `KM`, `M`, `CM`, `MM`; для имперской — `MI`, `YD`, `FT`, `IN`; для морской — `NM`, `YD`, `FT`; для смешанной — все девять. Имя вне списка допустимых читается как первая единица списка. Выбор `system` от 1 до 3 подставляет единицу по умолчанию (`KM`, `MI`, `NM`); если сохранённая единица отличается от неё, система автоматически переключается на «смешанную» (`4`). Пока `system` равен `0`, `distance` не используется: единица подбирается автоматически под значение.

  Начальное состояние `format` — индекс 0 (полный формат), хотя `getDefault()` свойства возвращает «обычный» (`NORMAL`).
- `textTemplate` — `template` (строка) и `vars` (формат каждой переменной: `currNum`, `currUnit`, `fullNum`, `fullUnit`). Значения в `makeText` передаются в порядке `currNum`, `currUnit`, `fullNum`, `fullUnit`.

Скин `minimal` меняет только `template` на `{currNum} {currUnit}`.

## Примеры

Метрическая система, метры, символьный формат, компактный текст:

```json
{
  "measurement": { "system": { "value": 1 }, "format": { "value": 3 }, "distance": { "value": "M" } },
  "textTemplate": { "template": "{currNum} {currUnit}", "vars": { "currNum": "%.0f", "currUnit": "%s", "fullNum": "%.0f", "fullUnit": "%s" } }
}
```

Здесь `system.value = 1` выбирает метрическую систему, `distance` — метры, `format.value = 3` — символьную подпись (`м`).

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`distanceText`) нельзя менять без миграции.
- Имена свойств (`Distance`, `valueText`, `unitFont`, `textAlign`, `measurement`, `textTemplate`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Имена переменных шаблона (`currNum`, `currUnit`, `fullNum`, `fullUnit`) и порядок значений в `makeText` — часть сохранённого формата.
- Переименование свойства опаснее смены порядка: порядок влияет в основном на интерфейс.
