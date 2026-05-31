# SlopeDetector

[Up](Code) | [Previous](MillimetersChart) | [Next](SlopeGroup) | [Русский](RU-SlopeDetector)

## Full source code with brief explanations

Below is the full source code of the class in documentation form. Comments inside the block explain the purpose of class parts, but they are not stored in the working file [SlopeDetector.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeDetector.java): production code stays clean, and explanations live in the wiki.

```java
package com.velitask.plugin.official.slope;

import com.velitask.sdk.data.SlopeSensorAtom;
import java.util.ArrayList;
import java.util.List;

/*
 * Streaming detector of slope groups. Accepts atoms one by one in timeRaw order,
 * gathers them into groups — consecutive atoms with the same slopeType.
 * Used in VelitaskPlagin.onSourceImported when importing a source.
 */
public class SlopeDetector {

    /* The group into which atoms are currently accumulated. */
    private SlopeGroup mCurrentGroup;

    /* All collected groups, in formation order (by timeRaw). */
    private final List<SlopeGroup> mGroups = new ArrayList<>();

    public List<SlopeGroup> getGroups() {
        return mGroups;
    }

    public SlopeGroup getCurrentGroup() {
        return mCurrentGroup;
    }

    /*
     * Feeds the detector one atom. Returns true if a new group started
     * (atom type != current type), false if the atom continued the current one.
     * Each atom lands in exactly one group — the current group at call time.
     */
    public boolean add(SlopeSensorAtom a) {
        if (mCurrentGroup == null) {
            /* First atom — starts the first group. */
            mGroups.add(mCurrentGroup = new SlopeGroup(a));
            return true;
        }
        if (mCurrentGroup.getType() == a.slopeType) {
            /* Type matched — continue the current group. */
            mCurrentGroup.add(a);
            return false;
        }
        /* Type changed — close the old group and open a new one. */
        mGroups.add(mCurrentGroup = new SlopeGroup(a));
        return true;
    }
}
```

## Purpose

`SlopeDetector` is a streaming aggregator of slope atoms into groups. It is called from [`VelitaskPlagin.onSourceImported`](VelitaskPlagin) when importing a source with a slope sensor: the detector is pumped through all track atoms and returns a list of slope groups — maximal continuous series of atoms with the same `slopeType` (ascent, descent, flat).

## How it works

**Data.** Input — [`SlopeSensorAtom`][javadoc-SlopeSensorAtom] atoms one by one in `timeRaw` order. Output — `List<SlopeGroup>` through `getGroups()`.

**Algorithm.** Simple state machine: the first atom starts the first group. Each next one: if `slopeType == current.type` → it is added to the current group; otherwise → it closes the old group and opens a new one with this atom as the first.

## Features and limitations

- **Streaming, not batch** — atoms must come in `timeRaw` order. Out of order means groups will be split incorrectly.
- **Each atom → exactly one group** — there are no atoms outside groups.
- **No immutability checks** — repeated `add()` calls after construction are valid (they simply continue the stream), but semantically they make no sense after `getGroups()`.

[javadoc-SlopeSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/data/SlopeSensorAtom.html




