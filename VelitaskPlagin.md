# VelitaskPlagin

[Up](Code) | [Next](TimeTextIndicator) | [Русский](RU-VelitaskPlagin)

## Full source code with brief explanations

Below is the full source code of the class in documentation form. Comments inside the block explain the purpose of class parts, but they are not stored in the working file [VelitaskPlagin.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/VelitaskPlagin.java): production code stays clean, and explanations live in the wiki.

```java
package com.velitask.plugin.official;

import com.velitask.plugin.official.slope.SlopeDetector;
import com.velitask.plugin.official.slope.SlopeGroup;
import com.velitask.plugin.official.slope.SlopeGroupAtom;
import com.velitask.sdk.IFileSource;
import com.velitask.sdk.IIndicator;
import com.velitask.sdk.IPlagin;
import com.velitask.sdk.SensorType;
import com.velitask.sdk.data.ISensor;
import com.velitask.sdk.data.SlopeSensorAtom;
import com.velitask.sdk.db.PluginDatabase;
import java.util.ArrayList;
import java.util.List;

/*
 * Entry point of the plugin-official plugin: registers built-in indicators
 * and computes slope groups when importing a source with a slope sensor.
 */
public class VelitaskPlagin implements IPlagin {

    /*
     * Stable plugin UID — identifies it in saved projects,
     * runtime registry, DB metadata, and localization keys. Do not change.
     */
    @Override
    public String getUID() {
        return "com.velitask.plagin.official";
    }

    /* Plugin version for UI and logs; updated manually in build.gradle. */
    @Override
    public String getVersion() {
        return "1.0.0";
    }

    /*
     * Plugin DB schema version = 1. Runtime SDK executes sql/setup/create.sql
     * on first install and sql/setup/upgrade-N.sql on bump to N.
     */
    @Override
    public int getDbVersion() {
        return 1;
    }

    /*
     * Additional locales besides the UI locale — guarantee that the Russian bundle
     * is loaded even if the UI is launched with the English locale.
     */
    @Override
    public String[] defineAdditionLocales() {
        return new String[]{"ru"};
    }

    /*
     * All 12 built-in plugin indicators in picker display order.
     * Each indicator has its own page in Code/.
     */
    @Override
    public IIndicator[] defineIndicators() {
        return new IIndicator[]{
            new VideoIndicator(),
            new SpeedometerIndicator(),
            new DistanceTextIndicator(),
            new SlopeChartIndicator(),
            new SlopeTextIndicator(),
            new TemperatureTextIndicator(),
            new TimeTextIndicator(),
            new GeoMapIndicator(),
            new CompassIndicator(),
            new RectangleIndicator(),
            new EllipseIndicator(),
            new LineIndicator()
        };
    }

    /*
     * Called by the SDK once for each imported source — single-threaded.
     * If the source has a slope sensor, slope groups are computed
     * (ascents / descents / flats) and saved to plugin tables
     * slope_groups + slope_atom_groups.
     */
    @Override
    public void onSourceImported(IFileSource source, PluginDatabase db) {
        if (source == null || db == null) {
            return;
        }
        ISensor slopeSensor = source.getSensorList().getBySensorType(SensorType.SLOPE);
        if (slopeSensor == null) {
            return;
        }

        /*
         * Idempotency: repeated import of the same source cleans old groups
         * and mapping for this sensor_id before building new ones.
         */
        db.execute(
                "DELETE FROM ${table:slope_atom_groups}"
                + " WHERE group_id IN ("
                + "   SELECT id FROM ${table:slope_groups} WHERE sensor_id = ?"
                + " )",
                slopeSensor.getId()
        );
        db.execute(
                "DELETE FROM ${table:slope_groups} WHERE sensor_id = ?",
                slopeSensor.getId()
        );

        /*
         * All slope atoms of this sensor, ordered by timeRaw.
         * Manual SQL — custom fields are needed (slopeType, slopePercent), which are not
         * in the standard SDK wrappers for the slope sensor.
         */
        List<SlopeSensorAtom> atoms = db.queryList(
                "SELECT data_id AS id, measureIndex AS \"index\","
                + "       timeRaw, duration,"
                + "       distance, distanceDelta, distanceSlope,"
                + "       elevation, elevationDelta,"
                + "       eleUp, eleUpDelta, eleDown, eleDownDelta,"
                + "       slopeType, slopePercent"
                + " FROM sensors_slope_data"
                + " WHERE sensor_id = ?"
                + " ORDER BY timeRaw",
                SlopeSensorAtom.class,
                slopeSensor.getId()
        );
        if (atoms == null || atoms.isEmpty()) {
            return;
        }

        /*
         * SlopeDetector aggregates the atom series into groups according to
         * slope classification rules (ascent / descent / flat).
         */
        SlopeDetector detector = new SlopeDetector();
        for (SlopeSensorAtom a : atoms) {
            detector.add(a);
        }

        /*
         * For each group:
         *  1. build summary SlopeGroupAtom through group.buildAtom();
         *  2. INSERT into slope_groups, read generated group_id;
         *  3. collect mapping atom_id → group_id for batch insert.
         */
        List<SlopeGroup> groups = detector.getGroups();
        int measureIndex = 0;
        List<Object[]> atomGroupRows = new ArrayList<>();
        for (SlopeGroup group : groups) {
            SlopeGroupAtom row = group.buildAtom(slopeSensor.getId(), measureIndex++);
            db.execute(
                    "INSERT INTO ${table:slope_groups}"
                    + " (sensor_id, measureIndex, timeRaw, duration,"
                    + "  distance, distanceDelta, elevation, elevationDelta,"
                    + "  eleUp, eleDown, slopeType, slopePercent)"
                    + " VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)",
                    row.sensor_id, row.measureIndex, row.timeRaw, row.duration,
                    row.distance, row.distanceDelta, row.elevation, row.elevationDelta,
                    row.eleUp, row.eleDown, row.slopeType, row.slopePercent
            );
            Long groupId = db.queryValue(
                    "SELECT id FROM ${table:slope_groups}"
                    + " WHERE sensor_id = ? AND measureIndex = ?",
                    Long.class,
                    row.sensor_id, row.measureIndex
            );
            if (groupId == null) {
                continue;
            }
            group.setId(groupId);
            for (SlopeSensorAtom a : group.getList()) {
                atomGroupRows.add(new Object[]{a.id, groupId});
            }
        }

        /*
         * One INSERT for all atom→group links at once — on large tracks
         * with thousands of atoms this is several times faster than row-by-row INSERT.
         */
        if (!atomGroupRows.isEmpty()) {
            db.batchInsert(
                    "INSERT INTO ${table:slope_atom_groups} (atom_id, group_id) VALUES (?, ?)",
                    atomGroupRows
            );
        }
    }

}
```

