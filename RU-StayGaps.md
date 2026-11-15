# StayGaps

[Вверх](RU-Code) | [Предыдущий](RU-SpeedThresholdGaps) | [Следующий](RU-GeoStayGaps) | [English](StayGaps)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [StayGaps.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/gaps/StayGaps.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.gaps;

import static com.velitask.plugin.official.processing.FormulaParameters.decimal;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.scenario.GapInput;
import com.velitask.sdk.scenario.GapsStep;
import com.velitask.sdk.scenario.IStepControl;
import com.velitask.sdk.scenario.StepException;

/* База формул пауз по стоянке: точки держатся в заданном радиусе дольше заданного времени. */
public abstract class StayGaps<A extends SensorAtom> extends GapsStep<A> {

    /* Имена параметров формулы: они же ключи значений в сценариях. */
    public static final String RADIUS_METERS = "radiusMeters";
    public static final String MIN_STAY_SEC = "minStaySec";

    /* Префикс ключей локализации параметров формул пауз: Plugin.ImportStep.gaps. */
    private static final String KEY = _KEY + ".gaps";
    /* Отмена проверяется, когда индекс опорной точки кратен 4096: поиск на длинной записи долгий. */
    private static final int CANCEL_CHECK_MASK = 0xFFF;

    private DoubleSpinnerProperty mRadiusMeters;
    private DoubleSpinnerProperty mMinStaySec;

    /* Наследник задаёт имя шага, версию логики и класс атомов. */
    protected StayGaps(String name, int version, Class<A> atomClass) {
        super(name, version, atomClass);
    }

    /* Расстояние между положениями двух атомов, в метрах; считает наследник. */
    protected abstract double distanceMeters(A from, A to);

    @Override
    /* Радиус и минимальное время стоянки; по умолчанию оба 0. */
    protected IProperty[] defineFormulaParameters() {
        mRadiusMeters = decimal(RADIUS_METERS, localized(KEY + "." + RADIUS_METERS + ".title"),
                localizedOrEmpty(KEY + "." + RADIUS_METERS + ".description"), 0);
        mMinStaySec = decimal(MIN_STAY_SEC, localized(KEY + "." + MIN_STAY_SEC + ".title"),
                localizedOrEmpty(KEY + "." + MIN_STAY_SEC + ".description"), 0);
        return new IProperty[]{mRadiusMeters, mMinStaySec};
    }

    @Override
    /* Бросает StepException, если запуск отменён. */
    protected boolean[] detect(GapInput<A> input, IStepControl control) throws StepException {
        A[] atoms = input.atoms();
        long[] times = input.times();
        boolean[] pauseAfter = new boolean[atoms.length];
        double radius = mRadiusMeters.get();
        long minStayMs = (long) (mMinStaySec.get() * 1000);
        /* anchor - первая точка проверяемой стоянки: расстояния считаются от неё, а не от предыдущей точки. */
        int anchor = 0;
        while (anchor < atoms.length) {
            if ((anchor & CANCEL_CHECK_MASK) == 0) {
                /* Проверка отмены раз в 4096 опорных точек. */
                control.throwIfCancelled();
            }
            /* end идёт вперёд, пока точки остаются в радиусе от опорной. */
            int end = anchor + 1;
            while (end < atoms.length && distanceMeters(atoms[anchor], atoms[end]) <= radius) {
                end++;
            }
            /* Стоянка - две и более точки, дольше минимального времени (строго). */
            if (end - 1 > anchor && times[end - 1] - times[anchor] > minStayMs) {
                for (int i = anchor; i < end - 1; i++) {
                    /* Пауза после каждой точки стоянки, кроме последней; поиск продолжается с первой точки за радиусом. */
                    pauseAfter[i] = true;
                }
                anchor = end;
            } else {
                /* Стоянки нет: сдвигаем опорную точку на следующую. */
                anchor++;
            }
        }
        return pauseAfter;
    }
}
```

## Назначение

`StayGaps<A>` — абстрактная основа формул, которые ищут паузы по стоянке: набор подряд идущих точек остаётся в пределах заданного радиуса дольше заданного времени. Способ измерить расстояние между двумя атомами задаёт наследник через `distanceMeters(from, to)`. Сейчас наследник один — [GeoStayGaps](RU-GeoStayGaps) («Паузы на стоянке: GPS»).

## Как работает

**Данные.** Формула берёт атомы и их времена (`GapInput.atoms()`, `times()`) и вызывает `distanceMeters(...)` для пар атомов.

**Параметры.** Два параметра формулы, у обоих умолчание 0:

| Параметр | Ключ | Смысл |
|---|---|---|
| «Радиус стоянки, м» | `radiusMeters` | Точки в пределах этого расстояния от первой точки стоянки считаются стоянием на месте. 0 — стоянкой считаются только точки с одинаковыми координатами. |
| «Минимальное время стоянки, с» | `minStaySec` | Стоянка короче паузой не считается. 0 — паузой становится любая стоянка. |

К ним добавляется общий параметр базового класса «Стоял, если сместился меньше, м» (`stoodMeters`, по умолчанию 30): он не влияет на поиск пауз, а помечает уже найденную паузу как стоянку по смещению трека.

**Алгоритм.**

1. Опорная точка `anchor` — первая точка проверяемой стоянки.
2. Указатель `end` идёт вперёд, пока расстояние от опорной точки до очередной точки не больше радиуса (нестрого).
3. Если в радиусе нашлась хотя бы ещё одна точка и время от опорной точки до последней точки в радиусе строго больше `minStaySec`, пауза ставится после каждой точки стоянки, кроме последней, а поиск продолжается с первой точки за радиусом.
4. Иначе опорная точка сдвигается на одну вперёд.

## Особенности и ограничения

- Расстояние считается от опорной (первой) точки стоянки, а не от предыдущей: медленный дрейф постепенно выводит точки из радиуса, и стоянка обрывается, когда накопленный уход превысил радиус.
- Для каждой опорной точки без стоянки просматривается хвост точек в радиусе, поэтому на очень длинных записях поиск заметно дороже, чем у формул с одним проходом; отмена запуска проверяется при индексе опорной точки, кратном 4096.
- Время стоянки — разность времён начала первой и последней точек стоянки; длительность последнего атома не входит.
- Точка, ушедшая за радиус и ставшая новой опорной, в предыдущую стоянку не входит.
- Класс абстрактный и сам в `BuiltinScenarios` не регистрируется.
