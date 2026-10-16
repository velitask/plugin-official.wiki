# VideoIndicator JSON

[Вверх](RU-Developer) | [Код](RU-VideoIndicator) | [English](VideoIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `video` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Видео JSON](RU-User-JSON-VideoIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: выбранный видеоисточник, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — шаблон: значения свойств без привязки к проекту и описание размещения слоя (`maket`). `VideoSourceProperty.toJSON(true)` возвращает пустой объект, поэтому выбранный источник в шаблон не попадает.

## Общая обёртка индикатора

Имя слоя строится из uid плагина и имени индикатора:

```json
{
  "name": "com.velitask.plagin.official.video",
  "data": {
    "properties": {}
  }
}
```

Стабильные части:

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `video` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма этих `State`-полей зависит от текущего runtime, поэтому показана сокращённая структура; свойства показаны полностью.

```json
{
  "name": "com.velitask.plagin.official.video",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "videoSource": {"sourceId": {"value": 12}},
      "adaptive": {"value": false},
      "fit": {"value": 0},
      "border": {
        "lineColor": {"r": 255, "g": 255, "b": 255, "a": 255},
        "thickness": {},
        "style": {"value": 0},
        "dashPattern": {"value": ""},
        "cornerRadius": {}
      },
      "audioEnabled": {"value": true},
      "volume": {"value": 100}
    }
  }
}
```

`sourceId` — идентификатор источника внутри проекта; `0` или отсутствие ключа означает «источник не выбран».

## Состояние шаблона

В шаблоне вместо `size` и `positionInParent` пишется `maket`. При экспорте шаблона из приложения слой записывается пропорциональным макетом (`preset: "proportional"` с долями `x`, `y`, `w`, `h`), вручную можно задать `auto`: тогда размещение берётся из `defineMaket(...)` индикатора — правый нижний угол, отступ 50 справа и снизу, размер 480×270. Источник в шаблоне отсутствует: `videoSource` — пустой объект.

```json
{
  "name": "com.velitask.plagin.official.video",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "videoSource": {},
      "adaptive": {"value": false},
      "fit": {"value": 0},
      "border": {
        "lineColor": {"r": 255, "g": 255, "b": 255, "a": 255},
        "thickness": {},
        "style": {"value": 0},
        "dashPattern": {"value": ""},
        "cornerRadius": {}
      },
      "audioEnabled": {"value": true},
      "volume": {"value": 100}
    }
  }
}
```

## Свойства

Порядок строк совпадает с `defineProperties()`.

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `videoSource` | `mVideo` | `VideoSourceProperty` | Выбранный видеоисточник. | Не выбран; в шаблоне `{}`. |
| `adaptive` | `mAdaptive` | `BooleanProperty` | Подбирать источник автоматически по текущему времени. | `false` |
| `fit` | `mFit` | `FitModeProperty` | Как кадр вписывается в слой. | `0` (`COVER`) |
| `border` | `mBorder` | `BorderProperty` | Рамка вокруг кадра. | Белая, толщина 1, сплошная, радиус 0. |
| `audioEnabled` | `mAudioEnabled` | `BooleanProperty` | Воспроизводить звук источника. | `true` |
| `volume` | `mVolume` | `IntegerSliderProperty` | Громкость в процентах. | `100`, диапазон `0..100` |

### videoSource

| Ключ | Значения | Смысл |
|---|---|---|
| `sourceId.value` | целое, `0` — не выбран | Идентификатор видеоисточника в проекте. Сохраняется только в реальном состоянии. |

Допускаются только источники типа «видео». Фактический источник на кадре определяется так: при `adaptive = false` — сохранённый `sourceId`; при `adaptive = true` — видеоисточник проекта, чей интервал времени содержит текущее время (при нескольких выигрывает начавшийся позже).

### adaptive, audioEnabled

`BooleanProperty` сохраняется как `{"value": true|false}`.

### fit

`FitModeProperty` (`EnumArrayProperty<FitMode>`) сохраняет индекс элемента `FitMode` как `{"value": N}`.

| `value` | `FitMode` | Поведение |
|---|---|---|
| `0` | `COVER` | Заполнить слой с сохранением пропорций, лишнее обрезается. |
| `1` | `CONTAIN` | Вписать целиком, возможны поля. |
| `2` | `FILL` | Растянуть на весь слой без сохранения пропорций. |
| `3` | `NONE` | Собственный размер, по центру. |

Индекс вне диапазона читается как `0`.

### border

`BorderProperty` — составное свойство: `LineProperty` плюс радиус скругления. Каждый дочерний ключ хранится отдельным объектом.

| Ключ | SDK type | Формат | Default | Смысл |
|---|---|---|---|---|
| `lineColor` | `ColorProperty` | `{"r","g","b","a"}`, каждое `0..255` | белый `255,255,255,255` | Цвет рамки (`a` — непрозрачность, `255` непрозрачно). |
| `thickness` | `ThicknessProperty` | `{"value": N}` | `1` | Толщина в пикселях, диапазон `0..50`; `0` — рамки нет. |
| `style` | `EnumArrayProperty<LineStyle>` | `{"value": N}` | `0` (`SOLID`) | Тип линии: `0` `SOLID`, `1` `DASH`, `2` `DOT`, `3` `DASH_DOT`, `4` `DASH_DOT_DOT`, `5` `LONG_DASH`, `6` `SHORT_DASH`, `7` `CUSTOM`. |
| `dashPattern` | `StringProperty` | `{"value": "12,6"}` | `""` | Паттерн штриха для `CUSTOM`. |
| `cornerRadius` | `CornerRadiusProperty` | `{"value": N}` | `0` | Радиус скругления в пикселях, диапазон `0..500`. |

`VideoIndicator.render()` использует только `lineColor`, `thickness` и `cornerRadius`; `style` и `dashPattern` сохраняются и редактируются, но на отрисовку не влияют. Диапазоны задаются при установке значения из интерфейса; при чтении JSON значение в диапазон не приводится. Для `thickness` и `cornerRadius` значение по умолчанию (`1` и `0`) в шаблоне записывается пустым объектом `{}` (ключ `value` отсутствует); при загрузке такой объект даёт значение по умолчанию. В реальном состоянии Mixel после изменения значения пишется `{"value": N}`.

Скины «framed» и «rounded» меняют только `lineColor` (белый), `thickness` (`4` / `0`) и `cornerRadius` (`0` / `30`).

### volume

`IntegerSliderProperty` сохраняет `{"value": N}`; допустимы `0..100`, итоговая громкость — `N / 100`. Свойство читается в `resolveVoice(TickContext)` только при `audioEnabled = true`.

## Примеры

Адаптивное видео с рамкой со скруглением и приглушённым звуком:

```json
{
  "name": "com.velitask.plagin.official.video",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "videoSource": {},
      "adaptive": {"value": true},
      "fit": {"value": 1},
      "border": {
        "lineColor": {"r": 255, "g": 255, "b": 255, "a": 255},
        "thickness": {"value": 4},
        "style": {"value": 0},
        "dashPattern": {"value": ""},
        "cornerRadius": {"value": 30}
      },
      "audioEnabled": {"value": true},
      "volume": {"value": 40}
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`video`) нельзя менять без миграции.
- Имена properties (`videoSource`, `adaptive`, `fit`, `border`, `audioEnabled`, `volume`) нельзя переименовывать без миграции: загрузка идёт по именам, переименование опаснее перестановки.
- Имена дочерних ключей `border` (`lineColor`, `thickness`, `style`, `dashPattern`, `cornerRadius`) определяются SDK и также должны оставаться стабильными.
- Индексы `fit` и `style` — порядковые номера констант `FitMode` и `LineStyle`; порядок констант менять нельзя.
- Звуком управляет именно `resolveVoice`; устаревшие поля звука самого `VideoSourceProperty` в JSON индикатора не используются.
