# UnchangedGaps

[Вверх](RU-Code) | [Предыдущий](RU-ExplicitGaps) | [Следующий](RU-FollowGaps) | [English](UnchangedGaps)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [UnchangedGaps.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/gaps/UnchangedGaps.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.gaps;

import static com.velitask.plugin.official.processing.FormulaParameters.decimal;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.scenario.GapInput;
import com.velitask.sdk.scenario.GapsStep;
import com.velitask.sdk.scenario.IStepControl;

/* Формула «Паузы по застывшему значению»: прибор писал, но значение стояло. */
public final class UnchangedGaps extends GapsStep<SensorAtom> {

    /* Стабильное имя шага; ключи локализации Plugin.ImportStep.unchangedGaps.* */
    public static final String NAME = "unchangedGaps";
    public static final String HOLD_SEC = "holdSec";

    /* Префикс ключей локализации параметров формул пауз: Plugin.ImportStep.gaps. */
    private static final String KEY = _KEY + ".gaps";

    /* Единственный параметр формулы; создаётся в defineFormulaParameters(). */
    private DoubleSpinnerProperty mHoldSec;

    public UnchangedGaps() {
        super(NAME, 1, SensorAtom.class);
    }

    @Override
    protected IProperty[] defineFormulaParameters() {
        /* Умолчание 0: паузой становится любой повтор значения подряд. */
        mHoldSec = decimal(HOLD_SEC, localized(KEY + "." + HOLD_SEC + ".title"),
                localizedOrEmpty(KEY + "." + HOLD_SEC + ".description"), 0);
        return new IProperty[]{mHoldSec};
    }

    @Override
    /* Ищем серии подряд идущих атомов с одним и тем же значением. */
    protected boolean[] detect(GapInput<SensorAtom> input, IStepControl control) {
        SensorAtom[] atoms = input.atoms();
        long[] times = input.times();
        boolean[] pauseAfter = new boolean[atoms.length];
        /* Время без изменений в миллисекундах. */
        long holdMs = (long) (mHoldSec.get() * 1000);
        /* start - первый атом текущей серии одинаковых значений. */
        int start = 0;
        for (int i = 1; i < atoms.length; i++) {
            /* Значение то же - серия продолжается; иначе серия закончилась перед атомом i. */
            if (atoms[i].sameValueAs(atoms[start])) {
                continue;
            }
            mark(pauseAfter, times, start, i - 1, holdMs);
            start = i;
        }
        /* Последняя серия закрывается после цикла. */
        if (atoms.length > 0) {
            mark(pauseAfter, times, start, atoms.length - 1, holdMs);
        }
        return pauseAfter;
    }

    /* Серия из одного атома или не дольше holdMs паузой не считается; иначе пауза после каждого атома серии, кроме последнего. */
    private void mark(boolean[] pauseAfter, long[] times, int first, int last, long holdMs) {
        if (last <= first || times[last] - times[first] <= holdMs) {
            return;
        }
        for (int i = first; i < last; i++) {
            pauseAfter[i] = true;
        }
    }
}
```

## Назначение

`UnchangedGaps` — формула «Паузы по застывшему значению» (`unchangedGaps`): ставит паузу там, где значение сенсора не менялось дольше заданного времени. Прибор при этом продолжал писать, но данные стояли — например пульс или скорость замерли на последнем значении после потери связи с датчиком. Формула зарегистрирована в `BuiltinScenarios`, но ни один встроенный сценарий импорта её не подключает: её выбирают в собственных сценариях.

## Как работает

**Данные.** Формула сравнивает значения атомов методом `SensorAtom.sameValueAs(...)`: атомы равны, если у них один класс и совпадают базовые значения. Времена берутся из `GapInput.times()`.

**Параметры.** Один параметр формулы: «Время без изменений, с» (`holdSec`, по умолчанию 0), дробное число секунд. К нему добавляется общий параметр «Стоял, если сместился меньше, м» (`stoodMeters`, по умолчанию 30): он не влияет на поиск пауз, а лишь помечает найденную паузу как стоянку.

**Алгоритм.**

1. Атомы делятся на серии подряд идущих атомов, значение которых равно значению первого атома серии.
2. Серия длиной в один атом паузой не считается.
3. Для остальных измеряется время от начала первого атома серии до начала последнего: если оно строго больше `holdSec`, пауза ставится после каждого атома серии, кроме последнего. Так паузой становится весь промежуток от первого до последнего повтора.

## Особенности и ограничения

- При значении 0 паузой становится любой повтор подряд: достаточно двух одинаковых атомов, идущих подряд.
- Длительность последнего атома серии во «время без изменений» не входит: считается разность времён начала первого и последнего атомов.
- Если атом не умеет сравнивать значения (по умолчанию `SensorAtom` считает значения неравными), серии получаются из одного атома и пауз нет.
- Формула применима к любому сенсору, но для медленно меняющихся значений (температура, высота) с малым временем даст много ложных пауз: время нужно подбирать под сенсор.
- Конечная точка записи тоже участвует в сравнении как обычный атом.
