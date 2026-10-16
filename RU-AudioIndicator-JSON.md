# AudioIndicator JSON

[Вверх](RU-Developer) | [Код](RU-AudioIndicator) | [English](AudioIndicator-JSON)

## Назначение

Эта страница описывает persisted-формат индикатора `audio` в проекте, Mixel и шаблонах. Пользовательскую инструкцию по ручному `.vttp` см. на странице [Аудио JSON](RU-User-JSON-AudioIndicator).

## Два режима сохранения

Индикатор сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: выбранный аудиоисточник, текущие значения свойств, размер и положение слоя.
- `toJSON(true)` — шаблон: значения свойств без привязки к проекту и описание размещения слоя (`maket`). `AudioSourceProperty.toJSON(true)` возвращает пустой объект, поэтому выбранный источник в шаблон не попадает.

## Общая обёртка индикатора

```json
{
  "name": "com.velitask.plagin.official.audio",
  "data": {
    "properties": {}
  }
}
```

| Часть | Значение |
|---|---|
| uid плагина | `com.velitask.plagin.official` |
| имя индикатора | `audio` |

## Реальное состояние микселя

В реальном Mixel рядом с `properties` хранятся размер и положение слоя. Точная форма этих `State`-полей зависит от текущего runtime, поэтому показана сокращённая структура; свойства показаны полностью.

```json
{
  "name": "com.velitask.plagin.official.audio",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "audioSource": {"sourceId": {"value": 5}},
      "windowSeconds": {"value": 10},
      "audioEnabled": {"value": true},
      "volume": {"value": 100}
    }
  }
}
```

`sourceId` — идентификатор источника внутри проекта; `0` или отсутствие ключа означает «источник не выбран».

## Состояние шаблона

В шаблоне вместо `size` и `positionInParent` пишется `maket`. При экспорте шаблона из приложения слой записывается пропорциональным макетом (`preset: "proportional"` с долями `x`, `y`, `w`, `h`), вручную можно задать `auto`: размещение берётся из `defineMaket(...)` — левый нижний угол, отступ 50 справа и снизу, размер 480×120. Источник в шаблоне отсутствует: `audioSource` — пустой объект.

```json
{
  "name": "com.velitask.plagin.official.audio",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "audioSource": {},
      "windowSeconds": {"value": 10},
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
| `audioSource` | `mAudio` | `AudioSourceProperty` | Выбранный аудиоисточник. | Не выбран; в шаблоне `{}`. |
| `windowSeconds` | `mWindowSeconds` | `IntegerSliderProperty` | Ширина окна осциллограммы в секундах. | `10`, диапазон `2..60` |
| `audioEnabled` | `mAudioEnabled` | `BooleanProperty` | Воспроизводить звук источника. | `true` |
| `volume` | `mVolume` | `IntegerSliderProperty` | Громкость в процентах. | `100`, диапазон `0..100` |

### audioSource

| Ключ | Значения | Смысл |
|---|---|---|
| `sourceId.value` | целое, `0` — не выбран | Идентификатор аудиоисточника в проекте. Сохраняется только в реальном состоянии. |

Допускаются только источники типа «аудио». У индикатора нет адаптивного режима: используется ровно сохранённый `sourceId`. Ключ `sensorId` у источников нет.

### windowSeconds

`IntegerSliderProperty` сохраняет `{"value": N}`, диапазон `2..60`. Если окно длиннее источника, оно сокращается до длительности источника. При установке значения из интерфейса оно ограничивается диапазоном; при чтении JSON значение в диапазон не приводится.

### audioEnabled

`BooleanProperty` сохраняется как `{"value": true|false}`. При `false` `resolveVoice` возвращает `null` и звук не воспроизводится; осциллограмма продолжает рисоваться.

### volume

`IntegerSliderProperty` сохраняет `{"value": N}`; допустимы `0..100`, итоговая громкость — `N / 100`. Свойство читается в `resolveVoice(TickContext)` только при `audioEnabled = true`.

## Примеры

Короткое окно (4 секунды), звук выключен:

```json
{
  "name": "com.velitask.plagin.official.audio",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "audioSource": {},
      "windowSeconds": {"value": 4},
      "audioEnabled": {"value": false},
      "volume": {"value": 100}
    }
  }
}
```

## Совместимость

- `VelitaskPlagin.getUID()` (`com.velitask.plagin.official`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`audio`) нельзя менять без миграции.
- Имена properties (`audioSource`, `windowSeconds`, `audioEnabled`, `volume`) нельзя переименовывать без миграции: загрузка идёт по именам, переименование опаснее перестановки.
- Цвета осциллограммы заданы в коде и в JSON не сохраняются.
- Звуком управляет именно `resolveVoice`; устаревшие поля звука самого `AudioSourceProperty` в JSON индикатора не используются.
