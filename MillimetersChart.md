# MillimetersChart

[Up](Code) | [Previous](EllipseIndicator) | [Next](SlopeDetector) | [Русский](RU-MillimetersChart)

## Full source code with brief explanations

Below is the full source code of the class in documentation form. Comments inside the block explain the purpose of class parts, but they are not stored in the working file [MillimetersChart.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/charts/MillimetersChart.java): production code stays clean, and explanations live in the wiki.

```java
package com.velitask.plugin.official.charts;

import org.abricos.geo.GeoUtils;

/*
 * mm↔pixels converter for charts. Accepts layer dimensions, geo zoom (for
 * calculating mm/pixel at latitude), center in mm, and X/Y scales. Used by
 * SpeedChart and SlopeChart to build a window around the current position.
 */
public class MillimetersChart {

    private final int mWidth;
    private final int mHeight;
    private final int mGeoZoom;

    /* Base coefficient: millimeters per 1 pixel at the selected geo zoom. */
    private final long mMmPerPixel;

    private final long mCenterMmX;
    private final long mCenterMmY;

    /* Window size in millimeters with scale applied. */
    private final long mMmWidth;
    private final long mMmHeight;

    /* Window bounds in millimeters: [min, max] around center. */
    private final long mMinMmX;
    private final long mMaxMmX;

    private final long mMinMmY;
    private final long mMaxMmY;

    /* Conversion coefficients mm → pixels for each axis. */
    private final double mKoefX;
    private final double mKoefY;

    /* Extra multipliers — allow stretching Y more than X (for the slope chart). */
    private final int mScaleX;
    private final int mScaleY;

    /*
     * Constructor. geoZoom + latitude → MmPerPixel through GeoUtils.calcMetersPerPixel
     * (accounting for latitude — at high latitudes a degree is shorter). Center and scale
     * define the window.
     */
    public MillimetersChart(
            int width, int height,
            int geoZoom, double latitude,
            long centerMmX, long centerMmY,
            int scaleX, int scaleY
    ) {
        mWidth = width;
        mHeight = height;
        mGeoZoom = geoZoom;
        mCenterMmX = centerMmX;
        mCenterMmY = centerMmY;

        /* Basic value: meters/pixel × 1000 = mm/pixel. */
        mMmPerPixel = ((Double) (GeoUtils.calcMetersPerPixel(geoZoom) * 1000d)).longValue();

        /* Protection from scale=0. */
        mScaleX = scaleX != 0 ? scaleX : 1;
        mScaleY = scaleY != 0 ? scaleY : 1;

        /* X window — width × (mmPerPx / scaleX). The larger the scale, the denser it is. */
        mMmWidth = mWidth * (long) ((double) mMmPerPixel / (double) mScaleX);
        mMinMmX = centerMmX - mMmWidth / 2;
        mMaxMmX = mMinMmX + mMmWidth;

        mMmHeight = mHeight * (long) ((double) mMmPerPixel / (double) mScaleY);
        mMinMmY = centerMmY - mMmHeight / 2;
        mMaxMmY = mMinMmY + mMmHeight;

        /* Inverse coefficients: pixels per mm. */
        mKoefX = (double) mWidth / (double) mMmWidth;
        mKoefY = (double) mHeight / (double) mMmHeight;
    }

    public int getGeoZoom() { return mGeoZoom; }
    public int getWidth() { return mWidth; }
    public int getHeight() { return mHeight; }
    public long getMmPerPixel() { return mMmPerPixel; }
    public long getMinMmX() { return mMinMmX; }
    public long getMaxMmX() { return mMaxMmX; }
    public long getMmWidth() { return mMmWidth; }
    public long getMinMmY() { return mMinMmY; }
    public long getMaxMmY() { return mMaxMmY; }
    public long getMmHeight() { return mMmHeight; }

    /* Conversion mm → pixel X: offset from minMmX × coefficient. */
    public int convertMmToPxX(long mm) {
        return (int) (mKoefX * (mm - mMinMmX));
    }

    /*
     * Conversion mm → pixel Y: INVERSION — pixel Y grows downward,
     * while height (elevation) grows upward. height − koef × offset.
     */
    public int convertMmToPxY(long mm) {
        return (int) (mHeight - mKoefY * (mm - mMinMmY));
    }
}
```

## Purpose

`MillimetersChart` is a "millimeters ↔ pixels" converter for chart indicators. It is used by [`SpeedChartIndicator`](SpeedChartIndicator) and [`SlopeChartIndicator`](SlopeChartIndicator) to compute the display window around the current position and convert atom coordinates (stored in millimeters) into layer pixels.

## How it works

**Data.** Input — layer size (px), geo zoom (defines mm/px at the current latitude through [`GeoUtils.calcMetersPerPixel`](https://github.com/abricos-platform/org.abricos.geo)), window center in millimeters (`centerMmX`, `centerMmY`), and independent X/Y scales (`scaleX`, `scaleY`). Internally, it calculates the base mm/px, then window bounds in mm and inverse coefficients for conversion.

**API.** Getters for window dimensions (`getMinMmX`/`getMaxMmX`/...) — for building SQL range queries. Conversion `convertMmToPxX(mm)` — linear from `minMmX`. Conversion `convertMmToPxY(mm)` — **inverted**: pixel Y grows downward, mm elevation grows upward, so `height - koef × (mm - minMmY)`.

**Usage.** Thin wrapper without state changes (immutable after constructor). Created per frame inside the main indicator's render(), not cached.

## Features and limitations

- **Immutable class** — all fields are `final`, the constructor performs all calculations immediately. Safe to create every frame.
- **`scaleX = 1, scaleY = N`** — typical SlopeChart pattern (reality on X, stretching on Y to make relief clearer). SpeedChart uses `1, 1` (X=geo, Y separately through speedScale).
- **`scale = 0` is protected through `?: 1`** — otherwise division by zero in `mmWidth/Height`.
- **`LAT_EQUATOR`** in both chart users is a simplification; see [`SpeedChartIndicator`](SpeedChartIndicator) Caveats.
- **No reverse conversion px → mm** — chart indicators only draw and do not react to clicks.




