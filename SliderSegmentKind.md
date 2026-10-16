# SliderSegmentKind

[Up](Code) | [Previous](SliderAppearanceOut) | [Next](SliderSegment) | [Русский](RU-SliderSegmentKind)

## Full source with short explanations

Below is the full source of the class in documentation form. The comments inside the block explain the purpose of the parts of the class, but they are not stored in the working file [SliderSegmentKind.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SliderSegmentKind.java): the production code stays clean, and the explanations live in the wiki.

```java
package com.velitask.plugin.official;

/* Kind of a slider map segment. */
enum SliderSegmentKind {
    /* Shows a source (a video or an image). */
    SOURCE,
    /* Empty: a pause between slides, or the start or end of the period without slides. */
    EMPTY
}
```

## Purpose

`SliderSegmentKind` distinguishes two kinds of segments of the [slider map](SliderTimelineMap): a segment where a source is shown (`SOURCE`) and an empty segment (`EMPTY`).

## How it works

**Data.** The `kind` field in each [SliderSegment](SliderSegment). `SOURCE` is created by the `SliderSegment.source(...)` factory, `EMPTY` by the `SliderSegment.empty(...)` factory.

**Settings.** There are no settings of its own.

**Drawing.** Based on the kind, `SliderIndicator` decides what to do at a given moment of time:

| Kind | Time for nested indicators | Nested indicators | Sound of nested ones | Appearance and disappearance effects |
|---|---|---|---|---|
| `SOURCE` | recalculated according to the time mode | drawn | according to the time mode and effects | applied |
| `EMPTY` | "dead" time (`Long.MIN_VALUE`) | hidden | off | not applied |

In addition, an `EMPTY` squeezed between two `SOURCE` segments is treated as a pause between slides: when the project time map is built, it is stretched to the "Min pause, s" value.

## Features and limitations

- Time outside the project period also yields no segment (`null`), and `SliderIndicator` handles it as `EMPTY`.
- The class is package-private.
