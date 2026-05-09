# SpeedChartIndicator

[Up](README) | [Previous](SlopeSpeedIndicator) | [Next](SlopeChartIndicator) | [Русский](SpeedChartIndicator_ru)

## Full source code with brief explanations

Below is the full class source in documentation form. The comments inside the block explain the purpose of each part of the class, but they are not kept in the working [SpeedChartIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SpeedChartIndicator.java): production code stays clean, and the explanations live in the wiki.

```java
package com.velitask.plugin.official;

import com.velitask.plugin.official.charts.MillimetersChart;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.data.DistanceSensorAtom;
import com.velitask.sdk.db.DataCacheRule;
import com.velitask.sdk.db.DataCacheStorage;
import com.velitask.sdk.db.DataParams;
import com.velitask.sdk.db.SensorData;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DisplayHint;
import com.velitask.sdk.properties.DistanceSensorProperty;
import com.velitask.sdk.properties.GeoZoomProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerProperty;
import com.velitask.sdk.properties.LineProperty;
import com.velitask.sdk.properties.PropertyGroup;
import java.awt.AlphaComposite;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.Polygon;
import java.awt.RenderingHints;
import java.util.List;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;
import org.abricos.geo.GeoUtils;

/*
 * Speed chart along distance: a window around the current position,
 * fill under the chart (color interpolated from low to high speed),
 * chart line, dashed average speed, and current position as a ring marker.
 */
public class SpeedChartIndicator extends Indicator {

    public static final String NAME = "speedChart";

    private static final String KEY = _KEY + "." + NAME;

    /* Speed and distance source (the same DistanceSensorProperty). */
    private final DistanceSensorProperty mDistance = new DistanceSensorProperty();

    {
        /*
         * Range query: atoms in the distance window [minDistance, maxDistance].
         * Cache: none; the window slides with time, so caching is not useful.
         */
        mDistance.query("speedRange")
                .where("(distance + distanceDelta) >= {minDistance} "
                        + "AND distance < {maxDistance}")
                .orderBy("timeRaw")
                .cache(DataCacheRule.none())
                .cacheSize(2)
                .buildList();

        /*
         * Aggregate: average speed across the whole track. Cached once
         * (ONCE_CACHE_RULE) because this value does not change for this sensor.
         */
        mDistance.aggregate("avgSpeed")
                .select("AVG(speed) AS avgSpeed")
                .where("speed > 0")
                .cache(ONCE_CACHE_RULE)
                .cacheSize(1)
                .build();
    }

    /* Geo zoom defines the X scale (mm/pixel through MillimetersChart). */
    private final GeoZoomProperty mGeoZoom = new GeoZoomProperty();

    /*
     * Chart height multiplier, 1..20. Anonymous IntegerProperty with a range
     * and skinnable disabled (scale does not depend on theme).
     */
    private final IntegerProperty mSpeedScale = new IntegerProperty() {
        {
            setRange(1, 20);
            setSkinnable(false);
        }

        @Override public String getName() { return "SpeedScale"; }
        @Override public Integer getDefault() { return 1; }
        @Override public String getTitle() { return localized(KEY + ".speedScale.title"); }
    };

    /* Chart line style (color, thickness). */
    private final LineProperty mLine = new LineProperty();

    /* Fill color at low speed. */
    private static final String FILL_COLOR_LOW = "fillColorLow";
    private final ColorProperty mFillColorLow = new ColorProperty(
            new Color(0, 200, 0, 60), FILL_COLOR_LOW,
            localized(KEY + "." + FILL_COLOR_LOW + ".title"));

    /* Fill color at high speed. */
    private static final String FILL_COLOR_HIGH = "fillColorHigh";
    private final ColorProperty mFillColorHigh = new ColorProperty(
            new Color(200, 0, 0, 60), FILL_COLOR_HIGH,
            localized(KEY + "." + FILL_COLOR_HIGH + ".title"));

    /* Color of the dashed average-speed line. */
    private static final String AVG_COLOR = "avgColor";
    private final ColorProperty mAvgColor = new ColorProperty(
            new Color(255, 255, 0, 180), AVG_COLOR,
            localized(KEY + "." + AVG_COLOR + ".title"));

    @Override public String getName() { return NAME; }
    @Override public String getTitle() { return localized(KEY + ".title"); }
    @Override public String getDescription() { return localized(KEY + ".description"); }
    @Override public String getTags() { return localized(KEY + ".tags"); }

    /* Initial layout: bottom-left, 100/100 margin, 600 x 300 size. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(100D, null, null, 100d);
        maket.setLayerSize(600d, 300d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mDistance, mGeoZoom, mSpeedScale, mLine,
            mFillColorLow, mFillColorHigh, mAvgColor
        };
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mGeoZoom, PropertyGroup.APPEARANCE);
        /* SLIDER hint: the UI renders speedScale as a 1..20 slider, not a spinner. */
        config.set(mSpeedScale, PropertyGroup.APPEARANCE, DisplayHint.SLIDER);
        config.set(mLine, PropertyGroup.APPEARANCE);
        config.set(mFillColorLow, PropertyGroup.APPEARANCE);
        config.set(mFillColorHigh, PropertyGroup.APPEARANCE);
        config.set(mAvgColor, PropertyGroup.APPEARANCE);
    }

    /* One "neon" skin: green neon line, glowing fill and avg line. */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("neon", localized(KEY + ".skin.neon"))
            .set(mLine.getColor().skin(0, 255, 100))
            .set(mLine.getThickness().skin(4))
            .set(mFillColorLow.skin(0, 100, 0, 40))
            .set(mFillColorHigh.skin(0, 255, 0, 80))
            .set(mAvgColor.skin(0, 200, 200, 150))
            .build()
        };
    }

    /*
     * Once-cache rule: stores one value (key "avg") forever until explicit
     * invalidation. Suitable for whole-track aggregates.
     */
    private static final DataCacheRule ONCE_CACHE_RULE = new DataCacheRule() {
        @Override public boolean isCached(DataParams p, DataCacheStorage c) { return c.has("avg"); }
        @Override public Object getFromCache(DataParams p, DataCacheStorage c) { return c.get("avg"); }
        @Override public void store(DataParams p, Object data, DataCacheStorage c) { c.put("avg", data); }
    };

    /*
     * Render: four layers: fill under the curve, the line itself, dashed
     * average, and a round current-position marker in the center.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        SpeedChartContext ctx = (SpeedChartContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        long rawTime = mDistance.convertToRawTime(ctx.player.time);
        if (ctx.player.isPreview) {
            rawTime = mDistance.clampToSensorRange(rawTime);
        }
        DistanceSensorAtom currAtom = mDistance.queryAtom(rawTime);
        if (currAtom == null) {
            return;
        }

        /*
         * Display window: center = current distance, width from mGeoZoom.
         * MillimetersChart converts millimeters to pixels at the selected zoom
         * at equator latitude (LAT_EQUATOR is a simplification for the chart case).
         */
        MillimetersChart chart = new MillimetersChart(
                ctx.width, ctx.height,
                ctx.geoZoom.value, GeoUtils.LAT_EQUATOR,
                currAtom.distance, 0,
                1, 1
        );

        /* Extend the range by 50px so the chart is not cut off at the edges. */
        long margin = chart.getMmPerPixel() * 50;
        long minDist = chart.getMinMmX() - margin;
        long maxDist = chart.getMaxMmX() + margin;

        /* Range query through the registered "speedRange" manager. */
        DataParams rangeParams = DataParams
                .of("sensorId", mDistance.getSensorId())
                .set("minDistance", minDist)
                .set("maxDistance", maxDist);

        List<DistanceSensorAtom> atoms = mDistance.queryList("speedRange", rangeParams);
        if (atoms == null || atoms.isEmpty()) {
            return;
        }

        /* maxSpeed is needed for Y-axis normalization and fill color interpolation. */
        int maxSpeed = 0;
        for (DistanceSensorAtom atom : atoms) {
            int s = Math.max(atom.speed, atom.speed + atom.speedDelta);
            if (s > maxSpeed) {
                maxSpeed = s;
            }
        }
        if (maxSpeed == 0) {
            return;
        }

        /* yScale: pixels per speed unit. *1.1 leaves 10% headroom at the top. */
        double yScale = (double) ctx.height * ctx.speedScale.value / (maxSpeed * 1.1);

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        renderFill(g, chart, atoms, maxSpeed, yScale, ctx);
        renderLine(g, chart, atoms, yScale, ctx);
        renderAvgLine(g, chart, yScale, ctx);
        renderMarker(g, chart, currAtom, yScale, ctx);
    }

    /* Speed -> pixel Y coordinate (snapped to the layer height). */
    private int speedToPixelY(int speed, double yScale, int height) {
        return height - (int) (speed * yScale);
    }

    /*
     * Fill under the chart with trapezoids. For points farther apart than
     * MIN_PX_BETWEEN_POINTS, one trapezoid is drawn; color is interpolated
     * between fillColorLow and fillColorHigh proportionally to the mean speed
     * in that segment. Grouping neighboring points reduces polygon count on
     * dense tracks.
     */
    private void renderFill(Graphics2D g, MillimetersChart chart,
            List<DistanceSensorAtom> atoms, int maxSpeed,
            double yScale, SpeedChartContext ctx) {
        int height = ctx.height;
        Color cLow = ctx.fillColorLow.value;
        Color cHigh = ctx.fillColorHigh.value;

        for (int i = 0; i < atoms.size(); i++) {
            DistanceSensorAtom atom = atoms.get(i);
            int x1 = chart.convertMmToPxX(atom.distance);
            int y1 = speedToPixelY(atom.speed, yScale, height);

            int x2, y2;
            int speedSum = atom.speed;
            int speedCount = 1;

            boolean found = false;
            /* Find the next point shifted by at least MIN_PX_BETWEEN_POINTS. */
            for (int j = i + 1; j < atoms.size(); j++) {
                DistanceSensorAtom next = atoms.get(j);
                x2 = chart.convertMmToPxX(next.getNextDistance());
                if ((x2 - x1) >= MIN_PX_BETWEEN_POINTS) {
                    y2 = speedToPixelY(next.getNextSpeed(), yScale, height);
                    speedSum += next.getNextSpeed();
                    speedCount++;
                    i = j;
                    found = true;

                    double ratio = (double) speedSum / speedCount / maxSpeed;
                    ratio = Math.max(0, Math.min(1, ratio));

                    Polygon polygon = new Polygon();
                    polygon.addPoint(x1, height);
                    polygon.addPoint(x1, y1);
                    polygon.addPoint(x2, y2);
                    polygon.addPoint(x2, height);

                    g.setColor(lerpColor(cLow, cHigh, ratio));
                    g.fillPolygon(polygon);
                    break;
                }
                speedSum += next.speed;
                speedCount++;
            }
            if (!found) {
                /* Hatch path: draw the final open-ended segment. */
                x2 = chart.convertMmToPxX(atom.getNextDistance());
                y2 = speedToPixelY(atom.getNextSpeed(), yScale, height);
                if (x2 - x1 < 1) continue;

                double ratio = (double) (atom.speed + atom.getNextSpeed()) / 2.0 / maxSpeed;
                ratio = Math.max(0, Math.min(1, ratio));

                Polygon polygon = new Polygon();
                polygon.addPoint(x1, height);
                polygon.addPoint(x1, y1);
                polygon.addPoint(x2, y2);
                polygon.addPoint(x2, height);

                g.setColor(lerpColor(cLow, cHigh, ratio));
                g.fillPolygon(polygon);
            }
        }
    }

    /* Minimum distance in pixels between two neighboring chart points. */
    private static final int MIN_PX_BETWEEN_POINTS = 2;

    /* Chart line over the fill: ROUND stroke with the same grouping logic. */
    private void renderLine(Graphics2D g, MillimetersChart chart,
            List<DistanceSensorAtom> atoms,
            double yScale, SpeedChartContext ctx) {
        int height = ctx.height;
        float depth = (float) (ctx.line.thickness * ctx.scale);
        g.setStroke(new BasicStroke(depth, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND));
        g.setColor(ctx.line.color);

        int x1, y1, x2, y2;
        for (int i = 0; i < atoms.size(); i++) {
            DistanceSensorAtom atom = atoms.get(i);
            x1 = chart.convertMmToPxX(atom.distance);
            y1 = speedToPixelY(atom.speed, yScale, height);

            boolean hasNext = false;
            i++;
            for (; i < atoms.size(); i++) {
                DistanceSensorAtom next = atoms.get(i);
                x2 = chart.convertMmToPxX(next.getNextDistance());
                y2 = speedToPixelY(next.getNextSpeed(), yScale, height);
                if ((x2 - x1) >= MIN_PX_BETWEEN_POINTS) {
                    hasNext = true;
                    g.drawLine(x1, y1, x2, y2);
                    break;
                }
            }
            if (!hasNext) {
                x2 = chart.convertMmToPxX(atom.getNextDistance());
                y2 = speedToPixelY(atom.getNextSpeed(), yScale, height);
                g.drawLine(x1, y1, x2, y2);
            }
        }
    }

    /* Horizontal dashed average speed across the whole track. Skipped if avg = 0. */
    private void renderAvgLine(Graphics2D g, MillimetersChart chart,
            double yScale, SpeedChartContext ctx) {
        DataParams avgParams = DataParams.of("sensorId", mDistance.getSensorId());
        SensorData avgData = mDistance.queryItem("avgSpeed", avgParams);
        if (avgData == null || !avgData.has("avgSpeed")) return;

        Object avgValue = avgData.get("avgSpeed");
        if (avgValue == null) return;
        int avgSpeed = ((Number) avgValue).intValue();
        if (avgSpeed <= 0) return;

        int y = speedToPixelY(avgSpeed, yScale, ctx.height);

        float[] dash = {10f, 8f};
        g.setStroke(new BasicStroke(
                2f, BasicStroke.CAP_SQUARE, BasicStroke.JOIN_ROUND,
                10f, dash, 0f
        ));
        g.setColor(ctx.avgColor.value);
        g.drawLine(0, y, ctx.width, y);
    }

    /*
     * Current-position marker: a ring in the center of the chart.
     * AlphaComposite.Clear cuts out the inner circle, creating the ring effect.
     */
    private void renderMarker(Graphics2D g, MillimetersChart chart,
            DistanceSensorAtom currAtom,
            double yScale, SpeedChartContext ctx) {
        float depth = (float) (ctx.line.thickness * ctx.scale);
        int rOut = (int) (depth * 6);
        int rIn = (int) (depth * 4);

        int x = ctx.width / 2;
        int y = speedToPixelY(currAtom.speed, yScale, ctx.height);

        g.setColor(ctx.line.color);
        g.fillOval(x - rOut / 2, y - rOut / 2, rOut, rOut);

        g.setComposite(AlphaComposite.Clear);
        g.fillOval(x - rIn / 2, y - rIn / 2, rIn, rIn);
        g.setComposite(AlphaComposite.SrcOver);
    }

    /* Linear interpolation between two colors by t in [0,1], including alpha. */
    private static Color lerpColor(Color a, Color b, double t) {
        return new Color(
                (int) (a.getRed() + (b.getRed() - a.getRed()) * t),
                (int) (a.getGreen() + (b.getGreen() - a.getGreen()) * t),
                (int) (a.getBlue() + (b.getBlue() - a.getBlue()) * t),
                (int) (a.getAlpha() + (b.getAlpha() - a.getAlpha()) * t)
        );
    }

    /* Context with snapshots of all properties. */
    public class SpeedChartContext extends IndicatorContext {

        public final IntegerProperty.IntegerContext geoZoom;
        public final IntegerProperty.IntegerContext speedScale;
        public final LineProperty.LineContext line;
        public final ColorProperty.ColorContext fillColorLow;
        public final ColorProperty.ColorContext fillColorHigh;
        public final ColorProperty.ColorContext avgColor;

        public SpeedChartContext(Player player, Canvas canvas) {
            super(player, canvas);
            geoZoom = mGeoZoom.createContext();
            speedScale = mSpeedScale.createContext();
            line = mLine.createContext();
            fillColorLow = mFillColorLow.createContext();
            fillColorHigh = mFillColorHigh.createContext();
            avgColor = mAvgColor.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new SpeedChartContext(player, canvas);
    }
}
```

