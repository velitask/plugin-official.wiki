# SlopeGroupAtom

[Up](Code) | [Previous](SlopeGroup) | [Next](GeoFigureContext) | [Русский](RU-SlopeGroupAtom)

## Full source code with brief explanations

Below is the full source code of the class in documentation form. Comments inside the block explain the purpose of class parts, but they are not stored in the working file [SlopeGroupAtom.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeGroupAtom.java): production code stays clean, and explanations live in the wiki.

```java
package com.velitask.plugin.official.slope;

/*
 * Plain row DTO for the slope_groups table in the plugin DB. Mapped by reflection
 * from PluginDatabase queries — field name = column name. All fields are public —
 * for direct initialization in SlopeGroup.buildAtom() and from SQL.
 */
public class SlopeGroupAtom {

    /* DB id (slope_groups.id). On insert = 0; filled after getting the generated id. */
    public long id;

    /* Sensor the group belongs to (slope_groups.sensor_id). */
    public long sensor_id;

    /* Group sequence number in the track (0,1,2,... in timeRaw order). */
    public int measureIndex;

    /* Raw start-of-group timestamp in the DB domain (without profile shift). */
    public long timeRaw;

    /* Group duration in milliseconds. */
    public long duration;

    /* Group start distance (mm from track start). */
    public long distance;

    /* Group distance delta: distance + distanceDelta = group end. */
    public long distanceDelta;

    /* Group start elevation (mm). */
    public int elevation;

    /* Group elevation delta: elevation + elevationDelta = group end. */
    public int elevationDelta;

    /* Accumulated ascent inside the group (always >= 0, in mm). */
    public int eleUp;

    /* Accumulated descent inside the group (always <= 0, in mm). */
    public int eleDown;

    /* Group type: -1 = down, 0 = plain, 1 = up. */
    public int slopeType;

    /*
     * Average slope percentage for the group, scaled ×100.
     * 10000 = 100%, 1500 = 15%.
     */
    public int slopePercent;
}
```

## Purpose

`SlopeGroupAtom` is a DTO (data transfer object) for one row of the `slope_groups` table in the plugin DB. It is used in two directions: creation through [`SlopeGroup.buildAtom()`](SlopeGroup) and saving to the DB through [`VelitaskPlagin.onSourceImported`](VelitaskPlagin); reading through direct SQL in [`SlopeChartIndicator`](SlopeChartIndicator) and [`SlopeTextIndicator`](SlopeTextIndicator) (reflection mapping by field name).

## How it works

**Structure.** Plain Java object without logic — all fields are `public`, without getters/setters. Field names **exactly match** column names in the table:

```sql
CREATE TABLE slope_groups (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    sensor_id INTEGER NOT NULL,
    measureIndex INTEGER,
    timeRaw INTEGER,
    duration INTEGER,
    distance INTEGER,
    distanceDelta INTEGER,
    elevation INTEGER,
    elevationDelta INTEGER,
    eleUp INTEGER,
    eleDown INTEGER,
    slopeType INTEGER,
    slopePercent INTEGER
)
```

**Mapping.** [`PluginDatabase.queryList(sql, SlopeGroupAtom.class, params)`](https://github.com/velitask/velitask-sdk) uses reflection: for each column in the result, it looks for a public field with the same name and assigns the value.

## Features and limitations

- **Field names are sensitive** — they must match SELECT aliases / column names. Changing a field name = breaking change for SQL.
- **`sensor_id` uses snake_case** — not `sensorId`, to match the column name. The only place with snake_case in the plugin; intentional.
- **`int` vs `long`** — `distance/duration/timeRaw` are `long` (large values, up to 2.1×10⁹ mm ≈ 2100 km safely), `elevation/eleUp/eleDown` are `int` (elevations in mm, up to 2.1×10⁶ m is enough forever).
- **`slopePercent` scaled ×100** — for int storage with the required precision. See also [`SlopeGroup.buildAtom()`](SlopeGroup) Features.
- **`eleDown` is stored negative** — indicators use `Math.abs()` for display.




