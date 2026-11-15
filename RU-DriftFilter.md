# DriftFilter

[Вверх](RU-Code) | [Предыдущий](RU-SpeedExponentialFilter) | [Следующий](RU-SpeedDriftFilter) | [English](DriftFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [DriftFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/DriftFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import static com.velitask.plugin.official.processing.FormulaParameters.decimal;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.scenario.IStepControl;

/* Обнуляет «дрейф» — малое ненулевое значение, которое прибор показывает на месте. */
public abstract class DriftFilter<A extends SensorAtom> extends ValueFilter<A> {

    /* Имена параметров: ключи в планах импорта и в настройках шага. */
    public static final String SPEED_BELOW = "speedBelow";
    public static final String SHIFT_BELOW = "shiftBelow";

    /* Префикс ключей локализации: Plugin.ImportStep.drift. */
    private static final String KEY = _KEY + ".drift";

    private DoubleSpinnerProperty mSpeedBelow;
    private DoubleSpinnerProperty mShiftBelow;

    protected DriftFilter(String name, int version, Class<A> atomClass) {
        super(name, version, atomClass);
    }

    /* Смещение точки за шаг записи в метрах; считает наследник. */
    protected abstract double shiftMeters(A atom);

    @Override
    /* Два параметра; по умолчанию оба 0 — фильтр ничего не меняет. */
    public IProperty[] defineParameters() {
        mSpeedBelow = decimal(SPEED_BELOW, localized(KEY + "." + SPEED_BELOW + ".title"),
                localizedOrEmpty(KEY + "." + SPEED_BELOW + ".description"), 0);
        mShiftBelow = decimal(SHIFT_BELOW, localized(KEY + "." + SHIFT_BELOW + ".title"),
                localizedOrEmpty(KEY + "." + SHIFT_BELOW + ".description"), 0);
        return new IProperty[]{mSpeedBelow, mShiftBelow};
    }

    @Override
    /* Копия значений, в которой «дрейфующие» значения заменены нулём. */
    protected double[] smooth(A[] atoms, double[] values, IStepControl control) {
        double speedBelow = mSpeedBelow.get();
        double shiftBelow = mShiftBelow.get();
        double[] result = values.clone();
        for (int i = 0; i < atoms.length; i++) {
            /* Условие: значение ниже порога и (смещение не проверяется или оно мало). */
            if (values[i] < speedBelow && (shiftBelow <= 0 || shiftMeters(atoms[i]) < shiftBelow)) {
                result[i] = 0;
            }
        }
        return result;
    }
}
```

## Назначение

`DriftFilter<A>` — основа фильтров «Дрейф … на стоянке». Приёмник GPS на месте показывает небольшую скорость: координаты «плавают» и рисуют движение, которого не было. Фильтр заменяет такое значение нулём. Наследник [SpeedDriftFilter](RU-SpeedDriftFilter) задаёт скорость и расчёт смещения. Основа — [ValueFilter](RU-ValueFilter).

## Как работает

**Параметры.** Оба создаются как `decimal(...)` (число не меньше нуля), по умолчанию **0**:

| Параметр (ключ) | Название в интерфейсе | Смысл |
|---|---|---|
| `speedBelow` | Обнулять ниже | Значение ниже порога заменяется нулём (для скорости — км/ч). 0 — не обнулять |
| `shiftBelow` | Смещение за шаг меньше, м | Обнулять, только если за шаг записи точка сместилась меньше этого расстояния, в метрах. 0 — не проверять смещение |

**Алгоритм.** `smooth` копирует значения (`values.clone()`) и для каждого атома `i` записывает 0, если выполняется:

`values[i] < speedBelow` **и** (`shiftBelow <= 0` **или** `shiftMeters(atoms[i]) < shiftBelow`).

Смещение за шаг — абстрактный `shiftMeters(atom)`; его считает наследник. Значения не сдвигаются и не сглаживаются: они либо остаются как есть, либо становятся нулём. Запись в атомы и пересчёт приращений — в [ValueFilter](RU-ValueFilter).

**Где применяется.** `speedDrift` зарегистрирован в `BuiltinScenarios`. В `GoproImportPlan` — в сценарии скорости: `speedBelow = 4` (скорость ниже 4 км/ч обнуляется); `shiftBelow` не задаётся.

## Особенности и ограничения

- При значениях по умолчанию (`speedBelow = 0`) условие `values[i] < 0` для неотрицательных значений не выполняется: фильтр ничего не меняет.
- Условие смещения добавляется через «и» к порогу, а не заменяет его: сработать должны оба.
- Шаг требует перед собой шаг пауз (по умолчанию для `FilterStep`).
