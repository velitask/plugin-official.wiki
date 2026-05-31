# VideoIndicator

[Вверх](RU-Code) | [Предыдущий](RU-GeoMapIndicator) | [Следующий](RU-CompassIndicator) | [English](VideoIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [VideoIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/VideoIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.properties.BorderProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.VideoSourceProperty;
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
 * Индикатор видеокадра: показывает кадр выбранного видеоисточника на момент
 * текущего времени плеера. Поддерживает рамку (цвет, толщина) и скруглённые
 * углы — оба через BorderProperty.
 */
public class VideoIndicator extends Indicator {

    public static final String NAME = "video";

    private static final String KEY = _KEY + "." + NAME;

    /* Источник видео — VideoSourceProperty даёт frameAt(rawTime, w, h) → BufferedImage. */
    private final VideoSourceProperty mVideo = new VideoSourceProperty();

    /* Рамка с настраиваемым цветом, толщиной и радиусом скругления. */
    private final BorderProperty mBorder = new BorderProperty();

    /* Доступ для других компонентов (например figures, использующих видеосенсор). */
    public VideoSourceProperty getVideo() {
        return mVideo;
    }

    public BorderProperty getBorder() {
        return mBorder;
    }

    @Override public String getName() { return NAME; }
    @Override public String getTitle() { return localized(KEY + ".title"); }
    @Override public String getDescription() { return localized(KEY + ".description"); }
    @Override public String getTags() { return localized(KEY + ".tags"); }

    /* Стартовый макет: низ-справа, отступ 50/50, размер 480x270 (16:9). */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, null, 50d, 50d);
        maket.setLayerSize(480d, 270d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{mVideo, mBorder};
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mBorder, PropertyGroup.APPEARANCE);
    }

    /*
     * Два встроенных скина:
     *   framed — белая рамка 4px без скругления (классическая «фоторамка»);
     *   rounded — без рамки, но углы скруглены 30px (бескадровое плавное окно).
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
     * Render: получает видеокадр на текущий raw-time, рисует его внутри рамки
     * с опциональным clip по скруглённым углам, поверх — рамка.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        VideoContext ctx = (VideoContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Внутренний размер с учётом рамки (border thickness scaled to canvas). */
        int bw = (int) (ctx.border.thickness * ctx.scale);
        int cr = (int) (ctx.border.radius * ctx.scale);
        int innerW = Math.max(1, ctx.width - bw);
        int innerH = Math.max(1, ctx.height - bw);

        /*
         * Запрос кадра в нужном размере — VideoSource сам делает scale.
         * Если кадра нет (вне диапазона видео, ошибка декодера) — пусто.
         */
        long rawTime = mVideo.convertToRawTime(ctx.player.time);
        if (ctx.player.isPreview) {
            rawTime = mVideo.clampToSensorRange(rawTime);
        }
        BufferedImage frame = ctx.video.frameAt(rawTime, innerW, innerH);
        if (frame == null) {
            return;
        }

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        /*
         * Скруглённые углы — clip через RoundRectangle2D перед drawImage,
         * затем восстанавливаем оригинальный clip.
         */
        Shape originalClip = g.getClip();
        if (cr > 0) {
            g.setClip(new RoundRectangle2D.Float(
                    bw / 2f, bw / 2f, innerW, innerH, cr, cr)
            );
        }
        g.drawImage(frame, bw / 2, bw / 2, innerW, innerH, null);
        g.setClip(originalClip);

        /* Рамка поверх кадра — со скруглением или без. */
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

    /* Контекст с снимками рамки и видео-source. */
    public class VideoContext extends IndicatorContext {

        public final BorderProperty.BorderContext border;
        public final VideoSourceProperty.VideoSourceContext video;

        public VideoContext(Player player, Canvas canvas) {
            super(player, canvas);
            border = mBorder.createContext();
            video = mVideo.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new VideoContext(player, canvas);
    }
}
```

## Назначение

`VideoIndicator` — окно видеокадра в проекте: показывает кадр выбранного видеоисточника на текущий момент времени плеера. Удобно для «картинка-в-картинке»: например, основная камера + дополнительная (action-cam с другого ракурса) или повтор. Поддерживает настраиваемую рамку и скруглённые углы.

## Как работает

**Данные.** [`VideoSourceProperty`][javadoc-VideoSourceProperty] — пользователь выбирает видеоисточник проекта; `ctx.video.frameAt(rawTime, w, h)` возвращает [`BufferedImage`][java-bufferedimage] нужного размера (Source сам делает scaling, не индикатор). UTC → raw-time с preview-clamp как в других индикаторах. Если кадр недоступен (вне диапазона видео, ошибка декодера) — индикатор пустой.

**Настройки.** Два свойства: источник видео и [`BorderProperty`][javadoc-BorderProperty] (composite — цвет, толщина, радиус скругления).

**Рисование.** Считается внутренний размер `(width-bw) × (height-bw)`. Если радиус > 0 — устанавливается clip по `RoundRectangle2D`, кадр рисуется через `drawImage` со scaled размерами под innerW/innerH. После — восстановление clip и рисование рамки `BasicStroke(bw)` через `drawRect` или `drawRoundRect`.

## Особенности и ограничения

- **Source делает scaling** — индикатор просит кадр в `(innerW, innerH)`, не делает `g.drawImage(scale)` сам. Это эффективнее: декодер может выбрать разрешение видео, наиболее близкое к запросу.
- **Скин `framed` и `rounded` несовместимы** — оба переопределяют те же три свойства border. Применение второго стирает первое (это базовая семантика SkinTransfer).
- **`bw / 2` смещение** в координатах — стандартный приём для `drawRect` с stroke: stroke рисуется по центру линии, поэтому смещение полтолщины внутрь кадрирует рамку без обрезки.
- Без скруглённых углов (`cr == 0`) clip-операция пропускается — лёгкая оптимизация для классического случая.

[javadoc-VideoSourceProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/VideoSourceProperty.html
[javadoc-BorderProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/BorderProperty.html
[java-bufferedimage]: https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/image/BufferedImage.html





