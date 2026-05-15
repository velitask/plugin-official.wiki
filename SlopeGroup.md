# SlopeGroup

[Up](Code) | [Previous](SlopeDetector) | [Next](SlopeGroupAtom) | [Русский](RU-SlopeGroup)

## Full source code with brief explanations

Below is the full source code of the class in documentation form. Comments inside the block explain the purpose of class parts, but they are not stored in the working file [SlopeGroup.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeGroup.java): production code stays clean, and explanations live in the wiki.

```java
package com.velitask.plugin.official.slope;

import com.velitask.sdk.data.SlopeSensorAtom;
import java.util.ArrayList;
import java.util.List;

/*
 * Mutable group accumulator. Stores atoms of one slopeType and can build
 * a summary SlopeGroupAtom for writing to the plugin DB (${table:slope_groups}).
 */
public class SlopeGroup {

    /* DB id of the record in slope_groups. Filled after INSERT through setId(). */
    private long mId;

    /* Group type: -1 down, 0 plain, 1 up. Fixed by the first atom. */
    private final int mType;

    /* Group atoms in arrival order (timeRaw). */
    private final List<SlopeSensorAtom> mList = new ArrayList<>();

    /* Constructor — starts a group from the first atom. The type is taken from it. */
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

    /* Adds an atom. SlopeDetector guarantees that the type matches. */
    public void add(SlopeSensorAtom atom) {
        mList.add(atom);
    }

    /*
     * Builds a summary SlopeGroupAtom for INSERT into slope_groups.
     * Aggregates:
     *   timeRaw, distance, elevation — from the first atom of the group;
     *   duration, distanceDelta, elevationDelta — summed for the group;
     *   eleUp, eleDown — separate accumulators (>0 in Up, <0 in Down);
     *   slopePercent — average slope percentage for the group, scaled ×10000.
     */
    public SlopeGroupAtom buildAtom(long sensorId, int measureIndex) {
        SlopeGroupAtom g = new SlopeGroupAtom();
        g.id = mId;
        g.sensor_id = sensorId;
        g.measureIndex = measureIndex;
        g.slopeType = mType;

        /* Empty group — return a minimally filled atom. */
        if (mList.isEmpty()) {
            return g;
        }
        SlopeSensorAtom first = mList.get(0);
        SlopeSensorAtom last = mList.get(mList.size() - 1);

        g.timeRaw = first.timeRaw;
        /* Group duration = (timeRaw + duration of last) − timeRaw of first. */
        g.duration = (last.timeRaw + last.duration) - first.timeRaw;
        g.distance = first.distance;
        g.elevation = first.elevation;

        /* Deltas: end - start, calculated by the last atom through its *Delta. */
        long endDistance = last.distance + last.distanceDelta;
        int endElevation = last.elevation + last.elevationDelta;
        g.distanceDelta = endDistance - first.distance;
        g.elevationDelta = endElevation - first.elevation;

        /*
         * eleUp / eleDown — separate accumulators by elevationDelta sign.
         * They count the full "vertical path" inside the group, not net.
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
         * Average slope percentage: ele/dist × 100 with an additional ×100 for
         * storing in int without losing precision. 10000 means exactly 100%.
         * With distanceDelta=0 (identical point), leave 0.
         */
        if (g.distanceDelta > 0) {
            // slopePercent scaled ×100: ele_mm / dist_mm × 100 × 100 = ele*10000/dist
            g.slopePercent = (int) (g.elevationDelta * 10000L / g.distanceDelta);
        }
        return g;
    }
}
```

## Purpose

`SlopeGroup` is a mutable accumulator for one slope group. It stores a collection of atoms of one slope type and can compute a summary [`SlopeGroupAtom`](SlopeGroupAtom) — a compact "card" of the group for INSERT into the plugin's `slope_groups` table.

## How it works

**State.** Slope type (`int`, fixed by the constructor), atom list (`ArrayList<SlopeSensorAtom>`), DB id (filled externally after INSERT through `setId()`).

**`buildAtom(sensorId, measureIndex)`.** Calculates summary values:
- **Start times/coordinates** — from the first atom (`timeRaw`, `distance`, `elevation`).
- **Duration and deltas** — full accumulations from the beginning to the end of the group (including the `duration` of the last atom).
- **`eleUp` / `eleDown`** — separate accumulators of the "full vertical path": sum of positive elevationDelta in `eleUp`, sum of negative values in `eleDown` (negative!). This is **not** net (`elevationDelta`), but total vertical work.
- **`slopePercent`** — average slope percentage for the group, scaled ×10000 (integer storage without losing precision; 10000 == 100%). Formula: `elevationDelta × 10000 / distanceDelta`.

## Features and limitations

- **`mType` is fixed by the first atom** — cannot be overridden later. SlopeDetector ensures all added atoms have the same type.
- **`eleUp` is positive, `eleDown` is negative** — do not confuse with "sum of absolute ascents / descents". For the absolute descent value, use `Math.abs(eleDown)` (indicators do this).
- **`slopePercent` scaled ×10000** — this means it must be divided by 100 for display in the UI (ordinary percentages with two decimal places). [`Angle.slopePercentToPercent`](https://github.com/abricos-platform/com.velitask.units) does this.
- **`distanceDelta == 0`** leaves `slopePercent = 0` — protection from division by zero.
- **Tracker pattern**: `mId` is set externally after INSERT — at the time the group is built, there is no id yet.




