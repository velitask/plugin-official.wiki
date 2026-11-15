# StayFilter

[Вверх](RU-Code) | [Предыдущий](RU-SpeedDriftFilter) | [Следующий](RU-GeoStayFilter) | [English](StayFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [StayFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/StayFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import static com.velitask.plugin.official.processing.FormulaParameters.decimal;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.scenario.FilterStep;
import com.velitask.sdk.scenario.IStepControl;
import com.velitask.sdk.scenario.StepException;
import com.velitask.sdk.scenario.StepInput;

/* Выпрямление стоянки: точки, оставшиеся рядом с первой, переносятся в неё. */
public abstract class StayFilter<A extends SensorAtom> extends FilterStep<A> {

    /* Имена параметров: ключи в настройках шага. */
    public static final String RADIUS_METERS = "radiusMeters";
    public static final String MIN_STAY_SEC = "minStaySec";

    /* Префикс ключей локализации: Plugin.ImportStep.stayFilter. */
    private static final String KEY = _KEY + ".stayFilter";
    private static final int CANCEL_CHECK_MASK = 0xFFF;

    private DoubleSpinnerProperty mRadiusMeters;
    private DoubleSpinnerProperty mMinStaySec;

    protected StayFilter(String name, int version, Class<A> atomClass) {
        super(name, version, atomClass);
    }

    /* Расстояние между двумя атомами в метрах; считает наследник. */
    protected abstract double distanceMeters(A from, A to);

    /* Копирует значение опорного атома (from) в атом стоянки (to). */
    protected abstract void copyValue(A from, A to);

    @Override
    /* Два параметра; по умолчанию оба 0. */
    public IProperty[] defineParameters() {
        mRadiusMeters = decimal(RADIUS_METERS, localized(KEY + "." + RADIUS_METERS + ".title"),
                localizedOrEmpty(KEY + "." + RADIUS_METERS + ".description"), 0);
        mMinStaySec = decimal(MIN_STAY_SEC, localized(KEY + "." + MIN_STAY_SEC + ".title"),
                localizedOrEmpty(KEY + "." + MIN_STAY_SEC + ".description"), 0);
        return new IProperty[]{mRadiusMeters, mMinStaySec};
    }

    @Override
    /* Идём по атомам с опорной точкой anchor и ищем стоянку, которая начинается в ней. */
    protected A[] filter(StepInput<A> input, IStepControl control) throws StepException {
        parameters();
        A[] atoms = input.atoms();
        double radius = mRadiusMeters.get();
        long minStayMs = (long) (mMinStaySec.get() * 1000);
        int anchor = 0;
        while (anchor < atoms.length) {
            if ((anchor & CANCEL_CHECK_MASK) == 0) {
                control.throwIfCancelled();
            }
            /* end - первый атом после стоянки: расширяем, пока атомы того же отрезка и в радиусе. */
            int end = anchor + 1;
            while (end < atoms.length && atoms[end - 1].continuesWith(atoms[end])
                    && distanceMeters(atoms[anchor], atoms[end]) <= radius) {
                end++;
            }
            /* Стоянка засчитывается: не меньше двух атомов и длится дольше минимума. */
            if (end - 1 > anchor && atoms[end - 1].timeRaw - atoms[anchor].timeRaw > minStayMs) {
                for (int i = anchor + 1; i < end; i++) {
                    /* Все атомы стоянки получают значение опорного. */
                    copyValue(atoms[anchor], atoms[i]);
                }
                anchor = end;
            } else {
                anchor++;
            }
        }
        /* Значения изменились: пересчитываем приращения. */
        ValueFilter.relink(atoms);
        return atoms;
    }
}
```

## Назначение

`StayFilter<A>` — основа фильтров «Стоянка в одной точке». Пока объект стоит, значения «плавают» и рисуют клубок на месте. Фильтр находит стоянку — группу подряд идущих атомов в пределах радиуса от первого — и переносит значение первого атома во все остальные. Наследник [GeoStayFilter](RU-GeoStayFilter) работает с координатами. Класс не удаляет атомы; одинаковые значения потом склеивает шаг «Сжатие данных».

В отличие от [GeoStayGaps](RU-GeoStayGaps), который ставит на стоянке **паузу**, этот фильтр лишь выпрямляет значения, паузы не создаёт.

## Как работает

**Параметры.** Оба — `decimal(...)` (число не меньше нуля), по умолчанию **0**:

| Параметр (ключ) | Название в интерфейсе | Смысл |
|---|---|---|
| `radiusMeters` | Радиус стоянки, м | Точки в пределах радиуса от первой точки стоянки переносятся в неё. 0 — только точки с теми же координатами |
| `minStaySec` | Минимальное время стоянки, с | Более короткая стоянка не выпрямляется. 0 — выпрямляется любая |

**Алгоритм.** Опорный индекс `anchor` начинается с 0. Для него:

1. `end` растёт от `anchor + 1`, пока атом `end` продолжает отрезок предыдущего (`continuesWith`) и `distanceMeters(anchor, end) <= radius`. Расстояние всегда считается от **опорного** атома.
2. Если в стоянку вошёл хотя бы ещё один атом (`end - 1 > anchor`) и `timeRaw` последнего атома больше `timeRaw` опорного более чем на `minStayMs` (`minStaySec * 1000`), все атомы с `anchor + 1` по `end - 1` получают значение опорного через `copyValue`, а `anchor` переходит к `end`.
3. Иначе `anchor` сдвигается на один атом вперёд.

В конце вызывается `ValueFilter.relink(atoms)`, который пересчитывает приращения. Возвращается тот же массив. Отмена проверяется раз в 4096 опорных индексов.

## Особенности и ограничения

- Шаг не входит ни в один встроенный план импорта: он только зарегистрирован в `BuiltinScenarios` (образец «выпрямления стоянки» для авторов плагинов). Пользователь может добавить его в сценарий вручную.
- Шаг требует перед собой шаг пауз (по умолчанию для `FilterStep`); стоянка не переходит через паузу, потому что `continuesWith` обрывает её на границе отрезка.
- Время стоянки считается по `timeRaw` первого и последнего атомов, а не по длительностям атомов; сравнение строгое (`>`): стоянка ровно в `minStaySec` секунд не выпрямляется.
- Если стоянка не засчитана (мало точек или она короче минимума), опорная точка сдвигается на один атом и поиск повторяется заново; на длинных «почти стоянках» с мелким шагом это увеличивает число проверок расстояния.
- Атомы остаются в данных: изменяется только значение. Число точек уменьшит последующее сжатие.
