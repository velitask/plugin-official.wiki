# Текст уклона JSON

[К списку](RU-User-JSON) | [Описание индикатора](RU-User-SlopeTextIndicator) | [English](User-JSON-SlopeTextIndicator)

## Назначение

Эта страница описывает JSON-шаблон индикатора `slopeText` для ручного редактирования `.vttp`.

## Полный шаблон

```json
{
  "name": "com.velitask.plagin.official.slopeText",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Slope": {},
      "font": {"name":"Dialog","style":{"value":0},"size":{"value":48},"color":{"r":255,"g":255,"b":255,"a":255}},
      "textAlign": {"value":0},
      "measurement": {"system":{"value":0},"unit":{"value":0},"format":{"value":0}},
      "textTemplate": {"template":"{type} {pc}% ({curr}{currUnit} / {length}{lengthUnit})","vars":{"type":"%s","typec":"%s","pc":"%.1f","curr":"%.1f","currUnit":"%s","length":"%.1f","lengthUnit":"%s","height":"%.1f","heightUnit":"%s","ele":"%.1f","eleUnit":"%s","eleCurr":"%.1f","up":"%.1f","down":"%.1f"}}
    }
  }
}
```

## Настройки

### Slope

Выбирает датчик уклона.

```json
{
  "Slope": {}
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
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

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

### measurement

Выбирает единицы расстояния и высоты.

```json
{
  "measurement": {"system":{"value":0},"unit":{"value":0},"format":{"value":0}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| value или вложенные поля | зависит от типа настройки | Хранит значение настройки. |

### textTemplate

Задаёт текст и переменные уклона.

```json
{
  "textTemplate": {"template":"{type} {pc}% ({curr}{currUnit} / {length}{lengthUnit})","vars":{"type":"%s","typec":"%s","pc":"%.1f","curr":"%.1f","currUnit":"%s","length":"%.1f","lengthUnit":"%s","height":"%.1f","heightUnit":"%s","ele":"%.1f","eleUnit":"%s","eleCurr":"%.1f","up":"%.1f","down":"%.1f"}}
}
```

| Поле | Значения | Что делает |
|---|---|---|
| template | строка с переменными в фигурных скобках | Итоговый текст. |
| vars | объект форматов переменных | Форматирует значения переменных. |









