# SliderIndicator JSON

[Вверх](RU-Developer) | [Код](RU-SliderIndicator) | [English](SliderIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `slider` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Слайдер JSON](RU-User-JSON-SliderIndicator).

Слайдер — контроллер без собственного изображения; все его свойства — числа и номера вариантов. Фигуры слайдер не объявляет.

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — template state: те же значения свойств плюс `maket`. У слайдера нет сенсоров и источников, которые шаблон должен очищать, поэтому ключи свойств в обоих режимах одинаковы.

## Общая обёртка индикатора

Идентификатор слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.slider",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `slider` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` runtime хранит геометрию слоя: размер, позицию и привязку к родителю. Точная форма `State`-полей зависит от текущего runtime, поэтому ниже показана сокращённая структура. Способ хранения вложенных индикаторов слайдера определяется runtime и в коде плагина не описан.

```json
{
  "name": "com.velitask.plagin.official.slider",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "sliderProject": {},
      "slideDuration": { "value": 15 },
      "pauseDuration": { "value": 0 },
      "timeMode": { "value": 0 },
      "appearanceIn": { "value": 0 },
      "appearanceOut": { "value": 0 },
      "appearanceDuration": { "value": 1.0 },
      "disappearanceDuration": { "value": 1.0 },
      "pointX": { "value": 960 },
      "pointY": { "value": 540 }
    }
  }
}
```

## Состояние шаблона

В шаблоне добавляется `maket`. `defineMaket(...)` слайдер не переопределяет, поэтому используется раскладка по умолчанию; форму `maket` см. в общей документации по макетам.

```json
{
  "name": "com.velitask.plagin.official.slider",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "sliderProject": {},
      "slideDuration": { "value": 15 },
      "pauseDuration": { "value": 0 },
      "timeMode": { "value": 0 },
      "appearanceIn": { "value": 0 },
      "appearanceOut": { "value": 0 },
      "appearanceDuration": { "value": 1.0 },
      "disappearanceDuration": { "value": 1.0 },
      "pointX": { "value": 960 },
      "pointY": { "value": 540 }
    }
  }
}
```

## Свойства

Порядок строк совпадает с `defineProperties()`.

| JSON key | Java property | SDK type | Пользовательский смысл | Default | Допустимые значения |
|---|---|---|---|---|---|
| `sliderProject` | `mProjectAccess` | `VideoSourceProperty` (скрытое, `setVisible(false)`) | Служебный доступ к проекту; пользователю не показывается. | `{}` | Всегда `{}`: `toJSON` возвращает пустой объект, `fromJSON` ничего не читает. |
| `slideDuration` | `mSlideDuration` | `IntegerSpinnerProperty` | «Длительность слайда, с». | `15` | Целое; диапазон в коде не задан. |
| `pauseDuration` | `mPauseDuration` | `IntegerSpinnerProperty` | «Минимальная пауза, с». | `0` | Целое; диапазон в коде не задан. |
| `timeMode` | `mTimeMode` | `EnumArrayProperty<SliderTimeMode>` | «Режим времени». | `0` | `0` `PARENT` («Скорость родителя»), `1` `FROZEN` («Стоп-кадр»), `2` `REAL` («Реальная скорость»). |
| `appearanceIn` | `mAppearanceIn` | `EnumArrayProperty<SliderAppearanceIn>` | «Появление». | `0` | `0` `NONE`, `1` `FADE`, `2` `FROM_LEFT`, `3` `FROM_RIGHT`, `4` `FROM_TOP`, `5` `FROM_BOTTOM`, `6` `FROM_POINT`. |
| `appearanceOut` | `mAppearanceOut` | `EnumArrayProperty<SliderAppearanceOut>` | «Уход». | `0` | `0` `NONE`, `1` `FADE`, `2` `TO_LEFT`, `3` `TO_RIGHT`, `4` `TO_TOP`, `5` `TO_BOTTOM`, `6` `TO_POINT`. |
| `appearanceDuration` | `mAppearanceDuration` | `DoubleSpinnerProperty` | «Появление, с». | `1.0` | Число `>= 0.0`; шаг спиннера `0.1`. |
| `disappearanceDuration` | `mDisappearanceDuration` | `DoubleSpinnerProperty` | «Затухание, с». | `1.0` | Число `>= 0.0`; шаг спиннера `0.1`. |
| `pointX` | `mPointX` | `IntegerSpinnerProperty` | «Точка X». | `960` | Целое; базовые пиксели родителя. |
| `pointY` | `mPointY` | `IntegerSpinnerProperty` | «Точка Y». | `540` | Целое; базовые пиксели родителя. |

Формат значений определяют состояния SDK:

- `IntegerSpinnerProperty` -> `{"value": <int>}` (`IntegerState`);
- `DoubleSpinnerProperty` -> `{"value": <double>}` (`DoubleState`);
- `EnumArrayProperty` -> `{"value": <порядковый номер константы>}` (`IntegerState`). Читается номер, а не имя; недопустимый номер даёт первую константу.

Вложенные типы: [SliderTimeMode](RU-SliderTimeMode), [SliderAppearanceIn](RU-SliderAppearanceIn), [SliderAppearanceOut](RU-SliderAppearanceOut).

## Примеры

Слайдер: 10 секунд на слайд, пауза 2 секунды, реальная скорость, въезд слева и выезд вправо за 0.5 секунды:

```json
{
  "name": "com.velitask.plagin.official.slider",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "sliderProject": {},
      "slideDuration": { "value": 10 },
      "pauseDuration": { "value": 2 },
      "timeMode": { "value": 2 },
      "appearanceIn": { "value": 2 },
      "appearanceOut": { "value": 3 },
      "appearanceDuration": { "value": 0.5 },
      "disappearanceDuration": { "value": 0.5 },
      "pointX": { "value": 960 },
      "pointY": { "value": 540 }
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`slider`) нельзя менять без миграции.
- Имена properties (`sliderProject`, `slideDuration`, `pauseDuration`, `timeMode`, `appearanceIn`, `appearanceOut`, `appearanceDuration`, `disappearanceDuration`, `pointX`, `pointY`) нельзя переименовывать без миграции.
- Номера констант `SliderTimeMode`, `SliderAppearanceIn` и `SliderAppearanceOut` сохраняются в файлах: порядок констант в enum менять нельзя.
- Порядок properties влияет в основном на UI, а загрузка persisted state идёт по именам; переименование опаснее перестановки.
