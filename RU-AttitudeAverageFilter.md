# AttitudeAverageFilter

[Вверх](RU-Code) | [Предыдущий](RU-OrientAverageFilter) | [Следующий](RU-SameValueCompress) | [English](AttitudeAverageFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [AttitudeAverageFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/AttitudeAverageFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.AttitudeSensorAtom;

/* Сглаживание средним для углов ориентации: рыскание, тангаж, крен в градусах. */
public final class AttitudeAverageFilter extends VectorAverageFilter<AttitudeSensorAtom> {

    /* Стабильное имя шага в планах импорта. */
    public static final String NAME = "attitudeAverage";

    /* Версия логики шага — 1; атомы AttitudeSensorAtom. */
    public AttitudeAverageFilter() {
        super(NAME, 1, AttitudeSensorAtom.class);
    }

    /* Три компоненты: yaw, pitch, roll. */
    @Override
    protected int components() {
        return 3;
    }

    /* Период 360 градусов: базовый класс разворачивает углы перед усреднением. */
    @Override
    protected double period() {
        return 360;
    }

    /* Индекс 0, 1, 2 — yaw, pitch, roll; другой индекс — IndexOutOfBoundsException. */
    @Override
    protected double component(AttitudeSensorAtom atom, int index) {
        return switch (index) {
            case 0 -> atom.yaw;
            case 1 -> atom.pitch;
            case 2 -> atom.roll;
            default -> throw new IndexOutOfBoundsException(index);
        };
    }

    /* Поля yaw, pitch, roll — double, значение пишется без округления. */
    @Override
    protected void setComponent(AttitudeSensorAtom atom, int index, double value) {
        switch (index) {
            case 0 -> atom.yaw = value;
            case 1 -> atom.pitch = value;
            case 2 -> atom.roll = value;
            default -> throw new IndexOutOfBoundsException(index);
        }
    }
}
```

## Назначение

Шаг «Сглаживание средним: углы» заменяет каждое значение угла средним за окно вокруг него. Убирает шум и вибрацию датчика, но смягчает и короткие удары (строка `Plugin.ImportStep.attitudeAverage.description`). Реализация [VectorAverageFilter](RU-VectorAverageFilter) для `AttitudeSensorAtom`: рыскание (`yaw`), тангаж (`pitch`) и крен (`roll`) корпуса или подвеса дрона (например, из телеметрии DJI).

## Как работает

Алгоритм — в [VectorAverageFilter](RU-VectorAverageFilter); от остальных наследников класс отличается переопределённым `period()`, который возвращает 360. Из-за этого базовый класс:

1. разворачивает каждый угол по отрезку записи, чтобы переход 359° → 1° не воспринимался как скачок на 358°;
2. усредняет развёрнутый ряд через [WindowAverage](RU-WindowAverage);
3. приводит результат к диапазону (−180; 180] и записывает изменившиеся значения.

Используется планами импорта DJI (видео с телеметрией) и DJI SRT: окно 0, то есть сглаживание в планах выключено; за ним идёт [AttitudeToleranceCompress](RU-AttitudeToleranceCompress) с допуском 1°. Шаг также зарегистрирован в `BuiltinScenarios.steps()`.

## Особенности и ограничения

- Все три угла считаются периодическими с периодом 360, включая тангаж и крен.
- Если исходные углы лежат вне (−180; 180] (например, рыскание 0…360), то при окне больше 0 сглаженные значения будут записаны в диапазон (−180; 180], даже если среднее почти не отличается от исходного.
- Умолчание окна 0: без явного значения в плане шаг ничего не меняет и приращения не пересчитывает.
