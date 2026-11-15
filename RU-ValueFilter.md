# ValueFilter

[Вверх](RU-Code) | [Предыдущий](RU-GeoStayGaps) | [Следующий](RU-BadPointFilter) | [English](ValueFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [ValueFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/ValueFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.scenario.FilterStep;
import com.velitask.sdk.scenario.IStepControl;
import com.velitask.sdk.scenario.StepException;
import com.velitask.sdk.scenario.StepInput;

/* Основа фильтров, которые заменяют одно числовое значение атома, не удаляя атомы. */
public abstract class ValueFilter<A extends SensorAtom> extends FilterStep<A> {

    protected ValueFilter(String name, int version, Class<A> atomClass) {
        super(name, version, atomClass);
    }

    /* Читает из атома числовое значение в удобных единицах (например, км/ч). */
    protected abstract double value(A atom);

    /* Записывает сглаженное значение обратно в атом в его единицах. */
    protected abstract void setValue(A atom, double value);

    /* Алгоритм наследника: по массиву значений возвращает массив той же длины. */
    protected abstract double[] smooth(A[] atoms, double[] values, IStepControl control) throws StepException;

    @Override
    /* Шаблон работы: прочитать значения, сгладить, записать изменённые, пересчитать приращения. */
    protected final A[] filter(StepInput<A> input, IStepControl control) throws StepException {
        parameters();
        A[] atoms = input.atoms();
        double[] values = new double[atoms.length];
        for (int i = 0; i < atoms.length; i++) {
            values[i] = value(atoms[i]);
        }
        double[] smoothed = smooth(atoms, values, control);
        for (int i = 0; i < atoms.length; i++) {
            /* Атом правится только там, где значение действительно изменилось. */
            if (smoothed[i] != values[i]) {
                setValue(atoms[i], smoothed[i]);
            }
        }
        relink(atoms);
        return atoms;
    }

    /* Пересчитывает приращения атомов внутри отрезков записи; общий для ValueFilter и StayFilter. */
    static void relink(SensorAtom[] atoms) {
        for (int i = 0; i < atoms.length; i++) {
            if (i < atoms.length - 1 && atoms[i].continuesWith(atoms[i + 1])) {
                atoms[i].setDeltaTo(atoms[i + 1]);
            } else {
                atoms[i].clearDelta();
            }
        }
    }

    /* Истина для первого атома записи и для первого атома после паузы. */
    static boolean startsSegment(SensorAtom[] atoms, int index) {
        return index == 0 || !atoms[index - 1].continuesWith(atoms[index]);
    }
}
```

## Назначение

`ValueFilter<A>` — общая основа фильтров, которые меняют одно числовое значение атомов сенсора и не удаляют атомы: [ExponentialFilter](RU-ExponentialFilter) (плавное сглаживание) и [DriftFilter](RU-DriftFilter) (обнуление дрейфа). Класс расширяет `FilterStep<A>` из SDK и берёт на себя рутину: чтение значений в массив, запись результата и пересчёт приращений. Наследник знает только свой атом (`value`, `setValue`) и свой алгоритм (`smooth`).

Класс абстрактный и как шаг не регистрируется: в `BuiltinScenarios` попадают конкретные наследники (`SpeedExponentialFilter`, `SpeedDriftFilter`).

## Как работает

**Данные.** Метод `filter` — `final`, наследники его не переопределяют:

1. вызывает `parameters()`, чтобы параметры шага были созданы (`defineParameters()` наследника вызывается один раз, результат запоминается);
2. берёт массив атомов из `input.atoms()` и копирует значение каждого атома в `double[] values` через `value(atom)`;
3. вызывает `smooth(atoms, values, control)` и получает массив сглаженных значений той же длины;
4. записывает в атом значение через `setValue` только там, где оно отличается от исходного (`smoothed[i] != values[i]`);
5. вызывает `relink(atoms)` и возвращает тот же массив атомов.

Атомы правятся на месте, их число и порядок не меняются, поэтому раскладку по отрезкам записи `FilterStep` не пересобирает (она нужна только когда атомов стало меньше).

**Параметры.** Сам `ValueFilter` параметров не объявляет — их задаёт наследник. Требования к порядку шагов остаются такими, как у `FilterStep`: перед фильтром должен стоять шаг пауз (`ImportStepKind.GAPS`), поэтому к моменту фильтра атомы уже разложены по отрезкам записи и `startsSegment` отличает начало отрезка.

**Приращения (`relink`).** У атома есть значение и приращение «до следующего атома» (`SensorAtom.setDeltaTo`). После правки значений приращения устаревают, поэтому для каждого атома:

- если за ним идёт продолжение того же отрезка (`continuesWith`), вызывается `setDeltaTo(следующий)`;
- иначе (последний атом отрезка, граница паузы) вызывается `clearDelta()`.

**`startsSegment(atoms, i)`.** Истинно для `i == 0` и для атома, который не продолжает предыдущий (`!atoms[i - 1].continuesWith(atoms[i])`), то есть для первого атома после паузы. Наследники используют его, чтобы не переносить значения через паузу.

## Особенности и ограничения

- `relink` и `startsSegment` — пакетные (`static` без модификатора доступа), их используют только фильтры пакета; `relink` вызывает и [StayFilter](RU-StayFilter).
- Сравнение `smoothed[i] != values[i]` — точное сравнение `double`. Для скорости `setValue` округляет результат до целого в тысячных долях км/ч, поэтому крошечное изменение может не изменить сам атом.
- Длина массива, который вернул `smooth`, должна совпадать с числом атомов: проверок нет, при несовпадении будет `ArrayIndexOutOfBoundsException`.
- Класс работает только со значениями; учёт времени и длительности атомов (например, в `DriftFilter`) — забота наследника.
