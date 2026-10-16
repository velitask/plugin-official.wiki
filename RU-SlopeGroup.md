# SlopeGroup

[Вверх](RU-Code) | [Предыдущий](RU-SlopeDetector) | [Следующий](RU-SlopeGroupAtom) | [English](SlopeGroup)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeGroup.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeGroup.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.slope;

import com.velitask.sdk.data.SlopeSensorAtom;
import java.util.ArrayList;
import java.util.List;

/* Серия подряд идущих атомов уклона одного типа; из неё строится строка для БД (SlopeGroupAtom). */
public class SlopeGroup {

    /* Идентификатор строки в таблице групп; назначается после вставки в БД. */
    private long mId;

    /* Тип уклона группы: -1 спуск, 0 равнина, 1 подъём. */
    private final int mType;
    /* Атомы группы в порядке времени. */
    private final List<SlopeSensorAtom> mList = new ArrayList<>();

    /* Группа создаётся первым атомом и берёт его тип. */
    public SlopeGroup(SlopeSensorAtom first) {
        mType = first.slopeType;
        mList.add(first);
    }

    public int getType() {
        return mType;
    }

    public List<SlopeSensorAtom> getList() {
        return mList;
    }

    public long getId() {
        return mId;
    }

    public void setId(long id) {
        mId = id;
    }

    public void add(SlopeSensorAtom atom) {
        mList.add(atom);
    }

    /*
     * Строит строку для таблицы групп: границы по первому и последнему атому,
     * суммы набора и сброса высоты, процент уклона (x100).
     */
    public SlopeGroupAtom buildAtom(long sensorId, int measureIndex) {
        SlopeGroupAtom g = new SlopeGroupAtom();
        g.id = mId;
        g.sensor_id = sensorId;
        g.measureIndex = measureIndex;
        g.slopeType = mType;

        if (mList.isEmpty()) {
            return g;
        }
        /* Начало группы - первый атом, конец - окно последнего атома. */
        SlopeSensorAtom first = mList.get(0);
        SlopeSensorAtom last = mList.get(mList.size() - 1);

        g.timeRaw = first.timeRaw;
        g.duration = (last.timeRaw + last.duration) - first.timeRaw;
        g.distance = first.distance;
        g.elevation = first.elevation;

        long endDistance = last.distance + last.distanceDelta;
        int endElevation = last.elevation + last.elevationDelta;
        g.distanceDelta = endDistance - first.distance;
        g.elevationDelta = endElevation - first.elevation;

        /* Набор и сброс высоты: суммы положительных и отрицательных приращений высоты атомов (сброс - со знаком минус). */
        int eleUp = 0;
        int eleDown = 0;
        for (SlopeSensorAtom a : mList) {
            if (a.elevationDelta > 0) {
                eleUp += a.elevationDelta;
            } else if (a.elevationDelta < 0) {
                eleDown += a.elevationDelta;
            }
        }
        g.eleUp = eleUp;
        g.eleDown = eleDown;

        /* Процент x100: приращение высоты * 10000 / длина. При нулевой длине остаётся 0. */
        if (g.distanceDelta > 0) {
            g.slopePercent = (int) (g.elevationDelta * 10000L / g.distanceDelta);
        }
        return g;
    }
}
```

## Назначение

`SlopeGroup` — группа подряд идущих атомов уклона одного типа (`slopeType`). Создаётся [SlopeDetector](RU-SlopeDetector) и умеет превратиться в строку таблицы `slope_groups` — [SlopeGroupAtom](RU-SlopeGroupAtom).

## Как работает

- Тип группы (`-1` спуск, `0` равнина, `1` подъём) фиксируется по первому атому и не меняется.
- `buildAtom(sensorId, measureIndex)` собирает строку:
  - `timeRaw` и `distance`, `elevation` — по первому атому; `duration` — от начала первого атома до конца последнего (`last.timeRaw + last.duration - first.timeRaw`);
  - `distanceDelta` и `elevationDelta` — разности между концом последнего атома (`distance + distanceDelta`, `elevation + elevationDelta`) и началом первого;
  - `eleUp` — сумма положительных, `eleDown` — сумма отрицательных `elevationDelta` атомов (значение отрицательное);
  - `slopePercent` — `elevationDelta * 10000 / distanceDelta`, то есть процент уклона, умноженный на 100, целая часть; при `distanceDelta <= 0` остаётся 0.
- `id` строки по умолчанию 0; настоящий идентификатор присваивается после вставки в БД через `setId`.
- Все расстояния и высоты — в миллиметрах, как в атомах датчика.

## Особенности и ограничения

- Пустой список атомов в конструкторе невозможен (первый атом передаётся сразу); проверка на пустоту в `buildAtom` — страховка.
- Процент уклона вычисляется по группе целиком: он усредняет все атомы группы и может отличаться от процентов отдельных атомов.
- Целочисленное деление отбрасывает дробную часть к нулю: уклон меньше 0,01% превращается в 0.
- `eleUp` и `eleDown` вычисляются в группе, но индикаторы плагина показывают накопленные значения атома, а не эти.
