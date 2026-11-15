# FormulaParameters

[Вверх](RU-Code) | [Предыдущий](RU-GeoPreviewGenerator) | [Следующий](RU-BuiltinScenarios) | [English](FormulaParameters)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [FormulaParameters.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/FormulaParameters.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing;

import com.velitask.sdk.properties.BooleanProperty;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IntegerProperty;

/* Фабрика параметров формул обработки: единый способ создавать числовые поля и флажки шагов. */
public final class FormulaParameters {

    /* Условное «без ограничения» для границ: очень большое число вместо бесконечности. */
    public static final double NO_LIMIT = 1.0e9;

    /* Служебный класс: экземпляров не создаётся. */
    private FormulaParameters() {
    }

    /* Целое поле: значение и умолчание совпадают. */
    public static IntegerProperty integer(String name, String title, String description, int value) {
        IntegerProperty property = new IntegerProperty(value, name, title);
        property.setDefault(value);
        property.setDescription(description);
        return property;
    }

    /* Дробное поле не меньше нуля (диапазон спиннера по умолчанию). */
    public static DoubleSpinnerProperty decimal(String name, String title, String description, double value) {
        DoubleSpinnerProperty property = new DoubleSpinnerProperty(value, name, title);
        property.setDescription(description);
        return property;
    }

    /* Дробное поле со знаком: диапазон от -NO_LIMIT до NO_LIMIT. */
    public static DoubleSpinnerProperty signed(String name, String title, String description, double value) {
        DoubleSpinnerProperty property = new DoubleSpinnerProperty(value, name, title);
        property.setRange(-NO_LIMIT, NO_LIMIT);
        property.setDescription(description);
        return property;
    }

    /* Флажок: включено или выключено. */
    public static BooleanProperty flag(String name, String title, String description, boolean value) {
        BooleanProperty property = new BooleanProperty(value, name, title);
        property.setDescription(description);
        return property;
    }
}
```

## Назначение

`FormulaParameters` — набор фабричных методов, которыми формулы обработки плагина (паузы, фильтры, сжатие) создают свои параметры. Формула объявляет параметры через эти методы, а не вызывает конструкторы `IntegerProperty`, `DoubleSpinnerProperty` и `BooleanProperty` напрямую. Так у всех шагов одинаково заданы умолчание, описание и диапазон. Заголовок и описание приходят из строк локализации (ключи вида `Plugin.ImportStep.gaps.minStepSec.title`) и передаются в методы аргументами `title` и `description`.

## Как работает

**Данные.** Все методы принимают одни и те же четыре аргумента: `name` (стабильное имя параметра, по нему план импорта передаёт значение), `title` (заголовок в интерфейсе), `description` (подсказка), `value` (начальное значение, оно же значение по умолчанию). Возвращается готовое свойство SDK.

**Настройки.** Четыре фабрики:

| Метод | Тип свойства | Особенности |
|---|---|---|
| `integer(...)` | `IntegerProperty` | значение и умолчание (`setDefault`) задаются одним числом |
| `decimal(...)` | `DoubleSpinnerProperty` | диапазон спиннера по умолчанию: от 0 до `Double.MAX_VALUE`, шаг 0,1; умолчание задаёт конструктор |
| `signed(...)` | `DoubleSpinnerProperty` | диапазон от `-NO_LIMIT` до `NO_LIMIT` для значений, которые могут быть отрицательными |
| `flag(...)` | `BooleanProperty` | включено или выключено |

Константа `NO_LIMIT` равна `1.0e9`. Планы импорта DJI и DJI SRT передают её как «Верхняя граница» скорости, чтобы проверка границ отсекала только отрицательные значения.

**Рисование.** Класс ничего не рисует: он создаёт свойства, а их поля в настройках шага строит приложение.

Где применяется: `decimal(...)` — в `ToleranceCompress`, `AverageFilter`, `VectorAverageFilter`, `ExponentialFilter`, `DriftFilter`, `StayFilter`, `BadPointFilter`, `StepGaps`, `UnchangedGaps`, `StayGaps`, `ThresholdGaps`; `integer(...)` — в `StepGaps`; `signed(...)` — в `BadPointFilter` (нижняя и верхняя границы, нижний порог всплеска) и `ThresholdGaps` (пороги остановки и движения); `flag(...)` — в `BadPointFilter` (флажки проверок).

## Особенности и ограничения

- Конструктор приватный, класс `final`: это набор статических методов.
- `decimal(...)` не допускает отрицательных значений: для них нужен `signed(...)`. Сверху `decimal(...)` не ограничен.
- Явный `setDefault` вызывается только в `integer(...)`; у остальных фабрик умолчание задаёт конструктор свойства.
- Описание задаётся через `setDescription(...)`; пустой текст фабрика не проверяет.
- Имена параметров (`name`) — часть соглашения с планами импорта и сохранёнными значениями: переименование делает прежние значения неприменимыми.
