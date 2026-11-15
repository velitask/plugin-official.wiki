# ToleranceCompress

[Вверх](RU-Code) | [Предыдущий](RU-SameValueCompress) | [Следующий](RU-AccelToleranceCompress) | [English](ToleranceCompress)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [ToleranceCompress.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/compress/ToleranceCompress.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.compress;

import static com.velitask.plugin.official.processing.FormulaParameters.decimal;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.scenario.CompressStep;
import com.velitask.sdk.scenario.IStepControl;
import com.velitask.sdk.scenario.SegmentView;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

/* Сжатие с допуском: ряд точек заменяется отрезками прямой, отклоняющимися от исходных значений не больше допуска. */
public abstract class ToleranceCompress<A extends SensorAtom> extends CompressStep<A> {

    /* Имя параметра в плане импорта и в JSON настроек этапа. */
    public static final String TOLERANCE = "tolerance";

    /* Допуск в единицах величины сенсора. Создаётся при первом вызове parameters(). */
    private DoubleSpinnerProperty mTolerance;

    /* name и version передаются в CompressStep; atomClass задаёт тип атомов. */
    protected ToleranceCompress(String name, int version, Class<A> atomClass) {
        super(name, version, atomClass);
    }

    /* Сколько компонент у атома. */
    protected abstract int components();

    /* Читает компоненту index. */
    protected abstract double component(A atom, int index);

    /* Период угловой величины; 0 — величина не угловая. */
    protected double period() {
        return 0;
    }

    /* Шаг спиннера допуска; наследники подбирают его под единицы своей величины. */
    protected double toleranceStep() {
        return 0.1;
    }

    /* Параметр tolerance, по умолчанию 0 (без потерь). Название и описание берутся по имени шага. */
    @Override
    public IProperty[] defineParameters() {
        mTolerance = decimal(TOLERANCE, localized(_KEY + "." + getName() + "." + TOLERANCE + ".title"),
                localizedOrEmpty(_KEY + "." + getName() + "." + TOLERANCE + ".description"), 0);
        /* Шаг изменения значения в спиннере. */
        mTolerance.setStep(toleranceStep());
        return new IProperty[]{mTolerance};
    }

    /* Сжимает один отрезок записи; короткие (до двух точек) возвращаются как есть. */
    @Override
    protected final A[] compress(SegmentView<A> segment, IStepControl control) {
        A[] atoms = segment.atoms();
        int n = atoms.length;
        /* Из двух точек ничего убрать нельзя. */
        if (n <= 2) {
            return atoms;
        }
        parameters();
        double tolerance = mTolerance.get();
        double period = period();
        int count = components();
        /* values[c][i] — значение компоненты c в точке i; для углов ряд разворачивается, чтобы не было скачков через период. */
        double[][] values = new double[count][n];
        for (int c = 0; c < count; c++) {
            for (int i = 0; i < n; i++) {
                values[c][i] = component(atoms[i], c);
                if (period > 0 && i > 0) {
                    double step = values[c][i] - values[c][i - 1];
                    values[c][i] = values[c][i - 1] + step - period * Math.ceil(step / period - 0.5);
                }
            }
        }
        /* Индексы точек, которые остаются. Первая точка остаётся всегда. */
        int[] kept = new int[n];
        int keptCount = 0;
        kept[keptCount++] = 0;
        /* anchor — опорная точка текущего звена, lo/hi — «коридор» допустимых наклонов для каждой компоненты. */
        int anchor = 0;
        double[] lo = new double[count];
        double[] hi = new double[count];
        resetCorridor(lo, hi);
        int k = 1;
        /* Идём вперёд, пока наклон от опоры к точке k укладывается в коридор всех компонент (и для углов в пределах 180 градусов). */
        while (k < n) {
            double dt = atoms[k].timeRaw - atoms[anchor].timeRaw;
            boolean fits = true;
            for (int c = 0; c < count && fits; c++) {
                double delta = values[c][k] - values[c][anchor];
                double slope = delta / dt;
                if (slope < lo[c] || slope > hi[c] || period > 0 && Math.abs(delta) > period / 2) {
                    fits = false;
                }
            }
            /* Точка подходит: коридор сужается с учётом допуска, продолжаем со следующей. */
            if (fits) {
                for (int c = 0; c < count; c++) {
                    double delta = values[c][k] - values[c][anchor];
                    lo[c] = Math.max(lo[c], (delta - tolerance) / dt);
                    hi[c] = Math.min(hi[c], (delta + tolerance) / dt);
                }
                k++;
            } else {
                /* Не подходит: предыдущая точка становится новой опорой и остаётся в результате, коридор сбрасывается. */
                anchor = k - 1;
                kept[keptCount++] = anchor;
                resetCorridor(lo, hi);
            }
        }
        /* Последняя точка отрезка остаётся всегда. */
        if (kept[keptCount - 1] != n - 1) {
            kept[keptCount++] = n - 1;
        }
        List<A> result = new ArrayList<>(keptCount);
        for (int i = 0; i < keptCount; i++) {
            A head = atoms[kept[i]];
            if (i + 1 < keptCount) {
                for (int j = kept[i] + 1; j < kept[i + 1]; j++) {
                    head.add(atoms[j]);
                }
                /* Оставленная точка поглощает длительность выброшенных; приращение считается до следующей оставленной. */
                head.setDeltaTo(atoms[kept[i + 1]]);
            }
            result.add(head);
        }
        return result.toArray(Arrays.copyOf(atoms, 0));
    }

    /* Коридор без ограничений: от минус до плюс бесконечности. */
    private void resetCorridor(double[] lo, double[] hi) {
        Arrays.fill(lo, Double.NEGATIVE_INFINITY);
        Arrays.fill(hi, Double.POSITIVE_INFINITY);
    }
}
```

## Назначение

`ToleranceCompress` — абстрактная основа шагов «Сжатие с допуском» для сенсоров с несколькими компонентами. Он заменяет ряд точек отрезками прямой, которые отходят от исходных значений не больше допуска: чем больше допуск, тем меньше места занимают данные; 0 — сжатие без потерь (описание шага в строках `Plugin.ImportStep.<имя шага>.description`). Наследники: [AccelToleranceCompress](RU-AccelToleranceCompress), [GyroToleranceCompress](RU-GyroToleranceCompress), [OrientToleranceCompress](RU-OrientToleranceCompress), [AttitudeToleranceCompress](RU-AttitudeToleranceCompress).

## Как работает

**Данные.** Класс наследует `CompressStep<A>`: базовый класс режет вход на отрезки записи, вызывает `compress` для каждого и проверяет итог (первый и последний атом сохранены, длительность отрезка не изменилась, перед паузой атом нулевой длительности). Наследник описывает атом: `components()`, `component(atom, index)`, при необходимости `period()` и `toleranceStep()`.

**Настройки.** Один параметр `tolerance` — `DoubleSpinnerProperty` с начальным значением 0. Название и описание берутся по имени шага: `Plugin.ImportStep.<имя>.tolerance.title` и `.description`, поэтому у каждого наследника свои единицы: «Допуск, мм/с²» (ускорение), «Допуск, °/с» (вращение), «Допуск (0,01 ≈ 1°)» (ориентация), «Допуск, °» (углы). Шаг спиннера `toleranceStep()` по умолчанию 0,1; наследники меняют его.

**Расчёт** — «коридор наклонов» (приём сжатия кривых «sleeve»):

1. Если в отрезке не больше двух точек, он возвращается без изменений (параметры при этом не создаются).
2. Из значений компонент собирается массив `values[c][i]`; для угловых величин (`period() > 0`) каждое значение разворачивается относительно предыдущего: к нему прибавляется разность, приведённая к диапазону половины периода.
3. Опорная точка `anchor` — первая точка отрезка. Для каждой следующей точки `k` считается наклон `delta / dt` от опоры (`dt` — разность времён `timeRaw`). Точка подходит, если наклон по каждой компоненте лежит в её коридоре `[lo; hi]`, а для углов отклонение от опоры не больше полупериода.
4. Подошла — коридор сужается: `lo = max(lo, (delta − tolerance) / dt)`, `hi = min(hi, (delta + tolerance) / dt)`.
5. Не подошла — предыдущая точка `k − 1` становится новой опорой, остаётся в результате, коридор сбрасывается.
6. В конце последняя точка отрезка добавляется, если её там ещё нет.
7. Каждая оставленная точка («голова») поглощает длительность выброшенных после неё (`head.add(...)`), а её приращение пересчитывается до следующей оставленной точки (`setDeltaTo`).

Так любое выброшенное значение отличается от прямой между оставленными точками не больше чем на `tolerance` по каждой компоненте. Значения оставленных точек не меняются, меняются только приращения и длительности.

## Особенности и ограничения

- Допуск задаётся для каждой компоненты отдельно и в единицах её величины; общего допуска на вектор (длину вектора) нет.
- При допуске 0 убираются только точки, лежащие ровно на прямой от опорной; для шумного ряда выигрыша нет.
- Допуск ограничивает отклонение от прямой, а не от «сглаженной» кривой; шум данных отдельно убирают фильтры среднего ([VectorAverageFilter](RU-VectorAverageFilter)).
- Для углов звено не может охватывать изменение больше 180° (проверка `Math.abs(delta) > period / 2`): `setDeltaTo` углов интерполирует по кратчайшей дуге.
- Времена берутся из `timeRaw` оставленных точек; внутри отрезка они строго возрастают, поэтому деления на ноль в `delta / dt` нет.
- Отрезки обрабатываются независимо: звенья не пересекают паузы записи.
