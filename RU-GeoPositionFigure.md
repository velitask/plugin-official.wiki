# GeoPositionFigure

[Вверх](RU-Code) | [Предыдущий](RU-GeoTrackFigure) | [Следующий](RU-GeoPlaceBoundaryFigure) | [English](GeoPositionFigure)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GeoPositionFigure.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/geo/GeoPositionFigure.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.geo;

import com.velitask.plugin.official.GeoMapIndicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.data.GeoSensorAtom;
import com.velitask.sdk.figures.Figure;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DisplayHint;
import com.velitask.sdk.properties.GeoSensorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.SizeProperty;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.geom.Point2D;

/* Фигура «Маркер позиции»: кружок на текущей позиции. */
public class GeoPositionFigure extends Figure<GeoFigureContext> {

    /* Имя фигуры (поле type в JSON фигуры). */
    public static final String NAME = "position";

    /* Префикс ключей локализации. */
    private static final String KEY = GeoMapIndicator.KEY + "." + NAME;

    /* Гео-сенсор фигуры; из него берётся текущая точка. */
    private final GeoSensorProperty mGeoSensor = new GeoSensorProperty();

    /* Имя свойства заливки. */
    private static final String FILL_COLOR = "fillColor";
    /* Заливка маркера, по умолчанию синяя (0, 0, 200). */
    private final ColorProperty mFillColor = new ColorProperty(
            new Color(0, 0, 200),
            FILL_COLOR,
            localized(KEY + "." + FILL_COLOR + ".title")
    );

    /* Имя свойства обводки. */
    private static final String BORDER_COLOR = "borderColor";
    /* Обводка маркера, по умолчанию белая. */
    private final ColorProperty mBorderColor = new ColorProperty(
            Color.WHITE,
            BORDER_COLOR,
            localized(KEY + "." + BORDER_COLOR + ".title")
    );

    /* Диаметр маркера в пикселях: 4..100, по умолчанию 30. */
    private final SizeProperty mSize = new SizeProperty() {
        {
            setRange(4, 100);
        }

        @Override
        public Integer getDefault() {
            return 30;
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
    /* Сохраняются Geo, fillColor, borderColor, size. */
    public IProperty[] defineProperties() {
        return new IProperty[]{mGeoSensor, mFillColor, mBorderColor, mSize};
    }

    @Override
    /* Размер показывается как счётчик со стрелками. */
    public void configureDisplay(DisplayConfig config) {
        config.set(mFillColor, PropertyGroup.APPEARANCE);
        config.set(mBorderColor, PropertyGroup.APPEARANCE);
        config.set(mSize, PropertyGroup.APPEARANCE, DisplayHint.SPINNER);
    }

    @Override
    /* Берёт текущую точку, переводит в экранную и рисует круг с обводкой. */
    public void render(GeoFigureContext baseCtx) {
        PositionContext ctx = (PositionContext) baseCtx;
        if (ctx.zoom == null || ctx.position.sensorId == 0) {
            return;
        }

        /* Атом на время кадра; в паузе записи - последний атом до паузы. */
        GeoSensorAtom atom = ctx.position.queryAtomOrBefore();
        if (atom == null) {
            return;
        }

        /* Координаты интерполируются на время кадра. */
        double lat = atom.calcLat(ctx.position.rawTime);
        double lon = atom.calcLon(ctx.position.rawTime);
        Point2D.Double pt = ctx.toScreen(lat, lon);
        int cx = (int) pt.x;
        int cy = (int) pt.y;

        /* Диаметр умножается на масштаб слоя; обводка шириной 2 с учётом масштаба. */
        int size = Math.max(1, (int) Math.round(ctx.size * ctx.scale));
        int x = cx - size / 2;
        int y = cy - size / 2;

        Graphics2D g = ctx.graphics;
        g.setColor(ctx.fill);
        g.fillOval(x, y, size, size);

        g.setColor(ctx.border);
        g.setStroke(new BasicStroke((float) Math.max(1, 2 * ctx.scale)));
        g.drawOval(x, y, size, size);
    }

    @Override
    /* Создание контекста по контексту индикатора. */
    public GeoFigureContext createContext(IndicatorContext indCtx) {
        PositionContext ctx = new PositionContext((GeoMapIndicator.GeoMapContext) indCtx);
        return ctx;
    }

    /* Контекст фигуры: значения свойств на кадре. */
    public class PositionContext extends GeoFigureContext {

        public final GeoSensorProperty.GeoSensorContext position;
        public final Color fill;
        public final Color border;
        public final int size;

        public PositionContext(GeoMapIndicator.GeoMapContext indCtx) {
            super(indCtx);
            position = mGeoSensor.createContext(indCtx);
            fill = mFillColor.get(indCtx);
            border = mBorderColor.get(indCtx);
            size = mSize.get(indCtx);
        }
    }

}
```

## Назначение

`GeoPositionFigure` рисует на карте круглый маркер текущей позиции: залитый кружок с обводкой. Вместе с [GeoTrackFigure](RU-GeoTrackFigure) входит в набор фигур [GeoMapIndicator](RU-GeoMapIndicator) по умолчанию. Если центр карты следует за носителем, маркер стоит в центре кадра (или в нижней трети, если выбрано такое положение).

## Как работает

**Данные.** Из `GeoSensorProperty` через `ctx.position.queryAtomOrBefore()` читается `GeoSensorAtom` текущего момента: атом, покрывающий время кадра, а в паузе записи (стоянка, автопауза прибора) — последний атом до паузы, поэтому маркер не пропадает и стоит на последней точке до паузы. Если зум индикатора `null`, `sensorId == 0` или атома нет (вне записи), фигура ничего не рисует. Широта и долгота вычисляются как `atom.calcLat(rawTime)` и `atom.calcLon(rawTime)` — интерполяция внутри окна атома на время кадра.

**Настройки.** Четыре свойства в JSON фигуры: `Geo`, `fillColor` (синий (0, 0, 200)), `borderColor` (белый) и `size` (`SizeProperty`, диапазон 4..100, по умолчанию 30). Цвета читаются как `mFillColor.get(indCtx)`, размер — как `mSize.get(indCtx)`.

**Рисование.** `toScreen(lat, lon)` с интерполированными координатами ([GeoFigureContext](RU-GeoFigureContext)) даёт центр маркера. Диаметр равен `size × scale` (не меньше 1 пикселя). Сначала `fillOval` закрашивает круг, затем `drawOval` рисует обводку толщиной `max(1, 2 × scale)`.

## Особенности и ограничения

- Маркер — всегда круг; поворот карты на него не действует, он не показывает направление движения.
- Координаты маркера интерполируются по `rawTime` так же, как центр карты в [GeoMapIndicator](RU-GeoMapIndicator) (`calcLat` / `calcLon`), поэтому маркер не отстаёт от центра между точками трека.
- Маркер не обрезается скруглением рамки карты: он рисуется после индикатора, поверх рамки.
- Свойство `Geo` не объявлено в `configureDisplay()`, поэтому в списке настроек фигуры отдельной строкой не выводится.
