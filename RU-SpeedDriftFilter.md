# SpeedDriftFilter

[Вверх](RU-Code) | [Предыдущий](RU-DriftFilter) | [Следующий](RU-StayFilter) | [English](SpeedDriftFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedDriftFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/SpeedDriftFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.SpeedSensorAtom;

/* Обнуление дрейфа скорости на стоянке. */
public final class SpeedDriftFilter extends DriftFilter<SpeedSensorAtom> {

    /* Стабильное имя шага в планах и настройках. */
    public static final String NAME = "speedDrift";

    /* Скорость в атоме хранится в тысячных долях км/ч. */
    private static final double UNITS_PER_KMH = 1000d;
    /* Делитель перевода км/ч в м/с. */
    private static final double KMH_PER_MS = 3.6;
    /* Миллисекунд в секунде: длительность атома хранится в мс. */
    private static final double MS_PER_SEC = 1000d;

    public SpeedDriftFilter() {
        /* Версия шага 1; атом сенсора — SpeedSensorAtom. */
        super(NAME, 1, SpeedSensorAtom.class);
    }

    @Override
    /* Скорость в км/ч. */
    protected double value(SpeedSensorAtom atom) {
        return atom.speed / UNITS_PER_KMH;
    }

    @Override
    /* Обратный перевод с округлением до целого числа тысячных км/ч. */
    protected void setValue(SpeedSensorAtom atom, double value) {
        atom.speed = (int) Math.round(value * UNITS_PER_KMH);
    }

    @Override
    /* Смещение за шаг: скорость в м/с на длительность атома в секундах. */
    protected double shiftMeters(SpeedSensorAtom atom) {
        return value(atom) / KMH_PER_MS * atom.duration / MS_PER_SEC;
    }
}
```

## Назначение

`SpeedDriftFilter` — шаг «Дрейф скорости на стоянке». Обнуляет малую скорость, которую приёмник GPS показывает на месте. Алгоритм и параметры `speedBelow`, `shiftBelow` — в [DriftFilter](RU-DriftFilter); здесь — скорость и расчёт смещения для атома `SpeedSensorAtom`.

## Как работает

- **Имя и версия:** `speedDrift`, версия 1.
- **`value`** — `atom.speed / 1000`: скорость в км/ч.
- **`setValue`** — `atom.speed = (int) Math.round(value * 1000)`: запись обратно с округлением.
- **`shiftMeters`** — `value(atom) / 3.6 * atom.duration / 1000`: скорость в м/с (деление км/ч на 3,6), умноженная на длительность атома в секундах (`duration` — в миллисекундах). Получается оценка смещения за шаг записи.

**Где применяется.** В `GoproImportPlan` в сценарии скорости: `SpeedBadPointFilter` → `ExplicitGaps` → `SpeedDriftFilter` (`speedBelow = 4`) → `SpeedExponentialFilter` → `SameValueCompress`. Сенсор скорости в плане GoPro помечен `disabled()`.

## Особенности и ограничения

- Смещение — оценка по скорости и длительности атома, а не расстояние по координатам; с реально пройденным расстоянием оно не сверяется.
- В плане GoPro `shiftBelow` не задан, поэтому смещение не проверяется и обнуление идёт по одному порогу скорости.
- Скорость (`speed`) целая: после записи значения округляются до 0,001 км/ч. Обнулённая скорость записывается как 0.
