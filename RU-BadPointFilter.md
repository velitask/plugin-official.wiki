# BadPointFilter

[Вверх](RU-Code) | [Предыдущий](RU-ValueFilter) | [Следующий](RU-GeoBadPointFilter) | [English](BadPointFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [BadPointFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/BadPointFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import static com.velitask.plugin.official.processing.FormulaParameters.decimal;
import static com.velitask.plugin.official.processing.FormulaParameters.flag;
import static com.velitask.plugin.official.processing.FormulaParameters.signed;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.data.SensorGap;
import com.velitask.sdk.data.SensorGapReason;
import com.velitask.sdk.properties.BooleanProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.Property;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.scenario.FilterStep;
import com.velitask.sdk.scenario.ImportStepKind;
import com.velitask.sdk.scenario.IStepControl;
import com.velitask.sdk.scenario.StepException;
import com.velitask.sdk.scenario.StepInput;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

/* Отбраковка плохих точек: удаляет атомы, которым нельзя верить. Конкретный сенсор задают наследники. */
public abstract class BadPointFilter<A extends SensorAtom> extends FilterStep<A> {

    /* Имена параметров: они же ключи в планах импорта и в сохранённых настройках шага. */
    public static final String SETTLE_SEC = "settleSec";
    public static final String USE_RANGE = "useRange";
    public static final String MIN = "min";
    public static final String MAX = "max";
    public static final String USE_MARKER = "useMarker";
    public static final String MAX_RATE = "maxRate";
    public static final String RATE_RESET_SEC = "rateResetSec";
    public static final String WINDOW_SEC = "windowSec";
    public static final String DEVIATION = "deviation";
    public static final String FLOOR = "floor";

    /* Префикс ключей локализации: Plugin.ImportStep.badPoint. */
    private static final String KEY = _KEY + ".badPoint";
    private static final String GROUP_SETTLE = "settle";
    private static final String GROUP_RANGE = "range";
    private static final String GROUP_RATE = "rate";
    private static final String GROUP_SPIKE = "spike";
    private static final double MS_PER_HOUR = 3_600_000d;
    /* Отмену проверяем раз в 4096 атомов, чтобы не тормозить цикл. */
    private static final int CANCEL_CHECK_MASK = 0xFFF;

    /* Параметры создаются в defineParameters(); всего десять. */
    private DoubleSpinnerProperty mSettleSec;
    private BooleanProperty mUseRange;
    private DoubleSpinnerProperty mMin;
    private DoubleSpinnerProperty mMax;
    private BooleanProperty mUseMarker;
    private DoubleSpinnerProperty mMaxRate;
    private DoubleSpinnerProperty mRateResetSec;
    private DoubleSpinnerProperty mWindowSec;
    private DoubleSpinnerProperty mDeviation;
    private DoubleSpinnerProperty mFloor;

    protected BadPointFilter(String name, int version, Class<A> atomClass) {
        super(name, version, atomClass);
    }

    /* Значение сенсора в единицах параметров (км/ч, м, уд/мин, Вт, %). */
    protected abstract double value(A atom);

    /* Размер изменения между двумя атомами для проверки скачка; по умолчанию разность значений. */
    protected double delta(A from, A to) {
        return Math.abs(value(to) - value(from));
    }

    /* Проверка границ; по умолчанию значение вне [min, max]. Наследники могут переопределить. */
    protected boolean outOfRange(A atom, A previous) {
        double value = value(atom);
        return value < mMin.get() || value > mMax.get();
    }

    /* Маркер «нет данных» прибора; по умолчанию маркера нет. */
    protected boolean isMarker(A atom) {
        return false;
    }

    @Override
    /* Фильтр не требует шага пауз перед собой и обычно стоит первым в сценарии сенсора. */
    public ImportStepKind[] requiresBefore() {
        return new ImportStepKind[0];
    }

    @Override
    /* Десять параметров; по умолчанию все выключены (0 или false). */
    public IProperty[] defineParameters() {
        mSettleSec = decimal(SETTLE_SEC, title(SETTLE_SEC), description(SETTLE_SEC), 0);
        mUseRange = flag(USE_RANGE, title(USE_RANGE), description(USE_RANGE), false);
        mMin = signed(MIN, title(MIN), description(MIN), 0);
        mMax = signed(MAX, title(MAX), description(MAX), 0);
        mUseMarker = flag(USE_MARKER, title(USE_MARKER), description(USE_MARKER), false);
        mMaxRate = decimal(MAX_RATE, title(MAX_RATE), description(MAX_RATE), 0);
        mRateResetSec = decimal(RATE_RESET_SEC, title(RATE_RESET_SEC), description(RATE_RESET_SEC), 0);
        mWindowSec = decimal(WINDOW_SEC, title(WINDOW_SEC), description(WINDOW_SEC), 0);
        mDeviation = decimal(DEVIATION, title(DEVIATION), description(DEVIATION), 0);
        mFloor = signed(FLOOR, title(FLOOR), description(FLOOR), 0);
        return new IProperty[]{mSettleSec, mUseRange, mMin, mMax, mUseMarker, mMaxRate, mRateResetSec, mWindowSec,
            mDeviation, mFloor};
    }

    @Override
    /* Раскладывает параметры по четырём группам с весами 10, 20, 30, 40. */
    public void configureDisplay(DisplayConfig config) {
        parameters();
        group(config, GROUP_SETTLE, 10, mSettleSec);
        group(config, GROUP_RANGE, 20, mUseRange, mMin, mMax, mUseMarker);
        group(config, GROUP_RATE, 30, mMaxRate, mRateResetSec);
        group(config, GROUP_SPIKE, 40, mWindowSec, mDeviation, mFloor);
    }

    @Override
    /* Один проход по атомам: оставляем только те, что прошли все проверки. */
    protected A[] filter(StepInput<A> input, IStepControl control) throws StepException {
        parameters();
        A[] atoms = input.atoms();
        long[] pauseEnds = pauseEnds(input.gaps());
        boolean[] spikes = spikes(atoms, control);
        List<A> kept = new ArrayList<>();
        A last = null;
        for (int i = 0; i < atoms.length; i++) {
            if ((i & CANCEL_CHECK_MASK) == 0) {
                control.throwIfCancelled();
            }
            A atom = atoms[i];
            /* Любая из проверок отбрасывает атом; порядок: пауза, маркер, границы, скачок, всплеск. */
            if (isSettling(pauseEnds, atom.timeRaw)
                    || mUseMarker.get() && isMarker(atom)
                    || mUseRange.get() && outOfRange(atom, i == 0 ? null : atoms[i - 1])
                    || isJump(last, atom)
                    || spikes[i]) {
                continue;
            }
            kept.add(atom);
            last = atom;
        }
        return kept.toArray(Arrays.copyOf(atoms, 0));
    }

    /* Заголовок параметра берётся из строк плагина по ключу badPoint.<имя>.title. */
    private String title(String name) {
        return localized(KEY + "." + name + ".title");
    }

    private String description(String name) {
        return localizedOrEmpty(KEY + "." + name + ".description");
    }

    /* Группа создаётся, только если в строках есть её заголовок. */
    private void group(DisplayConfig config, String id, int weight, Property<?>... parameters) {
        if (localizedOrEmpty(KEY + ".group." + id + ".title").isEmpty()) {
            return;
        }
        PropertyGroup group = new PropertyGroup(id, KEY + ".group." + id + ".title", weight);
        for (Property<?> parameter : parameters) {
            config.set(parameter, group);
        }
    }

    /* Концы пауз из файла: паузы шага по интервалу и ручные не считаются. */
    private long[] pauseEnds(List<SensorGap<A>> gaps) {
        return gaps.stream()
                .filter((gap) -> !gap.isManual()
                        && gap.getReason() != SensorGapReason.INTERVAL
                        && gap.getReason() != SensorGapReason.MANUAL)
                .mapToLong(SensorGap::getEndTimeRaw)
                .sorted()
                .toArray();
    }

    /* Двоичный поиск последней паузы, закончившейся не позже времени атома. */
    private boolean isSettling(long[] pauseEnds, long time) {
        long settleMs = (long) (mSettleSec.get() * 1000);
        if (settleMs <= 0) {
            return false;
        }
        int position = Arrays.binarySearch(pauseEnds, time);
        int index = position >= 0 ? position : -position - 2;
        return index >= 0 && time - pauseEnds[index] < settleMs;
    }

    /* Скорость изменения относительно последней принятой точки, в единицах в час. */
    private boolean isJump(A last, A atom) {
        double maxRate = mMaxRate.get();
        if (maxRate <= 0 || last == null) {
            return false;
        }
        long elapsedMs = atom.timeRaw - last.timeRaw;
        if (elapsedMs <= 0) {
            return false;
        }
        long resetMs = (long) (mRateResetSec.get() * 1000);
        if (resetMs > 0 && elapsedMs > resetMs) {
            return false;
        }
        return delta(last, atom) / (elapsedMs / MS_PER_HOUR) > maxRate;
    }

    /* Всплеск: отклонение от медианы окна не меньше порога; окно скользящее по времени. */
    private boolean[] spikes(A[] atoms, IStepControl control) throws StepException {
        boolean[] spikes = new boolean[atoms.length];
        long halfMs = (long) (mWindowSec.get() * 500);
        double deviation = mDeviation.get();
        if (halfMs <= 0 || deviation <= 0) {
            return spikes;
        }
        double floor = mFloor.get();
        double[] values = new double[atoms.length];
        for (int i = 0; i < atoms.length; i++) {
            values[i] = value(atoms[i]);
        }
        int low = 0;
        int high = 0;
        for (int i = 0; i < atoms.length; i++) {
            if ((i & CANCEL_CHECK_MASK) == 0) {
                control.throwIfCancelled();
            }
            long time = atoms[i].timeRaw;
            while (atoms[low].timeRaw < time - halfMs) {
                low++;
            }
            while (high < atoms.length && atoms[high].timeRaw <= time + halfMs) {
                high++;
            }
            if (values[i] >= floor) {
                double[] window = Arrays.copyOfRange(values, low, high);
                Arrays.sort(window);
                spikes[i] = Math.abs(values[i] - window[window.length / 2]) >= deviation;
            }
        }
        return spikes;
    }
}
```

## Назначение

`BadPointFilter<A>` — основа семейства фильтров «Плохие точки…»: он **удаляет** из данных сенсора значения, которым нельзя верить, — записанные сразу после паузы, выходящие за границы, слишком резко изменившиеся или одиночные всплески. Какие проверки применяются, определяют параметры; по умолчанию все выключены, и фильтр ничего не удаляет.

Наследники привязывают класс к атому сенсора и единицам: [GeoBadPointFilter](RU-GeoBadPointFilter), [HeartBadPointFilter](RU-HeartBadPointFilter), [SpeedBadPointFilter](RU-SpeedBadPointFilter), [CyclingPowerBadPointFilter](RU-CyclingPowerBadPointFilter), [PowerBalanceBadPointFilter](RU-PowerBalanceBadPointFilter), [ElevationBadPointFilter](RU-ElevationBadPointFilter), [SlopeBadPointFilter](RU-SlopeBadPointFilter). Каждый из них зарегистрирован в `BuiltinScenarios` как отдельный шаг, а планы импорта (`FitImportPlan`, `GoproImportPlan`, `DjiImportPlan`, `DjiSrtImportPlan`) ставят его первым шагом сенсора и задают значения параметров.

## Как работает

**Данные.** Шаг получает атомы сенсора `input.atoms()` и паузы `input.gaps()`. Фильтр объявляет, что перед ним не нужен шаг пауз (`requiresBefore()` возвращает пустой массив), поэтому в планах он стоит раньше паузы по шагу, на сырых атомах. Из `input.gaps()` берутся только паузы, записанные в файле: не ручные и с причиной, отличной от `INTERVAL` и `MANUAL` (то есть `TIMER`, `SEGMENT`, `SIGNAL`). Берётся конец каждой (`getEndTimeRaw`), массив сортируется.

**Параметры.** Все десять создаются в `defineParameters()` фабриками `FormulaParameters`: `decimal` (число не меньше нуля, по умолчанию 0), `signed` (число со знаком, диапазон ±10^9, по умолчанию 0) и `flag` (флажок, по умолчанию выключен). Названия — из строк плагина (`Plugin.ImportStep.badPoint.*`).

| Параметр (ключ) | Название в интерфейсе | Тип | Группа |
|---|---|---|---|
| `settleSec` | Время установления, с | число ≥ 0 | После паузы |
| `useRange` | Проверять границы | флажок | Границы |
| `min` | Нижняя граница | число со знаком | Границы |
| `max` | Верхняя граница | число со знаком | Границы |
| `useMarker` | Отбрасывать маркер «нет данных» | флажок | Границы |
| `maxRate` | Предел скорости изменения | число ≥ 0 | Скачки |
| `rateResetSec` | Сброс после перерыва, с | число ≥ 0 | Скачки |
| `windowSec` | Окно поиска всплеска, с | число ≥ 0 | Всплески |
| `deviation` | Отклонение всплеска | число ≥ 0 | Всплески |
| `floor` | Нижний порог всплеска | число со знаком | Всплески |

`configureDisplay` вешает параметры на четыре `PropertyGroup` с весами 10 («После паузы»), 20 («Границы»), 30 («Скачки»), 40 («Всплески»). Группа создаётся, только если в строках есть её заголовок; иначе параметры остаются без группы.

**Проверки.** `filter` идёт по атомам по порядку и отбрасывает атом, если срабатывает любая проверка (вычисляются слева направо):

1. **После паузы (`settleSec`).** Атом отбрасывается, если он записан раньше чем через `settleSec` секунд после конца ближайшей предыдущей паузы файла. При `settleSec = 0` проверка выключена.
2. **Маркер (`useMarker`).** При включённом флажке отбрасывается атом, для которого `isMarker` истинно. В базовом классе маркера нет — переопределяет его только GPS.
3. **Границы (`useRange`).** При включённом флажке отбрасывается атом, для которого `outOfRange` истинно: по умолчанию значение меньше `min` или больше `max`.
4. **Скачок (`maxRate`).** Атом сравнивается с **последним принятым** (не с соседом в исходных данных). Скорость изменения — `delta(последний, текущий) / (прошедшее время в часах)`; если она больше `maxRate`, атом отбрасывается. Проверка пропускается при `maxRate <= 0`, для первого атома, при неположительном интервале времени и — если задан `rateResetSec` и интервал больше него — после долгого перерыва.
5. **Всплеск (`windowSec`, `deviation`, `floor`).** Рассчитывается заранее для всех атомов: вокруг значения берётся окно `±windowSec / 2` секунд (скользящее, два указателя по времени), значения окна сортируются, берётся элемент с индексом `размер / 2` (медиана; для чётного размера — верхняя из двух средних). Атом — всплеск, если его значение не меньше `floor` и `|значение − медиана| >= deviation`. Проверка выключена, если `windowSec` или `deviation` равны нулю.

Принятые атомы собираются в новый массив, `last` обновляется только принятым атомом. Результат — массив, как правило, меньшей длины. Если вход уже разложен по отрезкам (фильтр стоит после паузы), `FilterStep` восстановит раскладку отрезков сам.

**Хуки для наследников.** `value(atom)` (обязательный), `delta(from, to)` (по умолчанию `|значение(to) − значение(from)|`), `outOfRange(atom, previous)` (значение вне `[min, max]`), `isMarker(atom)` (по умолчанию `false`).

## Особенности и ограничения

- По умолчанию фильтр «пустой»: параметры выключены, ничего не удаляется. Значения задают планы импорта; пользователь может изменить их в настройках шага.
- Флажок `useRange` без заданных границ опасен: `min = max = 0` по умолчанию, и проверка отбросит все значения, кроме нуля. Исключения — GPS, у которого границы зашиты в код (широта и долгота), и уклон со своим условием.
- Значение `floor` по умолчанию 0, а проверка всплеска применяется только к значениям `>= floor`; отрицательные значения при `floor = 0` на всплески не проверяются.
- Единицы `maxRate` — «единиц сенсора в час», для GPS — км/ч; единицы `min`, `max`, `deviation`, `floor` — те же, что в `value()` наследника.
- Всплески ищутся по исходным значениям всех атомов, в том числе тех, которые будут отброшены другой проверкой: окно может содержать плохие значения.
- Скачок сравнивается с последним принятым атомом: после настоящего скачка положения следующие точки отбрасываются, пока скорость изменения относительно последней принятой не упадёт ниже порога или не пройдёт `rateResetSec`.
- Окно всплесков предполагает, что вход упорядочен по времени (используется `timeRaw`).
- Каждое окно сортируется заново: большие `windowSec` на длинных записях замедляют импорт. Отмена проверяется раз в 4096 атомов.