## Purpose

`VelitaskPlagin` is the entry point of the plugin-official plugin. It implements the [`IPlagin`][javadoc-IPlagin] contract: fixes the uid and version, guarantees loading of the Russian localization bundle, registers 12 built-in plugin indicators, and when importing each source with a slope sensor, computes slope groups (ascents/descents/flats) for the plugin's own DB.

## How it works

**Registration and identification.** Returns stable uid `com.velitask.plagin.official` (used in all saved projects and DB metadata; must not be changed), version (manually from `build.gradle`), an array of 12 [`IIndicator`][javadoc-IIndicator] in picker display order, and `defineAdditionLocales()` with list `"ru"` — so the Russian bundle is loaded even with the English UI locale.

**Own plugin DB.** `getDbVersion()` = 1 — runtime SDK executes [`sql/setup/create.sql`](https://github.com/velitask/plugin-official/blob/main/src/main/resources/com/velitask/plugin/official/sql/setup/create.sql) on first plugin install into a project; on version bump it runs the corresponding `upgrade-N.sql`. Plugin tables: `slope_groups` (ascent/descent aggregates by `sensor_id`), `slope_atom_groups` (mapping `atom_id` ↔ `group_id`).

**Slope analytics on import.** Hook `onSourceImported(source, db)` is called by the SDK single-threaded for each imported source. If the source has a slope sensor: cleans old groups for this `sensor_id` (idempotency), reads all slope atoms from `sensors_slope_data` directly with SQL (custom fields `slopeType`, `slopePercent` are needed), passes them through [`SlopeDetector`](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeDetector.java), builds a summary `SlopeGroupAtom` for each group, and writes atom→group mapping with one `batchInsert`.

## Features and limitations

- **Idempotent by `sensor_id`** — repeated import of the same source overwrites slope groups. This is correct: the classification algorithm is deterministic.
- If there is no slope sensor in the source, `onSourceImported` is a no-op (returns immediately).
- `batchInsert` for atom→group is critical — on tracks with thousands of atoms, row-by-row INSERT is too slow.
- SQL uses placeholder `${table:slope_groups}` — runtime substitutes a plugin-prefixed table name to avoid collisions with other plugins.
- `SlopeDetector`, `SlopeGroup`, `SlopeGroupAtom` are internal helpers; they have separate `Code/` pages, and group usage is described in [SlopeChartIndicator](SlopeChartIndicator).

[javadoc-IPlagin]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/IPlagin.html
[javadoc-IIndicator]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/IIndicator.html




