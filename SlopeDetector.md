# SlopeDetector

[Up](Code) | [Previous](GeoPlaceLabelsFigure) | [Next](SlopeGroup) | [Русский](RU-SlopeDetector)

## Full source with short explanations

Below is the full source of the class in documentation form. The comments inside the block explain the purpose of the parts of the class, but they are not kept in the working file [SlopeDetector.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeDetector.java): the production code stays clean, and the explanations live in the wiki.

```java
package com.velitask.plugin.official.slope;

import com.velitask.sdk.data.SlopeSensorAtom;
import java.util.ArrayList;
import java.util.List;

/*
 * Streaming detector of slope groups. Takes atoms one by one in time order
 * and gathers consecutive atoms with the same slopeType into groups; recording pauses split groups.
 */
public class SlopeDetector {

    /* The group that atoms are currently accumulated into. */
    private SlopeGroup mCurrentGroup;
    /* All collected groups in the order they were formed. */
    private final List<SlopeGroup> mGroups = new ArrayList<>();

    public List<SlopeGroup> getGroups() {
        return mGroups;
    }

    public SlopeGroup getCurrentGroup() {
        return mCurrentGroup;
    }

    /*
     * Adds an atom. Returns true if a new group started (the first atom,
     * a slopeType change or a recording pause between atoms) and false if the atom was appended to the current one.
     */
    public boolean add(SlopeSensorAtom a) {
        if (mCurrentGroup == null) {
            mGroups.add(mCurrentGroup = new SlopeGroup(a));
            return true;
        }
        /* A group does not cross a recording pause: the atom must continue the last atom of the group. */
        List<SlopeSensorAtom> list = mCurrentGroup.getList();
        SlopeSensorAtom last = list.get(list.size() - 1);
        if (mCurrentGroup.getType() == a.slopeType && last.continuesWith(a)) {
            mCurrentGroup.add(a);
            return false;
        }
        mGroups.add(mCurrentGroup = new SlopeGroup(a));
        return true;
    }
}
```

## Purpose

`SlopeDetector` merges a sequence of slope atoms (`SlopeSensorAtom`) into groups: continuous sections of one type, which are climb, descent or flat. The groups are then used to build the rows of the `slope_groups` table that [SlopeTextIndicator](SlopeTextIndicator) and [SlopeChartIndicator](SlopeChartIndicator) use.

## How it works

- The detector is streaming: the calling code passes atoms one by one in `timeRaw` order.
- The first atom opens the first group.
- Each next atom is compared with the current group: if `slopeType` matches and the atom continues the last atom of the group (`last.continuesWith(a)`: it is later in time and belongs to the same recording segment, that is, there is no pause between them), it is appended to the group (`add` returns `false`); otherwise a new group is opened (`add` returns `true`).
- `getGroups()` returns all groups in creation order, `getCurrentGroup()` returns the last opened one.
- Usage: `VelitaskPlagin.onSourceImported` reads all atoms of the slope sensor in `timeRaw` order, runs them through the detector, then calls `SlopeGroup.buildAtom` for each group and writes the result into the plugin database (see [VelitaskPlagin](VelitaskPlagin)). The return value of `add` is not used there.

## Features and limitations

- The detector does not smooth the data: every short-lived change of `slopeType` creates a separate group, including one made of a single atom.
- A recording pause between atoms (including when `slopeType` is the same) always starts a new group: a climb section interrupted by a stop is split into two groups. Belonging to a recording segment is determined by the `segmentStart` field of the atom, which `VelitaskPlagin` reads from `sensors_slope_data`.
- The order of atoms is not checked: with unsorted input the groups come out wrong.
- The detector knows nothing about the database or the sensor; the sensor identifier and the group number (`measureIndex`) are filled in later in `SlopeGroup.buildAtom`.
- There is no thread safety: one instance per one import pass.
