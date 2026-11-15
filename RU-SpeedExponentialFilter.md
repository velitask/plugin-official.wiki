# SpeedExponentialFilter

[Вверх](RU-Code) | [Предыдущий](RU-ExponentialFilter) | [Следующий](RU-DriftFilter) | [English](SpeedExponentialFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedExponentialFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/SpeedExponentialFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.SpeedSensorAtom;

/* Плавное сглаживание скорости; значения алгоритма — км/ч. */
public final class SpeedExponentialFilter extends ExponentialFilter<SpeedSensorAtom> {

    /* Стабильное имя шага в планах и настройках. */
    public static final String NAME = "speedExponential";

    /* Скорость в атоме хранится в тысячных долях км/ч. */
    private static final double UNITS_PER_KMH = 1000d;

    public SpeedExponentialFilter() {
        /* Версия шага 1; атом сенсора — SpeedSensorAtom. */
        super(NAME, 1, SpeedSensorAtom.class);
    }

    @Override
    /* Читает скорость в км/ч. */
    protected double value(SpeedSensorAtom atom) {
        return atom.speed / UNITS_PER_KMH;
    }

    @Override
    /* Записывает скорость обратно: округление до целого числа тысячных км/ч. */
    protected void setValue(SpeedSensorAtom atom, double value) {
        atom.speed = (int) Math.round(value * UNITS_PER_KMH);
    }
}
```

## Назначение

`SpeedExponentialFilter` — шаг «Плавное сглаживание: скорость». Применяет экспоненциальное сглаживание из [ExponentialFilter](RU-ExponentialFilter) к полю `speed` атома `SpeedSensorAtom`. Формула, параметр `alpha` и его умолчание (1 — без сглаживания) описаны в базовом классе; общий порядок работы — в [ValueFilter](RU-ValueFilter).

## Как работает

- **Имя и версия:** `speedExponential`, версия 1.
- **`value`** — `atom.speed / 1000`: скорость в км/ч (в атоме — в тысячных долях км/ч).
- **`setValue`** — `atom.speed = (int) Math.round(value * 1000)`: сглаженное значение переводится обратно и округляется до целого.

**Где применяется.** В `GoproImportPlan` в сценарии скорости: `SpeedBadPointFilter` → `ExplicitGaps` → `SpeedDriftFilter` → `SpeedExponentialFilter` (`alpha = 0.4`) → `SameValueCompress`. Сам сенсор скорости в плане GoPro помечен `disabled()`.

## Особенности и ограничения

- Шаг требует перед собой шаг пауз (по умолчанию для `FilterStep`): сглаживание не переходит через паузу.
- Скорость целая: сглаженные значения округляются до 0,001 км/ч, дробный остаток теряется.
- Шаг ничего не удаляет, число атомов не меняется.
