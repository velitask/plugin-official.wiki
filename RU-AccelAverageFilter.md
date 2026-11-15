# AccelAverageFilter

[Вверх](RU-Code) | [Предыдущий](RU-VectorAverageFilter) | [Следующий](RU-GyroAverageFilter) | [English](AccelAverageFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [AccelAverageFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/AccelAverageFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.AccelerometerSensorAtom;

/* Сглаживание средним для акселерометра: три оси X, Y, Z. */
public final class AccelAverageFilter extends VectorAverageFilter<AccelerometerSensorAtom> {

    /* Стабильное имя шага в планах импорта. */
    public static final String NAME = "accelAverage";

    /* Версия логики шага — 1; атомы AccelerometerSensorAtom. */
    public AccelAverageFilter() {
        super(NAME, 1, AccelerometerSensorAtom.class);
    }

    /* Три компоненты: x, y, z. */
    @Override
    protected int components() {
        return 3;
    }

    /* Индекс 0, 1, 2 — оси x, y, z; другой индекс — IndexOutOfBoundsException. */
    @Override
    protected double component(AccelerometerSensorAtom atom, int index) {
        return switch (index) {
            case 0 -> atom.x;
            case 1 -> atom.y;
            case 2 -> atom.z;
            default -> throw new IndexOutOfBoundsException(index);
        };
    }

    /* Поля x, y, z целые (мм/с2), поэтому среднее округляется. */
    @Override
    protected void setComponent(AccelerometerSensorAtom atom, int index, double value) {
        int rounded = (int) Math.round(value);
        switch (index) {
            case 0 -> atom.x = rounded;
            case 1 -> atom.y = rounded;
            case 2 -> atom.z = rounded;
            default -> throw new IndexOutOfBoundsException(index);
        }
    }
}
```

## Назначение

Шаг «Сглаживание средним: ускорение» заменяет каждое значение ускорения по осям средним за окно вокруг него. Убирает шум и вибрацию датчика, но смягчает и короткие удары (строка `Plugin.ImportStep.accelAverage.description`). Реализация [VectorAverageFilter](RU-VectorAverageFilter) для `AccelerometerSensorAtom`.

## Как работает

Алгоритм — в [VectorAverageFilter](RU-VectorAverageFilter): параметр `windowSec` (умолчание 0), усреднение каждой компоненты через [WindowAverage](RU-WindowAverage), пересчёт приращений. Класс задаёт только состав атома:

- `components()` — 3;
- `component(atom, index)` — `atom.x`, `atom.y`, `atom.z`;
- `setComponent(atom, index, value)` — записывает `Math.round(value)`, потому что поля `x`, `y`, `z` целые;
- `period()` не переопределён: значения не угловые.

Используется планом импорта GoPro: окно 0,04 с для ускорения камеры (этап после «Паузы из файла» и перед «Сжатие с допуском: ускорение» — [AccelToleranceCompress](RU-AccelToleranceCompress)); сенсор в плане по умолчанию отключён. Шаг также зарегистрирован в `BuiltinScenarios.steps()`.

## Особенности и ограничения

- Единицы хранения — мм/с² (1 g ≈ 9807 мм/с², как в подсказке допуска сжатия), округление результата до целого.
- Оси сглаживаются независимо.
- Умолчание окна 0: без явного значения в плане шаг ничего не меняет.
