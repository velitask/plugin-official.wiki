# AverageFilter

[Вверх](RU-Code) | [Предыдущий](RU-WindowAverage) | [Следующий](RU-SpeedAverageFilter) | [English](AverageFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [AverageFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/AverageFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import static com.velitask.plugin.official.processing.FormulaParameters.decimal;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.scenario.IStepControl;
import com.velitask.sdk.scenario.StepException;

/* Сглаживание средним для сенсора с одной величиной на атом. Наследник говорит, как читать и писать значение. */
public abstract class AverageFilter<A extends SensorAtom> extends ValueFilter<A> {

    /* Имя параметра в плане импорта и в JSON настроек этапа. */
    public static final String WINDOW_SEC = "windowSec";

    /* Общий префикс ключей строк: Plugin.ImportStep.average — одни подписи для всех фильтров среднего. */
    private static final String KEY = _KEY + ".average";

    /* Ширина окна в секундах. Создаётся при первом вызове parameters(). */
    private DoubleSpinnerProperty mWindowSec;

    /* name и version передаются в FilterStep; atomClass задаёт тип атомов, с которыми работает шаг. */
    protected AverageFilter(String name, int version, Class<A> atomClass) {
        super(name, version, atomClass);
    }

    /* Один параметр: «Окно усреднения, с», по умолчанию 0 (сглаживание выключено). */
    @Override
    public IProperty[] defineParameters() {
        mWindowSec = decimal(WINDOW_SEC, localized(KEY + "." + WINDOW_SEC + ".title"),
                localizedOrEmpty(KEY + "." + WINDOW_SEC + ".description"), 0);
        return new IProperty[]{mWindowSec};
    }

    /* Полуокно в миллисекундах: секунды * 1000 / 2, с отбрасыванием дробной части. */
    @Override
    protected double[] smooth(A[] atoms, double[] values, IStepControl control) throws StepException {
        return WindowAverage.apply(atoms, values, (long) (mWindowSec.get() * 500), control);
    }
}
```

## Назначение

`AverageFilter` — абстрактная основа фильтров «Сглаживание средним» для сенсоров, у которых в атоме одно число. Он заменяет каждое значение средним за окно вокруг него: убирает дрожание, но смягчает и резкие изменения. Сам класс не регистрируется как шаг; регистрируется его наследник [SpeedAverageFilter](RU-SpeedAverageFilter).

## Как работает

**Данные.** Класс наследует `ValueFilter<A>`, и вся обвязка — в нём: `filter` читает значения всех атомов через `value(atom)`, вызывает `smooth(...)`, записывает через `setValue(...)` только изменившиеся значения и затем восстанавливает приращения атомов (`relink`). Подробности — на странице [ValueFilter](RU-ValueFilter). `AverageFilter` реализует только `smooth`: передаёт значения в [WindowAverage](RU-WindowAverage).

**Настройки.** Один параметр `windowSec` — `DoubleSpinnerProperty` с начальным значением 0 (минимум спиннера 0). Название и описание берутся из строк `Plugin.ImportStep.average.windowSec.title` и `.description`: «Окно усреднения, с» и «Сколько секунд вокруг каждой точки берётся в среднее. Чем шире окно, тем ровнее кривая. 0 — не сглаживать.» Заголовок и описание самого шага берутся у наследника по его имени.

**Расчёт.** Полуокно в миллисекундах — `(long) (windowSec * 500)`. Значение 0 и всё меньше 0,002 с дают полуокно 0, и `WindowAverage` возвращает значения без изменений.

## Особенности и ограничения

- Умолчание 0 означает «не сглаживать»: пока автор плана или пользователь не задал окно, шаг не меняет значения.
- Даже при окне 0 базовый `ValueFilter.filter` после расчёта вызывает `relink`: приращения всех атомов пересчитываются по соседним значениям (в пределах отрезка записи), а у последнего атома отрезка обнуляются. Значения при этом не меняются.
- Окно не пересекает паузы записи: каждый отрезок сглаживается отдельно (см. [WindowAverage](RU-WindowAverage)).
- Подписи параметра общие для всех фильтров среднего, единицы окна всегда секунды.
