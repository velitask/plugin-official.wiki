# RectangleIndicator

[Вверх](RU-Code) | [Предыдущий](RU-CompassIndicator) | [Следующий](RU-EllipseIndicator) | [English](RectangleIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [RectangleIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/RectangleIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.properties.BorderProperty;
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

public class RectangleIndicator extends Indicator {

    /* Имя индикатора; полное имя слоя в JSON: com.velitask.plagin.official.rectangle. */
    public static final String NAME = "rectangle";

    /* Префикс ключей локализации индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Цвет заливки (по умолчанию чёрный); его альфа-канал при рисовании не используется. */
    private static final String FILL_COLOR = "fillColor";
    private final ColorProperty mFillColor = new ColorProperty(
            new Color(0, 0, 0, 128),
            FILL_COLOR,
            localized(KEY + "." + FILL_COLOR + ".title")
    );

    /* Непрозрачность заливки 0..255 (по умолчанию 128); в скины не входит. */
    private final IntegerProperty mFillTransparency = new IntegerProperty() {
        {
            setRange(0, 255);
            setSkinnable(false);
        }

        @Override
        public String getName() {
            return "fillTransparency";
        }

        @Override
        public Integer getDefault() {
            return 128;
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".fillTransparency.title");
        }
    };

    /* Рамка: цвет, толщина, тип линии, паттерн штриха и радиус скругления. */
    private final BorderProperty mBorder = new BorderProperty();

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
    /* Макет по умолчанию: слева сверху, слой 400 x 200. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(100d, 100d, null, null);
        maket.setLayerSize(400d, 200d);
    }

    @Override
    /* Порядок свойств определяет порядок в панели и в JSON. */
    public IProperty[] defineProperties() {
        return new IProperty[]{mFillColor, mFillTransparency, mBorder};
    }

    @Override
    /* Заливка выводится в группе «Внешний вид»; прозрачность — ползунком. */
    public void configureDisplay(DisplayConfig config) {
        config.set(mFillColor, PropertyGroup.APPEARANCE);
        config.set(mFillTransparency, PropertyGroup.APPEARANCE, DisplayHint.SLIDER);
    }

    @Override
    /* Скины задают цвет и параметры рамки. */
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

    @Override
    /* Отрисовка одного кадра. */
    public void render(IndicatorContext indicatorContext) {
        RectangleContext ctx = (RectangleContext) indicatorContext;
        Graphics2D g = ctx.graphics;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        /* Толщина рамки и радиус скругления в пикселях с учётом масштаба. */
        int bw = (int) (ctx.border.thickness * ctx.scale);
        int cr = (int) (ctx.border.radius * ctx.scale);

        /* Рамка рисуется внутри слоя: фигура сдвинута и уменьшена на толщину линии. */
        int x = bw / 2, y = bw / 2;
        int w = Math.max(1, ctx.width - bw);
        int h = Math.max(1, ctx.height - bw);

        /* Цвет заливки берётся из fillColor, а альфа — из fillTransparency. */
        Color base = ctx.fillColor.value;
        int alpha = Math.max(0, Math.min(255, ctx.fillTransparency.value));
        g.setColor(new Color(base.getRed(), base.getGreen(), base.getBlue(), alpha));
        if (cr > 0) {
            g.fillRoundRect(x, y, w, h, cr, cr);
        } else {
            g.fillRect(x, y, w, h);
        }

        /* Рамка рисуется только при ненулевой толщине; тип линии и паттерн штриха здесь не применяются. */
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

    /* Снимок значений свойств для одного кадра. */
    public class RectangleContext extends IndicatorContext {

        public final ColorProperty.ColorContext fillColor;
        public final IntegerProperty.IntegerContext fillTransparency;
        public final BorderProperty.BorderContext border;

        public RectangleContext(FrameContext frame) {
            super(frame);
            fillColor = mFillColor.createContext(frame);
            fillTransparency = mFillTransparency.createContext(frame);
            border = mBorder.createContext(frame);
        }
    }

    @Override
    /* Создание контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new RectangleContext(frame);
    }

}
```

## Назначение

`RectangleIndicator` — декоративная фигура: прямоугольник с заливкой, рамкой и скруглёнными углами. Данных из источников не использует; обычно служит фоном или подложкой под другие индикаторы.

## Как работает

**Данные.** Сенсоры и источники не используются; индикатор зависит только от своих свойств и размера слоя.

**Настройки.** Три свойства в порядке `defineProperties()`:

- `fillColor` — `ColorProperty`, по умолчанию чёрный `(0, 0, 0, 128)`; из цвета используются только красный, зелёный и синий каналы;
- `fillTransparency` — `IntegerProperty`, диапазон 0..255, по умолчанию 128, в скины не входит (`setSkinnable(false)`); это альфа-канал заливки (0 — прозрачно, 255 — непрозрачно);
- `border` — `BorderProperty` (наследник `LineProperty`) с вложенными свойствами `lineColor` (по умолчанию белый), `thickness` (0..50, по умолчанию 1), `style` (тип линии, по умолчанию сплошная), `dashPattern` (по умолчанию пусто) и `cornerRadius` (0..500, по умолчанию 0).

В группу `PropertyGroup.APPEARANCE` выведены `fillColor` и `fillTransparency` (ползунок, `DisplayHint.SLIDER`); рамка показывается своим набором полей. Скины: `outline` (заливка `(0, 0, 0, 0)`, белая рамка 3, радиус 0) и `rounded` (заливка `(0, 0, 0, 160)`, белая рамка 0, радиус 20).

**Рисование.** Толщина рамки `bw` и радиус `cr` пересчитываются с учётом масштаба: `(int)(значение × ctx.scale)`. Фигура вписывается с отступом `bw / 2` со всех сторон, размер `w × h` уменьшается на `bw`. Сначала заливается цветом `fillColor` с альфой `fillTransparency` (`fillRoundRect`, если `cr > 0`, иначе `fillRect`), затем при `bw > 0` рисуется рамка линией шириной `bw` цветом `border.color`.

## Особенности и ограничения

- **Альфа-канал `fillColor` игнорируется.** Прозрачность заливки задаёт только `fillTransparency`; поэтому скины `outline` и `rounded`, меняющие альфа-канал `fillColor`, на итоговую прозрачность не влияют, а `fillTransparency` в скины не входит.
- **Тип линии и паттерн штриха рамки не применяются.** Рамка всегда рисуется сплошной линией: `BasicStroke(bw)` без штрихового массива, хотя свойства `style` и `dashPattern` в панели доступны.
- **Радиус скругления** передаётся в `fillRoundRect` / `drawRoundRect` как диаметр дуги (`arcWidth`/`arcHeight`), поэтому радиус 20 даёт дугу диаметром 20 пикселей.
- **Рамка по умолчанию видима**: толщина 1 и белый цвет. Чтобы убрать рамку, нужна толщина 0.
- **Название «Прозрачность заливки» вводит в заблуждение**: большее значение даёт менее прозрачную заливку.
