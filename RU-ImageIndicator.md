# ImageIndicator

[Вверх](RU-Code) | [Предыдущий](RU-GeoMapIndicator) | [Следующий](RU-LineIndicator) | [English](ImageIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [ImageIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/ImageIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.properties.BorderProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.ImageSourceProperty;
import com.velitask.sdk.properties.PropertyGroup;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.awt.Shape;
import java.awt.geom.RoundRectangle2D;
import java.awt.image.BufferedImage;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/*
 * Статичное изображение-оверлей: берёт кадр из выбранного image-источника,
 * вписывает его внутрь слоя и при необходимости рисует рамку (прямую или
 * скруглённую) поверх краёв.
 */
public class ImageIndicator extends Indicator {

    /* Стабильное имя индикатора для сохранённых проектов, шаблонов и локализации. */
    public static final String NAME = "image";

    /* Базовый ключ локализации для заголовка, описания, тегов и skin. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник изображения. Кадр статичен и не зависит от времени плеера. */
    private final ImageSourceProperty mImage = new ImageSourceProperty();

    /* Рамка: цвет, толщина, стиль линии и радиус скругления углов. */
    private final BorderProperty mBorder = new BorderProperty();

    /* Доступ к свойству изображения для runtime и UI. */
    public ImageSourceProperty getImage() {
        return mImage;
    }

    /* Доступ к свойству рамки для runtime и UI. */
    public BorderProperty getBorder() {
        return mBorder;
    }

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

    /*
     * Стартовый макет: низ-справа, отступ 50 px снизу и справа, размер 480 x 270.
     */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, null, 50d, 50d);
        maket.setLayerSize(480d, 270d);
    }

    /*
     * Регистрирует свойства в порядке показа в UI: источник изображения, рамка.
     */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mImage, mBorder
        };
    }

    /*
     * В панели свойств рамка относится к группе appearance.
     */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mBorder, PropertyGroup.APPEARANCE);
    }

    /*
     * Два skin'а меняют только параметры рамки:
     * framed — белая прямая рамка толщиной 4, без скругления;
     * rounded — без рамки, со скруглением углов 30.
     */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("framed", localized(KEY + ".skin.framed"))
            .set(mBorder.getColor().skin(Color.WHITE))
            .set(mBorder.getThickness().skin(4))
            .set(mBorder.getRadius().skin(0))
            .build(),
            IndicatorSkin.builder("rounded", localized(KEY + ".skin.rounded"))
            .set(mBorder.getColor().skin(Color.WHITE))
            .set(mBorder.getThickness().skin(0))
            .set(mBorder.getRadius().skin(30))
            .build()
        };
    }

    /*
     * Render вписывает кадр внутрь слоя с учётом толщины рамки, при ненулевом
     * радиусе обрезает картинку по скруглённому прямоугольнику и обводит контур.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        ImageContext ctx = (ImageContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Толщина и радиус масштабируются под текущий размер кадра. */
        int bw = (int) (ctx.border.thickness * ctx.scale);
        int cr = (int) (ctx.border.radius * ctx.scale);
        /* Внутренняя область — слой минус место под рамку, минимум 1 px. */
        int innerW = Math.max(1, ctx.width - bw);
        int innerH = Math.max(1, ctx.height - bw);

        /*
         * Время плеера переводится в raw-time источника. Изображение статично,
         * поэтому rawTime не влияет на результат, но кадр запрашивается под
         * нужный размер innerW x innerH.
         */
        long rawTime = mImage.convertToRawTime(ctx.player.time);
        BufferedImage frame = ctx.image.frameAt(rawTime, innerW, innerH);
        if (frame == null) {
            return;
        }

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        /* При скруглении временно ставится clip по RoundRectangle, затем восстанавливается. */
        Shape originalClip = g.getClip();
        if (cr > 0) {
            g.setClip(new RoundRectangle2D.Float(
                    bw / 2f, bw / 2f, innerW, innerH, cr, cr)
            );
        }
        g.drawImage(frame, bw / 2, bw / 2, innerW, innerH, null);
        g.setClip(originalClip);

        /* Рамка рисуется только при ненулевой толщине, прямая или скруглённая. */
        if (bw > 0) {
            g.setColor(ctx.border.color);
            g.setStroke(new BasicStroke(bw));
            if (cr > 0) {
                g.drawRoundRect(bw / 2, bw / 2, innerW, innerH, cr, cr);
            } else {
                g.drawRect(bw / 2, bw / 2, innerW, innerH);
            }
        }
    }

    /* Контекст фиксирует снимки свойств для конкретного кадра. */
    public class ImageContext extends IndicatorContext {

        public final BorderProperty.BorderContext border;
        public final ImageSourceProperty.ImageSourceContext image;

        public ImageContext(Player player, Canvas canvas) {
            super(player, canvas);
            border = mBorder.createContext();
            image = mImage.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new ImageContext(player, canvas);
    }
}
```

## Назначение

`ImageIndicator` — индикатор статичного изображения-оверлея. Он берёт кадр из выбранного image-источника проекта, вписывает его в слой и при необходимости обводит рамкой. Основной сценарий — наложить логотип, фото или произвольную картинку поверх Mixel, по аналогии с `VideoIndicator`, но без зависимости от времени.

## Как работает

**Данные.** Через [`ImageSourceProperty`][javadoc-ImageSourceProperty] индикатор получает `BufferedImage` методом `frameAt(rawTime, w, h)`. Время плеера переводится в raw-time источника через `convertToRawTime`, но изображение статично: один и тот же кадр возвращается для всей длительности источника, а `rawTime` принимается лишь для симметрии с видео-доступом. Кадр запрашивается сразу под целевой размер внутренней области, поэтому масштабирование выполняет сам источник с кешированием.

**Настройки.** Два свойства: image-источник ([`ImageSourceProperty`][javadoc-ImageSourceProperty]) и рамка ([`BorderProperty`][javadoc-BorderProperty]). `BorderProperty` наследует [`LineProperty`][javadoc-LineProperty] (цвет, толщина, стиль линии, паттерн пунктира) и добавляет [`CornerRadiusProperty`][javadoc-CornerRadiusProperty] — радиус скругления углов. Источник структурный и не участвует в skin/template; рамка отнесена к группе appearance.

**Рисование.** Толщина рамки `bw` и радиус `cr` масштабируются множителем `ctx.scale`. Внутренняя область рассчитывается как размер слоя минус `bw` (минимум 1 px). Кадр запрашивается под `innerW x innerH`; при `cr > 0` изображение обрезается clip'ом по `RoundRectangle2D`, после чего рисуется через `drawImage`. Если `bw > 0`, контур обводится `drawRoundRect` или `drawRect` цветом рамки с включённым antialiasing.

## Особенности и ограничения

- Если image-источник не выбран или пуст, `frameAt` возвращает `null` и индикатор ничего не рисует.
- Изображение статично: время плеера не влияет на показываемый кадр, перемотка не меняет картинку.
- Толщина и радиус задаются в координатах базового кадра и масштабируются под фактический размер слоя через `ctx.scale`.
- Рамка рисуется поверх краёв изображения: половина её толщины уходит наружу относительно внутренней области.
- Skin `framed` даёт прямую белую рамку толщиной 4 без скругления, skin `rounded` — скругление 30 без рамки; пользователь может переопределить оба параметра вручную.

[javadoc-ImageSourceProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/ImageSourceProperty.html
[javadoc-BorderProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/BorderProperty.html
[javadoc-LineProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/LineProperty.html
[javadoc-CornerRadiusProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/CornerRadiusProperty.html
