# AttitudeToleranceCompress

[Вверх](RU-Code) | [Предыдущий](RU-OrientToleranceCompress) | [English](AttitudeToleranceCompress)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [AttitudeToleranceCompress.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/compress/AttitudeToleranceCompress.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.compress;

import com.velitask.sdk.data.AttitudeSensorAtom;

/* Сжатие с допуском для углов ориентации: рыскание, тангаж, крен в градусах. */
public final class AttitudeToleranceCompress extends ToleranceCompress<AttitudeSensorAtom> {

    /* Стабильное имя шага; по нему берутся строки «Допуск, °». */
    public static final String NAME = "attitudeToleranceCompress";

    /* Версия логики шага — 1; атомы AttitudeSensorAtom. */
    public AttitudeToleranceCompress() {
        super(NAME, 1, AttitudeSensorAtom.class);
    }

    /* Три компоненты: yaw, pitch, roll. */
    @Override
    protected int components() {
        return 3;
    }

    /* Индексы 0 и 1 — yaw и pitch; любой другой — roll (проверки диапазона нет). */
    @Override
    protected double component(AttitudeSensorAtom atom, int index) {
        return switch (index) {
            case 0 -> atom.yaw;
            case 1 -> atom.pitch;
            default -> atom.roll;
        };
    }

    /* Период 360 градусов: углы разворачиваются, переход 359 -> 1 не считается скачком. */
    @Override
    protected double period() {
        return 360;
    }

    /* Шаг спиннера допуска — 0,1 градуса (как в базовом классе). */
    @Override
    protected double toleranceStep() {
        return 0.1;
    }
}
```

## Назначение

Шаг «Сжатие с допуском: углы» заменяет ряд точек отрезками прямой, которые отходят от исходных значений не больше допуска. Реализация [ToleranceCompress](RU-ToleranceCompress) для `AttitudeSensorAtom`: рыскание, тангаж и крен корпуса или подвеса дрона.

## Как работает

Алгоритм и параметр `tolerance` — в [ToleranceCompress](RU-ToleranceCompress). Класс задаёт три компоненты (`yaw`, `pitch`, `roll`), период 360 и шаг спиннера допуска 0,1. Допуск — в градусах (подпись «Допуск, °»), одинаковый для всех трёх углов. Период включает в базовом классе развёртывание углов и ограничение звена полупериодом (180°).

Используется планами импорта DJI (видео с телеметрией) и DJI SRT: допуск 1° после [AttitudeAverageFilter](RU-AttitudeAverageFilter) (в этих планах окно среднего 0). Шаг также зарегистрирован в `BuiltinScenarios.steps()`.

## Особенности и ограничения

- Метод `toleranceStep()` переопределён значением 0,1, равным умолчанию базового класса; поведение от этого не меняется.
- Любой индекс компоненты, кроме 0 и 1, возвращает `roll`.
- Умолчание допуска 0 — без потерь; в планах DJI оно переопределено на 1.
- Это последняя страница цепочки страниц кода: далее по оглавлению [RU-Code](RU-Code) страниц нет.
