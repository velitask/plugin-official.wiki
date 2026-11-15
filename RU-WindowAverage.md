# WindowAverage

[Вверх](RU-Code) | [Предыдущий](RU-GeoStayFilter) | [Следующий](RU-AverageFilter) | [English](WindowAverage)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [WindowAverage.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/WindowAverage.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.scenario.IStepControl;
import com.velitask.sdk.scenario.StepException;

/* Скользящее среднее по окну времени. Вспомогательный класс фильтров сглаживания, объектов не создаёт. */
final class WindowAverage {

    /* Закрытый конструктор: в классе только статические методы. */
    private WindowAverage() {
    }

    /* Возвращает новый массив сглаженных значений. atoms и values — параллельные массивы, */
    /* halfMs — половина окна в миллисекундах. Параметр control не используется. */
    static double[] apply(SensorAtom[] atoms, double[] values, long halfMs, IStepControl control)
            throws StepException {
        if (halfMs <= 0) {
            return values;
        }
        /* Префиксные суммы: сумма любого диапазона значений считается одним вычитанием. */
        double[] sums = new double[values.length + 1];
        for (int i = 0; i < values.length; i++) {
            sums[i + 1] = sums[i] + values[i];
        }
        double[] result = new double[values.length];
        /* segmentTo — конец текущего отрезка записи (не включая); окно — это диапазон [low; high). */
        int segmentTo = 0;
        int low = 0;
        int high = 0;
        for (int i = 0; i < atoms.length; i++) {
            /* На начале отрезка записи окно сбрасывается: через паузу значения не усредняются. */
            if (ValueFilter.startsSegment(atoms, i)) {
                segmentTo = segmentEnd(atoms, i);
                low = i;
                high = i;
            }
            /* Окно — атомы, чьё время отличается от времени текущего не больше чем на halfMs. */
            long time = atoms[i].timeRaw;
            while (atoms[low].timeRaw < time - halfMs) {
                low++;
            }
            while (high < segmentTo && atoms[high].timeRaw <= time + halfMs) {
                high++;
            }
            /* Обычное среднее по числу атомов в окне, без весов по длительности атомов. */
            result[i] = (sums[high] - sums[low]) / (high - low);
        }
        return result;
    }

    /* Индекс сразу за последним атомом отрезка, который начинается в атоме from. */
    private static int segmentEnd(SensorAtom[] atoms, int from) {
        int end = from + 1;
        while (end < atoms.length && atoms[end - 1].continuesWith(atoms[end])) {
            end++;
        }
        return end;
    }
}
```

## Назначение

`WindowAverage` — общий расчётный блок сглаживания средним. Он не является шагом импорта: ни `FilterStep`, ни параметров у него нет. Его вызывают фильтры [AverageFilter](RU-AverageFilter) (скалярные значения) и [VectorAverageFilter](RU-VectorAverageFilter) (многокомпонентные значения). Класс видят только фильтры своего пакета (`final class` без модификатора доступа).

## Как работает

**Данные.** Метод `apply(atoms, values, halfMs, control)` получает атомы сенсора (`SensorAtom[]`, нужны время `timeRaw` и признак принадлежности к отрезку записи) и параллельный массив `values` — значения одной величины. Возвращает новый массив той же длины; исходный `values` не меняется.

**Настройки.** Единственный параметр — `halfMs`, половина окна в миллисекундах. Если он не больше нуля, метод сразу возвращает исходный массив `values` (без копии). Ширина окна и её умолчание задаются вызывающими фильтрами.

**Расчёт.**

1. Строятся префиксные суммы значений: `sums[i + 1] = sums[i] + values[i]`.
2. Для каждого атома `i` окно — атомы того же отрезка записи, у которых `timeRaw` попадает в `[время(i) − halfMs; время(i) + halfMs]`. Нижняя граница `low` и верхняя `high` только двигаются вперёд, поэтому проход линейный.
3. Результат — `(sums[high] − sums[low]) / (high − low)`.

Отрезок записи определяет `ValueFilter.startsSegment`: новый отрезок начинается там, где атом не продолжает предыдущий (`continuesWith`), то есть после паузы. На начале отрезка `low` и `high` сбрасываются в текущий атом, а `segmentEnd` находит конец отрезка. Поэтому окно у границы паузы обрезается, а не захватывает данные по другую сторону.

## Особенности и ограничения

- Среднее арифметическое по числу атомов в окне, а не по времени: атомы разной длительности входят с одним весом. Окно всегда содержит сам атом `i`, поэтому деления на ноль нет.
- Время атома — это его начало (`timeRaw`), длительность не учитывается.
- Окно симметрично и при приближении к началу или концу отрезка укорачивается, поэтому края кривой сглажены слабее середины.
- Параметр `control` (`IStepControl`) в методе не используется: внутри расчёта нет проверки отмены и вывода прогресса.
- Значения считаются через вычитание префиксных сумм в `double`: у величин с большим разбросом результат может отличаться от точного среднего в последних разрядах, и у ряда одинаковых дробных значений среднее иногда не совпадает с ними бит в бит.
- Смотрите также: [ValueFilter](RU-ValueFilter) — базовый класс, который вызывает `AverageFilter`.
