# LineIndicator JSON

[Вверх](RU-Developer) | [Код](RU-LineIndicator) | [English](LineIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `line` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Линия JSON](RU-User-JSON-LineIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: `maket` вместо `size` и `positionInParent`. Свойства индикатора не связаны с источниками, поэтому `properties` в обоих режимах имеют одну форму.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.line",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `line` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма `State`-полей зависит от текущего runtime, поэтому для них показана сокращённая структура.

```json
{
  "name": "com.velitask.plagin.official.line",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "line": {
        "lineColor": {"r":255,"g":255,"b":255,"a":255},
        "thickness": {"value":1},
        "style": {"value":0},
        "dashPattern": {"value":""}
      },
      "direction": {"value":0}
    }
  }
}
```

## Состояние шаблона

```json
{
  "name": "com.velitask.plagin.official.line",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "line": {
        "lineColor": {"r":255,"g":255,"b":255,"a":255},
        "thickness": {},
        "style": {"value":0},
        "dashPattern": {"value":""}
      },
      "direction": {"value":0}
    }
  }
}
```

Именно так числовое поле записывает рантайм в шаблон. Пустой объект `{}` означает значение по умолчанию 1; чтобы задать своё — `{"value": N}`.

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `line` | `mLine` | `LineProperty` | Линия: цвет, толщина, тип, паттерн штриха. | См. вложенные поля. |
| `direction` | `mDirection` | `EnumArrayProperty<LineDirection>` | Направление линии. | `0` (`HORIZONTAL`). |

Вложенные поля `line` (составное свойство, дочерние свойства пишутся по именам):

| Поле | SDK type | Смысл | Default |
|---|---|---|---|
| `lineColor` | `ColorProperty` | Цвет линии (плоский `r`, `g`, `b`, `a`). | Белый. |
| `thickness` | `ThicknessProperty` | Толщина в базовых пикселях. | `1`. Диапазон `0..50`; при рисовании минимум 1 пиксель. |
| `style` | `EnumArrayProperty<LineStyle>` | Тип линии: `0` сплошная, `1` пунктир, `2` точки, `3` штрих-пунктир, `4` штрих-пунктир-пунктир, `5` длинный пунктир, `6` короткий пунктир, `7` свой. | `0`. |
| `dashPattern` | `StringProperty` | Паттерн штриха: числа через запятую, каждое больше нуля. | Пустая строка (сплошная). |

Паттерны типов линии: `1` — `12,6`; `2` — `2,4`; `3` — `12,6,2,6`; `4` — `12,6,2,6,2,6`; `5` — `20,8`; `6` — `6,4`. При выборе типа в панели паттерн подставляется автоматически, при ручном изменении паттерна тип переключается на `7` (свой). Индикатор рисует штрих по `dashPattern`, а не по `style`: при ручной правке JSON эти два поля нужно согласовывать самостоятельно. Если паттерн пуст или содержит нечисловое либо неположительное значение, линия сплошная.

`direction`: `{"value":N}`, индексы по порядку `LineDirection`: `0` `HORIZONTAL`, `1` `VERTICAL`, `2` `DIAGONAL_DOWN` (из левого верхнего угла в правый нижний), `3` `DIAGONAL_UP` (из левого нижнего в правый верхний). Индекс вне диапазона читается как `0`.

Скины индикатора: `dashed` (белая, `thickness` 2, тип «Пунктир») и `bold` (белая, `thickness` 8, сплошная).

## Примеры

Пунктирная диагональ ↗:

```json
{
  "name": "com.velitask.plagin.official.line",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "line": {
        "lineColor": {"r":255,"g":255,"b":255,"a":255},
        "thickness": {"value":2},
        "style": {"value":1},
        "dashPattern": {"value":"12,6"}
      },
      "direction": {"value":3}
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`line`) нельзя менять без миграции.
- Имена properties (`line`, `direction`) и вложенных полей `line` (`lineColor`, `thickness`, `style`, `dashPattern`) нельзя переименовывать без миграции.
- Порядок констант `LineDirection` и `LineStyle` определяет сохранённые индексы: переставлять константы нельзя.
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
