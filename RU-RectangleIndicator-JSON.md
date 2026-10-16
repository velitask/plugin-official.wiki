# RectangleIndicator JSON

[Вверх](RU-Developer) | [Код](RU-RectangleIndicator) | [English](RectangleIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `rectangle` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Прямоугольник JSON](RU-User-JSON-RectangleIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: `maket` вместо `size` и `positionInParent`. Свойства индикатора не связаны с источниками, поэтому `properties` в обоих режимах имеют одну форму.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.rectangle",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `rectangle` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма `State`-полей зависит от текущего runtime, поэтому для них показана сокращённая структура.

```json
{
  "name": "com.velitask.plagin.official.rectangle",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "fillColor": {"r":0,"g":0,"b":0,"a":128},
      "fillTransparency": {"value":128},
      "border": {
        "lineColor": {"r":255,"g":255,"b":255,"a":255},
        "thickness": {"value":1},
        "style": {"value":0},
        "dashPattern": {"value":""},
        "cornerRadius": {"value":0}
      }
    }
  }
}
```

## Состояние шаблона

```json
{
  "name": "com.velitask.plagin.official.rectangle",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "fillColor": {"r":0,"g":0,"b":0,"a":128},
      "fillTransparency": {},
      "border": {
        "lineColor": {"r":255,"g":255,"b":255,"a":255},
        "thickness": {},
        "style": {"value":0},
        "dashPattern": {"value":""},
        "cornerRadius": {}
      }
    }
  }
}
```

Числовое поле, которое пользователь не менял, записывается пустым объектом `{}` (например, `"thickness": {}`); при чтении оно означает значение по умолчанию. Именно так числовые поля записывает рантайм в шаблон. Пустой объект `{}` означает значение по умолчанию (`fillTransparency` 128, `thickness` 1, `cornerRadius` 0); чтобы задать своё — `{"value": N}`.

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `fillColor` | `mFillColor` | `ColorProperty` | Цвет заливки. Используются только каналы `r`, `g`, `b`. | `(0, 0, 0, 128)`. |
| `fillTransparency` | `mFillTransparency` | `IntegerProperty` | Альфа-канал заливки: `0` прозрачно, `255` непрозрачно. Не входит в скины. | `128`. Диапазон `0..255`. |
| `border` | `mBorder` | `BorderProperty` | Рамка. | См. вложенные поля. |

Вложенные поля `border` (составное свойство, дочерние свойства пишутся по именам):

| Поле | SDK type | Смысл | Default |
|---|---|---|---|
| `lineColor` | `ColorProperty` | Цвет рамки (плоский `r`, `g`, `b`, `a`). | Белый. |
| `thickness` | `ThicknessProperty` | Толщина рамки в базовых пикселях. | `1`. Диапазон `0..50`. |
| `style` | `EnumArrayProperty<LineStyle>` | Тип линии: `0` сплошная, `1` пунктир, `2` точки, `3` штрих-пунктир, `4` штрих-пунктир-пунктир, `5` длинный пунктир, `6` короткий пунктир, `7` свой. | `0`. |
| `dashPattern` | `StringProperty` | Паттерн штриха: числа через запятую. | Пустая строка. |
| `cornerRadius` | `CornerRadiusProperty` | Радиус скругления углов. | `0`. Диапазон `0..500`. |

Диапазоны ограничивают ввод в панели; при чтении из JSON значение не проверяется. Поля `style` и `dashPattern` сохраняются, но рамка индикатора всегда рисуется сплошной линией.

Скины индикатора: `outline` (`border.lineColor` белый, `thickness` 3, `cornerRadius` 0, `fillColor` `(0,0,0,0)`) и `rounded` (белая рамка, `thickness` 0, `cornerRadius` 20, `fillColor` `(0,0,0,160)`). Так как альфа заливки берётся из `fillTransparency`, а не из `fillColor`, изменение альфа-канала `fillColor` скином на рисунок не влияет.

## Примеры

Скруглённая тёмная плашка без рамки:

```json
{
  "name": "com.velitask.plagin.official.rectangle",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "fillColor": {"r":0,"g":0,"b":0,"a":255},
      "fillTransparency": {"value":160},
      "border": {
        "lineColor": {"r":255,"g":255,"b":255,"a":255},
        "thickness": {"value":0},
        "style": {"value":0},
        "dashPattern": {"value":""},
        "cornerRadius": {"value":20}
      }
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`rectangle`) нельзя менять без миграции.
- Имена properties (`fillColor`, `fillTransparency`, `border`) и вложенных полей `border` (`lineColor`, `thickness`, `style`, `dashPattern`, `cornerRadius`) нельзя переименовывать без миграции.
- Порядок констант `LineStyle` определяет сохранённый индекс `style`.
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
