# ImageIndicator

[Вверх](RU-Code) | [Предыдущий](RU-AudioIndicator) | [Следующий](RU-SliderIndicator) | [English](ImageIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [ImageIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/ImageIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.geom.FitGeometry;
import com.velitask.sdk.geom.FitMode;
import com.velitask.sdk.properties.BooleanProperty;
import com.velitask.sdk.properties.BorderProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FitModeProperty;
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
import org.abricos.core.state.Size;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Картинка-оверлей: статичное изображение источника проекта в рамке. */
public class ImageIndicator extends Indicator {

    /* Стабильное имя индикатора. */
    public static final String NAME = "image";

    /* Префикс ключей локализации индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Адаптивный источник: по умолчанию выключен (false). */
    private final BooleanProperty mAdaptive
            = new BooleanProperty(false, "adaptive", localized(KEY + ".adaptive.title"));

    /* Выбранный источник-изображение; в шаблоне не сохраняется. */
    private final ImageSourceProperty mImage = new ImageSourceProperty();

    /* Рамка: цвет, толщина, тип линии, паттерн, радиус скругления. */
    private final BorderProperty mBorder = new BorderProperty();

    /* Режим вписывания картинки в слой; по умолчанию COVER. */
    private final FitModeProperty mFit = new FitModeProperty();

    public ImageSourceProperty getImage() {
        return mImage;
    }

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

    @Override
    /* Размещение по умолчанию: правый нижний угол, отступ 50 справа и снизу, размер 480x270. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, null, 50d, 50d);
        maket.setLayerSize(480d, 270d);
    }

    @Override
    /* Порядок свойств = порядок в JSON и в панели настроек. */
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mImage, mAdaptive, mFit, mBorder
        };
    }

    @Override
    /* Рамка уходит в группу «Внешний вид»; остальное в основной группе. */
    public void configureDisplay(DisplayConfig config) {
        config.set(mBorder, PropertyGroup.APPEARANCE);
    }

    @Override
    /* Два скина меняют только рамку: «В рамке» (белая, 4, без скругления) и «Скруглённый» (без линии, радиус 30). */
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

    @Override
    /* Рисование: расчёт геометрии, получение картинки нужного размера, обрезка по рамке, обводка. */
    public void render(IndicatorContext indicatorContext) {
        ImageContext ctx = (ImageContext) indicatorContext;
        /* В адаптивном режиме без подходящего изображения на текущем времени ничего не рисуем. */
        if (ctx.adaptive && ctx.image.sourceId == 0) {
            return;
        }
        Graphics2D g = ctx.graphics;

        /* Толщина и радиус рамки масштабируются вместе со слоем. */
        int bw = (int) (ctx.border.thickness * ctx.scale);
        int cr = (int) (ctx.border.radius * ctx.scale);
        int innerW = Math.max(1, ctx.width - bw);
        int innerH = Math.max(1, ctx.height - bw);

        Size nat = ctx.image.imageSize();
        int nw = nat != null ? nat.getWidthInt() : innerW;
        int nh = nat != null ? nat.getHeightInt() : innerH;
        /* d = {x, y, ширина, высота} картинки внутри внутренней области; собственный размер берётся из метаданных. */
        int[] d = FitGeometry.fit(ctx.fit, nw, nh, innerW, innerH);

        long rawTime = ctx.image.convertToRawTime(ctx.player.time);
        /* Картинка статична: время на результат не влияет, кадр кэшируется по размеру. */
        BufferedImage frame = ctx.image.frameAt(rawTime, d[2], d[3]);
        if (frame == null) {
            return;
        }

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_INTERPOLATION, RenderingHints.VALUE_INTERPOLATION_BILINEAR);

        int x = bw / 2;
        int y = bw / 2;
        /* Картинка рисуется внутри области отсечения (со скруглением при радиусе > 0). */
        Shape originalClip = g.getClip();
        if (cr > 0) {
            g.setClip(new RoundRectangle2D.Float(x, y, innerW, innerH, cr, cr));
        } else {
            g.setClip(x, y, innerW, innerH);
        }
        g.drawImage(frame, x + d[0], y + d[1], d[2], d[3], null);
        g.setClip(originalClip);

        /* Рамка рисуется поверх только при ненулевой толщине; тип линии и паттерн здесь не используются. */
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

    /* Снимок значений свойств на кадр: рамка, источник, режим вписывания, адаптивность. */
    public class ImageContext extends IndicatorContext {

        public final BorderProperty.BorderContext border;
        public final ImageSourceProperty.ImageSourceContext image;
        final FitMode fit;
        final boolean adaptive;

        public ImageContext(FrameContext frame) {
            super(frame);
            adaptive = mAdaptive.get(frame);
            /* Режим адаптивности передаётся свойству источника до создания контекста источника. */
            mImage.setAdaptive(adaptive);
            fit = mFit.get(frame);
            border = mBorder.createContext(frame);
            image = mImage.createContext(frame);
        }
    }

    @Override
    /* Контекст создаётся из FrameContext текущего кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new ImageContext(frame);
    }
}
```

## Назначение

`ImageIndicator` накладывает на видео статичное изображение (логотип, фото, подпись-картинку) из источников проекта. Изображение можно вписать разными способами, обвести рамкой и скруглить углы. Размещение по умолчанию — правый нижний угол, 480×270 с отступом 50 справа и снизу. Звука у индикатора нет.

## Как работает

**Данные.** `ImageSourceProperty` создаёт `ImageSourceContext`: из него берутся `sourceId`, собственный размер картинки `imageSize()` и масштабированное изображение `frameAt(rawTime, w, h)`. Картинка статична: `rawTime` принимается ради симметрии с видео и на результат не влияет, а масштабированные изображения кэшируются свойством по размеру.

**Настройки.** Четыре свойства в порядке `defineProperties()`:

- `imageSource` (`ImageSourceProperty`) — выбор источника-изображения.
- `adaptive` (`BooleanProperty`, `false`) — при `true` источник подбирается автоматически: из источников-изображений проекта выбирается тот, чей интервал содержит текущее время (при нескольких — начавшийся позже). Если подходящего нет, индикатор ничего не рисует.
- `fit` (`FitModeProperty`, `COVER`) — режим вписывания: `COVER`, `CONTAIN`, `FILL`, `NONE`; геометрию считает `FitGeometry.fit`.
- `border` (`BorderProperty`) — рамка; в группе `PropertyGroup.APPEARANCE`.

Два скина («framed» и «rounded») переопределяют только цвет, толщину и радиус рамки; текстовых шаблонов нет.

**Рисование.**

1. Если режим адаптивный и источник не найден — выход.
2. Толщина и радиус рамки умножаются на `ctx.scale`; внутренняя область — слой минус толщина рамки.
3. `FitGeometry.fit` вычисляет положение и размер картинки по её собственному размеру (если метаданных нет, размер берётся равным внутренней области).
4. Запрашивается картинка нужного размера; `null` — выход без рисования.
5. Включаются сглаживание и билинейная интерполяция; ставится область отсечения (со скруглением при радиусе > 0), в неё рисуется картинка, затем область восстанавливается.
6. При толщине рамки > 0 поверх рисуется контур цветом рамки.

## Особенности и ограничения

- Код практически повторяет `VideoIndicator` без звука, времени и режима предпросмотра: изображение одно и то же на всём протяжении источника.
- В шаблоне источник не хранится: после применения шаблона источник выбирается заново (или подбирается в адаптивном режиме).
- `style` и `dashPattern` рамки доступны в настройках, но при рисовании не используются: контур всегда сплошной.
- Режим `NONE` рисует картинку в собственном размере по центру; всё, что выходит за слой, отсекается.
- Описание формата сохранения — [ImageIndicator JSON](RU-ImageIndicator-JSON); пользовательские страницы — [Картинка](RU-User-ImageIndicator) и [Картинка JSON](RU-User-JSON-ImageIndicator).
