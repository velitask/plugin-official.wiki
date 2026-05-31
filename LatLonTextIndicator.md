# LatLonTextIndicator

[Up](Code) | [Previous](GeoMapIndicator) | [Next](CompassIndicator) | [Русский](RU-LatLonTextIndicator)

## Full source code with brief explanations

Below is the full source code of the class in documentation form. Comments inside the block explain the purpose of class parts, but they are not stored in the working file [LatLonTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/LatLonTextIndicator.java): production code stays clean, and explanations live in the wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.data.GeoSensorAtom;
import com.velitask.sdk.properties.ArrayProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.EnumArrayProperty;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.GeoSensorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TextAlignProperty;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.util.Locale;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/*
 * Text coordinates indicator: reads latitude and longitude from a geo sensor
 * and draws a string in one of three formats (decimal, decimal with N/S/E/W, DMS).
 */
public class LatLonTextIndicator extends Indicator {

    /* Stable indicator name for saved projects, templates, and localization. */
    public static final String NAME = "latLonText";

    /* Base localization key for title, description, tags, and settings. */
    private static final String KEY = _KEY + "." + NAME;

    /* Three ways to format coordinates, selectable by the user. */
    public enum DisplayType {
        DECIMAL,        // 55.751244, 37.618423
        DECIMAL_NSEW,   // 55.751244°N, 37.618423°E
        DMS             // 55°45'04.48"N, 37°37'06.32"E
    }

    /* Geo data source. The atom stores the track's latitude and longitude. */
    private final GeoSensorProperty mGeo = new GeoSensorProperty();

    /* Font and color of the final text string. */
    private final FontColorProperty mFont = new FontColorProperty();

    /* Text alignment inside the layer. */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Coordinate format selection; option titles come from localization. */
    private final EnumArrayProperty<DisplayType> mDisplayType = new EnumArrayProperty<>(DisplayType.class) {
        @Override
        public String getName() {
            return "displayType";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".displayType.title");
        }

