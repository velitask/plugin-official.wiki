# SlopeBadPointFilter

[Вверх](RU-Code) | [Предыдущий](RU-ElevationBadPointFilter) | [Следующий](RU-ExponentialFilter) | [English](SlopeBadPointFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeBadPointFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/SlopeBadPointFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.SlopeSensorAtom;
import com.velitask.units.angle.Angle;

/* Плохие точки уклона: границы проверяются только после короткого отрезка. */
public final class SlopeBadPointFilter extends BadPointFilter<SlopeSensorAtom> {

    /* Стабильное имя шага в планах и настройках. */
    public static final String NAME = "slopeBadPoint";

    /* Короткий отрезок: не длиннее одного метра (в миллиметрах). */
    private static final long SHORT_DISTANCE_MM = 1000;

    public SlopeBadPointFilter() {
        /* Версия шага 2; атом сенсора — SlopeSensorAtom. */
        super(NAME, 2, SlopeSensorAtom.class);
    }

    @Override
    /* Уклон в процентах: slopePercent хранится в сотых долях процента. */
    protected double value(SlopeSensorAtom atom) {
        return Angle.slopePercentToPercent(atom.slopePercent);
    }

    @Override
    /* Границы действуют, только если предыдущий атом не длиннее 1 м. */
    protected boolean outOfRange(SlopeSensorAtom atom, SlopeSensorAtom previous) {
        return previous != null
                && previous.distanceDelta <= SHORT_DISTANCE_MM
                && super.outOfRange(atom, previous);
    }
}
```

## Назначение

`SlopeBadPointFilter` — фильтр «Плохие точки уклона» для вычисляемого сенсора уклона (`SlopeSensorAtom`). Отбрасывает значения уклона, которым нельзя верить: сразу после паузы, вне границ на очень коротком отрезке, со слишком быстрым скачком или одиночным всплеском. Общий алгоритм и параметры — в [BadPointFilter](RU-BadPointFilter).

## Как работает

- **Имя и версия:** `slopeBadPoint`, версия 2. Версия поднималась (в журнале изменений — раздел «Исправлено» про импорт GoPro и треков с уклоном): у уже импортированных источников уклон пересчитывается при следующем открытии проекта.
- **`value`** — `Angle.slopePercentToPercent(atom.slopePercent)`: поле хранится в сотых долях процента, результат — проценты (1550 → 15,5).
- **`outOfRange`** переопределён: границы `min` и `max` проверяются, только если есть предыдущий атом (`previous != null`) и его `distanceDelta` не больше 1000 мм (`SHORT_DISTANCE_MM`, один метр); после этого вызывается базовая проверка `super.outOfRange`.
- **Предыдущий атом** берётся из входного массива (`atoms[i - 1]`), а не из принятых.

**Где применяется.** Шаг стоит первым в сценарии вычисляемого сенсора `SLOPE` в `FitImportPlan` и `GoproImportPlan`: `useRange = true`, `min = -45`, `max = 45`. В обоих планах сценарий уклона помечен `disabled()`.

## Особенности и ограничения

- Первый атом проверку границ не проходит никогда (предыдущего нет).
- Отрезок длиннее метра по границам не проверяется. От нереального уклона на нём защищают скачок и всплеск, если они включены.
- Граница применяется к проценту уклона, а не к углу в градусах: ±45 % — это примерно ±24°.
