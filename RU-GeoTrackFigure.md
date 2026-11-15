# GeoTrackFigure

[Вверх](RU-Code) | [Предыдущий](RU-GeoFigureContext) | [Следующий](RU-GeoPositionFigure) | [English](GeoTrackFigure)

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
import com.velitask.sdk.properties.VisibleProperty;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.geom.Point2D;
import java.util.List;

/* Фигура «Трек»: линия GPS-трека поверх карты. */
public class GeoTrackFigure extends Figure<GeoFigureContext> {

    /* Имя фигуры (поле type в JSON фигуры). */
    public static final String NAME = "track";

    /* Префикс ключей локализации. */
    private static final String KEY = GeoMapIndicator.KEY + "." + NAME;

    /* Гео-сенсор фигуры; запрос track отдаёт точки трека для зума. */
    private final GeoSensorProperty mGeoSensor = new GeoSensorProperty();

    {
        mGeoSensor.query("track")
                /* Нужна упрощённая копия трека на выбранном масштабе, а не только точные атомы. */
                .anyLevel()
                .where("zoom = {zoom}")
                .orderBy("timeRaw")
                .cache(DataCacheRule.byParams())
                .cacheSize(2)
                .buildList();
    }

    /* Линия трека: цвет, толщина, стиль, паттерн штриха. */
    private final LineProperty mLine = new LineProperty();

    {
        /* Цвет по умолчанию красный (200, 0, 0). */
        mLine.getColor().setDefault(new Color(200, 0, 0));
        mLine.getColor().set(new Color(200, 0, 0));
        /* Толщина 1..30, по умолчанию 5. */
        mLine.getThickness().setRange(1, 30);
        mLine.getThickness().setDefault(5);
        mLine.getThickness().set(5);
    }