        @Override
        protected String[] defineTitles() {
            return new String[]{
                localized(KEY + ".displayType.decimal"),
                localized(KEY + ".displayType.decimalNsew"),
                localized(KEY + ".displayType.dms")
            };
        }
    };

    /* Number of decimal places for decimal formats: range 0..12, default 7. */
    private final IntegerProperty mPrecision = new IntegerProperty() {
        {
            setRange(0, 12);
        }

        @Override
        public String getName() {
            return "precision";
        }

        @Override
        public Integer getDefault() {
            return 7;
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".precision.title");
        }
    };

    @Override
    public String getName() {
        return NAME;
    }

    @Override
    public String getTitle() {
        return localized(KEY + ".title");
    }

    @Override
    public String getDescription() {
        return localized(KEY + ".description");
    }

    @Override
    public String getTags() {
        return localized(KEY + ".tags");
    }

    /*
     * Initial layout: bottom-center, 50 px bottom margin, 800 x 80 size.
     */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.CENTER);
        maket.setLayerMargin(null, null, 50d, null);
        maket.setLayerSize(800d, 80d);
    }

    /*
     * Registers properties in UI order:
     * source, font, alignment, format, precision.
     */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mGeo,
            mFont,
            mTextAlign,
            mDisplayType,
            mPrecision
        };
    }

    /*
     * In the property panel, alignment, format, and precision belong to the appearance group.
     */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mDisplayType, PropertyGroup.APPEARANCE);
        config.set(mPrecision, PropertyGroup.APPEARANCE);
    }

    /*
     * Render reads the current geo atom, computes lat/lon at rawTime,
     * formats the string according to the selected format and precision, and draws it.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        LatLonTextContext ctx = (LatLonTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /*
         * Player time is UTC, while sensor data is queried by raw-time.
         * In preview, time is clamped to the selected sensor range.
         */
        long rawTime = mGeo.convertToRawTime(ctx.player.time);
        if (ctx.player.isPreview) {
            rawTime = mGeo.clampToSensorRange(rawTime);
        }
        GeoSensorAtom atom = mGeo.queryAtom(rawTime);
        if (atom == null) {
            return;
        }

        /* The atom interpolates coordinates at rawTime. */
        double lat = atom.calcLat(rawTime);
        double lon = atom.calcLon(rawTime);

        /* The string is assembled from the selected format and number of decimal places. */
        String text = format(lat, lon, ctx.displayType.value, ctx.precision.value);

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.font.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.font.color.value);

        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /* Formatting dispatcher: picks the implementation by DisplayType. */
    private static String format(double lat, double lon, DisplayType type, int precision) {
        if (type == null) {
            type = DisplayType.DECIMAL;
        }
        return switch (type) {
            case DECIMAL_NSEW ->
                formatDecimalNSEW(lat, lon, precision);
            case DMS ->
                formatDMS(lat, lon);
            default ->
                formatDecimal(lat, lon, precision);
        };
    }

    /* Decimal format with sign: "55.751244, 37.618423". */
    private static String formatDecimal(double lat, double lon, int precision) {
        int p = Math.max(0, precision);
        String fmt = "%." + p + "f, %." + p + "f";
        return String.format(Locale.US, fmt, lat, lon);
    }

    /* Decimal format with hemispheres: "55.751244°N, 37.618423°E". */
    private static String formatDecimalNSEW(double lat, double lon, int precision) {
        int p = Math.max(0, precision);
        String fmt = "%." + p + "f°%s, %." + p + "f°%s";
        return String.format(Locale.US, fmt,
                Math.abs(lat), lat >= 0 ? "N" : "S",
                Math.abs(lon), lon >= 0 ? "E" : "W");
    }

    /* Degrees-minutes-seconds format for latitude and longitude. */
    private static String formatDMS(double lat, double lon) {
        return toDMS(lat, "N", "S") + ", " + toDMS(lon, "E", "W");
    }

    /*
     * Converts a decimal angle to DMS: whole degrees, minutes, and
     * seconds with two decimals, plus the hemisphere letter.
     */
    private static String toDMS(double v, String pos, String neg) {
        double abs = Math.abs(v);
        int deg = (int) abs;
        double minF = (abs - deg) * 60.0;
        int min = (int) minF;
        double sec = (minF - min) * 60.0;
        return String.format(Locale.US, "%d°%02d'%05.2f\"%s",
                deg, min, sec, v >= 0 ? pos : neg);
    }

    /* Context fixes property snapshots for a specific frame. */
    public class LatLonTextContext extends IndicatorContext {

        public final FontColorProperty.FontColorContext font;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final ArrayProperty<DisplayType>.ArrayContext displayType;
        public final IntegerProperty.IntegerContext precision;

        public LatLonTextContext(Player player, Canvas canvas) {
            super(player, canvas);
            font = mFont.createContext();
            textAlign = mTextAlign.createContext();
            displayType = mDisplayType.createContext();
            precision = mPrecision.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new LatLonTextContext(player, canvas);
    }
}
```

## Purpose

`LatLonTextIndicator` is a text indicator for current coordinates. It reads latitude and longitude from the selected geo sensor and outputs them as a string in one of three formats: decimal with sign, decimal with hemisphere letters (N/S/E/W), or degrees-minutes-seconds. The main use case is showing a position from a GPX track as a simple text overlay.

## How it works

**Data.** Through [`GeoSensorProperty`][javadoc-GeoSensorProperty], the indicator reads the current [`GeoSensorAtom`][javadoc-GeoSensorAtom]. Player time is converted to the selected source raw-time through the sensor property; in preview it is also clamped to the sensor range. Coordinates come from `atom.calcLat(rawTime)` and `atom.calcLon(rawTime)`, so interpolation is used inside the atom window.

**Settings.** Five properties: geo sensor, font+color ([`FontColorProperty`][javadoc-FontColorProperty]), alignment ([`TextAlignProperty`][javadoc-TextAlignProperty]), coordinate format ([`EnumArrayProperty`][javadoc-EnumArrayProperty] over `DisplayType`), and number of decimal places ([`IntegerProperty`][javadoc-IntegerProperty], range `0..12`, default `7`). Format and precision affect only how the string is assembled.

**Drawing.** The `format(lat, lon, type, precision)` method picks one of three implementations. `formatDecimal` produces `"lat, lon"` with sign; `formatDecimalNSEW` uses the absolute value and a hemisphere letter; `formatDMS` converts the angle to degrees, minutes, and seconds. All three use `Locale.US`, so the decimal separator is always a dot. Then `TextAlignProperty.drawText` draws the string inside the layer with antialiasing.

## Features and limitations

- If no geo sensor is selected or there is no atom at the current time, the indicator draws nothing.
- Coordinates `0.0, 0.0` are a valid value and are not treated as missing data.
- The precision setting affects only the decimal formats (`DECIMAL`, `DECIMAL_NSEW`). The DMS format (`DMS`) always prints seconds with two decimal places and ignores precision.
- Negative values are dropped only in the hemisphere formats: for southern latitude and western longitude the letters `S` and `W` are shown, and the number itself is taken as an absolute value.
- The string is always formatted in `Locale.US` (decimal separator is a dot), regardless of the interface language.

[javadoc-GeoSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/GeoSensorProperty.html
[javadoc-GeoSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/data/GeoSensorAtom.html
[javadoc-FontColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/FontColorProperty.html
[javadoc-TextAlignProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/TextAlignProperty.html
[javadoc-EnumArrayProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/EnumArrayProperty.html
[javadoc-IntegerProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/IntegerProperty.html
