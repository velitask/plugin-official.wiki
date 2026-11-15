# SpeedTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-SpeedTextIndicator) | [English](SpeedTextIndicator-JSON)

## Назначение

Страница описывает сохранённый (persisted) формат индикатора `speedText` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Скорость Текст JSON](RU-User-JSON-SpeedTextIndicator).

## Два режима сохранения

Слой индикатора сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: сенсор записывается как `sourceId` и `sensorId`, у слоя есть `size` и `positionInParent`.
- `toJSON(true)` — состояние шаблона: у сенсора ключи `sourceId` и `sensorId` не пишутся (объект пустой), вместо `size` и `positionInParent` записывается `maket`. При загрузке шаблона для свойств `Speed` и `Distance` автоматически подбираются подходящие сенсоры проекта.

Остальные свойства в обоих режимах записываются одинаково.

## Общая обёртка индикатора

```json
{
  "name": "com.velitask.plagin.official.speedText",
  "data": {
    "properties": {}
  }
}
```

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `speedText` |

Кроме `properties` в `data` лежат общие поля слоя (видимость, прозрачность, вложенные слои и др.); они не относятся к индикатору и здесь не описываются.

## Реальное состояние микселя

Форма `size` и `positionInParent` определяется текущим runtime, поэтому показана сокращённо. Числа `sourceId` и `sensorId` в примере условные.

```json
{
  "name": "com.velitask.plagin.official.speedText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Speed": {
        "sourceId": { "value": 1 },
        "sensorId": { "value": 3 }
      },
      "Distance": {
        "sourceId": { "value": 1 },
        "sensorId": { "value": 2 }
      },
      "font": { "name": "Dialog", "style": 0, "size": 48, "color": { "r": 255, "g": 255, "b": 255, "a": 255 } },
      "textAlign": { "value": 4 },
      "measurement": { "system": { "value": 0 }, "format": { "value": 0 }, "speed": { "value": "KMH" } },
      "textTemplate": { "template": "{currNum} {currUnit}", "vars": { "currNum": "%.1f", "currUnit": "%s" } }
    }
  }
}
```

## Состояние шаблона

```json
{
  "name": "com.velitask.plagin.official.speedText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Speed": {},
      "Distance": {},
      "font": { "name": "Dialog", "style": 0, "size": 48, "color": { "r": 255, "g": 255, "b": 255, "a": 255 } },
      "textAlign": { "value": 4 },
      "measurement": { "system": { "value": 0 }, "format": { "value": 0 }, "speed": { "value": "KMH" } },
      "textTemplate": { "template": "{currNum} {currUnit}", "vars": { "currNum": "%.1f", "currUnit": "%s" } }
    }
  }
}
```

Значения — начальные значения из кода. При записи шаблона `maket` в режиме `toJSON(true)` — предустановка `proportional` с долями `x`, `y`, `w`, `h`; при чтении допускаются также `auto` и `fill`.

## Свойства

Порядок строк совпадает с `defineProperties()`.

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Speed` | `mSpeed` | `SpeedAtomProperty` | Сенсор скорости. | Пустой выбор: `{}` в шаблоне. |
| `Distance` | `mDistance` | `DistanceSensorProperty` | Запасной сенсор дистанции («Дистанция»): скорость берётся из него, если сенсор `Speed` не выбран. | Пустой выбор: `{}` в шаблоне. |
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет текста. | Dialog, обычный, 48, белый. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Выравнивание текста в слое. | `{"value":4}` (`CENTER`). |
| `measurement` | `mUnits` | `MeasurementProperty` | Система измерений, формат и единица скорости. | `system` 0, `format` 0, `speed` `"KMH"`. |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Шаблон строки с двумя переменными. | `{currNum} {currUnit}`. |

Форматы значений:

- `Speed` и `Distance` — `sourceId` и `sensorId`, каждое вида `{"value": <long>}`; в шаблоне объект пустой.
- `font` — плоский объект: `name` (строка), `style` (`0` обычный, `1` жирный, `2` курсив), `size` (целое 1–999), `color` (`r`, `g`, `b`, `a` в диапазоне 0–255).
- `textAlign` — `{"value": 0..8}`: `0` `TOP_LEFT`, `1` `TOP_CENTER`, `2` `TOP_RIGHT`, `3` `CENTER_LEFT`, `4` `CENTER`, `5` `CENTER_RIGHT`, `6` `BOTTOM_LEFT`, `7` `BOTTOM_CENTER`, `8` `BOTTOM_RIGHT`. Значение вне диапазона трактуется как `CENTER_LEFT`.
- `measurement` — составное свойство без ключа `unit`. Дочерние ключи по порядку: `system`, `format`, `speed`.

| Ключ | Тип | Значения |
|---|---|---|
| `system` | `{"value": int}` | `0` из глобальных настроек, `1` метрическая, `2` имперская, `3` морская, `4` смешанная |
| `format` | `{"value": int}` | `0` полный, `1` обычный, `2` короткий, `3` символ |
| `speed` | `{"value": string}` | имя `SpeedUnit`: `KMH`, `MPS`, `MPH`, `KNOTS`, `FPS` |

  Допустимые единицы зависят от `system`: для метрической — `KMH`, `MPS`; для имперской — `MPH`, `FPS`; для морской — `KNOTS`, `MPS`; для смешанной — все пять. Имя вне списка допустимых читается как первая единица списка. Выбор `system` от 1 до 3 подставляет единицу по умолчанию (`KMH`, `MPH`, `KNOTS`); если сохранённая единица отличается от неё, система автоматически переключается на «смешанную» (`4`). Пока `system` равен `0`, `speed` не используется: единица берётся из общих настроек приложения.

  Начальное состояние `format` — индекс 0 (полный формат), хотя `getDefault()` свойства возвращает «обычный» (`NORMAL`).
- `textTemplate` — `template` (строка) и `vars` (формат каждой переменной: `currNum`, `currUnit`). Значения в `makeText` передаются в порядке `currNum`, `currUnit`.

Скин `compact` меняет только `template` на `{currNum}{currUnit}`.

## Примеры

Узлы, короткий формат, компактный текст:

```json
{
  "measurement": { "system": { "value": 3 }, "format": { "value": 2 }, "speed": { "value": "KNOTS" } },
  "textTemplate": { "template": "{currNum}{currUnit}", "vars": { "currNum": "%.1f", "currUnit": "%s" } }
}
```

Здесь `system.value = 3` выбирает морскую систему, `speed` — узлы, `format.value = 2` — короткую подпись (`уз`).

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`speedText`) нельзя менять без миграции.
- Имена свойств (`Speed`, `Distance`, `font`, `textAlign`, `measurement`, `textTemplate`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Имена переменных шаблона (`currNum`, `currUnit`) и порядок значений в `makeText` — часть сохранённого формата.
- Переименование свойства опаснее смены порядка: порядок влияет в основном на интерфейс.
