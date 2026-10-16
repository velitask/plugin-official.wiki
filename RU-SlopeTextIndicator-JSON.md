# SlopeTextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-SlopeTextIndicator) | [English](SlopeTextIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `slopeText` («Уклон Текст») в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Уклон Текст JSON](RU-User-JSON-SlopeTextIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: содержит выбранный source/sensor, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: содержит только значения, которые можно переносить между проектами. Для `Slope` source и sensor не записываются, объект остаётся пустым `{}`; при добавлении индикатора из шаблона runtime подбирает сенсор уклона автоматически.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.slopeText",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `slopeText` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` runtime хранит геометрию слоя: размер, позицию и привязку к родителю. Точная форма этих `State`-полей зависит от текущего runtime, поэтому они показаны сокращённо.

```json
{
  "name": "com.velitask.plagin.official.slopeText",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Slope": {
        "sourceId": { "value": 1 },
        "sensorId": { "value": 2 }
      },
      "font": {
        "name": "Dialog",
        "style": 0,
        "size": 48,
        "color": { "r": 255, "g": 255, "b": 255, "a": 255 }
      },
      "textAlign": { "value": 4 },
      "measurement": {
        "system": { "value": 0 },
        "format": { "value": 0 },
        "distance": { "value": "MM" },
        "altitude": { "value": 0 }
      },
      "textTemplate": {
        "template": "{type} {pc}% ({curr}{currUnit} / {length}{lengthUnit})",
        "vars": { "...": "см. раздел «Состояние шаблона»" }
      }
    }
  }
}
```

Значения `sourceId` и `sensorId` — идентификаторы из конкретного проекта.

## Состояние шаблона

В шаблоне используется `maket`, а `Slope` остаётся пустым. Это реальный вывод `toJSON(true)` свежесозданного индикатора; строка `template` приведена для русской локали (значение берётся из локализации).

```json
{
  "name": "com.velitask.plagin.official.slopeText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Slope": {},
      "font": {
        "name": "Dialog",
        "style": 0,
        "size": 48,
        "color": { "r": 255, "g": 255, "b": 255, "a": 255 }
      },
      "textAlign": { "value": 4 },
      "measurement": {
        "system": { "value": 0 },
        "format": { "value": 0 },
        "distance": { "value": "MM" },
        "altitude": { "value": 0 }
      },
      "textTemplate": {
        "template": "{type} {pc}% ({curr}{currUnit} / {length}{lengthUnit})",
        "vars": {
          "type": "%s",
          "typec": "%s",
          "pc": "%.1f",
          "curr": "%.3f",
          "currUnit": "%s",
          "length": "%.2f",
          "lengthUnit": "%s",
          "height": "%.0f",
          "heightUnit": "%s",
          "ele": "%.0f",
          "eleUnit": "%s",
          "eleCurr": "%.1f",
          "up": "%.0f",
          "down": "%.0f"
        }
      }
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
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет текста («Шрифт»). | `Dialog`, стиль `0`, размер `48`, белый. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Выравнивание текста («Выравнивание текста»). | `4` (по центру), диапазон `0..8`. |
| `measurement` | `mUnits` | `MeasurementProperty` | Единицы расстояния и высоты («Единицы измерения»). | система `0`, формат `0`, расстояние `"MM"`, высота `0`. |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Шаблон текста с переменными уклона («Шаблон текста»). | `{type} {pc}% ({curr}{currUnit} / {length}{lengthUnit})` (русская локаль). |

Форматы состояний:

- `font` — плоский объект: `name` (строка), `style` (число: `0` обычный, `1` жирный, `2` курсив), `size` (`1..999`) и вложенный `color` (`r`, `g`, `b`, `a`, `0..255`).
- `textAlign` — `{ "value": 0..8 }`: `0` вверху слева, `1` вверху по центру, `2` вверху справа, `3` по центру слева, `4` по центру, `5` по центру справа, `6` внизу слева, `7` внизу по центру, `8` внизу справа.
- `measurement` — составное свойство с дочерними `system`, `format`, `distance`, `altitude`, потому что индикатор объявляет виды `DISTANCE` и `ALTITUDE`.
  - `system.value` — индекс: `0` из глобальных настроек, `1` метрическая, `2` имперская, `3` морская, `4` смешанная.
  - `format.value` — индекс формата подписи единицы: `0` полный, `1` обычный, `2` короткий, `3` символ. Хотя `MeasurementProperty` объявляет значением по умолчанию `NORMAL`, реальное начальное значение в состоянии — `0` (полный).
  - `distance.value` — строка с именем единицы `DistanceUnit` (`MM`, `CM`, `M`, `KM`, `IN`, `FT`, `YD`, `MI`, `NM`); в шаблоне при системе `0` стоит `"MM"` (первый элемент списка), и значение не используется, пока система не выбрана.
  - `altitude.value` — индекс: `0` метры, `1` футы.
- `textTemplate` — объект `template` (строка) и `vars` (имя переменной → формат). Скины «Краткий» и «Подробный» меняют только `template`.

## Примеры

Короткая подпись типа и процента, метрическая система, вывод слева сверху:

```json
{
  "name": "com.velitask.plagin.official.slopeText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Slope": {},
      "font": {
        "name": "Dialog",
        "style": 1,
        "size": 64,
        "color": { "r": 255, "g": 255, "b": 255, "a": 255 }
      },
      "textAlign": { "value": 0 },
      "measurement": {
        "system": { "value": 1 },
        "format": { "value": 2 },
        "distance": { "value": "KM" },
        "altitude": { "value": 0 }
      },
      "textTemplate": {
        "template": "{typec} {pc}%",
        "vars": {
          "type": "%s",
          "typec": "%s",
          "pc": "%.1f",
          "curr": "%.3f",
          "currUnit": "%s",
          "length": "%.2f",
          "lengthUnit": "%s",
          "height": "%.0f",
          "heightUnit": "%s",
          "ele": "%.0f",
          "eleUnit": "%s",
          "eleCurr": "%.1f",
          "up": "%.0f",
          "down": "%.0f"
        }
      }
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`slopeText`) нельзя менять без миграции.
- Имена properties (`Slope`, `font`, `textAlign`, `measurement`, `textTemplate`) и имена переменных шаблона нельзя переименовывать без миграции.
- Порядок переменных в `defineVars()` совпадает с порядком аргументов `makeText(...)` в `render()`; перестановка без синхронного изменения вызова сдвинет значения.
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
- Таблица `slope_groups`, из которой берутся данные участка, не входит в JSON индикатора (см. [SlopeGroupAtom](RU-SlopeGroupAtom)).
