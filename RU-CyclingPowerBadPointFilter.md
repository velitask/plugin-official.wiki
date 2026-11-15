# CyclingPowerBadPointFilter

[Вверх](RU-Code) | [Предыдущий](RU-SpeedBadPointFilter) | [Следующий](RU-PowerBalanceBadPointFilter) | [English](CyclingPowerBadPointFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [CyclingPowerBadPointFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/CyclingPowerBadPointFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.CyclingPowerSensorAtom;

/* Плохие точки мощности. */
public final class CyclingPowerBadPointFilter extends BadPointFilter<CyclingPowerSensorAtom> {

    /* Стабильное имя шага в планах и настройках. */
    public static final String NAME = "cyclingPowerBadPoint";

    public CyclingPowerBadPointFilter() {
        /* Версия шага 1; атом сенсора — CyclingPowerSensorAtom. */
        super(NAME, 1, CyclingPowerSensorAtom.class);
    }

    @Override
    /* Мощность, Вт. */
    protected double value(CyclingPowerSensorAtom atom) {
        return atom.power;
    }
}
```

## Назначение

`CyclingPowerBadPointFilter` — фильтр «Плохие точки мощности» для сенсора `CyclingPowerSensorAtom`. Отбрасывает значения, которым нельзя верить: сразу после паузы, вне границ, со слишком быстрым скачком или одиночным всплеском. Весь алгоритм и десять параметров — в базовом классе [BadPointFilter](RU-BadPointFilter); класс лишь привязывает его к атому.

## Как работает

- **Имя и версия:** `cyclingPowerBadPoint`, версия 1.
- **`value`** — поле `power` атома без пересчёта (Вт). Параметры в единицах сенсора (`min`, `max`, `deviation`, `floor`) задаются в ваттах; `maxRate` — в этих единицах в час.

**Где применяется.** Шаг зарегистрирован в `BuiltinScenarios`. В `FitImportPlan` — первый шаг сенсора мощности: границы не включены, зато настроен поиск всплесков: `windowSec = 5`, `deviation = 1000`, `floor = 1500`. Значение от 1500 Вт и выше, отличающееся от медианы окна в 5 секунд на 1000 Вт и более, отбрасывается.

## Особенности и ограничения

- По умолчанию все параметры выключены (0 или `false`), и фильтр ничего не удаляет; значения задают планы импорта, пользователь может изменить их в настройках шага.
- Флажок «Проверять границы» без заданных границ отбросит все значения, кроме нуля (`min = max = 0` по умолчанию).
- Остальные особенности (порядок проверок, сравнение с последней принятой точкой, медианное окно всплесков) — в [BadPointFilter](RU-BadPointFilter).
