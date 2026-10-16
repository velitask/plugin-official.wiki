# VelitaskPlagin

[Up](Code) | [Next](VideoIndicator) | [Русский](RU-VelitaskPlagin)

## Full source with short explanations

Below is the full source of the class in documentation form. The comments inside the block explain the purpose of the parts of the class, but they are not stored in the working file [VelitaskPlagin.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/VelitaskPlagin.java): the production code stays clean and the explanations live in the wiki.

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
 * The entry point of the plugin-official plugin: registers the 26 built-in indicators
 * and, when a source is imported, computes slope groups for the plugin DB.
 */
public class VelitaskPlagin implements IPlagin {

    /*
     * The stable plugin UID: the plugin is identified by it in projects, the registry,
     * DB metadata and localization keys. It must not be changed.
     */
    @Override
    public String getUID() {
        return "com.velitask.plagin.official";
    }

    /* The plugin version for the log and the plugins panel; it has nothing to do with the DB schema version. */
    @Override
    public String getVersion() {
        return "1.0.2";
    }

    /*
     * The plugin DB schema version. A new database runs only create.sql (a snapshot of this
     * version); an existing one catches up through the chain upgrade-(old+1)..getDbVersion().
     */
    @Override
    public int getDbVersion() {
        return 1;
    }

    /* An additional locale: the Russian bundle is loaded even with the English interface. */
    @Override
    public String[] defineAdditionLocales() {
        return new String[]{"ru"};
    }

    /*
     * All 26 indicators in the order they appear in the picker: media, slider, sensor
     * data, charts, text, map and compass, then shapes.
     */
    @Override
    public IIndicator[] defineIndicators() {
        return new IIndicator[]{
            new VideoIndicator(),
            new AudioIndicator(),
            new ImageIndicator(),
            new SliderIndicator(),
            new SpeedometerIndicator(),
            new DistanceTextIndicator(),
            new SlopeChartIndicator(),
            new SpeedChartIndicator(),
            new SlopeTextIndicator(),
            new SlopeSpeedIndicator(),
            new TemperatureTextIndicator(),
            new HeartTextIndicator(),
            new PowerTextIndicator(),
            new LapTextIndicator(),
            new SpeedTextIndicator(),
            new CadenceTextIndicator(),
            new TimeTextIndicator(),
            new SubtitlesIndicator(),
            new TextIndicator(),
            new FileExtensionIndicator(),
            new LatLonTextIndicator(),
            new GeoMapIndicator(),
            new CompassIndicator(),
            new RectangleIndicator(),
            new EllipseIndicator(),
            new LineIndicator()
        };
    }

