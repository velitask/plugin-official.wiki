# Текст времени JSON

[К списку](RU-User-JSON) | [Описание индикатора](RU-User-TimeTextIndicator) | [English](User-JSON-TimeTextIndicator)

## Назначение

Эта страница описывает JSON-шаблон индикатора `timeText` для ручного редактирования `.vttp`.

## Полный шаблон

```json
{
  "name": "com.velitask.plagin.official.timeText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "font": {"name":"Dialog","style":{"value":0},"size":{"value":48},"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":0},
      "timeZone": {"value":""},
      "timeFormat": {"value":"dd.MM.yyyy HH:mm:ss"},
      "durationFormat": {"value":"HH:mm:ss"},
      "textTemplate": {"template":"Время {curr} / прошло {passed}","vars":{"curr":"%s","tzid":"%s","passed":"%s","left":"%s"}}
    }
  }
}
```

## Настройки

### font

Меняет шрифт и цвет текста.

```json
{
  "font": {"name":"Dialog","style":{"value":0},"size":{"value":48},"color":{"r":255,"g":255,"b":255,"a":255}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### textAlign

Выравнивает текст.

```json
{
  "textAlign": {"value":0}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### timeZone

Выбирает часовой пояс.

```json
{
  "timeZone": {"value":""}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### timeFormat

Задаёт формат даты и времени.

```json
{
  "timeFormat": {"value":"dd.MM.yyyy HH:mm:ss"}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### durationFormat

Задаёт формат прошедшего и оставшегося времени.

```json
{
  "durationFormat": {"value":"HH:mm:ss"}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### textTemplate

Задаёт итоговую строку с переменными времени.

```json
{
  "textTemplate": {"template":"Время {curr} / прошло {passed}","vars":{"curr":"%s","tzid":"%s","passed":"%s","left":"%s"}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| template | строка с переменными в фигурных скобках | Итоговый текст. |
| vars | объект форматов переменных | Форматирует значения переменных. |









