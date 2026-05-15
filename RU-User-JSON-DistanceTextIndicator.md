# Дистанция Текст JSON

[К списку](RU-User-JSON) | [Описание индикатора](RU-User-DistanceTextIndicator) | [English](User-JSON-DistanceTextIndicator)

## Назначение

Эта страница описывает JSON-шаблон индикатора `distanceText` для ручного редактирования `.vttp`.

## Полный шаблон

```json
{
  "name": "com.velitask.plagin.official.distanceText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Distance": {},
      "textAlign": {"value":0},
      "valueText": {"name":"Dialog","style":{"value":0},"size":{"value":48},"color":{"r":255,"g":255,"b":255,"a":255}},
      "unitFont": {"name":"Dialog","style":{"value":0},"size":{"value":28}},
      "measurement": {"system":{"value":0},"unit":{"value":0},"format":{"value":0}},
      "textTemplate": {"template":"{currNum} {currUnit} из {fullNum} {fullUnit}","vars":{"currNum":"%.2f","currUnit":"%s","fullNum":"%.0f","fullUnit":"%s"}}
    }
  }
}
```

## Настройки

### Distance

Выбирает датчик дистанции.

```json
{
  "Distance": {}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| sourceId | id источника в проекте | В реальном Mixel выбирает источник данных. В шаблоне может отсутствовать. |
| sensorId | id сенсора в источнике | В реальном Mixel выбирает конкретный сенсор. В шаблоне может отсутствовать. |

### textAlign

Выравнивает текст внутри слоя.

```json
{
  "textAlign": {"value":0}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### valueText

Меняет шрифт числа.

```json
{
  "valueText": {"name":"Dialog","style":{"value":0},"size":{"value":48},"color":{"r":255,"g":255,"b":255,"a":255}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### unitFont

Меняет шрифт единицы измерения.

```json
{
  "unitFont": {"name":"Dialog","style":{"value":0},"size":{"value":28}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### measurement

Выбирает систему измерения, единицу и формат подписи.

```json
{
  "measurement": {"system":{"value":0},"unit":{"value":0},"format":{"value":0}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### textTemplate

Задаёт строку дистанции. В шаблоне доступны текущая дистанция, полная дистанция и их единицы измерения.

```json
{
  "textTemplate": {"template":"{currNum} {currUnit} из {fullNum} {fullUnit}","vars":{"currNum":"%.2f","currUnit":"%s","fullNum":"%.0f","fullUnit":"%s"}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| template | строка с переменными в фигурных скобках | Итоговый текст. |
| vars | объект форматов переменных | Форматирует значения переменных. |

#### Переменные шаблона

| Переменная | Формат по умолчанию | Что показывает |
|---|---|---|
| `{currNum}` | `%.2f` | Текущая дистанция от начала трека до текущего момента. |
| `{currUnit}` | `%s` | Единица измерения для `{currNum}`. |
| `{fullNum}` | `%.0f` | Полная дистанция трека по последнему атому датчика. |
| `{fullUnit}` | `%s` | Единица измерения для `{fullNum}`. |

