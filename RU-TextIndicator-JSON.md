# TextIndicator JSON

[Вверх](RU-Developer) | [Код](RU-TextIndicator) | [English](TextIndicator-JSON)

## Назначение

Страница описывает сохранённый (persisted) формат индикатора `text` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Текст JSON](RU-User-JSON-TextIndicator).

## Два режима сохранения

Слой индикатора сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: у слоя есть `size` и `positionInParent`.
- `toJSON(true)` — состояние шаблона: вместо `size` и `positionInParent` записывается `maket`.

Свойства индикатора не связаны с сенсорами, поэтому в обоих режимах записываются одинаково, а автоподбор сенсора при загрузке шаблона не нужен.

## Общая обёртка индикатора

```json
{
  "name": "com.velitask.plagin.official.text",
  "data": {
    "properties": {}
  }
}
```

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `text` |

Кроме `properties` в `data` лежат общие поля слоя (видимость, прозрачность, вложенные слои и др.); они не относятся к индикатору и здесь не описываются.

## Реальное состояние микселя

Форма `size` и `positionInParent` определяется текущим runtime, поэтому показана сокращённо.

```json
{
  "name": "com.velitask.plagin.official.text",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "value": { "value": "Текст" },
      "font": { "name": "Dialog", "style": 0, "size": 48, "color": { "r": 255, "g": 255, "b": 255, "a": 255 } },
      "textAlign": { "value": 4 }
    }
  }
}
```

## Состояние шаблона

```json
{
  "name": "com.velitask.plagin.official.text",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "value": { "value": "Текст" },
      "font": { "name": "Dialog", "style": 0, "size": 48, "color": { "r": 255, "g": 255, "b": 255, "a": 255 } },
      "textAlign": { "value": 4 }
    }
  }
}
```

Значения — начальные значения из кода. Начальный текст берётся из локализации плагина: в русской локали «Текст», в английской `Text`. При записи шаблона `maket` в режиме `toJSON(true)` — предустановка `proportional` с долями `x`, `y`, `w`, `h`; при чтении допускаются также `auto` и `fill`.

## Свойства

Порядок строк совпадает с `defineProperties()`.

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `value` | `mValue` | `StringProperty` | Выводимая строка («Текст»). | Локализованное «Текст» / `Text`. |
| `font` | `mFont` | `FontColorProperty` | Шрифт и цвет текста. | Dialog, обычный, 48, белый. |
| `textAlign` | `mTextAlign` | `TextAlignProperty` | Выравнивание текста в слое. | `{"value":4}` (`CENTER`). |

Форматы значений:

- `value` — `{"value": "<строка>"}`. Если сохранена пустая строка, свойство возвращает значение по умолчанию (пустого текста получить нельзя).
- `font` — плоский объект: `name` (строка), `style` (`0` обычный, `1` жирный, `2` курсив), `size` (целое 1–999), `color` (`r`, `g`, `b`, `a` в диапазоне 0–255).
- `textAlign` — `{"value": 0..8}`: `0` `TOP_LEFT`, `1` `TOP_CENTER`, `2` `TOP_RIGHT`, `3` `CENTER_LEFT`, `4` `CENTER`, `5` `CENTER_RIGHT`, `6` `BOTTOM_LEFT`, `7` `BOTTOM_CENTER`, `8` `BOTTOM_RIGHT`. Значение вне диапазона трактуется как `CENTER_LEFT`.

## Примеры

Жирная жёлтая подпись по левому краю, по центру по вертикали:

```json
{
  "value": { "value": "Заезд 1" },
  "font": { "name": "Dialog", "style": 1, "size": 64, "color": { "r": 255, "g": 220, "b": 0, "a": 255 } },
  "textAlign": { "value": 3 }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`text`) нельзя менять без миграции.
- Имена свойств (`value`, `font`, `textAlign`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Переименование свойства опаснее смены порядка: порядок влияет в основном на интерфейс.