## Purpose

`SpeedChartIndicator` is a speed chart along distance. It shows a window around the current position (width is set by geoZoom): the speed curve itself, fill under it with interpolated color (green -> red by speed level), a horizontal dashed line for track average speed, and a round "you are here" marker in the center. It is tuned for overview monitoring: you can see where acceleration and braking happen, and how current speed compares with the average.

## How it works

**Data.** [`DistanceSensorProperty`][javadoc-DistanceSensorProperty] has two custom query managers: `"speedRange"` returns atoms in the `distance` window `[minDistance, maxDistance]` (no cache because the window slides), and `"avgSpeed"` returns `AVG(speed) WHERE speed > 0` across the whole track (cached once forever because the track aggregate does not change). The current atom for the marker comes from the standard `queryAtom(rawTime)`.

**Settings.** Seven properties: source, [`GeoZoomProperty`][javadoc-GeoZoomProperty] (X scale through [`MillimetersChart`](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/charts/MillimetersChart.java), the mm-to-px converter at equator latitude), [`IntegerProperty`][javadoc-IntegerProperty] `speedScale` (Y multiplier, 1..20, rendered with the [`SLIDER`][javadoc-DisplayHint] hint), [`LineProperty`][javadoc-LineProperty] (curve color and thickness), and three [`ColorProperty`][javadoc-ColorProperty] values (low fill, high fill, average-line color).