    /*
     * The hook after a source import. If the source has a slope sensor, it builds
     * slope groups (uphill / downhill / flat) and saves them to the plugin tables.
     */
    @Override
    public void onSourceImported(IFileSource source, PluginDatabase db) {
        if (source == null || db == null) {
            return;
        }
        /* Without a slope sensor the analytics is not needed. */
        ISensor slopeSensor = source.getSensorList().getBySensorType(SensorType.SLOPE);
        if (slopeSensor == null) {
            return;
        }

        /*
         * Idempotence: before recomputing, delete the old groups and links
         * of this sensor_id.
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
         * All slope atoms of the sensor in ascending timeRaw order. Direct SQL is needed:
         * the slopeType and slopePercent fields are not available through the standard SDK wrappers.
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

        /* SlopeDetector joins the sequence of atoms into groups by slope type. */
        SlopeDetector detector = new SlopeDetector();
        for (SlopeSensorAtom a : atoms) {
            detector.add(a);
        }

        /*
         * For each group: a summary SlopeGroupAtom record -> INSERT into slope_groups
         * -> read the group id -> accumulate atom_id / group_id pairs.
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

        /* All atom -> group links in a single batchInsert: on long tracks it is faster than inserting row by row. */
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

`VelitaskPlagin` is the entry point of the plugin-official plugin. It implements the `IPlagin` contract: it sets the UID and version, declares the Russian locale, registers 26 built-in indicators, and, when a source with a slope sensor is imported, computes slope groups (uphills, downhills, flats) for the plugin's own DB.

Each registered indicator has its own pages: the code walkthrough is in the [Code](Code) table of contents, and the description and settings are in the [Indicators](Indicators) overview.

## How it works

**Registration and identification.** `getUID()` returns the stable identifier `com.velitask.plagin.official`: it is written in saved projects, the plugin registry, DB metadata and localization keys, so it must not be changed. `getVersion()` returns `1.0.2`; this is a string for the log and the plugins panel, and it is not related to the DB schema version. `defineIndicators()` is called once when the plugin is loaded and returns 26 indicators; the array order is kept in the picker list.

**Localization.** `defineAdditionLocales()` returns `"ru"`: the Russian strings are loaded regardless of the interface language. The string files live in the `localization/` folder of the plugin resources, the application finds them by this path, and no separate manifest attribute is needed (more in [Resources](Resources)).

**Plugin DB.** `getDbVersion()` returns `1`. The method `getMinSupportedDbVersion()` is not overridden, and the default value `1` applies (all stored versions are supported). The file [`sql/setup/create.sql`](https://github.com/velitask/plugin-official/blob/main/src/main/resources/sql/setup/create.sql) is a full snapshot of the schema of the current version. If the project has no stored version for the plugin, only `create.sql` runs and the version is recorded as `getDbVersion()`. If an older version is stored, `upgrade-(old+1)` … `upgrade-getDbVersion()` run in order, each step in its own transaction; there are no such files right now. A released `upgrade-N.sql` is not edited: any schema change gets a new number. If the database could not be brought to the required version, the plugin is disconnected from the project, the project opens without it, an entry goes to the application log, and the attempt is repeated the next time the project is opened. The plugin tables are `slope_groups` (section aggregates by `sensor_id`) and `slope_atom_groups` (the link `atom_id` — `group_id`).

**Slope analytics on import.** The hook `onSourceImported(source, db)` is called after each source import. If there is no slope sensor, the method returns immediately. Otherwise it:

1. deletes the previous groups and links of this `sensor_id` (a repeated import gives the same result);
2. reads the slope atoms from `sensors_slope_data` with direct SQL, because the `slopeType` and `slopePercent` fields are needed;
3. passes the atoms through the [`SlopeDetector`](SlopeDetector), which assembles them into groups;
4. for each group, builds a summary record [`SlopeGroupAtom`](SlopeGroupAtom) (the `buildAtom` method of the class [`SlopeGroup`](SlopeGroup)), inserts it into `slope_groups` and reads the assigned `id`;
5. writes the atom — group links into `slope_atom_groups` with a single `batchInsert`.

## Features and limitations

- The processing is idempotent per `sensor_id`: the classification algorithm is deterministic, so a repeated import of the same source overwrites the groups with the same result.
- If the source has no slope sensor or no atoms, `onSourceImported` does nothing.
- The hook runs synchronously, with no progress report; on long tracks the insert time is noticeable.
- `batchInsert` for the atom — group links matters: row-by-row `INSERT` on thousands of atoms is much slower.
- The SQL uses the substitution `${table:slope_groups}`: the runtime replaces it with the table name carrying the plugin prefix, which rules out collisions with other plugins.
- The helper classes `SlopeDetector`, `SlopeGroup` and `SlopeGroupAtom` have their own pages: [SlopeDetector](SlopeDetector), [SlopeGroup](SlopeGroup), [SlopeGroupAtom](SlopeGroupAtom). How the indicators use the groups is described in [SlopeChartIndicator](SlopeChartIndicator), [SlopeTextIndicator](SlopeTextIndicator) and [SlopeSpeedIndicator](SlopeSpeedIndicator).
