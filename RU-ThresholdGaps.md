# ThresholdGaps

[Вверх](RU-Code) | [Предыдущий](RU-FollowGaps) | [Следующий](RU-SpeedThresholdGaps) | [English](ThresholdGaps)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [ThresholdGaps.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/gaps/ThresholdGaps.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.gaps;

import static com.velitask.plugin.official.processing.FormulaParameters.decimal;
import static com.velitask.plugin.official.processing.FormulaParameters.signed;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.scenario.GapInput;
import com.velitask.sdk.scenario.GapsStep;
import com.velitask.sdk.scenario.IStepControl;

/* База формул пауз по порогам остановки и движения; значение сенсора задаёт наследник. */
public abstract class ThresholdGaps<A extends SensorAtom> extends GapsStep<A> {

    /* Имена параметров формулы: они же ключи значений в сценариях. */
    public static final String STOP_BELOW = "stopBelow";
    public static final String RESUME_ABOVE = "resumeAbove";
    public static final String DELAY_SEC = "delaySec";

    /* Префикс ключей локализации параметров формул пауз: Plugin.ImportStep.gaps. */
    private static final String KEY = _KEY + ".gaps";

    private DoubleSpinnerProperty mStopBelow;
    private DoubleSpinnerProperty mResumeAbove;
    private DoubleSpinnerProperty mDelaySec;

    /* Наследник задаёт имя шага, версию логики и класс атомов. */
    protected ThresholdGaps(String name, int version, Class<A> atomClass) {
        super(name, version, atomClass);
    }

    /* Значение атома в единицах порогов; в них же вводятся пороги в настройках. */
    protected abstract double value(A atom);

    @Override
    /* Пороги могут быть отрицательными: диапазон -1e9...1e9; по умолчанию все три параметра равны 0. */
    protected IProperty[] defineFormulaParameters() {
        mStopBelow = signed(STOP_BELOW, localized(KEY + "." + STOP_BELOW + ".title"),
                localizedOrEmpty(KEY + "." + STOP_BELOW + ".description"), 0);
        mResumeAbove = signed(RESUME_ABOVE, localized(KEY + "." + RESUME_ABOVE + ".title"),
                localizedOrEmpty(KEY + "." + RESUME_ABOVE + ".description"), 0);
        mDelaySec = decimal(DELAY_SEC, localized(KEY + "." + DELAY_SEC + ".title"),
                localizedOrEmpty(KEY + "." + DELAY_SEC + ".description"), 0);
        return new IProperty[]{mStopBelow, mResumeAbove, mDelaySec};
    }

    @Override
    protected boolean[] detect(GapInput<A> input, IStepControl control) {
        A[] atoms = input.atoms();
        long[] times = input.times();
        boolean[] pauseAfter = new boolean[atoms.length];
        double stopBelow = mStopBelow.get();
        double resumeAbove = mResumeAbove.get();
        long delayMs = (long) (mDelaySec.get() * 1000);
        /* stopFrom - атом, с которого началась остановка; -1, пока остановки нет. */
        int stopFrom = -1;
        for (int i = 0; i < atoms.length; i++) {
            double value = value(atoms[i]);
            if (stopFrom < 0) {
                /* Остановка начинается, когда значение стало ниже порога остановки. */
                if (value < stopBelow) {
                    stopFrom = i;
                }
            /* Остановка заканчивается, когда значение стало выше порога движения. */
            } else if (value > resumeAbove) {
                mark(pauseAfter, times, stopFrom, i, delayMs);
                stopFrom = -1;
            }
        }
        /* Остановка, не закончившаяся до конца записи, закрывается последним атомом. */
        if (stopFrom >= 0) {
            mark(pauseAfter, times, stopFrom, atoms.length - 1, delayMs);
        }
        return pauseAfter;
    }

    /* Остановка не длиннее минимальной паузой не считается; иначе пауза после каждого атома остановки. */
    private void mark(boolean[] pauseAfter, long[] times, int first, int last, long delayMs) {
        if (times[last] - times[first] <= delayMs) {
            return;
        }
        for (int i = first; i < last; i++) {
            pauseAfter[i] = true;
        }
    }
}
```

## Назначение

`ThresholdGaps<A>` — абстрактная основа формул, которые ищут паузы по значению сенсора с двумя порогами: ниже порога остановки сенсор «остановился», выше порога движения — «поехал снова». Чем измеряется значение, решает наследник через `value(A atom)`. Сейчас наследник один — [SpeedThresholdGaps](RU-SpeedThresholdGaps) («Паузы по остановке: скорость»).

## Как работает

**Данные.** Для каждого атома вызывается `value(atom)`; времена берутся из `GapInput.times()`.

**Параметры.** Три параметра формулы, у всех умолчание 0:

| Параметр | Ключ | Смысл |
|---|---|---|
| «Порог остановки» | `stopBelow` | Остановка начинается, когда значение опускается ниже порога. |
| «Порог движения» | `resumeAbove` | Остановка заканчивается, когда значение поднимается выше порога. |
| «Минимальная остановка, с» | `delaySec` | Остановка короче паузой не считается. |

Пороги — знаковые числа (диапазон от -1·10⁹ до 1·10⁹), время — дробные секунды. Единицы порогов — единицы значения наследника. К ним добавляется общий параметр базового класса «Стоял, если сместился меньше, м» (`stoodMeters`, по умолчанию 30): он не влияет на поиск, а помечает найденную паузу как стоянку.

**Алгоритм** — автомат с двумя состояниями: «идёт» и «остановка с атома `stopFrom`».

1. Пока остановки нет, первый атом со значением строго ниже `stopBelow` её начинает.
2. Во время остановки первый атом со значением строго выше `resumeAbove` её заканчивает.
3. Если время от начала остановки до этого атома строго больше `delaySec`, пауза ставится после каждого атома остановки, включая последний перед атомом возобновления.
4. Остановка, не закончившаяся до конца записи, закрывается последним атомом (с той же проверкой времени).

## Особенности и ограничения

- Значения между `stopBelow` и `resumeAbove` состояние не меняют. Если `resumeAbove` меньше `stopBelow`, остановка может закончиться сразу после начала. Описание параметра советует ставить порог движения не ниже порога остановки, чтобы колебания около порога не дробили паузу.
- При умолчании 0 для обоих порогов формула для неотрицательных значений (скорость) остановок не находит: ниже нуля значение не бывает.
- Конечная точка записи тоже участвует в переборе как атом.
- Класс абстрактный и сам в `BuiltinScenarios` не регистрируется.
