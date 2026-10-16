# SpeedometerIndicator JSON

[Вверх](RU-Developer) | [Код](RU-SpeedometerIndicator) | [English](SpeedometerIndicator-JSON)

## Назначение

Страница описывает сохранённый (persisted) формат индикатора `speedometer` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручной правке `.vttp` см. на странице [Спидометр JSON](RU-User-JSON-SpeedometerIndicator).

## Два режима сохранения

Слой индикатора сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: сенсор записывается как `sourceId` и `sensorId`, у слоя есть `size` и `positionInParent`.
- `toJSON(true)` — состояние шаблона: у сенсора ключи `sourceId` и `sensorId` не пишутся (объект пустой), вместо `size` и `positionInParent` записывается `maket`. При загрузке шаблона для свойства `Distance` автоматически подбирается подходящий сенсор проекта.

Остальные свойства (`speedScale`, цвета, шрифт, шаблон текста, фон) в обоих режимах записываются одинаково.

## Общая обёртка индикатора

Имя слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.speedometer",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `speedometer` |

Кроме `properties` в `data` лежат общие поля слоя (видимость, прозрачность, вложенные слои и др.); они не относятся к индикатору и здесь не описываются.

## Реальное состояние микселя

В реальном Mixel у слоя есть `size` и `positionInParent`; точная форма их `State`-полей определяется текущим runtime, поэтому ниже она показана сокращённо. Сенсор хранит идентификаторы источника и сенсора проекта.

```json
{
  "name": "com.velitask.plagin.official.speedometer",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Distance": {
        "sourceId": { "value": 1 },
        "sensorId": { "value": 2 }
      },
      "speedScale": { "value": 2 },
      "font": { "name": "Dialog", "style": 0, "size": 120, "color": { "r": 255, "g": 255, "b": 255, "a": 255 } },
      "textTemplate": { "template": "{curr}", "vars": { "curr": "%.0f" } },
      "scaleColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "arrowFillColor": { "r": 204, "g": 88, "b": 84, "a": 255 },
      "arrowStrokeColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "tailColor": { "r": 103, "g": 136, "b": 166, "a": 178 },
      "background": {
        "color": { "r": 204, "g": 204, "b": 204, "a": 255 },
        "transparency": {}
      }
    }
  }
}
```

Числа `sourceId` и `sensorId` в примере условные.

## Состояние шаблона

В шаблоне вместо `size` и `positionInParent` пишется `maket` (при записи шаблона слоя с родителем — предустановка `proportional` с долями `x`, `y`, `w`, `h`; при чтении допускаются также `auto` и `fill`). Свойство `Distance` пустое.

```json
{
  "name": "com.velitask.plagin.official.speedometer",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Distance": {},
      "speedScale": { "value": 2 },
      "font": { "name": "Dialog", "style": 0, "size": 120, "color": { "r": 255, "g": 255, "b": 255, "a": 255 } },
      "textTemplate": { "template": "{curr}", "vars": { "curr": "%.0f" } },
      "scaleColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "arrowFillColor": { "r": 204, "g": 88, "b": 84, "a": 255 },
      "arrowStrokeColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "tailColor": { "r": 103, "g": 136, "b": 166, "a": 178 },
      "background": {
        "color": { "r": 204, "g": 204, "b": 204, "a": 255 },
        "transparency": {}
      }
    }
  }
}
```

Значения в примере — начальные значения из кода. Нетронутое свойство может быть записано пустым объектом: например, начальная `transparency` не имеет сохранённого `value` и возвращает 80 через `getDefault()`, поэтому при записи даёт `{}`; при чтении отсутствие ключа даёт то же значение 80.

## Свойства

Порядок строк совпадает с `defineProperties()`.

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Distance` | `mDistance` | `DistanceSensorProperty` | Сенсор дистанции, из атома которого берётся скорость. | Пустой выбор: `{}` в шаблоне. |
| `speedScale` | `mSpeedScale` | `EnumArrayProperty<SpeedScale>` | Максимум шкалы. | `{"value":2}` (160 км/ч). |
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет числа в центре. | Dialog, обычный, 120, белый. |
| `textTemplate` | `mTemplate` | `TextTemplateProperty` | Шаблон числа в центре. | `{curr}`, формат `%.0f`. |
| `scaleColor` | `mScaleColor` | `ColorProperty` | Цвет делений и чисел шкалы. | `255, 255, 255, 255`. |
| `arrowFillColor` | `mArrowFillColor` | `ColorProperty` | Заливка стрелки. | `204, 88, 84, 255`. |
| `arrowStrokeColor` | `mArrowStrokeColor` | `ColorProperty` | Обводка стрелки и центральной точки. | `255, 255, 255, 255`. |
| `tailColor` | `mTailColor` | `ColorProperty` | Цвет закрашенного сектора за стрелкой. | `103, 136, 166, 178`. |
| `background` | `mBackground` | `TransparentColorProperty` | Цвет фона и его прозрачность. | Цвет `204, 204, 204, 255`, прозрачность 80. |

Форматы значений:

- `Distance` — `sourceId` и `sensorId`, каждое вида `{"value": <long>}`; в шаблоне объект пустой.
- `speedScale` — индекс варианта `SpeedScale`.

| `value` | Шкала |
|---|---|
| `0` | 40 км/ч |
| `1` | 80 км/ч |
| `2` | 160 км/ч |
| `3` | 320 км/ч |

- `font` — плоский объект: `name` (строка), `style` (`0` обычный, `1` жирный, `2` курсив), `size` (целое 1–999) и `color` (`r`, `g`, `b`, `a` в диапазоне 0–255).
- `textTemplate` — `template` (строка) и `vars` (формат каждой переменной). Переменная одна: `curr`.
- Цветовые свойства — плоский объект `r`, `g`, `b`, `a` (0–255).
- `background` — составное свойство: вложенные `color` (объект `r`, `g`, `b`, `a`) и `transparency` (`{"value": 0..100}`; 0 — непрозрачно, 100 — полностью прозрачно). Непрозрачность фона при рисовании: `(100 - transparency) / 100`.

Скин `night` — единственный зарегистрированный. Он переписывает свойства `font` (только цвет), `background` (цвет и прозрачность), `scaleColor`, `arrowFillColor`, `arrowStrokeColor` и `tailColor`; шаблон текста не меняется.

## Примеры

Значения скина `night`, записанные как состояние свойств:

```json
{
  "font": { "name": "Dialog", "style": 0, "size": 120, "color": { "r": 170, "g": 170, "b": 170, "a": 255 } },
  "scaleColor": { "r": 136, "g": 136, "b": 136, "a": 255 },
  "arrowFillColor": { "r": 85, "g": 43, "b": 42, "a": 255 },
  "arrowStrokeColor": { "r": 170, "g": 170, "b": 170, "a": 255 },
  "tailColor": { "r": 51, "g": 68, "b": 85, "a": 170 },
  "background": {
    "color": { "r": 17, "g": 17, "b": 17, "a": 255 },
    "transparency": { "value": 33 }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`speedometer`) нельзя менять без миграции.
- Имена свойств (`Distance`, `speedScale`, `font`, `textTemplate`, `scaleColor`, `arrowFillColor`, `arrowStrokeColor`, `tailColor`, `background`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Порядок элементов `SpeedScale` задаёт значение `speedScale.value`: перестановка или вставка в середину меняет смысл уже сохранённых проектов.
- Переименование свойства опаснее смены порядка: порядок влияет в основном на интерфейс, а загрузка состояния идёт по именам.
