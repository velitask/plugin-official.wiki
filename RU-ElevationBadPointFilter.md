# ElevationBadPointFilter

[Вверх](RU-Code) | [Предыдущий](RU-PowerBalanceBadPointFilter) | [Следующий](RU-SlopeBadPointFilter) | [English](ElevationBadPointFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [ElevationBadPointFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/ElevationBadPointFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.ElevationSensorAtom;

/* Плохие точки высоты. */
public final class ElevationBadPointFilter extends BadPointFilter<ElevationSensorAtom> {

    /* Стабильное имя шага в планах и настройках. */
    public static final String NAME = "elevationBadPoint";

    /* Высота в атоме хранится в тысячных долях метра. */
    private static final double UNITS_PER_METER = 1000d;

    public ElevationBadPointFilter() {
        /* Версия шага 1; атом сенсора — ElevationSensorAtom. */
        super(NAME, 1, ElevationSensorAtom.class);
    }

    @Override
    /* Высота в метрах. */
    protected double value(ElevationSensorAtom atom) {
        return atom.elevation / UNITS_PER_METER;
    }
}
```

## Назначение

`ElevationBadPointFilter` — фильтр «Плохие точки высоты» для сенсора `ElevationSensorAtom`. Отбрасывает значения, которым нельзя верить: сразу после паузы, вне границ, со слишком быстрым скачком или одиночным всплеском. Весь алгоритм и десять параметров — в базовом классе [BadPointFilter](RU-BadPointFilter); класс лишь привязывает его к атому.

## Как работает

- **Имя и версия:** `elevationBadPoint`, версия 1.
- **`value`** — поле `elevation` атома, делённое на 1000: фильтр работает в метрах (константа `UNITS_PER_METER`). Параметры в единицах сенсора (`min`, `max`, `deviation`, `floor`) задаются в метрах; `maxRate` — в этих единицах в час.

**Где применяется.** Шаг зарегистрирован в `BuiltinScenarios`. В `GoproImportPlan` — первый шаг сенсора высоты: `settleSec = 8` (сенсор высоты в этом плане помечен `disabled()`). В других встроенных планах не используется.

## Особенности и ограничения

- По умолчанию все параметры выключены (0 или `false`), и фильтр ничего не удаляет; значения задают планы импорта, пользователь может изменить их в настройках шага.
- Флажок «Проверять границы» без заданных границ отбросит все значения, кроме нуля (`min = max = 0` по умолчанию).
- Остальные особенности (порядок проверок, сравнение с последней принятой точкой, медианное окно всплесков) — в [BadPointFilter](RU-BadPointFilter).
