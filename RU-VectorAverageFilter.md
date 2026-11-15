# VectorAverageFilter

[Вверх](RU-Code) | [Предыдущий](RU-SpeedAverageFilter) | [Следующий](RU-AccelAverageFilter) | [English](VectorAverageFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [VectorAverageFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/VectorAverageFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import static com.velitask.plugin.official.processing.FormulaParameters.decimal;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.scenario.FilterStep;
import com.velitask.sdk.scenario.IStepControl;
import com.velitask.sdk.scenario.StepException;
import com.velitask.sdk.scenario.StepInput;

/* Сглаживание средним для сенсоров с несколькими компонентами в атоме (оси, углы, кватернион). */
public abstract class VectorAverageFilter<A extends SensorAtom> extends FilterStep<A> {

    /* Имя параметра; совпадает с AverageFilter.WINDOW_SEC. */
    public static final String WINDOW_SEC = "windowSec";

    /* Те же строки, что у AverageFilter: Plugin.ImportStep.average.*. */
    private static final String KEY = _KEY + ".average";

    /* Ширина окна в секундах. */
    private DoubleSpinnerProperty mWindowSec;

    protected VectorAverageFilter(String name, int version, Class<A> atomClass) {
        super(name, version, atomClass);
    }

    /* Сколько компонент у атома. */
    protected abstract int components();

    /* Читает компоненту index. */
    protected abstract double component(A atom, int index);

    /* Записывает компоненту index (наследник сам округляет, если поле целое). */
    protected abstract void setComponent(A atom, int index, double value);

    /* Период угловой величины в градусах; 0 — величина не угловая. */
    protected double period() {
        return 0;
    }

    /* Один параметр windowSec, по умолчанию 0. */
    @Override
    public IProperty[] defineParameters() {
        mWindowSec = decimal(WINDOW_SEC, localized(KEY + "." + WINDOW_SEC + ".title"),
                localizedOrEmpty(KEY + "." + WINDOW_SEC + ".description"), 0);
        return new IProperty[]{mWindowSec};
    }

    /* Весь шаг: окно 0 — выход без изменений; иначе каждая компонента сглаживается отдельно. */
    @Override
    protected final A[] filter(StepInput<A> input, IStepControl control) throws StepException {
        /* Создаёт параметры при первом вызове, чтобы mWindowSec был заполнен. */
        parameters();
        A[] atoms = input.atoms();
        /* Полуокно в миллисекундах, как у AverageFilter. */
        long halfMs = (long) (mWindowSec.get() * 500);
        if (halfMs <= 0) {
            return atoms;
        }
        double period = period();
        int count = components();
        for (int c = 0; c < count; c++) {
            double[] original = new double[atoms.length];
            for (int i = 0; i < atoms.length; i++) {
                original[i] = component(atoms[i], c);
            }
            /* Для обычных величин сглаживаются исходные значения. */
            double[] values = original;
            /* Для углов значения сначала «разворачиваются»: скачок через границу периода не считается разрывом. */
            if (period > 0) {
                values = new double[atoms.length];
                for (int i = 0; i < atoms.length; i++) {
                    if (ValueFilter.startsSegment(atoms, i)) {
                        values[i] = original[i];
                    } else {
                        values[i] = values[i - 1] + normalize(original[i] - original[i - 1], period);
                    }
                }
            }
            /* Среднее по окну считает WindowAverage. */
            double[] smoothed = WindowAverage.apply(atoms, values, halfMs, control);
            for (int i = 0; i < atoms.length; i++) {
                /* Результат для углов возвращается в диапазон периода; пишутся только изменившиеся значения. */
                double value = period > 0 ? normalize(smoothed[i], period) : smoothed[i];
                if (value != original[i]) {
                    setComponent(atoms[i], c, value);
                }
            }
        }
        /* Приращения всех атомов пересчитываются по новым значениям. */
        ValueFilter.relink(atoms);
        return atoms;
    }

    /* Приводит значение к диапазону (-period/2; period/2]. */
    private static double normalize(double value, double period) {
        return value - period * Math.ceil(value / period - 0.5);
    }
}
```

## Назначение

`VectorAverageFilter` — абстрактная основа фильтров «Сглаживание средним» для сенсоров с несколькими числами в атоме: ускорение и вращение по осям, ориентация кватернионом, углы ориентации. Каждая компонента сглаживается независимо. Наследники: [AccelAverageFilter](RU-AccelAverageFilter), [GyroAverageFilter](RU-GyroAverageFilter), [OrientAverageFilter](RU-OrientAverageFilter), [AttitudeAverageFilter](RU-AttitudeAverageFilter).

## Как работает

**Данные.** Класс наследует `FilterStep<A>` напрямую (не `ValueFilter`, у которого одна величина). Наследник описывает атом: `components()` — число компонент, `component(atom, index)` и `setComponent(atom, index, value)` — чтение и запись, `period()` — период для углов (по умолчанию 0).

**Настройки.** Один параметр `windowSec` («Окно усреднения, с») с умолчанием 0 — как у [AverageFilter](RU-AverageFilter), с теми же строками `Plugin.ImportStep.average.*`.

**Расчёт** в `filter`:

1. `halfMs = (long) (windowSec * 500)`. Если оно не больше нуля, метод возвращает `input.atoms()` как есть: значения и приращения не трогаются.
2. Для каждой компоненты `c` собирается массив исходных значений.
3. Если `period() > 0`, значения разворачиваются по отрезкам записи: первое значение отрезка берётся как есть, каждое следующее — это предыдущее развёрнутое плюс разность соседних исходных, приведённая функцией `normalize` к диапазону половины периода. Так угол 359° после 1° считается шагом −2°, а не скачком на 358°.
4. [WindowAverage](RU-WindowAverage) усредняет массив по окну.
5. Для углов результат снова приводится `normalize(value, period)`; значение пишется в атом только если оно не равно исходному.
6. После всех компонент `ValueFilter.relink` пересчитывает приращения атомов.

Функция `normalize(value, period)` — это `value − period * ceil(value / period − 0,5)`; для периода 360 она даёт диапазон (−180; 180].

## Особенности и ограничения

- Компоненты сглаживаются раздельно. У кватерниона ([OrientAverageFilter](RU-OrientAverageFilter)) результат поэтому не нормируется обратно к единичной длине, а эквивалентность знаков `q` и `−q` не учитывается.
- Для углов: если исходные значения лежат вне (−180; 180] (например, 0…360), то при окне больше 0 все они будут переписаны в этот диапазон.
- При окне 0 шаг ничего не меняет, в том числе не вызывает `relink` (в отличие от [AverageFilter](RU-AverageFilter), у которого `relink` выполняется всегда).
- Окно не пересекает паузы записи, отрезки сглаживаются отдельно.
- Развёртывание углов идёт по отрезку от его первого значения; в начале каждого отрезка накопление сбрасывается.
