# Текст температуры JSON

[К списку](RU-User-JSON) | [Описание индикатора](RU-User-TemperatureTextIndicator) | [English](User-JSON-TemperatureTextIndicator)

## Назначение

Эта страница описывает JSON-шаблон индикатора `temperatureText` для ручного редактирования `.vttp`.

## Полный шаблон

```json
{
  "name": "com.velitask.plagin.official.temperatureText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Temperature": {},
      "font": {"name":"Dialog","style":{"value":0},"size":{"value":48},"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":0},
      "measurement": {"system":{"value":0},"format":{"value":1},"temperature":{"value":0}},
      "textTemplate": {"template":"{currNum} {currUnit}","vars":{"currNum":"%.1f","currUnit":"%s","celsius":"%.1f"}}
    }
  }
}
```

## Настройки

### Temperature

Выбирает температурный сенсор.

```json
{
  "Temperature": {}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| sourceId | id источника в проекте | В реальном Mixel выбирает источник данных. В шаблоне может отсутствовать. |
| sensorId | id сенсора в источнике | В реальном Mixel выбирает конкретный сенсор. В шаблоне может отсутствовать. |

### font

Меняет шрифт и цвет текста.

```json
{
  "font": {"name":"Dialog","style":{"value":0},"size":{"value":48},"color":{"r":255,"g":255,"b":255,"a":255}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| name | имя шрифта | Выбирает семейство шрифта. |
| style.value | число | Хранит стиль шрифта. |
| size.value | число | Размер шрифта. |
| color | `r/g/b/a` 0..255 | Цвет и прозрачность текста. |

### textAlign

Выравнивает текст внутри слоя.

```json
{
  "textAlign": {"value":0}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение выравнивания. |

### measurement

Выбирает систему измерения, шкалу температуры и формат подписи единицы.

```json
{
  "measurement": {"system":{"value":0},"format":{"value":1},"temperature":{"value":0}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| system.value | `0` inherit, `1` metric, `2` imperial, `3` nautical, `4` mixed | Выбирает общую систему измерения или наследование глобальных настроек. |
| format.value | `0` full, `1` normal, `2` short, `3` symbol | Выбирает формат подписи единицы. |
| temperature.value | `0` Celsius, `1` Fahrenheit, `2` Kelvin | Выбирает температурную шкалу. |

При `system.value = 0` индикатор наследует глобальные настройки единиц, а конкретная шкала может не использоваться runtime'ом.

### textTemplate

Задаёт текст текущей температуры. В шаблоне доступны преобразованное значение, его единица и исходная температура в Цельсиях.

```json
{
  "textTemplate": {"template":"{currNum} {currUnit}","vars":{"currNum":"%.1f","currUnit":"%s","celsius":"%.1f"}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| template | строка с переменными в фигурных скобках | Итоговый текст. |
| vars | объект форматов переменных | Форматирует значения переменных. |

#### Переменные шаблона

| Переменная | Формат по умолчанию | Что показывает |
|---|---|---|
| `{currNum}` | `%.1f` | Текущая температура в выбранной шкале. |
| `{currUnit}` | `%s` | Единица измерения для `{currNum}`. |
| `{celsius}` | `%.1f` | Текущая температура в градусах Цельсия, независимо от выбранной шкалы. |
