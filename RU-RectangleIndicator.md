# RectangleIndicator

[Вверх](RU-Code) | [Предыдущий](RU-LineIndicator) | [Следующий](RU-EllipseIndicator) | [English](RectangleIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [RectangleIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/RectangleIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.properties.BorderProperty;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/*
 * Декоративный прямоугольник с заливкой и рамкой. Поддерживает скруглённые
 * углы через BorderProperty.radius. Используется как фон / контейнер для
 * текстовых блоков, или просто как декор.
 */
public class RectangleIndicator extends Indicator {

    public static final String NAME = "rectangle";

    private static final String KEY = _KEY + "." + NAME;

    /* Цвет заливки. По умолчанию полупрозрачный чёрный. */
    private static final String FILL_COLOR = "fillColor";
    private final ColorProperty mFillColor = new ColorProperty(
            new Color(0, 0, 0, 128), FILL_COLOR,
            localized(KEY + "." + FILL_COLOR + ".title"));

    /* Рамка с цветом, толщиной, радиусом скругления. */
    private final BorderProperty mBorder = new BorderProperty();

    @Override public String getName() { return NAME; }
    @Override public String getTitle() { return localized(KEY + ".title"); }
    @Override public String getDescription() { return localized(KEY + ".description"); }
    @Override public String getTags() { return localized(KEY + ".tags"); }

    /* Стартовый макет: верх-слева, отступ 100/100, размер 400x200. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(100d, 100d, null, null);
        maket.setLayerSize(400d, 200d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{mFillColor, mBorder};
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mFillColor, PropertyGroup.APPEARANCE);
    }

    /*
     * Два встроенных скина:
     *   outline — прозрачная заливка + белая 3px рамка без скругления;
     *   rounded — полупрозрачный чёрный фон + скруглённые углы 20px без рамки.
     */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("outline", localized(KEY + ".skin.outline"))
            .set(mFillColor.skin(0, 0, 0, 0))
            .set(mBorder.getColor().skin(Color.WHITE))
            .set(mBorder.getThickness().skin(3))
            .set(mBorder.getRadius().skin(0))
            .build(),
            IndicatorSkin.builder("rounded", localized(KEY + ".skin.rounded"))
            .set(mFillColor.skin(0, 0, 0, 160))
            .set(mBorder.getColor().skin(Color.WHITE))
            .set(mBorder.getThickness().skin(0))
            .set(mBorder.getRadius().skin(20))
            .build()
        };
    }

    /*
     * Render: заливка + опциональная рамка. Координаты с offset bw/2,
     * размер с компенсацией толщины — стандартный паттерн для drawRect
     * со stroke (stroke рисуется по центру линии).
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        RectangleContext ctx = (RectangleContext) indicatorContext;
        Graphics2D g = ctx.graphics;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        int bw = (int) (ctx.border.thickness * ctx.scale);
        int cr = (int) (ctx.border.radius * ctx.scale);

        int x = bw / 2, y = bw / 2;
        int w = Math.max(1, ctx.width - bw);
        int h = Math.max(1, ctx.height - bw);

        /* Заливка: round или обычная по наличию radius. */
        g.setColor(ctx.fillColor.value);
        if (cr > 0) {
            g.fillRoundRect(x, y, w, h, cr, cr);
        } else {
            g.fillRect(x, y, w, h);
        }

        /* Рамка поверх (если толщина > 0). */
        if (bw > 0) {
            g.setColor(ctx.border.color);
            g.setStroke(new BasicStroke(bw));
            if (cr > 0) {
                g.drawRoundRect(x, y, w, h, cr, cr);
            } else {
                g.drawRect(x, y, w, h);
            }
        }
    }

    public class RectangleContext extends IndicatorContext {

        public final ColorProperty.ColorContext fillColor;
        public final BorderProperty.BorderContext border;

        public RectangleContext(Player player, Canvas canvas) {
            super(player, canvas);
            fillColor = mFillColor.createContext();
            border = mBorder.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new RectangleContext(player, canvas);
    }

}
```

## Назначение

`RectangleIndicator` — декоративный прямоугольник с заливкой и опциональной рамкой. Поддерживает скруглённые углы. Чаще всего используется как «задник» под текстовые элементы (для контраста с видео-фоном) или как декоративный контейнер.

## Как работает

**Данные.** Сенсоры не используются.

**Настройки.** Два свойства: [`ColorProperty`][javadoc-ColorProperty] заливки (по умолчанию полупрозрачный чёрный, 128/255) и [`BorderProperty`][javadoc-BorderProperty] (composite — цвет рамки, толщина, радиус скругления).

**Рисование.** Внутренний прямоугольник с offset `bw/2` и размером `(width - bw, height - bw)` — стандартный приём чтобы stroke не вылезал за края. Заливка `fillRect` или `fillRoundRect` (по `cr > 0`); если толщина > 0 — рамка тем же методом, но `drawRect`/`drawRoundRect`.

## Особенности и ограничения

- **`bw / 2` — компенсация stroke**: stroke в Java2D рисуется по центру линии, поэтому без offset рамка перерисовала бы по половине ширины снаружи слоя.
- **Скины несовместимы** между собой (как в [`VideoIndicator`](RU-VideoIndicator)) — применение второго отменяет первый.
- Поведение при `bw == 0` и `cr == 0` — обычная сплошная заливка прямоугольника без рамки. При `bw == 0` и `cr > 0` — заливка с скруглёнными углами без видимой границы.

[javadoc-ColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/ColorProperty.html
[javadoc-BorderProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/BorderProperty.html





