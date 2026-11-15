# ExponentialFilter

[Вверх](RU-Code) | [Предыдущий](RU-SlopeBadPointFilter) | [Следующий](RU-SpeedExponentialFilter) | [English](ExponentialFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [ExponentialFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/ExponentialFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import static com.velitask.plugin.official.processing.FormulaParameters.decimal;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.scenario.IStepControl;

/* Экспоненциальное сглаживание значения: каждое новое значение смешивается с предыдущим сглаженным. */
public abstract class ExponentialFilter<A extends SensorAtom> extends ValueFilter<A> {

    /* Имя параметра: ключ в планах импорта и в настройках шага. */
    public static final String ALPHA = "alpha";

    /* Префикс ключей локализации: Plugin.ImportStep.exponential. */
    private static final String KEY = _KEY + ".exponential";

    private DoubleSpinnerProperty mAlpha;

    protected ExponentialFilter(String name, int version, Class<A> atomClass) {
        super(name, version, atomClass);
    }

    @Override
    /* Один параметр alpha; по умолчанию 1 — без сглаживания. */
    public IProperty[] defineParameters() {
        mAlpha = decimal(ALPHA, localized(KEY + "." + ALPHA + ".title"),
                localizedOrEmpty(KEY + "." + ALPHA + ".description"), 1);
        return new IProperty[]{mAlpha};
    }

    @Override
    /* Рекуррентная формула по отрезкам записи; первое значение отрезка остаётся как есть. */
    protected double[] smooth(A[] atoms, double[] values, IStepControl control) {
        double alpha = mAlpha.get();
        double[] result = new double[values.length];
        for (int i = 0; i < values.length; i++) {
            /* Начало отрезка (запись или первая точка после паузы) не сглаживается и сбрасывает цепочку. */
            if (startsSegment(atoms, i)) {
                result[i] = values[i];
            } else {
                /* Новое = alpha * текущее + (1 - alpha) * предыдущее сглаженное. */
                result[i] = alpha * values[i] + (1 - alpha) * result[i - 1];
            }
        }
        return result;
    }
}
```

## Назначение

`ExponentialFilter<A>` — основа фильтров «Плавное сглаживание». Каждое значение заменяется смесью самого себя и предыдущего сглаженного значения: чем меньше коэффициент, тем плавнее кривая и тем сильнее она запаздывает. Наследник [SpeedExponentialFilter](RU-SpeedExponentialFilter) задаёт скорость. Основа — [ValueFilter](RU-ValueFilter): класс реализует только `smooth` и параметр.

## Как работает

**Параметр.** Один: `alpha`, «Коэффициент сглаживания» — `decimal(...)` (`DoubleSpinnerProperty`, число не меньше нуля), значение по умолчанию **1**. Описание из строк: доля нового значения в результате от 0 до 1, без единиц; 1 — без сглаживания, 0,4 — заметно плавнее.

**Формула.** Для каждого значения `i` по массиву `values`:

- если `startsSegment(atoms, i)` (первый атом записи или первый после паузы) — `result[i] = values[i]`;
- иначе `result[i] = alpha * values[i] + (1 - alpha) * result[i - 1]`.

Сглаживание идёт по времени вперёд и не переходит через паузу: цепочка сбрасывается в начале каждого отрезка. Время между атомами не учитывается — формула считает точки, а не секунды.

**Результат.** Массив сглаженных значений; запись в атомы и пересчёт приращений выполняет [ValueFilter](RU-ValueFilter).

**Где применяется.** Шаг `speedExponential` зарегистрирован в `BuiltinScenarios`. В `GoproImportPlan` он стоит в сценарии скорости после «Дрейфа скорости на стоянке»: `alpha = 0.4`; сенсор скорости в плане помечен `disabled()`.

## Особенности и ограничения

- При `alpha = 1` результат равен входу (сглаживания нет), атомы не меняются.
- При `alpha = 0` кривая застывает на первом значении отрезка (так сказано и в описании параметра): значение не используйте.
- Верхней границы у параметра нет (диапазон до `Double.MAX_VALUE`): значения больше 1 допускаются, но дают «перерегулирование» — результат выходит за пределы входных значений.
- Формула считает точки, а не время, поэтому один и тот же `alpha` при другой частоте записи даёт другую плавность.
