# AccelToleranceCompress

[Вверх](RU-Code) | [Предыдущий](RU-ToleranceCompress) | [Следующий](RU-GyroToleranceCompress) | [English](AccelToleranceCompress)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [AccelToleranceCompress.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/compress/AccelToleranceCompress.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.compress;

import com.velitask.sdk.data.AccelerometerSensorAtom;

/* Сжатие с допуском для акселерометра: три оси X, Y, Z. */
public final class AccelToleranceCompress extends ToleranceCompress<AccelerometerSensorAtom> {

    /* Стабильное имя шага; по нему берутся строки «Допуск, мм/с2». */
    public static final String NAME = "accelToleranceCompress";

    /* Версия логики шага — 1; атомы AccelerometerSensorAtom. */
    public AccelToleranceCompress() {
        super(NAME, 1, AccelerometerSensorAtom.class);
    }

    /* Три компоненты: x, y, z. */
    @Override
    protected int components() {
        return 3;
    }

    /* Индексы 0 и 1 — оси x и y; любой другой — ось z (проверки диапазона нет). */
    @Override
    protected double component(AccelerometerSensorAtom atom, int index) {
        return switch (index) {
            case 0 -> atom.x;
            case 1 -> atom.y;
            default -> atom.z;
        };
    }

    /* Шаг спиннера допуска — 10 мм/с2. */
    @Override
    protected double toleranceStep() {
        return 10;
    }
}
```

## Назначение

Шаг «Сжатие с допуском: ускорение» заменяет ряд точек отрезками прямой, которые отходят от исходных значений не больше допуска. Реализация [ToleranceCompress](RU-ToleranceCompress) для `AccelerometerSensorAtom`.

## Как работает

Алгоритм и параметр `tolerance` — в [ToleranceCompress](RU-ToleranceCompress). Класс задаёт: три компоненты (`x`, `y`, `z`), `period()` не переопределён (значения не угловые), шаг спиннера допуска 10. Допуск — в мм/с² (подпись «Допуск, мм/с²»; в подсказке: 1 g ≈ 9807 мм/с²), одинаковый для всех трёх осей.

Используется планом импорта GoPro: допуск 981 мм/с² (около 0,1 g) после [AccelAverageFilter](RU-AccelAverageFilter); сенсор в плане по умолчанию отключён. Шаг также зарегистрирован в `BuiltinScenarios.steps()`.

## Особенности и ограничения

- Умолчание допуска 0 — без потерь; в плане GoPro оно переопределено.
- В `component` нет ветки с ошибкой для неверного индекса: любой индекс, кроме 0 и 1, даёт ось `z` (у фильтров среднего неверный индекс вызывает `IndexOutOfBoundsException`). На работу это не влияет: `components()` возвращает 3.
