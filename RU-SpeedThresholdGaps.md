# SpeedThresholdGaps

[Вверх](RU-Code) | [Предыдущий](RU-ThresholdGaps) | [Следующий](RU-StayGaps) | [English](SpeedThresholdGaps)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedThresholdGaps.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/gaps/SpeedThresholdGaps.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.gaps;

import com.velitask.sdk.data.SpeedSensorAtom;

/* Формула «Паузы по остановке: скорость»: пороги остановки и движения задаются в км/ч. */
public final class SpeedThresholdGaps extends ThresholdGaps<SpeedSensorAtom> {

    /* Стабильное имя шага; ключи локализации Plugin.ImportStep.speedThresholdGaps.* */
    public static final String NAME = "speedThresholdGaps";

    /* В атоме скорость хранится в тысячных долях км/ч. */
    private static final double UNITS_PER_KMH = 1000d;

    public SpeedThresholdGaps() {
        /* Формула работает с атомами сенсора скорости (SpeedSensorAtom). */
        super(NAME, 1, SpeedSensorAtom.class);
    }

    @Override
    /* Значение для порогов - скорость в км/ч. */
    protected double value(SpeedSensorAtom atom) {
        return atom.speed / UNITS_PER_KMH;
    }
}
```

## Назначение

`SpeedThresholdGaps` — формула «Паузы по остановке: скорость» (`speedThresholdGaps`): ставит паузу, когда скорость опустилась ниже порога остановки и не поднималась выше порога движения дольше заданного времени. Подходит для записей, где прибор пишет и на стоянке (скорость около нуля), а явной паузы в файле нет. Формула зарегистрирована в `BuiltinScenarios`, но ни один встроенный сценарий её не подключает: её выбирают в собственных сценариях для сенсора скорости.

## Как работает

**Данные.** Класс — наследник [ThresholdGaps](RU-ThresholdGaps) для атомов `SpeedSensorAtom`. Метод `value(...)` возвращает `atom.speed / 1000`: в атоме скорость хранится в тысячных долях километра в час, поэтому пороги вводятся в км/ч.

**Параметры.** Три параметра базового класса: «Порог остановки», «Порог движения» (оба в км/ч) и «Минимальная остановка, с»; по умолчанию все равны 0. Общий параметр «Стоял, если сместился меньше, м» (`stoodMeters`, 30) идёт от `GapsStep`. Автомат поиска остановок описан на странице [ThresholdGaps](RU-ThresholdGaps).

## Особенности и ограничения

- С умолчаниями (порог остановки 0) формула пауз не находит: скорость не бывает меньше нуля. Чтобы она заработала, нужен порог остановки больше нуля, например 1 км/ч.
- Порог движения лучше ставить не ниже порога остановки, иначе дрожание скорости около порога разобьёт одну паузу на несколько.
- Скорость берётся из самого атома, без сглаживания: шумный сенсор лучше предварительно сгладить фильтром.
