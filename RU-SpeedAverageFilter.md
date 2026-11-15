# SpeedAverageFilter

[Вверх](RU-Code) | [Предыдущий](RU-AverageFilter) | [Следующий](RU-VectorAverageFilter) | [English](SpeedAverageFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedAverageFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/SpeedAverageFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.SpeedSensorAtom;

/* Сглаживание средним для скорости. Атом скорости хранит целое число в тысячных долях км/ч. */
public final class SpeedAverageFilter extends AverageFilter<SpeedSensorAtom> {

    /* Стабильное имя шага в планах импорта и в сохранённых настройках. */
    public static final String NAME = "speedAverage";

    /* Сколько единиц хранения в одном км/ч. */
    private static final double UNITS_PER_KMH = 1000d;

    /* Версия логики шага — 1; работает с атомами SpeedSensorAtom. */
    public SpeedAverageFilter() {
        super(NAME, 1, SpeedSensorAtom.class);
    }

    /* Для расчёта скорость переводится в км/ч. */
    @Override
    protected double value(SpeedSensorAtom atom) {
        return atom.speed / UNITS_PER_KMH;
    }

    /* Обратно записывается округлённое целое. */
    @Override
    protected void setValue(SpeedSensorAtom atom, double value) {
        atom.speed = (int) Math.round(value * UNITS_PER_KMH);
    }
}
```

## Назначение

Шаг «Сглаживание средним: скорость» заменяет каждое значение скорости средним за окно вокруг него. Убирает дрожание, но смягчает и резкие разгоны (описание из строки `Plugin.ImportStep.speedAverage.description`). Это единственная конкретная реализация [AverageFilter](RU-AverageFilter).

## Как работает

Весь алгоритм — в базовых классах: [AverageFilter](RU-AverageFilter) (параметр `windowSec`, расчёт через [WindowAverage](RU-WindowAverage)) и [ValueFilter](RU-ValueFilter) (чтение, запись, пересчёт приращений). Класс добавляет два метода:

- `value(atom)` отдаёт `atom.speed / 1000` — скорость в км/ч;
- `setValue(atom, value)` записывает `Math.round(value * 1000)` в `atom.speed` (тип `int`, тысячные доли км/ч).

Приращение `speedDelta` пересчитывает базовый класс (`SpeedSensorAtom.setDeltaTo`).

Шаг зарегистрирован в `BuiltinScenarios.steps()`, то есть доступен как этап обработки. Ни в одном из встроенных планов импорта (`processing/plans`) он сейчас не используется: пользователь или автор плагина добавляют его сами, параметр `windowSec` по умолчанию 0.

## Особенности и ограничения

- Точность после сглаживания — 0,001 км/ч (округление до целого в единицах хранения).
- Значение записывается только если оно изменилось по сравнению с исходным.
- Скорость сглаживается как обычное число: если нужно убрать выбросы, а не шум, отбраковку плохих точек (`SpeedBadPointFilter`) ставят до среднего.