    /* «Только пройденный путь»: рисовать трек только до текущей позиции. */
    private final VisibleProperty mPassedOnly = new VisibleProperty() {
        {
            setDefault(false);
            set(false);
        }

        @Override
        public String getName() {
            return "passedOnly";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".passedOnly.title");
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
    /* Сохраняются три свойства: Geo, line, passedOnly. */
    public IProperty[] defineProperties() {
        return new IProperty[]{mGeoSensor, mLine, mPassedOnly};
    }

    @Override
    /* В панели видны линия и «Только пройденный путь». */
    public void configureDisplay(DisplayConfig config) {
        config.set(mLine, PropertyGroup.APPEARANCE);
        config.set(mPassedOnly, PropertyGroup.APPEARANCE);
    }

    @Override
    /* Выбирает точки трека и рисует ломаную в экранных координатах. */
    public void render(GeoFigureContext baseCtx) {
        TrackContext ctx = (TrackContext) baseCtx;
        if (ctx.indicator.zoom == null || ctx.position.sensorId == 0) {
            return;
        }

        /* Берётся ближайший доступный зум данных трека. */
        int actualZoom = ctx.position.approximateZoom(ctx.zoom.getLevel());
        DataParams params = DataParams.of("sensorId", ctx.position.sensorId)
                .set("zoom", actualZoom);
        List<GeoSensorAtom> points = ctx.position.queryList("track", params);
        if (points == null || points.size() < 2) {
            return;
        }

        Graphics2D g = ctx.graphics;
        g.setColor(ctx.line.color);

        float strokeWidth = (float) (ctx.line.thickness * ctx.scale);
        g.setStroke(buildStroke(strokeWidth, ctx.line.dashPattern));

        /* С passedOnly трек обрывается на текущей позиции: последний отрезок тянется до интерполированной точки. */
        int upTo = points.size();
        Point2D.Double tail = null;
        if (ctx.passedOnly.value) {
            long rawTime = ctx.position.rawTime;
            int idx = lowerBoundByTimeRaw(points, rawTime);
            upTo = Math.min(idx + 1, points.size());
            GeoSensorAtom curr = points.get(Math.min(idx, points.size() - 1));
            /* Хвост до текущей позиции - только если следующая точка продолжает запись (нет паузы между ними). */
            if (idx + 1 < points.size() && curr.continuesWith(points.get(idx + 1))) {
                tail = ctx.toScreen(curr.calcLat(rawTime), curr.calcLon(rawTime));
            }
        }

        /* Ломаная из отрезков между последовательными точками. */
        int prevX = Integer.MIN_VALUE, prevY = Integer.MIN_VALUE;
        for (int i = 0; i < upTo; i++) {
            GeoSensorAtom p = points.get(i);
            Point2D.Double pt = ctx.toScreen(p.lat, p.lon);
            int sx = (int) pt.x;
            int sy = (int) pt.y;
            if (prevX != Integer.MIN_VALUE) {
                g.drawLine(prevX, prevY, sx, sy);
            }
            prevX = sx;
            prevY = sy;
        }
        if (tail != null && prevX != Integer.MIN_VALUE) {
            g.drawLine(prevX, prevY, (int) tail.x, (int) tail.y);
        }
    }

    /* Бинарный поиск последней точки не позже заданного времени. */
    private static int lowerBoundByTimeRaw(List<GeoSensorAtom> points, long t) {
        int lo = 0;
        int hi = points.size();
        while (lo < hi) {
            int mid = (lo + hi) >>> 1;
            if (points.get(mid).timeRaw <= t) {
                lo = mid + 1;
            } else {
                hi = mid;
            }
        }
        return Math.max(0, lo - 1);
    }

    /* Штрих из паттерна «длина,пробел,...»; при пустом или неверном паттерне — сплошная линия. */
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

    /* Контекст фигуры: значения свойств на кадре. */
    public class TrackContext extends GeoFigureContext {

        public final GeoSensorProperty.GeoSensorContext position;
        public final LineProperty.LineContext line;
        public final VisibleProperty.BooleanContext passedOnly;

        public TrackContext(GeoMapIndicator.GeoMapContext indCtx) {
            super(indCtx);
            position = mGeoSensor.createContext(indCtx);
            line = mLine.createContext(indCtx);
            passedOnly = mPassedOnly.createContext(indCtx);
        }
    }

    @Override
    /* Создание контекста по контексту индикатора. */
    public GeoFigureContext createContext(IndicatorContext indCtx) {
        TrackContext ctx = new TrackContext((GeoMapIndicator.GeoMapContext) indCtx);
        return ctx;
    }

}
```

## Назначение

`GeoTrackFigure` рисует на карте линию GPS-трека выбранного гео-сенсора. Это одна из двух фигур, которые [GeoMapIndicator](RU-GeoMapIndicator) добавляет по умолчанию. Линия настраивается как обычная линия (цвет, толщина, стиль, паттерн), а флаг «Только пройденный путь» оставляет видимой лишь часть трека до текущего момента.

## Как работает

**Данные.** `GeoSensorProperty` с запросом `track` (`anyLevel()`, `zoom = {zoom}`, сортировка по `timeRaw`, кэш на два набора параметров) возвращает список `GeoSensorAtom`. Вызов `anyLevel()` снимает ограничение запроса точными атомами: трек читается из упрощённых копий на нужном масштабе, уровень выбирает условие `zoom = {zoom}`. Зум запроса — `ctx.position.approximateZoom(ctx.zoom.getLevel())`, то есть ближайший доступный набор точек. Если точек меньше двух, `sensorId == 0` или зум индикатора `null`, ничего не рисуется. Текущее время берётся из `ctx.position.rawTime`.

**Настройки.** Три свойства, сохраняемые в JSON фигуры: `Geo`, `line` и `passedOnly`. `line` — `LineProperty` (цвет по умолчанию (200, 0, 0), толщина 1..30 с умолчанием 5, стиль «Сплошная»). `passedOnly` — `VisibleProperty`, по умолчанию выключен. Свойство `Geo` не объявлено в `configureDisplay()`, поэтому в списке настроек фигуры отдельной строкой не выводится.

**Рисование.** Толщина умножается на `scale` слоя. Штрих строится из `dashPattern` с круглыми концами и соединениями. Каждая точка переводится методом `toScreen(lat, lon)` ([GeoFigureContext](RU-GeoFigureContext)) и приводится к целым пикселям, затем соседние точки соединяются `drawLine`. При включённом `passedOnly` берутся точки до текущей включительно, а последний отрезок идёт к интерполированной позиции (`calcLat` / `calcLon`), но только если следующая точка продолжает ту же запись (`continuesWith`); в паузе записи и на последней точке «хвоста» нет, линия кончается на последней точке до паузы. Сама ломаная паузами не разрывается: соседние точки трека соединяются всегда.

## Особенности и ограничения

- Линия рисуется отрезками по целым координатам: при очень малых масштабах отрезки могут превращаться в ступеньки.
- Весь трек проходится на каждом кадре, без отсечения по видимой области; для длинных треков стоимость кадра растёт линейно.
- Паттерн штриха принимает числа через запятую; любое нечисловое или неположительное значение даёт сплошную линию.
- `Geo` фигуры и `Geo` индикатора — независимые свойства; у каждого свой выбранный источник (в шаблоне источник подбирается заново).
- Порядок фигур в списке определяет порядок рисования: фигуры, добавленные позже, рисуются поверх.
