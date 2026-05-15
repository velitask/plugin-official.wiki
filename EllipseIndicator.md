# EllipseIndicator

[Up](Code) | [Previous](RectangleIndicator) | [Next](MillimetersChart) | [Русский](RU-EllipseIndicator)

## Full source code with brief explanations

Below is the full source code of the class in documentation form. Comments inside the block explain the purpose of class parts, but they are not stored in the working file [EllipseIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/EllipseIndicator.java): production code stays clean, and explanations live in the wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.properties.BorderWidthProperty;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DisplayHint;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerProperty;
import com.velitask.sdk.properties.PropertyGroup;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/*
 * Decorative oval/circle with fill and border. The oval size is inscribed in
 * the rectangular layer (square → circle, rectangle → stretched oval).
 */
public class EllipseIndicator extends Indicator {

    public static final String NAME = "ellipse";

    private static final String KEY = _KEY + "." + NAME;

    /* Fill color. Default is semi-transparent black. */
    private static final String FILL_COLOR = "fillColor";
    private final ColorProperty mFillColor = new ColorProperty(
            new Color(0, 0, 0, 128), FILL_COLOR,
            localized(KEY + "." + FILL_COLOR + ".title"));

    /* Border color. */
    private static final String BORDER_COLOR = "borderColor";
    private final ColorProperty mBorderColor = new ColorProperty(
            Color.WHITE, BORDER_COLOR,
            localized(KEY + "." + BORDER_COLOR + ".title"));

    /*
     * Border thickness 0..50, default 0. Separate BorderWidthProperty (not
     * BorderProperty) — because the oval has no radius (it is round by itself).
     */
    private final BorderWidthProperty mBorderWidth = new BorderWidthProperty() {
        {
            setRange(0, 50);
        }

        @Override
        public Integer getDefault() {
            return 0;
        }
    };

    @Override public String getName() { return NAME; }
    @Override public String getTitle() { return localized(KEY + ".title"); }
    @Override public String getDescription() { return localized(KEY + ".description"); }
    @Override public String getTags() { return localized(KEY + ".tags"); }

    /* Initial layout: top-left, 100/100 margins, size 200x200 (square → circle). */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(100d, 100d, null, null);
        maket.setLayerSize(200d, 200d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{mFillColor, mBorderColor, mBorderWidth};
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mFillColor, PropertyGroup.APPEARANCE);
        config.set(mBorderColor, PropertyGroup.APPEARANCE);
        /* SPINNER hint — thickness in the UI as a spin box, not a slider. */
        config.set(mBorderWidth, PropertyGroup.APPEARANCE, DisplayHint.SPINNER);
    }

    /*
     * Two built-in skins:
     *   outline — transparent fill + white 3px border;
     *   solidLight — semi-transparent white fill + black 2px border.
     */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("outline", localized(KEY + ".skin.outline"))
            .set(mFillColor.skin(0, 0, 0, 0))
            .set(mBorderColor.skin(Color.WHITE))
            .set(mBorderWidth.skin(3))
            .build(),
            IndicatorSkin.builder("solidLight", localized(KEY + ".skin.solidLight"))
            .set(mFillColor.skin(255, 255, 255, 180))
            .set(mBorderColor.skin(Color.BLACK))
            .set(mBorderWidth.skin(2))
            .build()
        };
    }

    /*
     * Render: fillOval fill + optional drawOval border.
     * Same bw/2 offset / size - bw as in RectangleIndicator.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        EllipseContext ctx = (EllipseContext) indicatorContext;
        Graphics2D g = ctx.graphics;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        int bw = (int) (ctx.borderWidth.value * ctx.scale);
        int x = bw / 2, y = bw / 2;
        int w = Math.max(1, ctx.width - bw);
        int h = Math.max(1, ctx.height - bw);

        g.setColor(ctx.fillColor.value);
        g.fillOval(x, y, w, h);

        if (bw > 0) {
            g.setColor(ctx.borderColor.value);
            g.setStroke(new BasicStroke(bw));
            g.drawOval(x, y, w, h);
        }
    }

    public class EllipseContext extends IndicatorContext {

        public final ColorProperty.ColorContext fillColor;
        public final ColorProperty.ColorContext borderColor;
        public final IntegerProperty.IntegerContext borderWidth;

        public EllipseContext(Player player, Canvas canvas) {
            super(player, canvas);
            fillColor = mFillColor.createContext();
            borderColor = mBorderColor.createContext();
            borderWidth = mBorderWidth.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new EllipseContext(player, canvas);
    }

}
```

## Purpose

`EllipseIndicator` is a decorative oval inscribed in a rectangular layer. On a square layer it becomes a circle; on a rectangular layer it becomes a stretched oval. Useful as a marker / accent / background for single values.

## How it works

**Data.** Sensors are not used.

**Settings.** Three properties: fill [`ColorProperty`][javadoc-ColorProperty], border color [`ColorProperty`][javadoc-ColorProperty], and an anonymous [`BorderWidthProperty`][javadoc-BorderWidthProperty] (subclass of [`IntegerProperty`][javadoc-IntegerProperty], 0..50, default 0). There is no `BorderProperty` here (as in Rectangle/Video) — an oval has no concept of radius (it is round by nature), so only width is needed.

**Drawing.** Simple `g.fillOval(x, y, w, h)` for fill, optionally `g.drawOval` with stroke for the border. Same coordinate offsets as in `RectangleIndicator` (`bw/2` shift to compensate stroke).

## Features and limitations

- **Oval, not circle.** If the layer is rectangular, the oval is stretched to the proportions. To guarantee a circle, set equal width/height in Maket.
- **No `radius`** unlike `Rectangle` — it is redundant for an oval.
- **`SPINNER` hint** for thickness — it is more convenient for the user to choose an exact value than to drag a slider.
- Minimum `Math.max(1, ...)` size for w/h — protection from degenerating into a point with a very thick/small border.

[javadoc-ColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/ColorProperty.html
[javadoc-BorderWidthProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/BorderWidthProperty.html
[javadoc-IntegerProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/IntegerProperty.html




