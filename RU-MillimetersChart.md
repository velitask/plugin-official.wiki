# MillimetersChart

[Вверх](RU-Code) | [Предыдущий](RU-EllipseIndicator) | [Следующий](RU-SlopeDetector) | [English](MillimetersChart)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [MillimetersChart.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/charts/MillimetersChart.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.charts;

import org.abricos.geo.GeoUtils;

/*
 * Конвертер мм↔пиксели для графиков. Принимает размеры слоя, geo-zoom (для
 * расчёта mm/pixel на широте), центр в мм и масштабы по X/Y. Используется
 * SpeedChart и SlopeChart для построения окна вокруг текущей позиции.
 */
public class MillimetersChart {

    private final int mWidth;
    private final int mHeight;
    private final int mGeoZoom;

    /* Базовый коэффициент: миллиметры на 1 пиксель при выбранном geo-zoom. */
    private final long mMmPerPixel;

    private final long mCenterMmX;
    private final long mCenterMmY;

    /* Размер окна в миллиметрах с учётом scale. */
    private final long mMmWidth;
    private final long mMmHeight;

    /* Границы окна в миллиметрах: [min, max] вокруг центра. */
    private final long mMinMmX;
    private final long mMaxMmX;

    private final long mMinMmY;
    private final long mMaxMmY;

    /* Коэффициенты пересчёта мм → пиксели по каждой оси. */
    private final double mKoefX;
    private final double mKoefY;

    /* Дополнительные множители — позволяют растянуть Y больше чем X (для slope-чарта). */
    private final int mScaleX;
    private final int mScaleY;

    /*
     * Конструктор. geoZoom + latitude → MmPerPixel через GeoUtils.calcMetersPerPixel
     * (с учётом широты — на больших широтах градус короче). Центр и scale
     * определяют окно.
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

        /* Базовое: метры/пиксель × 1000 = мм/пиксель. */
        mMmPerPixel = ((Double) (GeoUtils.calcMetersPerPixel(geoZoom) * 1000d)).longValue();

        /* Защита от scale=0. */
        mScaleX = scaleX != 0 ? scaleX : 1;
        mScaleY = scaleY != 0 ? scaleY : 1;

        /* Окно по X — width × (mmPerPx / scaleX). Чем больше scale — тем плотнее. */
        mMmWidth = mWidth * (long) ((double) mMmPerPixel / (double) mScaleX);
        mMinMmX = centerMmX - mMmWidth / 2;
        mMaxMmX = mMinMmX + mMmWidth;

        mMmHeight = mHeight * (long) ((double) mMmPerPixel / (double) mScaleY);
        mMinMmY = centerMmY - mMmHeight / 2;
        mMaxMmY = mMinMmY + mMmHeight;

        /* Обратные коэффициенты: пиксели на мм. */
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

    /* Конверсия мм → пиксель X: смещение от minMmX × коэффициент. */
    public int convertMmToPxX(long mm) {
        return (int) (mKoefX * (mm - mMinMmX));
    }

    /*
     * Конверсия мм → пиксель Y: ИНВЕРСИЯ — пиксельная Y растёт вниз,
     * а высота (elevation) вверх. height − koef × смещение.
     */
    public int convertMmToPxY(long mm) {
        return (int) (mHeight - mKoefY * (mm - mMinMmY));
    }
}
```

## Назначение

`MillimetersChart` — конвертер «миллиметры ↔ пиксели» для chart-индикаторов. Используется [`SpeedChartIndicator`](RU-SpeedChartIndicator) и [`SlopeChartIndicator`](RU-SlopeChartIndicator) чтобы вычислить окно отображения вокруг текущей позиции и переводить координаты атомов (хранятся в миллиметрах) в пиксели слоя.

## Как работает

**Данные.** На вход — размер слоя (px), geo-zoom (определяет mm/px на текущей широте через [`GeoUtils.calcMetersPerPixel`](https://github.com/abricos-platform/org.abricos.geo)), центр окна в миллиметрах (`centerMmX`, `centerMmY`) и независимые масштабы по X/Y (`scaleX`, `scaleY`). Внутри считается базовый mm/px и из него — границы окна в мм и обратные коэффициенты для конверсии.

**API.** Геттеры на размеры окна (`getMinMmX`/`getMaxMmX`/...) — для построения SQL range-query. Конверсия `convertMmToPxX(mm)` — линейная от `minMmX`. Конверсия `convertMmToPxY(mm)` — **инвертированная**: пиксельная Y растёт вниз, mm-высота вверх, поэтому `height - koef × (mm - minMmY)`.

**Применение.** Тонкая обёртка без состояния (immutable после конструктора). Создаётся per-frame внутри render() основного индикатора, не кешируется.

## Особенности и ограничения

- **Класс immutable** — все поля `final`, конструктор делает все расчёты сразу. Безопасно создавать каждый кадр.
- **`scaleX = 1, scaleY = N`** — типовой паттерн SlopeChart (по X reality, по Y растяжение для наглядности рельефа). SpeedChart использует `1, 1` (X=geo, Y отдельно через speedScale).
- **`scale = 0` защищён через `?: 1`** — иначе деление на ноль в `mmWidth/Height`.
- **`LAT_EQUATOR`** в обоих использующих chart'ах — упрощение, см. [`SpeedChartIndicator`](RU-SpeedChartIndicator) Caveats.
- **Нет обратной конверсии px → mm** — chart-индикаторы только рисуют, не реагируют на клик.





