# MillimetersChart

[Вверх](RU-Code) | [Предыдущий](RU-SlopeGroupAtom) | [Следующий](RU-SliderTimeMode) | [English](MillimetersChart)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [MillimetersChart.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/charts/MillimetersChart.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.charts;

import org.abricos.geo.GeoUtils;

/*
 * Преобразование «миллиметры -> пиксели» для графиков вокруг текущей точки.
 * Окно строится вокруг центра (centerMmX, centerMmY), масштаб задаётся уровнем карты.
 */
public class MillimetersChart {

    /* Размер области в пикселях. */
    private final int mWidth;
    private final int mHeight;
    /* Уровень масштаба карты, от которого зависит число миллиметров в пикселе. */
    private final int mGeoZoom;

    /* Миллиметров на пиксель при масштабе 1:1 (для экватора). */
    private final long mMmPerPixel;

    /* Центр окна в миллиметрах по X (дистанция) и по Y (высота). */
    private final long mCenterMmX;

    private final long mCenterMmY;

    /* Размер окна в миллиметрах. */
    private final long mMmWidth;
    private final long mMmHeight;

    /* Границы окна по X в миллиметрах. */
    private final long mMinMmX;
    private final long mMaxMmX;

    /* Границы окна по Y в миллиметрах. */
    private final long mMinMmY;
    private final long mMaxMmY;

    /* Коэффициенты «пикселей на миллиметр». */
    private final double mKoefX;
    private final double mKoefY;

    /* Множители масштаба по осям: во сколько раз растянуть ось относительно 1:1. */
    private final int mScaleX;
    private final int mScaleY;

    /*
     * Параметр latitude принимается, но в расчёте не используется:
     * миллиметры на пиксель берутся для экватора.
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

        /* Миллиметры на пиксель из уровня масштаба; дробная часть отбрасывается. */
        mMmPerPixel = ((Double) (GeoUtils.calcMetersPerPixel(geoZoom) * 1000d)).longValue();

        /* Нулевой множитель заменяется на 1. */
        mScaleX = scaleX != 0 ? scaleX : 1;
        mScaleY = scaleY != 0 ? scaleY : 1;

        /* Ширина окна в мм: пиксели * мм на пиксель / множитель X; середина окна - центр. */
        mMmWidth = mWidth * (long) ((double) mMmPerPixel / (double) mScaleX);
        mMinMmX = centerMmX - mMmWidth / 2;
        mMaxMmX = mMinMmX + mMmWidth;

        /* То же по Y. */
        mMmHeight = mHeight * (long) ((double) mMmPerPixel / (double) mScaleY);
        mMinMmY = centerMmY - mMmHeight / 2;
        mMaxMmY = mMinMmY + mMmHeight;

        /* Пикселей на миллиметр. */
        mKoefX = (double) mWidth / (double) mMmWidth;
        mKoefY = (double) mHeight / (double) mMmHeight;
    }

    public int getGeoZoom() {
        return mGeoZoom;
    }

    public int getWidth() {
        return mWidth;
    }

    public int getHeight() {
        return mHeight;
    }

    public long getMmPerPixel() {
        return mMmPerPixel;
    }

    public long getMinMmX() {
        return mMinMmX;
    }

    public long getMaxMmX() {
        return mMaxMmX;
    }

    public long getMmWidth() {
        return mMmWidth;
    }

    public long getMinMmY() {
        return mMinMmY;
    }

    public long getMaxMmY() {
        return mMaxMmY;
    }

    public long getMmHeight() {
        return mMmHeight;
    }

    /* X в пикселях: левая граница окна - 0. */
    public int convertMmToPxX(long mm) {
        return (int) (mKoefX * (mm - mMinMmX));
    }

    /* Y в пикселях с инверсией: большая высота - меньший Y (выше на экране). */
    public int convertMmToPxY(long mm) {
        return (int) (mHeight - mKoefY * (mm - mMinMmY));
    }

}
```

## Назначение

`MillimetersChart` — вспомогательная система координат для графиков [SlopeChartIndicator](RU-SlopeChartIndicator) и [SpeedChartIndicator](RU-SpeedChartIndicator). Она сопоставляет значения в миллиметрах (дистанция по X, высота по Y) пикселям слоя так, чтобы текущая точка была в центре окна.

## Как работает

- Масштаб по умолчанию (1:1) — число миллиметров в одном пикселе веб-меркаторного тайла при уровне `geoZoom`: `GeoUtils.calcMetersPerPixel(geoZoom) * 1000`, дробная часть отбрасывается. Для некоторых уровней:

| `geoZoom` | 8 | 10 | 12 | 14 | 16 | 19 |
|---|---|---|---|---|---|---|
| мм на пиксель | 611 496 | 152 874 | 38 218 | 9 554 | 2 388 | 298 |

- Множители `scaleX` и `scaleY` растягивают оси: окно по оси занимает `размер_в_пикселях * (long)(mmPerPixel / scale)` миллиметров, то есть при `scaleY = 10` один пиксель по высоте соответствует десятой части `mmPerPixel`. Нулевой множитель заменяется на 1.
- Окно: `minMmX = centerMmX - mmWidth / 2`, `maxMmX = minMmX + mmWidth`; по Y аналогично.
- `convertMmToPxX(mm)` возвращает `(int)(koefX * (mm - minMmX))`, где `koefX = width / mmWidth`.
- `convertMmToPxY(mm)` возвращает `(int)(height - koefY * (mm - minMmY))`: ось Y инвертирована, большая высота выше на экране.
- Геттеры (`getMinMmX()`, `getMaxMmX()`, `getMmPerPixel()` и др.) нужны индикаторам для расчёта запасной зоны запроса данных.

## Особенности и ограничения

- **Параметр `latitude` не используется.** Конструктор принимает широту, но вызывает `GeoUtils.calcMetersPerPixel(geoZoom)` без неё, то есть считает для экватора. Фактическое поведение: масштаб зависит только от `geoZoom`, поправка на широту не применяется. Оба индикатора передают `GeoUtils.LAT_EQUATOR`, поэтому на результат это не влияет.
- Значения вне окна не обрезаются: координаты могут выходить за пределы слоя, обрезка остаётся за `Graphics2D`.
- Нулевая ширина или высота окна приводит к делению на ноль (`koef` становится бесконечностью или `NaN`); индикаторы вызывают класс с размерами слоя.
- Округление `mmPerPixel` и `(long)(mmPerPixel / scale)` до целых миллиметров делает масштаб немного неточным на больших `geoZoom` и больших множителях.
- Класс не хранит данные трека: только геометрию окна.
