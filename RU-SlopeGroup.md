# SlopeGroup

[Вверх](RU-Code) | [Предыдущий](RU-SlopeDetector) | [Следующий](RU-SlopeGroupAtom) | [English](SlopeGroup)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeGroup.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeGroup.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.slope;

import com.velitask.sdk.data.SlopeSensorAtom;
import java.util.ArrayList;
import java.util.List;

/*
 * Mutable-аккумулятор группы. Хранит атомы одного slopeType, может построить
 * сводный SlopeGroupAtom для записи в БД плагина (${table:slope_groups}).
 */
public class SlopeGroup {

    /* DB-id записи в slope_groups. Заполняется после INSERT'а через setId(). */
    private long mId;

    /* Тип группы: -1 down, 0 plain, 1 up. Фиксируется первым атомом. */
    private final int mType;

    /* Атомы группы в порядке поступления (timeRaw). */
    private final List<SlopeSensorAtom> mList = new ArrayList<>();

    /* Конструктор — стартует группа от первого атома. Тип берётся из него. */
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

    /* Добавление атома. SlopeDetector гарантирует что тип совпадает. */
    public void add(SlopeSensorAtom atom) {
        mList.add(atom);
    }

    /*
     * Построение сводного SlopeGroupAtom для INSERT в slope_groups.
     * Агрегаты:
     *   timeRaw, distance, elevation — от первого атома группы;
     *   duration, distanceDelta, elevationDelta — суммарные по группе;
     *   eleUp, eleDown — раздельные накопители (>0 в Up, <0 в Down);
     *   slopePercent — средний процент уклона по группе, scaled ×10000.
     */
    public SlopeGroupAtom buildAtom(long sensorId, int measureIndex) {
        SlopeGroupAtom g = new SlopeGroupAtom();
        g.id = mId;
        g.sensor_id = sensorId;
        g.measureIndex = measureIndex;
        g.slopeType = mType;

        /* Пустая группа — возвращаем минимально заполненный атом. */
        if (mList.isEmpty()) {
            return g;
        }
        SlopeSensorAtom first = mList.get(0);
        SlopeSensorAtom last = mList.get(mList.size() - 1);

        g.timeRaw = first.timeRaw;
        /* Длительность группы = (timeRaw + duration последнего) − timeRaw первого. */
        g.duration = (last.timeRaw + last.duration) - first.timeRaw;
        g.distance = first.distance;
        g.elevation = first.elevation;

        /* Дельты: end - start, считаются по последнему атому через его *Delta. */
        long endDistance = last.distance + last.distanceDelta;
        int endElevation = last.elevation + last.elevationDelta;
        g.distanceDelta = endDistance - first.distance;
        g.elevationDelta = endElevation - first.elevation;

        /*
         * eleUp / eleDown — раздельные накопители по знаку elevationDelta.
         * Считают полный «вертикальный путь» внутри группы, не нетто.
         */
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

        /*
         * Средний процент уклона: ele/dist × 100 с дополнительным ×100 для
         * хранения в int без потери точности. 10000 значит ровно 100 %.
         * При distanceDelta=0 (тождественная точка) — оставляем 0.
         */
        if (g.distanceDelta > 0) {
            // slopePercent scaled ×100: ele_mm / dist_mm × 100 × 100 = ele*10000/dist
            g.slopePercent = (int) (g.elevationDelta * 10000L / g.distanceDelta);
        }
        return g;
    }
}
```

## Назначение

`SlopeGroup` — mutable-аккумулятор одной slope-группы. Хранит коллекцию атомов одного типа уклона и умеет вычислить сводный [`SlopeGroupAtom`](RU-SlopeGroupAtom) — компактную «карточку» группы для INSERT в таблицу плагина `slope_groups`.

## Как работает

**Состояние.** Тип уклона (`int`, фиксируется конструктором), список атомов (`ArrayList<SlopeSensorAtom>`), DB-id (заполняется после INSERT'а внешне через `setId()`).

**`buildAtom(sensorId, measureIndex)`.** Рассчитывает сводные значения:
- **Времена/координаты начала** — от первого атома (`timeRaw`, `distance`, `elevation`).
- **Длительность и дельты** — полные накопления от начала до конца группы (включая `duration` последнего атома).
- **`eleUp` / `eleDown`** — раздельные накопители «полного вертикального пути»: сумма положительных elevationDelta в `eleUp`, сумма отрицательных в `eleDown` (отрицательное!). Это **не** нетто (`elevationDelta`), а суммарная вертикальная работа.
- **`slopePercent`** — средний процент уклона по группе, scaled ×10000 (целочисленное хранение без потери точности; 10000 == 100%). Формула: `elevationDelta × 10000 / distanceDelta`.

## Особенности и ограничения

- **`mType` фиксируется первым атомом** — нельзя переопределить позже. SlopeDetector следит, чтобы все добавляемые атомы имели тот же тип.
- **`eleUp` положительное, `eleDown` отрицательное** — не путать со «сумма абсолютных подъёмов / спусков». Для абсолютной величины спусков `Math.abs(eleDown)` (так делают индикаторы).
- **`slopePercent` scaled ×10000** — значит для отображения в UI нужно делить на 100 (получим обычные проценты с двумя знаками после точки). [`Angle.slopePercentToPercent`](https://github.com/abricos-platform/com.velitask.units) делает это.
- **`distanceDelta == 0`** оставляет `slopePercent = 0` — защита от деления на ноль.
- **Tracker-pattern**: `mId` ставится извне после INSERT'а — в момент построения группы id ещё нет.