**Drawing.** A window is built around the current distance, the range query returns an atom array, and `maxSpeed` is computed for Y normalization (`yScale = height * speedScale / (maxSpeed * 1.1)`, leaving 10% headroom). Four layers are drawn in order: (1) **fill** with trapezoids, with color interpolated by `lerpColor(low, high, mean/max)`; points are grouped by `MIN_PX_BETWEEN_POINTS=2` to avoid drawing thousands of micro-polygons on dense tracks; (2) **chart line** with `BasicStroke` ROUND and the same grouping logic; (3) **average dashed line**, a horizontal line across the full width; (4) **position marker**, a ring in the center whose inner circle is cut out through `AlphaComposite.Clear`.

## Features and limitations

- **`MillimetersChart` uses `LAT_EQUATOR`** as a chart-specific simplification (X scaling does not depend on the track's real latitude). For high-latitude tracks this creates a small scale distortion, but it is visually negligible on the speed chart.
- **`MIN_PX_BETWEEN_POINTS = 2`**: on dense GPS tracks, hundreds of atoms can land on one chart point, so coarse grouping is required. Without it, each frame would draw thousands of polygons.
- **Average cache is once forever** through `ONCE_CACHE_RULE` (key `"avg"`). Reimporting a source does not automatically invalidate the cache, which is OK because a new import creates a new sensorId.
- **Marker through `AlphaComposite.Clear`**: the ring is drawn as a filled large circle minus a filled small circle cleared from the middle. `g.drawOval` with stroke would be an alternative, but clear gives an even border without inner stroke antialiasing.
- If `maxSpeed == 0` (a track with all zero speeds), the indicator draws nothing to avoid division by zero.

[javadoc-DistanceSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/DistanceSensorProperty.html
[javadoc-GeoZoomProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/GeoZoomProperty.html
[javadoc-IntegerProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/IntegerProperty.html
[javadoc-DisplayHint]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/DisplayHint.html
[javadoc-LineProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/LineProperty.html
[javadoc-ColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/ColorProperty.html
