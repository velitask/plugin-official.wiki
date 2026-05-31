# CompassIndicator

[Вверх](RU-Code) | [Предыдущий](RU-VideoIndicator) | [Следующий](RU-LineIndicator) | [English](CompassIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [CompassIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/CompassIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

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

/*
 * Компас: SVG-картинка с поворачивающейся стрелкой по bearing трека.
 * Bearing вычисляется из geo-сенсора (latDelta, lonDelta) — направление
 * движения, а не магнитный север (магнитное склонение не учитывается).
 */
public class CompassIndicator extends Indicator {

    public static final String NAME = "compass";

    private static final String KEY = _KEY + "." + NAME;

    /* Источник geo-данных — нужны атомы с latDelta/lonDelta для bearing. */
    private final GeoSensorProperty mGeoSensor = new GeoSensorProperty();

    /* Цвет тела компаса (фон-кружок). */
    private static final String BODY_COLOR = "bodyColor";
    private final ColorProperty mBodyColor = new ColorProperty(
            new Color(0x22, 0x33, 0x44), BODY_COLOR,
            localized(KEY + "." + BODY_COLOR + ".title"));

    /* Цвет внешнего кольца + делений (тиков). */
    private static final String RING_COLOR = "ringColor";
    private final ColorProperty mRingColor = new ColorProperty(
            Color.WHITE, RING_COLOR,
            localized(KEY + "." + RING_COLOR + ".title"));

    /* Цвет северной стрелки. */
    private static final String NEEDLE_NORTH_COLOR = "needleNorthColor";
    private final ColorProperty mNeedleNorthColor = new ColorProperty(
            new Color(0xcc, 0x33, 0x33), NEEDLE_NORTH_COLOR,
            localized(KEY + "." + NEEDLE_NORTH_COLOR + ".title"));

    /* Цвет южной стрелки. */
    private static final String NEEDLE_SOUTH_COLOR = "needleSouthColor";
    private final ColorProperty mNeedleSouthColor = new ColorProperty(
            new Color(0xdd, 0xdd, 0xdd), NEEDLE_SOUTH_COLOR,
            localized(KEY + "." + NEEDLE_SOUTH_COLOR + ".title"));

    /*
     * SVG-компас с привязками:
     *   .body — fill mBodyColor;
     *   .ring и .tick — stroke mRingColor (одинаковый цвет);
     *   .needle-n — fill mNeedleNorthColor;
     *   .needle-s — fill mNeedleSouthColor.
     */
    private final SvgProperty mCompassSvg = new SvgProperty("CompassSvg", "svg/compass.svg")
            .bind(".body", "fill", mBodyColor)
            .bind(".ring", "stroke", mRingColor)
            .bind(".tick", "stroke", mRingColor)
            .bind(".needle-n", "fill", mNeedleNorthColor)
            .bind(".needle-s", "fill", mNeedleSouthColor);

    @Override public String getName() { return NAME; }
    @Override public String getTitle() { return localized(KEY + ".title"); }
    @Override public String getDescription() { return localized(KEY + ".description"); }
    @Override public String getTags() { return localized(KEY + ".tags"); }

    /* Стартовый макет: верх-справа, отступ 50/50, размер 200x200. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, 50d, 50d, null);
        maket.setLayerSize(200d, 200d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{mGeoSensor, mBodyColor, mRingColor, mNeedleNorthColor, mNeedleSouthColor};
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mBodyColor, PropertyGroup.APPEARANCE);
        config.set(mRingColor, PropertyGroup.APPEARANCE);
        config.set(mNeedleNorthColor, PropertyGroup.APPEARANCE);
        config.set(mNeedleSouthColor, PropertyGroup.APPEARANCE);
    }

    /*
     * Два встроенных скина:
     *   dark — тёмный body + светлое кольцо + ярко-красная северная стрелка;
     *   brass — латунные тона (медный body, песочное кольцо, бордовая стрелка).
     */
    @Override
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

    /*
     * Render: считает bearing из последнего deltatime, рисует SVG с rotation.
     * Без атома bearing = 0 (стрелка смотрит вверх).
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        CompassContext ctx = (CompassContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        double bearing = 0;
        long rawTime = mGeoSensor.convertToRawTime(ctx.player.time);
        if (ctx.player.isPreview) {
            rawTime = mGeoSensor.clampToSensorRange(rawTime);
        }
        GeoSensorAtom atom = mGeoSensor.queryAtom(rawTime);
        if (atom != null) {
            /*
             * Bearing из direction vector (latDelta, lonDelta) на широте lat.
             * Это направление движения (track-bearing), не магнитный.
             */
            bearing = Coordinates.bearing(atom.latDelta, atom.lonDelta, atom.lat);
        }

        /* Квадратный inscribed-размер с центрированием в слое. */
        int size = Math.min(ctx.width, ctx.height);
        int x = (ctx.width - size) / 2;
        int y = (ctx.height - size) / 2;

        /* Render SVG с rotation = bearing. */
        ctx.compassSvg.render(g, x, y, size, size, bearing);
    }

    /* Контекст с подготовленным SVG-context (применит cached цветовые bind'ы). */
    public class CompassContext extends IndicatorContext {

        public final SvgProperty.SvgContext compassSvg;

        public CompassContext(Player player, Canvas canvas) {
            super(player, canvas);
            compassSvg = mCompassSvg.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new CompassContext(player, canvas);
    }

}
```

## Назначение

`CompassIndicator` — компас, показывающий направление движения трека. SVG-картинка с body, кольцом, делениями и двусторонней стрелкой (north/south); поворачивается вокруг центра по bearing. Bearing считается из направления движения (delta lat/lon на текущей широте), **не из магнитного севера** — магнитное склонение не учитывается.

## Как работает

**Данные.** [`GeoSensorProperty`][javadoc-GeoSensorProperty] → [`GeoSensorAtom`][javadoc-GeoSensorAtom] на текущий момент. Bearing вычисляется через `Coordinates.bearing(latDelta, lonDelta, lat)` — функция из `com.velitask.units.coordinates`, учитывающая широту (на больших широтах градус долготы короче). Без атома bearing = 0 (стрелка смотрит вверх — на север).

**Настройки.** Пять свойств: источник geo и четыре [`ColorProperty`][javadoc-ColorProperty] для body / ring (deviding ticks) / needle-north / needle-south. Графика — один [`SvgProperty`][javadoc-SvgProperty] (`svg/compass.svg`) с пятью bind'ами (`.body`/`.ring`/`.tick`/`.needle-n`/`.needle-s`) — runtime подставит текущие цвета в атрибуты SVG.

**Рисование.** Квадратный inscribed-размер (`min(width,height)`) с центрированием. SVG рендерится через `ctx.compassSvg.render(g, x, y, size, size, bearing)` — последний параметр это rotation в градусах. Сама SVG имеет статичные элементы (body, ring, ticks) и поворачивающуюся стрелку — вращение применяется ко всему SVG, поэтому ticks тоже поворачиваются (это намеренно для «смотри куда едешь» сценария).

## Особенности и ограничения

- **Bearing — track-bearing, не magnetic.** Если нужен магнитный север с компенсацией склонения — это отдельная фича, потребует дополнительного источника данных.
- **Без `latDelta/lonDelta` (стационарный трек, точка)** bearing нестабильный. На low-speed GPS с шумом стрелка дёргается.
- **SVG-bind применяется один раз** при `createContext()`, не каждый кадр. Если цвет меняется в runtime (например через скин) — нужен новый context. Это происходит автоматически, потому что render вызывается с фрешем context'ом.
- **Скины меняют все 4 цвета сразу** — это тематические пресеты, не точечные настройки. Для тонкой настройки — править Color properties вручную.

[javadoc-GeoSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/GeoSensorProperty.html
[javadoc-GeoSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/data/GeoSensorAtom.html
[javadoc-ColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/ColorProperty.html
[javadoc-SvgProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/SvgProperty.html





