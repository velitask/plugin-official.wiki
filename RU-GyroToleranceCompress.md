# GyroToleranceCompress

[Вверх](RU-Code) | [Предыдущий](RU-AccelToleranceCompress) | [Следующий](RU-OrientToleranceCompress) | [English](GyroToleranceCompress)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GyroToleranceCompress.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/compress/GyroToleranceCompress.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.compress;

import com.velitask.sdk.data.GyroscopeSensorAtom;

/* Сжатие с допуском для гироскопа: угловая скорость по трём осям. */
public final class GyroToleranceCompress extends ToleranceCompress<GyroscopeSensorAtom> {

    /* Стабильное имя шага; по нему берутся строки «Допуск, °/с». */
    public static final String NAME = "gyroToleranceCompress";

    /* Версия логики шага — 1; атомы GyroscopeSensorAtom. */
    public GyroToleranceCompress() {
        super(NAME, 1, GyroscopeSensorAtom.class);
    }

    /* Три компоненты: x, y, z. */
    @Override
    protected int components() {
        return 3;
    }

    /* Индексы 0 и 1 — оси x и y; любой другой — ось z (проверки диапазона нет). */
    @Override
    protected double component(GyroscopeSensorAtom atom, int index) {
        return switch (index) {
            case 0 -> atom.x;
            case 1 -> atom.y;
            default -> atom.z;
        };
    }

    /* Шаг спиннера допуска — 0,5 °/с. */
    @Override
    protected double toleranceStep() {
        return 0.5;
    }
}
```

## Назначение

Шаг «Сжатие с допуском: вращение» заменяет ряд точек отрезками прямой, которые отходят от исходных значений не больше допуска. Реализация [ToleranceCompress](RU-ToleranceCompress) для `GyroscopeSensorAtom`.

## Как работает

Алгоритм и параметр `tolerance` — в [ToleranceCompress](RU-ToleranceCompress). Класс задаёт три компоненты (`x`, `y`, `z`), шаг спиннера допуска 0,5 и не переопределяет `period()`. Допуск — в °/с (подпись «Допуск, °/с»), одинаковый для всех осей.

Используется планом импорта GoPro: допуск 4 °/с после [GyroAverageFilter](RU-GyroAverageFilter); сенсор в плане по умолчанию отключён. Шаг также зарегистрирован в `BuiltinScenarios.steps()`.

## Особенности и ограничения

- Умолчание допуска 0 — без потерь; в плане GoPro оно переопределено.
- Как и у [AccelToleranceCompress](RU-AccelToleranceCompress), любой индекс компоненты, кроме 0 и 1, возвращает ось `z`.
