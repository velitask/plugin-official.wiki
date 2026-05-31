# GeoTrackFigure

[Up](Code) | [Previous](GeoPositionFigure) | [Русский](RU-GeoTrackFigure)

## Full source code with brief explanations

Below is the full source code of the class in documentation form. Comments inside the block explain the purpose of class parts, but they are not stored in the working file [GeoTrackFigure.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/geo/GeoTrackFigure.java): production code stays clean, and explanations live in the wiki.

```java
package com.velitask.plugin.official.geo;

import com.velitask.plugin.official.GeoMapIndicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.data.GeoSensorAtom;
import com.velitask.sdk.db.DataCacheRule;
import com.velitask.sdk.db.DataParams;
import com.velitask.sdk.figures.Figure;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.GeoSensorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.LineProperty;
import com.velitask.sdk.properties.PropertyGroup;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.util.List;

/*
 * Figure for GeoMapIndicator: track line through all geo sensor points.
 * Points are filtered by zoom (to simplify detail) and cached.
 */
public class GeoTrackFigure extends Figure<GeoFigureContext> {

    public static final String NAME = "track";

    private static final String KEY = GeoMapIndicator.KEY + "." + NAME;

    private final GeoSensorProperty mGeoSensor = new GeoSensorProperty();

    {
        /*
         * Custom manager "track": all points of this sensor for the specified
         * zoom level. Cache byParams — repeated request with the same sensorId+zoom
         * is taken from cache (tracks can be thousands of points).
         */
        mGeoSensor.query("track")
                .where("zoom = {zoom}")
                .orderBy("timeRaw")
                .cache(DataCacheRule.byParams())
                .cacheSize(2)
                .buildList();
    }

    private final LineProperty mLine = new LineProperty();

    {
        /*
         * Track line defaults: red, thickness 5, thickness range 1..30.
         * setRange/setDefault/set — runtime value setup in the LineProperty instance.
         */
        mLine.getColor().setDefault(new Color(200, 0, 0));
        mLine.getColor().set(new Color(200, 0, 0));
        mLine.getThickness().setRange(1, 30);
        mLine.getThickness().setDefault(5);
        mLine.getThickness().set(5);
    }

    @Override public String getName() { return NAME; }
    @Override public String getTitle() { return localized(KEY + ".title"); }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{mGeoSensor, mLine};
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mLine, PropertyGroup.APPEARANCE);
    }

    /*
     * Render: requests all track points at a suitable zoom, projects
     * each through toScreenX/Y, draws polyline drawLine(prev, curr).
     */
    @Override
    public void render(GeoFigureContext baseCtx) {
        TrackContext ctx = (TrackContext) baseCtx;
        if (ctx.indicator.zoom == null || ctx.sensorId == 0) {
            return;
        }

        /*
         * approximateZoom: the sensor decides which cache zoom level
         * fits best (geo sensor can store tracks at several
         * levels of detail).
         */
        int actualZoom = mGeoSensor.approximateZoom(ctx.zoom.getLevel());
        DataParams params = DataParams.of("sensorId", ctx.sensorId)
                .set("zoom", actualZoom);
        List<GeoSensorAtom> points = mGeoSensor.queryList("track", params);
        if (points == null || points.size() < 2) {
            return;
        }

        Graphics2D g = ctx.graphics;
        g.setColor(ctx.line.color);

        /* Thickness accounting for canvas scale. */
        float strokeWidth = (float) (ctx.line.thickness * ctx.scale);
        g.setStroke(buildStroke(strokeWidth, ctx.line.dashPattern));

        /*
         * Iterate over points: store prev, draw drawLine from prev to curr.
         * First point is only remembered (prev == MIN_VALUE — skipped).
         */
        int prevX = Integer.MIN_VALUE, prevY = Integer.MIN_VALUE;
        for (GeoSensorAtom p : points) {
            int sx = ctx.toScreenX(p.lon);
            int sy = ctx.toScreenY(p.lat);
            if (prevX != Integer.MIN_VALUE) {
                g.drawLine(prevX, prevY, sx, sy);
            }
            prevX = sx;
            prevY = sy;
        }
    }

    /*
     * Helper: builds BasicStroke with dash pattern or solid (as in LineIndicator).
     * ROUND cap for smooth joins on the polyline — important on sharp turns.
     */
    private static BasicStroke buildStroke(float width, String pattern) {
        if (pattern == null || pattern.isBlank()) {
            return new BasicStroke(width, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND);
        }
        String[] parts = pattern.split(",");
        float[] dash = new float[parts.length];
        try {
            for (int i = 0; i < parts.length; i++) {
                dash[i] = Float.parseFloat(parts[i].trim());
                if (dash[i] <= 0) {
                    throw new NumberFormatException();
                }
            }
        } catch (NumberFormatException ex) {
            return new BasicStroke(width, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND);
        }
        return new BasicStroke(width,
                BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND,
                10f, dash, 0f
        );
    }

    /* Context with snapshots. */
    public class TrackContext extends GeoFigureContext {

        public final long sensorId;
        public final LineProperty.LineContext line;

        public TrackContext(GeoMapIndicator.GeoMapContext indCtx) {
            super(indCtx);
            sensorId = mGeoSensor.getSensorId();
            line = mLine.createContext();
        }
    }

    @Override
    public GeoFigureContext createContext(IndicatorContext indCtx) {
        TrackContext ctx = new TrackContext((GeoMapIndicator.GeoMapContext) indCtx);
        return ctx;
    }

}
```

## Purpose

`GeoTrackFigure` is a figure for [`GeoMapIndicator`](GeoMapIndicator) that draws the full track through geo sensor points as a polyline on the map. Default settings are a red line 5px thick (classic "red track on map").

## How it works

**Data.** Own [`GeoSensorProperty`][javadoc-GeoSensorProperty] with custom manager `"track"` — `WHERE zoom = {zoom}` (sensor stores the track at several detail levels, choose the suitable one through `approximateZoom`). `byParams` cache (sensorId + zoom) — repeated request with the same parameters is taken from cache; tracks can be thousands of points, repeated DB reads are expensive.

**Settings.** Two properties: geo source and [`LineProperty`][javadoc-LineProperty] (color, thickness, dash pattern). Defaults are overridden in the init block: red, 5px, range 1..30.

**Drawing.** `approximateZoom(currentZoom)` → suitable zoom level → `queryList("track", params)`. Each point is projected through [`GeoFigureContext.toScreenX/Y`](GeoFigureContext). Line — consecutive `drawLine(prev, curr)`. `BasicStroke` with CAP_ROUND/JOIN_ROUND for smooth joins on sharp turns.

## Features and limitations

- **`approximateZoom`** — sensor decides which cache zoom level fits best. For small map scale (far overview), a coarse level is selected; for close overview, a detailed one. Transparent for the figure.
- **`byParams` cache is critical.** Without it, every render() reads the whole track from DB — hundreds of ms on large tracks. Now it reads once, then from memory.
- **Minimum 2 points.** Fewer — draws nothing; there is nothing to build a polyline from.
- **No compaction.** All fetched points are drawn with `drawLine`. On very large tracks (10k+ points at close zoom) it can slow down — potential optimization: visual simplify (drop points closer than 1px from the previous one).
- **No "as playback progresses" animation** — the full track is always visible. For a "growing" track, another figure with filter `timeRaw <= player.time` is needed.

[javadoc-GeoSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/GeoSensorProperty.html
[javadoc-LineProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/LineProperty.html




