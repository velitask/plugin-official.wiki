# StepGaps

[Вверх](RU-Code) | [Предыдущий](RU-DjiSrtImportPlan) | [Следующий](RU-ExplicitGaps) | [English](StepGaps)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [StepGaps.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/gaps/StepGaps.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.gaps;

import static com.velitask.plugin.official.processing.FormulaParameters.decimal;
import static com.velitask.plugin.official.processing.FormulaParameters.integer;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerProperty;
import com.velitask.sdk.scenario.GapInput;
import com.velitask.sdk.scenario.GapTrack;
import com.velitask.sdk.scenario.GapsStep;
import com.velitask.sdk.scenario.IStepControl;
import java.util.Arrays;

/* Формула пауз «Паузы по разрыву записи»: пауза там, где между соседними точками слишком большой разрыв по времени. */
public final class StepGaps extends GapsStep<SensorAtom> {

    /* Стабильное имя шага; от него строятся ключи локализации Plugin.ImportStep.stepGaps.* */
    public static final String NAME = "stepGaps";
    /* Имена параметров формулы: они же ключи значений в сценариях и в сохранённых настройках. */
    public static final String MIN_STEP_SEC = "minStepSec";
    public static final String STEP_FACTOR = "stepFactor";
    public static final String MAX_SPEED = "maxSpeed";

    /* Префикс ключей локализации параметров всех формул пауз: Plugin.ImportStep.gaps. */
    private static final String KEY = _KEY + ".gaps";
    /* Умолчания: минимальный разрыв 10 с, множитель 5; скорость движения 0 (не проверять). */
    private static final int DEFAULT_MIN_STEP_SEC = 10;
    private static final double DEFAULT_STEP_FACTOR = 5;

    /* Параметры создаются в defineFormulaParameters(). */
    private IntegerProperty mMinStepSec;
    private DoubleSpinnerProperty mStepFactor;
    private DoubleSpinnerProperty mMaxSpeed;

    public StepGaps() {
        /* Имя шага, версия логики 1 и класс атомов: формула работает с атомами любого сенсора. */
        super(NAME, 1, SensorAtom.class);
    }

    @Override
    /* Три параметра формулы в порядке показа в окне настроек шага. */
    protected IProperty[] defineFormulaParameters() {
        mMinStepSec = integer(MIN_STEP_SEC, localized(KEY + "." + MIN_STEP_SEC + ".title"),
                localizedOrEmpty(KEY + "." + MIN_STEP_SEC + ".description"), DEFAULT_MIN_STEP_SEC);
        mStepFactor = decimal(STEP_FACTOR, localized(KEY + "." + STEP_FACTOR + ".title"),
                localizedOrEmpty(KEY + "." + STEP_FACTOR + ".description"), DEFAULT_STEP_FACTOR);
        mMaxSpeed = decimal(MAX_SPEED, localized(KEY + "." + MAX_SPEED + ".title"),
                localizedOrEmpty(KEY + "." + MAX_SPEED + ".description"), 0);
        return new IProperty[]{mMinStepSec, mStepFactor, mMaxSpeed};
    }

    @Override
    /* pauseAfter[i] = true означает паузу между атомом i и следующим за ним. */
    protected boolean[] detect(GapInput<SensorAtom> input, IStepControl control) {
        long[] times = input.times();
        boolean[] pauseAfter = new boolean[times.length];
        if (times.length < 2) {
            return pauseAfter;
        }
        /* steps[i] - разрыв по времени между началом атома i и началом атома i + 1. */
        long[] steps = new long[times.length - 1];
        for (int i = 0; i < steps.length; i++) {
            steps[i] = times[i + 1] - times[i];
        }
        long[] sorted = steps.clone();
        Arrays.sort(sorted);
        /* Обычный шаг записи - медиана всех разрывов. */
        long median = sorted[sorted.length / 2];
        /* Нижняя граница порога: заданный минимум, но не меньше шага записи файла. */
        long minStepMs = Math.max(mMinStepSec.get() * 1000L, input.recordStepMs());
        /* Порог паузы: большее из минимума и медианы, умноженной на множитель. */
        long threshold = Math.max(minStepMs, (long) (mStepFactor.get() * median));
        double maxSpeed = mMaxSpeed.get();
        for (int i = 0; i < steps.length; i++) {
            /* Разрыв - пауза, только если за его время трек не прошёл быстро. */
            boolean moving = movedFast(input.track(), times[i], times[i + 1], steps[i], maxSpeed);
            pauseAfter[i] = steps[i] > threshold && !moving;
        }
        return pauseAfter;
    }

    /* Скорость в разрыве: миллиметры на миллисекунды равны метрам в секунду. */
    private boolean movedFast(GapTrack track, long from, long to, long stepMs, double maxSpeed) {
        if (maxSpeed <= 0 || track == null) {
            return false;
        }
        Long distanceMm = track.distanceMm(from, to);
        return distanceMm != null && (double) distanceMm / stepMs >= maxSpeed;
    }
}
```

## Назначение

`StepGaps` — формула «Паузы по разрыву записи» (`stepGaps`): ставит паузу там, где между соседними точками сенсора прошло заметно больше времени, чем обычно в этой записи. Это основная формула поиска пауз по данным во встроенных сценариях импорта: она нужна, когда прибор перестаёт писать, пока владелец стоит, а явной отметки паузы в файле нет.

## Как работает

**Данные.** Формула берёт из входа `GapInput` времена атомов (`times()`), шаг записи файла (`recordStepMs()`) и трек (`track()`). Работает с атомами любого сенсора (`SensorAtom`). Если точек меньше двух, пауз нет.

**Параметры.** Три параметра формулы:

| Параметр | Ключ | Умолчание | Смысл |
|---|---|---|---|
| «Минимальный разрыв, с» | `minStepSec` | 10 | Разрыв короче не считается паузой. Если прибор пишет реже, порогом служит его шаг записи. |
| «Множитель обычного шага» | `stepFactor` | 5 | Паузой считается разрыв длиннее обычного шага (медианы), умноженного на это число. |
| «Скорость движения в разрыве, м/с» | `maxSpeed` | 0 | Если за разрыв трек сместился с такой скоростью или быстрее, это не пауза. 0 — не проверять. |

Умолчания одинаковы для всех сенсоров: от типа сенсора формула их не меняет. Встроенные сценарии переопределяют значения под сенсор: в GPX для GPS и высоты — `10`, `5` и скорость движения `2` м/с, для температуры (GPX и FIT) — `60` и `5`; в DJI SRT для GPS и высоты — `10` и `5`.

Кроме параметров формулы, у шага есть общий параметр базового класса `GapsStep` — «Стоял, если сместился меньше, м» (`stoodMeters`, по умолчанию 30). Он не меняет места пауз: по нему уже найденная пауза помечается как стоянка, если за её время трек сместился меньше этого расстояния. Параметр идёт первым, параметры формулы — после него.

**Алгоритм.**

1. Вычисляются разрывы `steps[i] = times[i + 1] - times[i]` и их медиана (элемент с индексом `длина / 2` отсортированного массива).
2. Минимальный разрыв в миллисекундах: `max(minStepSec * 1000, recordStepMs)`.
3. Порог: `max(минимальный разрыв, stepFactor * медиана)`.
4. Пауза после атома `i` ставится, если `steps[i]` строго больше порога и трек за этот разрыв не двигался быстро.

Проверка движения включается, только если `maxSpeed` больше нуля и трек есть. Расстояние между положениями трека в начале и конце разрыва берётся через `GapTrack.distanceMm(...)` и делится на длину разрыва в миллисекундах; миллиметры на миллисекунду равны метрам в секунду. Если трек не покрывает один из моментов, `distanceMm` возвращает `null`, и разрыв считается неподвижным, то есть паузой.

## Особенности и ограничения

- Пауза после последнего атома не ставится: пауза описывает промежуток до следующего атома, а у последнего его нет.
- Медиана считается по всем разрывам сенсора сразу, одна на всю запись; у записи, где обычный шаг меняется, порог один и тот же.
- Разрыв сравнивается с порогом строго («больше») и измеряется между началами атомов, длительность атома в нём не учитывается.
- Для сенсора без координат (например высоты) проверка движения работает только при привязанном треке: во встроенных сценариях это GPS-сенсор источника, роль `track`.
- Умолчание `maxSpeed` равно 0, поэтому без явной настройки быстрое движение в разрыве паузой всё равно считается; во встроенном сценарии GPX проверка включена со значением 2 м/с.
- Имена параметров (`minStepSec`, `stepFactor`, `maxSpeed`) — ключи значений в сценариях; их переименование ломает сохранённые настройки.
