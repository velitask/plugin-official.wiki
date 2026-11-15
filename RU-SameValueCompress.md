# SameValueCompress

[Вверх](RU-Code) | [Предыдущий](RU-AttitudeAverageFilter) | [Следующий](RU-ToleranceCompress) | [English](SameValueCompress)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SameValueCompress.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/compress/SameValueCompress.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.compress;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.scenario.CompressStep;
import com.velitask.sdk.scenario.IStepControl;
import com.velitask.sdk.scenario.SegmentView;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

/* Сжатие данных: склеивает подряд идущие одинаковые точки отрезка записи. Работает с атомами любого сенсора. */
public final class SameValueCompress extends CompressStep<SensorAtom> {

    /* Стабильное имя шага в планах импорта и в сохранённых настройках. */
    public static final String NAME = "sameValueCompress";

    /* Версия логики шага — 1; общий тип атомов SensorAtom, поэтому шаг подходит любому сенсору. */
    public SameValueCompress() {
        super(NAME, 1, SensorAtom.class);
    }

    /* Вызывается базовым CompressStep на каждый отрезок записи отдельно. */
    @Override
    protected SensorAtom[] compress(SegmentView<SensorAtom> segment, IStepControl control) {
        SensorAtom[] atoms = segment.atoms();
        /* kept — оставшиеся атомы; last — последний оставленный, в него «вливаются» следующие. */
        List<SensorAtom> kept = new ArrayList<>();
        SensorAtom last = null;
        for (SensorAtom atom : atoms) {
            /* Следующий атом подходит — продлеваем last на его длительность; иначе он остаётся отдельным. */
            if (last != null && canMerge(last, atom)) {
                last.add(atom);
            } else {
                kept.add(atom);
                last = atom;
            }
        }
        /* Массив того же типа, что и входной (типизированный пустой массив-образец). */
        return kept.toArray(Arrays.copyOf(atoms, 0));
    }

    /* Склеивать можно, если следующий атом не нулевой длительности, у обоих нет приращений и значения равны. */
    private boolean canMerge(SensorAtom last, SensorAtom next) {
        return next.duration != 0
                && last.hasZeroDelta()
                && next.hasZeroDelta()
                && next.sameValueAs(last);
    }
}
```

## Назначение

Шаг «Сжатие данных» объединяет подряд идущие одинаковые точки, чтобы данные занимали меньше места; значения при этом не меняются (строка `Plugin.ImportStep.sameValueCompress.description`). Параметров у шага нет.

## Как работает

**Данные.** Базовый `CompressStep` режет вход на отрезки записи (по `segmentStart`), вызывает `compress` для каждого отрезка и проверяет итог: первый и последний атом отрезка сохранены, атом перед паузой имеет нулевую длительность, общая длительность отрезка не изменилась. Нарушение — `StepException` с причиной `compress.segment-broken`. Шагу требуется этап пауз перед ним в сценарии (`requiresBefore`).

**Расчёт.** `compress` идёт по атомам отрезка по порядку. Первый атом всегда остаётся. Каждый следующий атом `atom` вливается в последний оставленный `last` (`last.add(atom)` — продлевает окно `last` на длительность `atom`), если выполняются все четыре условия `canMerge`:

1. `last != null` — есть, с чем склеивать;
2. `next.duration != 0` — атом ненулевой длительности (атом нулевой длительности, замыкающий отрезок перед паузой, всегда остаётся);
3. `last.hasZeroDelta()` и `next.hasZeroDelta()` — у обоих нет приращений, то есть значение не меняется внутри атома;
4. `next.sameValueAs(last)` — значения совпадают точно, без допуска.

Иначе атом добавляется в `kept` и становится новым `last`.

**Настройки.** Нет. Название шага «Сжатие данных» задаёт строка `Plugin.ImportStep.sameValueCompress.title`.

**Где применяется.** Шаг зарегистрирован в `BuiltinScenarios.steps()` и стоит последним этапом практически у каждого сенсора в планах импорта GPX, FIT, TCX, TMG, GoPro, DJI и DJI SRT, а у вычисленных сенсоров (расстояние, перегрузка, уклон) — единственным этапом сжатия. Сенсоры с несколькими компонентами (ускорение, вращение, ориентация, углы) сжимаются с допуском: [ToleranceCompress](RU-ToleranceCompress).

## Особенности и ограничения

- Склеиваются только точно равные значения: шум датчика, из-за которого значения чуть различаются, сжатия не даёт — для этого есть сжатие с допуском.
- Атомы с ненулевым приращением (значение линейно меняется) не склеиваются, даже если соседние значения равны.
- Атомы-события (круг, передачи, субтитры) по правилам SDK никогда не равны по значению, поэтому для них шаг ничего не склеивает.
- Класс работает с `SensorAtom`; для типизированного результата используется `Arrays.copyOf(atoms, 0)`.
