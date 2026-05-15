# GeoFigureContext

[Up](Code) | [Previous](SlopeGroupAtom) | [Next](GeoPositionFigure) | [Русский](RU-GeoFigureContext)

## Full source code with brief explanations

Below is the full source code of the class in documentation form. Comments inside the block explain the purpose of class parts, but they are not stored in the working file [GeoFigureContext.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/geo/GeoFigureContext.java): production code stays clean, and explanations live in the wiki.

```java
package com.velitask.plugin.official.geo;

import com.velitask.plugin.official.GeoMapIndicator;
import com.velitask.sdk.figures.FigureContext;
import org.abricos.geo.MapZoom;

/*
 * Base figure context for all geo figures over GeoMapIndicator.
 * Provides helper methods toScreenX/toScreenY — conversion
 * of (lat, lon) into layer pixel coordinates with the current zoom and center.
 */
public class GeoFigureContext extends FigureContext<GeoMapIndicator.GeoMapContext> {

    /* Map zoom level (mirrored from GeoMapContext). */
    public MapZoom zoom;

    /* Map center in global pixel coordinates at the current zoom. */
    public double centerPx;
    public double centerPy;

    /*
     * The constructor copies zoom + center from the indicator context. This is all
     * figures need to project (lat, lon) → screen pixel.
     */
    public GeoFigureContext(GeoMapIndicator.GeoMapContext indCtx) {
        super(indCtx);
        zoom = indCtx.zoom;
        centerPx = indCtx.centerPx;
        centerPy = indCtx.centerPy;
    }

    /*
     * Lon → screen X: global pixel X at the current zoom minus the map center,
     * plus the layer center. In other words, "how far right of the map center this point is".
     */
    public int toScreenX(double lon) {
        double globalX = zoom.pixelX(lon);
        return (int) (globalX - centerPx + width / 2.0);
    }

    /*
     * Lat → screen Y: same as X. Lat → globalY is already inverted
     * (lat grows north = global Y decreases); MapZoom.pixelY handles this
     * internally.
     */
    public int toScreenY(double lat) {
        double globalY = zoom.pixelY(lat);
        return (int) (globalY - centerPy + height / 2.0);
    }
}
```

## Purpose

`GeoFigureContext` is the shared base context for all figures inside `GeoMapIndicator`. It is passed to [`Figure.render(...)`][javadoc-Figure] methods and provides `toScreenX(lon)` / `toScreenY(lat)` — the only thing a figure needs to draw geographic coordinates on the canvas. Map state (zoom, center) is copied from the parent `GeoMapContext` at creation time.

## How it works

**State.** Three fields: `zoom` ([`MapZoom`][geo-mapzoom]), `centerPx` / `centerPy` (world pixel coordinates of the map center at this zoom). Plus the layer `width`/`height`, inherited from `FigureContext`.

**Conversion.** Lat/lon → layer pixel coordinates. `MapZoom.pixelX(lon)` gives global X in the OSM tile system, we subtract the map center (getting offset from center), then add `width/2` (layer center). Same for Y.

## Features and limitations

- **Base class for other figure contexts.** [`GeoPositionFigure.PositionContext`](GeoPositionFigure) and [`GeoTrackFigure.TrackContext`](GeoTrackFigure) extend it, adding their own properties (color, size, line).
- **Fields are mutable** (`public`, not final) — subclasses can override them (though in practice they do not). They could be sealed, but this is a simplification for the figure pattern.
- **Y is inverted correctly** — thanks to `MapZoom.pixelY(lat)` (Mercator y grows south, matching top-to-bottom pixel y).
- **Depends on `GeoMapIndicator.GeoMapContext`** — the figure context knows the parent type. This is normal practice for typed figures in the SDK.

[javadoc-Figure]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/figures/Figure.html
[geo-mapzoom]: https://github.com/abricos-platform/org.abricos.geo




