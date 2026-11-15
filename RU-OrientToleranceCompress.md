# OrientToleranceCompress

[Вверх](RU-Code) | [Предыдущий](RU-GyroToleranceCompress) | [Следующий](RU-AttitudeToleranceCompress) | [English](OrientToleranceCompress)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [OrientToleranceCompress.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/compress/OrientToleranceCompress.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.compress;

import com.velitask.sdk.data.OrientationSensorAtom;

/* Сжатие с допуском для ориентации камеры: кватернион w, x, y, z. */
public final class OrientToleranceCompress extends ToleranceCompress<OrientationSensorAtom> {

    /* Стабильное имя шага; по нему берутся строки «Допуск (0,01 ≈ 1°)». */
    public static final String NAME = "orientToleranceCompress";

    /* Версия логики шага — 1; атомы OrientationSensorAtom. */
    public OrientToleranceCompress() {
        super(NAME, 1, OrientationSensorAtom.class);
    }

    /* Четыре компоненты кватерниона: w, x, y, z. */
    @Override
    protected int components() {
        return 4;
    }

    /* Индексы 0, 1, 2 — w, x, y; любой другой — z (проверки диапазона нет). */
    @Override
    protected double component(OrientationSensorAtom atom, int index) {
        return switch (index) {
            case 0 -> atom.w;
            case 1 -> atom.x;
            case 2 -> atom.y;
            default -> atom.z;
        };
    }

    /* Шаг спиннера допуска — 0,001. */
    @Override
    protected double toleranceStep() {
        return 0.001;
    }
}
```

## Назначение

Шаг «Сжатие с допуском: ориентация камеры» заменяет ряд точек отрезками прямой, которые отходят от исходных значений не больше допуска. Реализация [ToleranceCompress](RU-ToleranceCompress) для `OrientationSensorAtom`.

## Как работает

Алгоритм и параметр `tolerance` — в [ToleranceCompress](RU-ToleranceCompress). Класс задаёт четыре компоненты кватерниона (`w`, `x`, `y`, `z`), шаг спиннера допуска 0,001 и не переопределяет `period()`. Допуск — в единицах компонент кватерниона, одинаковый для всех четырёх (подпись «Допуск (0,01 ≈ 1°)»: 0,01 примерно соответствует одному градусу).

Используется планом импорта GoPro: допуск 0,01 после [OrientAverageFilter](RU-OrientAverageFilter); сенсор в плане по умолчанию отключён. Шаг также зарегистрирован в `BuiltinScenarios.steps()`.

## Особенности и ограничения

- Допуск проверяется по каждой компоненте отдельно, а не по углу между поворотами: связь «0,01 ≈ 1°» приближённая.
- Умолчание допуска 0 — без потерь; в плане GoPro оно переопределено.
- Любой индекс компоненты, кроме 0, 1 и 2, возвращает `z`.
