# Линия JSON

[К списку](RU-User-JSON) | [Описание индикатора](RU-User-LineIndicator) | [English](User-JSON-LineIndicator)

## Назначение

Эта страница описывает JSON-шаблон индикатора `line` для ручного редактирования `.vttp`.

## Полный шаблон

```json
{
  "name": "com.velitask.plagin.official.line",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "line": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""}},
      "direction": {"value":0}
    }
  }
}
```

## Настройки

### line

Настраивает цвет, толщину, стиль и пунктир.

```json
{
  "line": {"lineColor":{"r":255,"g":255,"b":255,"a":255},"thickness":{"value":1},"style":{"value":0},"dashPattern":{"value":""}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### direction

Выбирает горизонталь, вертикаль или диагональ.

```json
{
  "direction": {"value":0}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |









