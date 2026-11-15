# PowerBalanceBadPointFilter

[Вверх](RU-Code) | [Предыдущий](RU-CyclingPowerBadPointFilter) | [Следующий](RU-ElevationBadPointFilter) | [English](PowerBalanceBadPointFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [PowerBalanceBadPointFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/PowerBalanceBadPointFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.PowerBalanceSensorAtom;

/* Плохие точки баланса мощности. */
public final class PowerBalanceBadPointFilter extends BadPointFilter<PowerBalanceSensorAtom> {

    /* Стабильное имя шага в планах и настройках. */
    public static final String NAME = "powerBalanceBadPoint";

    public PowerBalanceBadPointFilter() {
        /* Версия шага 1; атом сенсора — PowerBalanceSensorAtom. */
        super(NAME, 1, PowerBalanceSensorAtom.class);
    }

    @Override
    /* Доля мощности правой ноги, %. */
    protected double value(PowerBalanceSensorAtom atom) {
        return atom.rightPercent;
    }
}
```

## Назначение

`PowerBalanceBadPointFilter` — фильтр «Плохие точки баланса мощности» для сенсора `PowerBalanceSensorAtom`. Отбрасывает значения, которым нельзя верить: сразу после паузы, вне границ, со слишком быстрым скачком или одиночным всплеском. Весь алгоритм и десять параметров — в базовом классе [BadPointFilter](RU-BadPointFilter); класс лишь привязывает его к атому.

## Как работает

- **Имя и версия:** `powerBalanceBadPoint`, версия 1.
- **`value`** — поле `rightPercent` атома (доля правой ноги, %); доля левой ноги отдельно не проверяется. Параметры в единицах сенсора (`min`, `max`, `deviation`, `floor`) задаются в процентах; `maxRate` — в этих единицах в час.

**Где применяется.** Шаг зарегистрирован в `BuiltinScenarios`. В `FitImportPlan` — первый шаг сенсора баланса: `useRange = true`, `min = 0`, `max = 100`.

## Особенности и ограничения

- По умолчанию все параметры выключены (0 или `false`), и фильтр ничего не удаляет; значения задают планы импорта, пользователь может изменить их в настройках шага.
- Флажок «Проверять границы» без заданных границ отбросит все значения, кроме нуля (`min = max = 0` по умолчанию).
- Остальные особенности (порядок проверок, сравнение с последней принятой точкой, медианное окно всплесков) — в [BadPointFilter](RU-BadPointFilter).
