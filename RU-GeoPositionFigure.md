# GeoPositionFigure

[Вверх](RU-Code) | [Предыдущий](RU-GeoFigureContext) | [Следующий](RU-GeoTrackFigure) | [English](GeoPositionFigure)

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

/*
 * Figure для GeoMapIndicator: круглый маркер «вы здесь» в текущей геопозиции.
 * Позиция читается из своего GeoSensorProperty (может быть тот же sensor что
 * у GeoMap или другой).
 */
public class GeoPositionFigure extends Figure<GeoFigureContext> {

    public static final String NAME = "position";

    /* Базовый ключ локализации в namespace GeoMap.position. */
    private static final String KEY = GeoMapIndicator.KEY + "." + NAME;

    /* Свой geo-sensor для маркера (может отличаться от sensor'а карты). */
    private final GeoSensorProperty mGeoSensor = new GeoSensorProperty();

    /* Заливка маркера. По умолчанию синий. */
    private static final String FILL_COLOR = "fillColor";
    private final ColorProperty mFillColor = new ColorProperty(
            new Color(0, 0, 200), FILL_COLOR,
            localized(KEY + "." + FILL_COLOR + ".title"));

    /* Цвет рамки маркера. */
    private static final String BORDER_COLOR = "borderColor";
    private final ColorProperty mBorderColor = new ColorProperty(
            Color.WHITE, BORDER_COLOR,
            localized(KEY + "." + BORDER_COLOR + ".title"));

    /* Размер маркера в пикселях, 4..100, дефолт 30. */
    private final SizeProperty mSize = new SizeProperty() {
        {
            setRange(4, 100);
        }

        @Override
        public Integer getDefault() {
            return 30;
        }
    };

    @Override public String getName() { return NAME; }
    @Override public String getTitle() { return localized(KEY + ".title"); }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{mGeoSensor, mFillColor, mBorderColor, mSize};
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mFillColor, PropertyGroup.APPEARANCE);
        config.set(mBorderColor, PropertyGroup.APPEARANCE);
        config.set(mSize, PropertyGroup.APPEARANCE, DisplayHint.SPINNER);
    }

    /*
     * Render: запрашивает текущий geo-атом, проектирует lat/lon в screen
     * координаты через GeoFigureContext, рисует filled-круг + рамку.
     */
    @Override
    public void render(GeoFigureContext baseCtx) {
        PositionContext ctx = (PositionContext) baseCtx;
        /* Выходим если карта не инициализирована или sensor не привязан. */
        if (ctx.zoom == null || ctx.sensorId == 0) {
            return;
        }

        /* Стандартный UTC → raw-time + preview-clamp. */
        long rawTime = mGeoSensor.convertToRawTime(ctx.indicator.player.time);
        if (ctx.indicator.player.isPreview) {
            rawTime = mGeoSensor.clampToSensorRange(rawTime);
        }
        GeoSensorAtom atom = mGeoSensor.queryAtom(rawTime);
        if (atom == null) {
            return;
        }

        /* lat/lon → screen pixel через helper родителя. */
        int cx = ctx.toScreenX(atom.lon);
        int cy = ctx.toScreenY(atom.lat);

        /* Размер с учётом scale канваса; защита min 1px. */
        int size = Math.max(1, (int) Math.round(ctx.size * ctx.scale));
        int x = cx - size / 2;
        int y = cy - size / 2;

        Graphics2D g = ctx.graphics;
        g.setColor(ctx.fill);
        g.fillOval(x, y, size, size);

        /* Рамка фиксированной толщины 2 (с учётом scale). */
        g.setColor(ctx.border);
        g.setStroke(new BasicStroke((float) Math.max(1, 2 * ctx.scale)));
        g.drawOval(x, y, size, size);
    }

    @Override
    public GeoFigureContext createContext(IndicatorContext indCtx) {
        PositionContext ctx = new PositionContext((GeoMapIndicator.GeoMapContext) indCtx);
        return ctx;
    }

    /* Контекст с снимками всех свойств на момент создания. */
    public class PositionContext extends GeoFigureContext {

        public final long sensorId;
        public final Color fill;
        public final Color border;
        public final int size;

        public PositionContext(GeoMapIndicator.GeoMapContext indCtx) {
            super(indCtx);
            sensorId = mGeoSensor.getSensorId();
            fill = mFillColor.createContext().value;
            border = mBorderColor.createContext().value;
            size = mSize.createContext().value;
        }
    }

}
```

## Назначение

`GeoPositionFigure` — figure для [`GeoMapIndicator`](RU-GeoMapIndicator), отрисовывающая круглый маркер «вы здесь» в текущей геопозиции на карте. Используется как индикация в реальном времени: точка движется по карте вместе с проигрыванием.

## Как работает

**Данные.** Свой [`GeoSensorProperty`][javadoc-GeoSensorProperty] (может совпадать с sensor'ом карты или быть другим — например, основной трек на карте, маркер по другой записи). Запрашивает [`GeoSensorAtom`][javadoc-GeoSensorAtom] на текущее время с UTC→raw переводом и preview-clamp.

**Настройки.** Четыре свойства: источник geo, [`ColorProperty`][javadoc-ColorProperty] заливки, [`ColorProperty`][javadoc-ColorProperty] рамки, [`SizeProperty`][javadoc-SizeProperty] (диаметр маркера, 4..100, default 30, рендерится как `SPINNER`).

**Рисование.** lat/lon из атома проектируется через [`GeoFigureContext.toScreenX/Y`](RU-GeoFigureContext) → пиксельный центр маркера. `fillOval` для заливки, `drawOval` для рамки фиксированной толщины 2px (с учётом canvas scale). Маркер центрируется относительно (cx, cy).

## Особенности и ограничения

- **Свой sensor** независим от sensor'а карты — позволяет показать чужую точку (например, фигуристы на одной карте, каждый со своим маркером).
- **Без атома → не рисует.** Маркер исчезает, когда время плеера за пределами диапазона sensor'а.
- **Размер в base-pixels**, scale применяется при рендере (`size * ctx.scale`). Это даёт «честное» масштабирование при экспорте в 4K и т.п.
- **Рамка `2 * scale`** — захардкожена. Не настраивается; для большего контраста стоит увеличить.

[javadoc-GeoSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/GeoSensorProperty.html
[javadoc-GeoSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/data/GeoSensorAtom.html
[javadoc-ColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/ColorProperty.html
[javadoc-SizeProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/SizeProperty.html





