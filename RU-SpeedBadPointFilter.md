# SpeedBadPointFilter

[Вверх](RU-Code) | [Предыдущий](RU-HeartBadPointFilter) | [Следующий](RU-CyclingPowerBadPointFilter) | [English](SpeedBadPointFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedBadPointFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/SpeedBadPointFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.SpeedSensorAtom;

/* Плохие точки скорости. */
public final class SpeedBadPointFilter extends BadPointFilter<SpeedSensorAtom> {

    /* Стабильное имя шага в планах и настройках. */
    public static final String NAME = "speedBadPoint";

    /* В атоме скорость хранится в тысячных долях км/ч. */
    private static final double UNITS_PER_KMH = 1000d;

    public SpeedBadPointFilter() {
        /* Версия шага 1; атом сенсора — SpeedSensorAtom. */
        super(NAME, 1, SpeedSensorAtom.class);
    }

    @Override
    /* Скорость в км/ч. */
    protected double value(SpeedSensorAtom atom) {
        return atom.speed / UNITS_PER_KMH;
    }
}
```

## Назначение

`SpeedBadPointFilter` — фильтр «Плохие точки скорости» для сенсора `SpeedSensorAtom`. Отбрасывает значения, которым нельзя верить: сразу после паузы, вне границ, со слишком быстрым скачком или одиночным всплеском. Весь алгоритм и десять параметров — в базовом классе [BadPointFilter](RU-BadPointFilter); класс лишь привязывает его к атому.

## Как работает

- **Имя и версия:** `speedBadPoint`, версия 1.
- **`value`** — поле `speed` атома, делённое на 1000: в атоме скорость хранится в тысячных долях км/ч, фильтр работает в км/ч (константа `UNITS_PER_KMH`). Параметры в единицах сенсора (`min`, `max`, `deviation`, `floor`) задаются в км/ч; `maxRate` — в этих единицах в час.

**Где применяется.** Шаг зарегистрирован в `BuiltinScenarios`. Планы: `FitImportPlan` — `useRange = true`, `min = 0`, `max = 120`; `DjiImportPlan` и `DjiSrtImportPlan` — `useRange = true`, `min = 0`, `max = FormulaParameters.NO_LIMIT` (10^9, то есть отбрасываются только отрицательные скорости); `GoproImportPlan` — `settleSec = 8` (сенсор скорости в плане GoPro помечен `disabled()`).

## Особенности и ограничения

- По умолчанию все параметры выключены (0 или `false`), и фильтр ничего не удаляет; значения задают планы импорта, пользователь может изменить их в настройках шага.
- Флажок «Проверять границы» без заданных границ отбросит все значения, кроме нуля (`min = max = 0` по умолчанию).
- Остальные особенности (порядок проверок, сравнение с последней принятой точкой, медианное окно всплесков) — в [BadPointFilter](RU-BadPointFilter).
