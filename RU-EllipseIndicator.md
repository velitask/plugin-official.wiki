# EllipseIndicator

[Вверх](RU-Code) | [Предыдущий](RU-RectangleIndicator) | [Следующий](RU-LineIndicator) | [English](EllipseIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [EllipseIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/EllipseIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.properties.BorderWidthProperty;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DisplayHint;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerProperty;
import com.velitask.sdk.properties.PropertyGroup;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

public class EllipseIndicator extends Indicator {

    /* Имя индикатора; полное имя слоя в JSON: com.velitask.plagin.official.ellipse. */
    public static final String NAME = "ellipse";

    /* Префикс ключей локализации индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Цвет заливки с учётом прозрачности (по умолчанию чёрный, альфа 128). */
    private static final String FILL_COLOR = "fillColor";
    private final ColorProperty mFillColor = new ColorProperty(
            new Color(0, 0, 0, 128),
            FILL_COLOR,
            localized(KEY + "." + FILL_COLOR + ".title")
    );

    /* Цвет рамки (по умолчанию белый). */
    private static final String BORDER_COLOR = "borderColor";
    private final ColorProperty mBorderColor = new ColorProperty(
            Color.WHITE,
            BORDER_COLOR,
            localized(KEY + "." + BORDER_COLOR + ".title")
    );

    /* Толщина рамки 0..50; для эллипса по умолчанию 0, то есть без рамки. */
    private final BorderWidthProperty mBorderWidth = new BorderWidthProperty() {
        {
            setRange(0, 50);
        }

        @Override
        public Integer getDefault() {
            return 0;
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
    public String getDescription() {
        return localized(KEY + ".description");
    }

    @Override
    public String getTags() {
        return localized(KEY + ".tags");
    }

    @Override
    /* Макет по умолчанию: слева сверху, слой 200 x 200. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(100d, 100d, null, null);
        maket.setLayerSize(200d, 200d);
    }

    @Override
    /* Порядок свойств определяет порядок в панели и в JSON. */
    public IProperty[] defineProperties() {
        return new IProperty[]{mFillColor, mBorderColor, mBorderWidth};
    }

    @Override
    /* Свойства выводятся в группе «Внешний вид»; толщина — полем-счётчиком. */
    public void configureDisplay(DisplayConfig config) {
        config.set(mFillColor, PropertyGroup.APPEARANCE);
        config.set(mBorderColor, PropertyGroup.APPEARANCE);
        config.set(mBorderWidth, PropertyGroup.APPEARANCE, DisplayHint.SPINNER);
    }

    @Override
    /* Скины задают заливку, цвет и толщину рамки. */
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("outline", localized(KEY + ".skin.outline"))
            .set(mFillColor.skin(0, 0, 0, 0))
            .set(mBorderColor.skin(Color.WHITE))
            .set(mBorderWidth.skin(3))
            .build(),
            IndicatorSkin.builder("solidLight", localized(KEY + ".skin.solidLight"))
            .set(mFillColor.skin(255, 255, 255, 180))
            .set(mBorderColor.skin(Color.BLACK))
            .set(mBorderWidth.skin(2))
            .build()
        };
    }

    @Override
    /* Отрисовка одного кадра. */
    public void render(IndicatorContext indicatorContext) {
        EllipseContext ctx = (EllipseContext) indicatorContext;
        Graphics2D g = ctx.graphics;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        /* Толщина рамки в пикселях с учётом масштаба. */
        int bw = (int) (ctx.borderWidth.value * ctx.scale);
        /* Рамка рисуется внутри слоя: эллипс сдвинут и уменьшен на толщину линии. */
        int x = bw / 2, y = bw / 2;
        int w = Math.max(1, ctx.width - bw);
        int h = Math.max(1, ctx.height - bw);

        g.setColor(ctx.fillColor.value);
        g.fillOval(x, y, w, h);

        /* Рамка рисуется только при ненулевой толщине. */
        if (bw > 0) {
            g.setColor(ctx.borderColor.value);
            g.setStroke(new BasicStroke(bw));
            g.drawOval(x, y, w, h);
        }
    }

    /* Снимок значений свойств для одного кадра. */
    public class EllipseContext extends IndicatorContext {

        public final ColorProperty.ColorContext fillColor;
        public final ColorProperty.ColorContext borderColor;
        public final IntegerProperty.IntegerContext borderWidth;

        public EllipseContext(FrameContext frame) {
            super(frame);
            fillColor = mFillColor.createContext(frame);
            borderColor = mBorderColor.createContext(frame);
            borderWidth = mBorderWidth.createContext(frame);
        }
    }

    @Override
    /* Создание контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new EllipseContext(frame);
    }

}
```

## Назначение

`EllipseIndicator` — декоративная фигура: эллипс (при квадратном слое — круг) с заливкой и необязательной рамкой. Данных из источников не использует.

## Как работает

**Данные.** Сенсоры и источники не используются; индикатор зависит только от своих свойств и размера слоя.

**Настройки.** Три свойства в порядке `defineProperties()`:

- `fillColor` — `ColorProperty`, по умолчанию `(0, 0, 0, 128)`; альфа-канал используется при рисовании;
- `borderColor` — `ColorProperty`, по умолчанию белый;
- `borderWidth` — `BorderWidthProperty` (`IntegerSpinnerProperty`), диапазон 0..50; значение по умолчанию переопределено на 0 (в базовом свойстве оно 5).

Все три выведены в группу `PropertyGroup.APPEARANCE`, толщина — полем-счётчиком (`DisplayHint.SPINNER`). Скины: `outline` (заливка `(0, 0, 0, 0)`, белая рамка 3) и `solidLight` (заливка `(255, 255, 255, 180)`, чёрная рамка 2).

**Рисование.** Толщина рамки `bw = (int)(borderWidth × ctx.scale)`. Эллипс вписывается с отступом `bw / 2`, размер `w × h` уменьшается на `bw`. Сначала `fillOval` цветом заливки, затем при `bw > 0` — `drawOval` линией шириной `bw` цветом рамки.

## Особенности и ограничения

- **Рамка по умолчанию отключена** (`borderWidth = 0`), в отличие от общего свойства «Толщина обводки», у которого по умолчанию 5.
- **Альфа-канал `fillColor` работает**: прозрачность заливки задаётся самим цветом, отдельного свойства нет (в отличие от прямоугольника).
- **Рамка рисуется внутрь слоя**, поэтому размер эллипса вместе с рамкой не превышает слой.
- Рамка всегда сплошная; настроек типа линии у эллипса нет.
