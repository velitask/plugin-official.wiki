# OrientAverageFilter

[Вверх](RU-Code) | [Предыдущий](RU-GyroAverageFilter) | [Следующий](RU-AttitudeAverageFilter) | [English](OrientAverageFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [OrientAverageFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/OrientAverageFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.OrientationSensorAtom;

/* Сглаживание средним для ориентации камеры: кватернион w, x, y, z. */
public final class OrientAverageFilter extends VectorAverageFilter<OrientationSensorAtom> {

    /* Стабильное имя шага в планах импорта. */
    public static final String NAME = "orientAverage";

    /* Версия логики шага — 1; атомы OrientationSensorAtom. */
    public OrientAverageFilter() {
        super(NAME, 1, OrientationSensorAtom.class);
    }

    /* Четыре компоненты кватерниона: w, x, y, z. */
    @Override
    protected int components() {
        return 4;
    }

    /* Индекс 0..3 — w, x, y, z; другой индекс — IndexOutOfBoundsException. */
    @Override
    protected double component(OrientationSensorAtom atom, int index) {
        return switch (index) {
            case 0 -> atom.w;
            case 1 -> atom.x;
            case 2 -> atom.y;
            case 3 -> atom.z;
            default -> throw new IndexOutOfBoundsException(index);
        };
    }

    /* Поля w, x, y, z — double, значение пишется без округления. */
    @Override
    protected void setComponent(OrientationSensorAtom atom, int index, double value) {
        switch (index) {
            case 0 -> atom.w = value;
            case 1 -> atom.x = value;
            case 2 -> atom.y = value;
            case 3 -> atom.z = value;
            default -> throw new IndexOutOfBoundsException(index);
        }
    }
}
```

## Назначение

Шаг «Сглаживание средним: ориентация камеры» заменяет каждое значение ориентации средним за окно вокруг него. Убирает шум и вибрацию датчика, но смягчает и короткие удары (строка `Plugin.ImportStep.orientAverage.description`). Реализация [VectorAverageFilter](RU-VectorAverageFilter) для `OrientationSensorAtom`.

## Как работает

Алгоритм — в [VectorAverageFilter](RU-VectorAverageFilter). Класс задаёт четыре компоненты кватерниона в порядке `w`, `x`, `y`, `z` (`double`); `period()` не переопределён, углов нет. Каждая компонента усредняется независимо.

Используется планом импорта GoPro: окно 0, то есть шаг в плане ничего не сглаживает; следующий этап — [OrientToleranceCompress](RU-OrientToleranceCompress). Сенсор в плане по умолчанию отключён. Шаг также зарегистрирован в `BuiltinScenarios.steps()`.

## Особенности и ограничения

- Среднее компонент кватерниона не является корректным средним поворота: результат не нормируется к единице. На малых окнах и плавном движении разница мала; на быстрых поворотах и при знаковых скачках кватерниона (`q` и `−q` — один поворот) — заметна.
- Класс не переводит кватернион в углы; для рыскания, тангажа и крена есть отдельный сенсор и [AttitudeAverageFilter](RU-AttitudeAverageFilter).
- Умолчание окна 0: без явного значения в плане шаг ничего не меняет.
