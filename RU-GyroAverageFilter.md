# GyroAverageFilter

[Вверх](RU-Code) | [Предыдущий](RU-AccelAverageFilter) | [Следующий](RU-OrientAverageFilter) | [English](GyroAverageFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GyroAverageFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/GyroAverageFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.GyroscopeSensorAtom;

/* Сглаживание средним для гироскопа: угловая скорость по трём осям. */
public final class GyroAverageFilter extends VectorAverageFilter<GyroscopeSensorAtom> {

    /* Стабильное имя шага в планах импорта. */
    public static final String NAME = "gyroAverage";

    /* Версия логики шага — 1; атомы GyroscopeSensorAtom. */
    public GyroAverageFilter() {
        super(NAME, 1, GyroscopeSensorAtom.class);
    }

    /* Три компоненты: x, y, z. */
    @Override
    protected int components() {
        return 3;
    }

    /* Индекс 0, 1, 2 — оси x, y, z; другой индекс — IndexOutOfBoundsException. */
    @Override
    protected double component(GyroscopeSensorAtom atom, int index) {
        return switch (index) {
            case 0 -> atom.x;
            case 1 -> atom.y;
            case 2 -> atom.z;
            default -> throw new IndexOutOfBoundsException(index);
        };
    }

    /* Поля x, y, z — double, значение пишется без округления. */
    @Override
    protected void setComponent(GyroscopeSensorAtom atom, int index, double value) {
        switch (index) {
            case 0 -> atom.x = value;
            case 1 -> atom.y = value;
            case 2 -> atom.z = value;
            default -> throw new IndexOutOfBoundsException(index);
        }
    }
}
```

## Назначение

Шаг «Сглаживание средним: вращение» заменяет каждое значение угловой скорости средним за окно вокруг него. Убирает шум и вибрацию датчика, но смягчает и короткие удары (строка `Plugin.ImportStep.gyroAverage.description`). Реализация [VectorAverageFilter](RU-VectorAverageFilter) для `GyroscopeSensorAtom`.

## Как работает

Алгоритм — в [VectorAverageFilter](RU-VectorAverageFilter). Класс задаёт состав атома: три компоненты `x`, `y`, `z` (`double`, угловая скорость в °/с, как в подписи допуска [GyroToleranceCompress](RU-GyroToleranceCompress)); значения записываются как есть, без округления; `period()` не переопределён.

Используется планом импорта GoPro: окно 0,04 с, сенсор в плане по умолчанию отключён; следующий этап — [GyroToleranceCompress](RU-GyroToleranceCompress). Шаг также зарегистрирован в `BuiltinScenarios.steps()`.

## Особенности и ограничения

- Оси сглаживаются независимо.
- Поля `double`: в отличие от акселерометра, округления нет, поэтому после усреднения значения могут отличаться от исходных в последних разрядах и записываться, даже когда ряд почти постоянный.
- Умолчание окна 0: без явного значения в плане шаг ничего не меняет.
