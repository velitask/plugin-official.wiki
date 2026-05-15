# GeoTrackFigure

[Вверх](RU-Code) | [Предыдущий](RU-GeoPositionFigure) | [English](GeoTrackFigure)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GeoTrackFigure.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/geo/GeoTrackFigure.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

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
 * Figure для GeoMapIndicator: линия трека по всем точкам geo-сенсора.
 * Точки фильтруются по zoom (для упрощения детализации) и кешируются.
 */
public class GeoTrackFigure extends Figure<GeoFigureContext> {

    public static final String NAME = "track";

    private static final String KEY = GeoMapIndicator.KEY + "." + NAME;

    private final GeoSensorProperty mGeoSensor = new GeoSensorProperty();

    {
        /*
         * Кастомный manager "track": все точки этого sensor для заданного
         * zoom-уровня. Кеш byParams — повторный запрос с тем же sensorId+zoom
         * берётся из кеша (треки могут быть тысячи точек).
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
         * Дефолты для линии трека: красная, толщина 5, диапазон толщины 1..30.
         * setRange/setDefault/set — runtime-установка значений в инстансе LineProperty.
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
     * Render: запрашивает все точки трека на подходящем zoom, проектирует
     * каждую через toScreenX/Y, рисует ломаную drawLine(prev, curr).
     */
    @Override
    public void render(GeoFigureContext baseCtx) {
        TrackContext ctx = (TrackContext) baseCtx;
        if (ctx.indicator.zoom == null || ctx.sensorId == 0) {
            return;
        }

        /*
         * approximateZoom: sensor сам решает какой zoom-уровень кеша
         * подходит лучше всего (геосенсор может хранить треки на нескольких
         * уровнях детализации).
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

        /* Толщина с учётом scale канваса. */
        float strokeWidth = (float) (ctx.line.thickness * ctx.scale);
        g.setStroke(buildStroke(strokeWidth, ctx.line.dashPattern));

        /*
         * Проход по точкам: сохраняем prev, рисуем drawLine от prev к curr.
         * Первая точка только запоминается (prev == MIN_VALUE — пропускается).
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
     * Helper: строит BasicStroke с dash-pattern или solid (как в LineIndicator).
     * ROUND-cap для плавных стыков на ломаной — важно на крутых поворотах.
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

    /* Контекст с снимками. */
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

## Назначение

`GeoTrackFigure` — figure для [`GeoMapIndicator`](RU-GeoMapIndicator), отрисовывающая полный трек по точкам geo-сенсора как ломаную линию на карте. Дефолтные настройки — красная линия толщиной 5px (классический «red track on map»).

## Как работает

**Данные.** Свой [`GeoSensorProperty`][javadoc-GeoSensorProperty] с кастомным manager `"track"` — `WHERE zoom = {zoom}` (sensor хранит трек на нескольких уровнях детализации, выбираем подходящий через `approximateZoom`). Кеш `byParams` (sensorId + zoom) — повторный запрос с теми же параметрами берётся из кеша; треки могут быть тысячи точек, повторное чтение из БД дорого.

**Настройки.** Два свойства: источник geo и [`LineProperty`][javadoc-LineProperty] (цвет, толщина, dash-pattern). Дефолты переопределены в init-блоке: красный, 5px, диапазон 1..30.

**Рисование.** `approximateZoom(currentZoom)` → подходящий zoom-уровень → `queryList("track", params)`. Каждая точка проектируется через [`GeoFigureContext.toScreenX/Y`](RU-GeoFigureContext). Линия — последовательные `drawLine(prev, curr)`. `BasicStroke` с CAP_ROUND/JOIN_ROUND для плавных стыков на крутых поворотах.

## Особенности и ограничения

- **`approximateZoom`** — sensor сам решает какой zoom-уровень кеша лучше подходит. Для маленького масштаба карты (далёкий обзор) выбирается грубый уровень, для близкого обзора — детальный. Прозрачно для figure.
- **Кеш `byParams` критичен.** Без него при каждом render() из БД читается весь трек — сотни мс на больших треках. Сейчас читается раз, потом из памяти.
- **Минимум 2 точки.** Меньше — не рисует ничего; не из чего строить ломаную.
- **Без compaction.** Все полученные точки рисуются как `drawLine`. На очень больших треках (10k+ точек на близком zoom) может тормозить — потенциальная оптимизация: визуальный simplify (drop точек ближе 1px от предыдущей).
- **Нет анимации «по мере проигрывания»** — трек целиком виден всегда. Для «нарастающего» трека нужна другая figure с фильтром по `timeRaw <= player.time`.

[javadoc-GeoSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/GeoSensorProperty.html
[javadoc-LineProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/LineProperty.html





