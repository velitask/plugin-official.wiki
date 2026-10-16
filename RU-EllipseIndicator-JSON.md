# EllipseIndicator JSON

[Вверх](RU-Developer) | [Код](RU-EllipseIndicator) | [English](EllipseIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `ellipse` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Эллипс JSON](RU-User-JSON-EllipseIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: `maket` вместо `size` и `positionInParent`. Свойства индикатора не связаны с источниками, поэтому `properties` в обоих режимах имеют одну форму.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.ellipse",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `ellipse` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма `State`-полей зависит от текущего runtime, поэтому для них показана сокращённая структура.

```json
{
  "name": "com.velitask.plagin.official.ellipse",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "fillColor": {"r":0,"g":0,"b":0,"a":128},
      "borderColor": {"r":255,"g":255,"b":255,"a":255},
      "borderWidth": {"value":0}
    }
  }
}
```

## Состояние шаблона

```json
{
  "name": "com.velitask.plagin.official.ellipse",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "fillColor": {"r":0,"g":0,"b":0,"a":128},
      "borderColor": {"r":255,"g":255,"b":255,"a":255},
      "borderWidth": {}
    }
  }
}
```

Именно так числовое поле записывает рантайм в шаблон. Пустой объект `{}` означает значение по умолчанию 0; чтобы задать своё — `{"value": N}`.

## Свойства

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `fillColor` | `mFillColor` | `ColorProperty` | Цвет заливки; альфа-канал учитывается. | `(0, 0, 0, 128)`. |
| `borderColor` | `mBorderColor` | `ColorProperty` | Цвет рамки. | Белый. |
| `borderWidth` | `mBorderWidth` | `BorderWidthProperty` | Толщина рамки в базовых пикселях. | `0` (в базовом `BorderWidthProperty` — `5`, здесь переопределено). Диапазон `0..50`. |

Формат состояний: цвет — плоский объект `r`, `g`, `b`, `a` (каждое `0..255`); `borderWidth` — `{"value":N}`. Диапазон `0..50` ограничивает ввод в панели; при чтении из JSON значение не проверяется.

Скины индикатора: `outline` (`fillColor` `(0,0,0,0)`, `borderColor` белый, `borderWidth` 3) и `solidLight` (`fillColor` `(255,255,255,180)`, `borderColor` чёрный, `borderWidth` 2).

## Примеры

Белый круг с чёрной рамкой (скин `solidLight`):

```json
{
  "name": "com.velitask.plagin.official.ellipse",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "fillColor": {"r":255,"g":255,"b":255,"a":180},
      "borderColor": {"r":0,"g":0,"b":0,"a":255},
      "borderWidth": {"value":2}
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`ellipse`) нельзя менять без миграции.
- Имена properties (`fillColor`, `borderColor`, `borderWidth`) нельзя переименовывать без миграции.
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
