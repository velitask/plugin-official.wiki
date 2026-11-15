# CompassIndicator

[Вверх](RU-Code) | [Предыдущий](RU-GeoMapIndicator) | [Следующий](RU-RectangleIndicator) | [English](CompassIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [CompassIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/CompassIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.data.GeoSensorAtom;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.GeoSensorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.SvgProperty;
import com.velitask.units.coordinates.Coordinates;
import java.awt.Color;
import java.awt.Graphics2D;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

public class CompassIndicator extends Indicator {

    /* Имя индикатора; полное имя слоя в JSON: com.velitask.plagin.official.compass. */
    public static final String NAME = "compass";

    /* Префикс ключей локализации индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Гео-сенсор: из него берётся направление движения. */
    private final GeoSensorProperty mGeoSensor = new GeoSensorProperty();

    /* Цвет корпуса (по умолчанию 223344). */
    private static final String BODY_COLOR = "bodyColor";
    private final ColorProperty mBodyColor = new ColorProperty(
            new Color(0x22, 0x33, 0x44),
            BODY_COLOR,
            localized(KEY + "." + BODY_COLOR + ".title")
    );

    /* Цвет кольца и делений (по умолчанию белый). */
    private static final String RING_COLOR = "ringColor";
    private final ColorProperty mRingColor = new ColorProperty(
            Color.WHITE,
            RING_COLOR,
            localized(KEY + "." + RING_COLOR + ".title")
    );

    /* Цвет северной части стрелки (по умолчанию CC3333). */
    private static final String NEEDLE_NORTH_COLOR = "needleNorthColor";
    private final ColorProperty mNeedleNorthColor = new ColorProperty(
            new Color(0xcc, 0x33, 0x33),
            NEEDLE_NORTH_COLOR,
            localized(KEY + "." + NEEDLE_NORTH_COLOR + ".title")
    );

    /* Цвет южной части стрелки (по умолчанию DDDDDD). */
    private static final String NEEDLE_SOUTH_COLOR = "needleSouthColor";
    private final ColorProperty mNeedleSouthColor = new ColorProperty(
            new Color(0xdd, 0xdd, 0xdd),
            NEEDLE_SOUTH_COLOR,
            localized(KEY + "." + NEEDLE_SOUTH_COLOR + ".title")
    );

    /* SVG розы компаса: цвета свойств подставляются в элементы по CSS-селекторам. */
    /* Это свойство не сохраняется в JSON и не видно в панели. */
    private final SvgProperty mCompassSvg = new SvgProperty("CompassSvg", "svg/compass.svg")
            .bind(".body", "fill", mBodyColor)
            .bind(".ring", "stroke", mRingColor)
            .bind(".tick", "stroke", mRingColor)
            .bind(".needle-n", "fill", mNeedleNorthColor)
            .bind(".needle-s", "fill", mNeedleSouthColor);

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

    @Override
    /* Макет по умолчанию: справа сверху, слой 200 x 200. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, 50d, 50d, null);
        maket.setLayerSize(200d, 200d);
    }

    @Override
    /* Сохраняются и показываются только сенсор и четыре цвета. */
    public IProperty[] defineProperties() {
        return new IProperty[]{mGeoSensor, mBodyColor, mRingColor, mNeedleNorthColor, mNeedleSouthColor};
    }

    @Override
    /* Цвета выводятся в группе «Внешний вид». */
    public void configureDisplay(DisplayConfig config) {
        config.set(mBodyColor, PropertyGroup.APPEARANCE);
        config.set(mRingColor, PropertyGroup.APPEARANCE);
        config.set(mNeedleNorthColor, PropertyGroup.APPEARANCE);
        config.set(mNeedleSouthColor, PropertyGroup.APPEARANCE);
    }

    @Override
    /* Скины меняют все четыре цвета сразу. */
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("dark", localized(KEY + ".skin.dark"))
            .set(mBodyColor.skin(0x1a, 0x1a, 0x1a))
            .set(mRingColor.skin(0xcc, 0xcc, 0xcc))
            .set(mNeedleNorthColor.skin(0xff, 0x44, 0x44))
            .set(mNeedleSouthColor.skin(0xaa, 0xaa, 0xaa))
            .build(),
            IndicatorSkin.builder("brass", localized(KEY + ".skin.brass"))
            .set(mBodyColor.skin(0x8b, 0x6f, 0x3a))
            .set(mRingColor.skin(0xd4, 0xa7, 0x5f))
            .set(mNeedleNorthColor.skin(0x6b, 0x2b, 0x1c))
            .set(mNeedleSouthColor.skin(0xe8, 0xd9, 0xb0))
            .build()
        };
    }

    @Override
    /* Отрисовка одного кадра. */
    public void render(IndicatorContext indicatorContext) {
        CompassContext ctx = (CompassContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Нет атома (вне записи или в паузе) - компас не рисуется. */
        GeoSensorAtom atom = ctx.geoSensor.queryAtom();
        if (atom == null) {
            return;
        }
        /* Азимут считается по приращению координат и широте. */
        double bearing = Coordinates.bearing(atom.latDelta, atom.lonDelta, atom.lat);

        /* Компас квадратный и центрируется в слое. */
        int size = Math.min(ctx.width, ctx.height);
        int x = (ctx.width - size) / 2;
        int y = (ctx.height - size) / 2;

        /* SVG поворачивается на азимут. */
        ctx.compassSvg.render(g, x, y, size, size, bearing);
    }

    /* Снимок значений свойств для одного кадра. */
    public class CompassContext extends IndicatorContext {

        public final GeoSensorProperty.GeoSensorContext geoSensor;
        public final SvgProperty.SvgContext compassSvg;

        public CompassContext(FrameContext frame) {
            super(frame);
            geoSensor = mGeoSensor.createContext(frame);
            compassSvg = mCompassSvg.createContext(frame);
        }
    }

    @Override
    /* Создание контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new CompassContext(frame);
    }

}
```

## Назначение

`CompassIndicator` рисует круглую розу компаса, которая поворачивается по азимуту движения. Азимут вычисляется по GPS-данным; цвета корпуса, кольца и двух половин стрелки настраиваются.

## Как работает

**Данные.** Через `GeoSensorProperty` запрашивается `GeoSensorAtom` (`ctx.geoSensor.queryAtom()`). Азимут считается как `Coordinates.bearing(atom.latDelta, atom.lonDelta, atom.lat)` — по приращениям координат относительно предыдущей точки и по текущей широте. Атом берётся точный (уровень геодатчика с исходными координатами, не упрощённая копия трека). Если атома нет, `render` сразу выходит и компас не рисуется.

**Настройки.** Пять свойств в порядке `defineProperties()`:

- `Geo` — `GeoSensorProperty`;
- `bodyColor` — `ColorProperty`, по умолчанию `223344`;
- `ringColor` — `ColorProperty`, по умолчанию белый;
- `needleNorthColor` — `ColorProperty`, по умолчанию `CC3333`;
- `needleSouthColor` — `ColorProperty`, по умолчанию `DDDDDD`.

Все четыре цвета выведены в группу `PropertyGroup.APPEARANCE`. Скины: `dark` и `brass` — меняют все четыре цвета. `SvgProperty` с графикой компаса (`svg/compass.svg`) в `defineProperties()` не входит: он не сохраняется и не виден в панели. Его селекторы связывают свойства с SVG: `.body` (fill) ← `bodyColor`, `.ring` и `.tick` (stroke) ← `ringColor`, `.needle-n` (fill) ← `needleNorthColor`, `.needle-s` (fill) ← `needleSouthColor`.

**Рисование.** Сторона квадрата `size = min(width, height)`; квадрат центрируется в слое. SVG рисуется методом `ctx.compassSvg.render(g, x, y, size, size, bearing)` с поворотом на азимут.

## Особенности и ограничения

- **Без GPS-данных** (вне записи, а также в паузе записи — `queryAtom()` в паузе возвращает `null`) компас не рисуется: слой пустой. Раньше в этом случае стрелка смотрела на север.
- **Азимут — по движению, а не по магнитному полю**: он вычисляется из приращений координат GPS, а не из датчика компаса.
- **Слой не обязан быть квадратным**: компас всегда вписан в меньшую сторону и центрируется.
