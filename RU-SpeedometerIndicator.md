# SpeedometerIndicator

[Вверх](RU-Code) | [Предыдущий](RU-TemperatureTextIndicator) | [Следующий](RU-SlopeSpeedIndicator) | [English](SpeedometerIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedometerIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SpeedometerIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.DistanceSensorAtom;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DistanceSensorProperty;
import com.velitask.sdk.properties.EnumArrayProperty;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.SvgProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import com.velitask.sdk.properties.TransparentColorProperty;
import java.awt.Color;
import java.awt.Font;
import java.awt.FontMetrics;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.awt.geom.Arc2D;
import java.awt.geom.Rectangle2D;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/*
 * Классический круглый спидометр со стрелкой и числовым значением скорости.
 * Собирается из SVG-частей (фон, шкала, цифры, стрелка, хвост-arc), цвета
 * каждой части настраиваются пользователем и привязываются к SVG через
 * SvgProperty.bind(...). Скорость берётся из distance-сенсора.
 */
public class SpeedometerIndicator extends Indicator {

    public static final String NAME = "speedometer";

    private static final String KEY = _KEY + "." + NAME;

    /* Базовый путь к SVG-ресурсам спидометра в jar плагина. */
    private static final String SVG_PATH = "svg/speedometer/";

    /* Источник скорости — distance-сенсор (поле speed в DistanceSensorAtom). */
    private final DistanceSensorProperty mDistance = new DistanceSensorProperty();

    /*
     * Доступные шкалы: 40, 80, 160, 320 km/h. Скорость > scale зажимается
     * в scale (стрелка остаётся на максимуме). Каждая шкала имеет свой SVG
     * с цифрами.
     */
    public static enum SpeedScale {
        SCALE_40(40),
        SCALE_80(80),
        SCALE_160(160),
        SCALE_320(320);

        public final int value;

        SpeedScale(int value) {
            this.value = value;
        }
    }

    private static final String SPEED_SCALE = "speedScale";

    /*
     * Выбор шкалы — anonymous EnumArrayProperty с дефолтом SCALE_160 и
     * локализованными подписями (просто числа: "40", "80", "160", "320").
     */
    private final EnumArrayProperty<SpeedScale> mSpeedScale
            = new EnumArrayProperty<>(SpeedScale.class) {
        {
            set(SpeedScale.SCALE_160);
        }

        @Override
        public String getName() {
            return SPEED_SCALE;
        }

        @Override
        public String getTitle() {
            return localized(KEY + "." + SPEED_SCALE + ".title");
        }

        @Override
        protected String[] defineTitles() {
            SpeedScale[] vs = SpeedScale.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = String.valueOf(vs[i].value);
            }
            return t;
        }
    };

    /* Шрифт + цвет числового значения скорости в центре. Default size = 120. */
    private final FontColorProperty mText = new FontColorProperty(120);

    private static final String BACKGROUND = "background";
    /* Цвет круглого фона (полупрозрачный по умолчанию: серый, alpha=80). */
    private final TransparentColorProperty mBackground = new TransparentColorProperty(
            BACKGROUND,
            localized(KEY + "." + BACKGROUND + ".title"),
            new Color(204, 204, 204), 80
    );

    private static final String SCALE_COLOR = "scaleColor";
    /* Цвет цифр и делений шкалы. */
    private final ColorProperty mScaleColor = new ColorProperty(
            Color.WHITE,
            SCALE_COLOR,
            localized(KEY + "." + SCALE_COLOR + ".title")
    );

    private static final String ARROW_FILL_COLOR = "arrowFillColor";
    /* Цвет заливки стрелки. */
    private final ColorProperty mArrowFillColor = new ColorProperty(
            new Color(0xcc, 0x58, 0x54),
            ARROW_FILL_COLOR,
            localized(KEY + "." + ARROW_FILL_COLOR + ".title")
    );

    private static final String ARROW_STROKE_COLOR = "arrowStrokeColor";
    /* Цвет обводки стрелки. */
    private final ColorProperty mArrowStrokeColor = new ColorProperty(
            Color.WHITE,
            ARROW_STROKE_COLOR,
            localized(KEY + "." + ARROW_STROKE_COLOR + ".title")
    );

    private static final String TAIL_COLOR = "tailColor";
    /* Цвет хвоста — заполненный сектор за стрелкой, показывает заполнение. */
    private final ColorProperty mTailColor = new ColorProperty(
            new Color(0x67, 0x88, 0xa6, 0xb2),
            TAIL_COLOR,
            localized(KEY + "." + TAIL_COLOR + ".title")
    );

    /* Шаблон числовой подписи скорости. По умолчанию "%.0f", скин float — "%.1f". */
    private final SpeedometerClassicTextTemplateProperty mTemplate = new SpeedometerClassicTextTemplateProperty();

    private TextTemplateProperty getTemplate() {
        return mTemplate;
    }

    /*
     * Background SVG: ".ring" привязан к цвету фона. Bind означает, что при
     * рендеринге SVG runtime подставит текущее значение mBackground в атрибут fill
     * элемента .ring.
     */
    private final SvgProperty mBgSvg = new SvgProperty("bgSvg", SVG_PATH + "background.svg")
            .bind(".ring", "fill", mBackground.getColor());

    /* Деления шкалы (тики), привязка ".tick" → mScaleColor. */
    private final SvgProperty mDelimiterSvg = new SvgProperty("delimiterSvg", SVG_PATH + "delimiter.svg")
            .bind(".tick", "fill", mScaleColor);

    /*
     * Цифры шкалы — четыре отдельных SVG для каждой шкалы скорости.
     * Render выбирает один из четырёх по mSpeedScale.
     */
    private final SvgProperty[] mScaleSvgs = new SvgProperty[]{
        new SvgProperty("scale40", SVG_PATH + "numeric_40.svg")
        .bind(".number", "fill", mScaleColor),
        new SvgProperty("scale80", SVG_PATH + "numeric_80.svg")
        .bind(".number", "fill", mScaleColor),
        new SvgProperty("scale160", SVG_PATH + "numeric_160.svg")
        .bind(".number", "fill", mScaleColor),
        new SvgProperty("scale320", SVG_PATH + "numeric_320.svg")
        .bind(".number", "fill", mScaleColor)
    };

    /* Стрелка: заливка + обводка. */
    private final SvgProperty mArrowSvg = new SvgProperty("arrowSvg", SVG_PATH + "arrow.svg")
            .bind(".arrow-body", "fill", mArrowFillColor)
            .bind(".arrow-body", "stroke", mArrowStrokeColor);

    /* Хвост — линия (через stroke), которая будет clipped по углу в render(). */
    private final SvgProperty mTailSvg = new SvgProperty("tailSvg", SVG_PATH + "arrow_tail.svg")
            .bind(".tail", "stroke", mTailColor);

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

    /* Стартовый макет: верх-справа, отступ 50/50, размер 400 x 400 (квадрат). */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, null, 50d, 50d);
        maket.setLayerSize(400d, 400d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mDistance, mSpeedScale,
            mText, getTemplate(),
            mScaleColor,
            mArrowFillColor, mArrowStrokeColor, mTailColor,
            mBackground
        };
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mSpeedScale, PropertyGroup.APPEARANCE);
        config.set(mScaleColor, PropertyGroup.APPEARANCE);
        config.set(mArrowFillColor, PropertyGroup.APPEARANCE);
        config.set(mArrowStrokeColor, PropertyGroup.APPEARANCE);
        config.set(mTailColor, PropertyGroup.APPEARANCE);
        config.set(mBackground, PropertyGroup.APPEARANCE);
    }

    /*
     * Один скин "night": переопределяет все цветовые свойства на тёмные тона
     * для использования на тёмном фоне видео.
     */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("night", localized(KEY + ".skin.night"))
            .set(mText.getColor().skin(0xaa, 0xaa, 0xaa))
            .set(mBackground.getColor().skin(0x11, 0x11, 0x11))
            .set(mBackground.getTransparency().skin(33))
            .set(mScaleColor.skin(0x88, 0x88, 0x88))
            .set(mArrowFillColor.skin(0x55, 0x2b, 0x2a))
            .set(mArrowStrokeColor.skin(0xaa, 0xaa, 0xaa))
            .set(mTailColor.skin(0x33, 0x44, 0x55, 0xaa))
            .build()
        };
    }

    /*
     * Render: вычисляет скорость, угол стрелки = speed/scale * 360°,
     * рисует слои в порядке background → tail → delimiter → scale → arrow → text.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        SpeedometerClassicContext ctx = (SpeedometerClassicContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Размер квадрата = меньшая из ширины/высоты слоя; центрируем его. */
        int size = Math.min(ctx.width, ctx.height);
        int x = (ctx.width - size) / 2;
        int y = (ctx.height - size) / 2;

        /* Фон рисуется первым, с пользовательской прозрачностью. */
        ctx.bgSvg.render(g, x, y, size, size, ctx.background.alpha);

        /* Скорость: атом → speed (в "1/1000 km/h" → делим на 1000.0). */
        double speedKmh = 0;
        long rawTime = mDistance.convertToRawTime(ctx.player.time);
        if (ctx.player.isPreview) {
            rawTime = mDistance.clampToSensorRange(rawTime);
        }
        DistanceSensorAtom atom = mDistance.queryAtom(rawTime);
        if (atom != null) {
            speedKmh = atom.speed / 1000.0;
        }
        /* Угол стрелки: 0..scale → 0..360°. Выше scale зажимается в scale. */
        int scale = Math.max(1, ctx.speedScale.value);
        double angleDeg = Math.min(speedKmh, scale) * 360.0 / scale;

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        /* Сектор-хвост за стрелкой (clip arc + render SVG). */
        renderTailArc(g, ctx.tailSvg, x, y, size, angleDeg);

        /* Деления шкалы. */
        ctx.delimiterSvg.render(g, x, y, size, size);

        /* Цифры шкалы (выбранный SVG для текущего scale). */
        ctx.scaleSvg.render(g, x, y, size, size);

        /* Стрелка с rotation = angleDeg. */
        ctx.arrowSvg.render(g, x, y, size, size, angleDeg);

        /* Числовое значение скорости в центре, по template. */
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        Font font = ctx.text.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.text.color.value);
        String text = ctx.template.makeText(speedKmh);
        FontMetrics fm = g.getFontMetrics(font);
        Rectangle2D r = fm.getStringBounds(text, g);
        int tx = (ctx.width - (int) r.getWidth()) / 2;
        int ty = (ctx.height - (int) r.getHeight()) / 2 + fm.getAscent();
        g.drawString(text, tx, ty);
    }

    /*
     * Хвост рисуется как pie-shape (circular arc), затем используется как clip
     * для рендера tail SVG. Угол начинается с 270° (12 часов) против часовой,
     * длина равна angleDeg.
     */
    private static void renderTailArc(Graphics2D g, SvgProperty.SvgContext tailSvg,
            int x, int y, int size, double angleDeg) {
        if (angleDeg <= 0) {
            return;
        }
        /* Полный круг — не нужен clip, рисуем SVG напрямую. */
        if (angleDeg >= 360) {
            tailSvg.render(g, x, y, size, size);
            return;
        }
        float cx = x + size / 2f;
        float cy = y + size / 2f;
        float r = size;
        Arc2D pie = new Arc2D.Float(
                cx - r, cy - r,
                2 * r, 2 * r,
                270f, (float) -angleDeg,
                Arc2D.PIE
        );
        Graphics2D g2 = (Graphics2D) g.create();
        try {
            g2.clip(pie);
            tailSvg.render(g2, x, y, size, size);
        } finally {
            g2.dispose();
        }
    }

    /*
     * Шаблон числовой подписи: только переменная "curr".
     * Default format "%.0f"; скин float меняет на "%.1f".
     */
    static class SpeedometerClassicTextTemplateProperty extends TextTemplateProperty {

        private static final String KEY_PROPERTY = KEY + "." + NAME;
        private static final String KEY_PROPERTY_TEMPLATE = KEY_PROPERTY + ".template";
        private static final String KEY_PROPERTY_VAR = KEY_PROPERTY + ".var";
        private static final String KEY_PROPERTY_VAR_CURR = KEY_PROPERTY_VAR + ".curr";

        @Override
        protected String defineTemplate() {
            return localized(KEY_PROPERTY_TEMPLATE + ".default");
        }

        @Override
        protected Var[] defineVars() {
            return new Var[]{
                new Var("curr", "%.0f", localized(KEY_PROPERTY_VAR_CURR))
            };
        }

        public IndicatorSkinTransfer skinFloat() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".float"),
                    new Var[]{new Var("curr", "%.1f", localized(KEY_PROPERTY_VAR_CURR))});
        }
    }

    /* Контекст с снимками всех свойств + готовыми SVG-контекстами для рендера. */
    public class SpeedometerClassicContext extends IndicatorContext {

        public final SpeedScale speedScale;
        public final FontColorProperty.FontColorContext text;
        public final TextTemplateProperty.TextTemplateContext template;

        public final TransparentColorProperty.TransparentColorContext background;

        public final SvgProperty.SvgContext bgSvg;
        public final SvgProperty.SvgContext delimiterSvg;
        public final SvgProperty.SvgContext scaleSvg;
        public final SvgProperty.SvgContext arrowSvg;
        public final SvgProperty.SvgContext tailSvg;

        public SpeedometerClassicContext(Player player, Canvas canvas) {
            super(player, canvas);
            speedScale = mSpeedScale.get();
            text = mText.createContext();
            template = getTemplate().createContext();
            background = mBackground.createContext();

            bgSvg = mBgSvg.createContext();
            delimiterSvg = mDelimiterSvg.createContext();
            /* Выбор SVG со шкалой соответствующей выбранной speedScale. */
            scaleSvg = scaleSvgFor(speedScale).createContext();
            arrowSvg = mArrowSvg.createContext();
            tailSvg = mTailSvg.createContext();
        }

        private SvgProperty scaleSvgFor(SpeedScale scale) {
            return mScaleSvgs[scale.ordinal()];
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new SpeedometerClassicContext(player, canvas);
    }
}
```

## Назначение

`SpeedometerIndicator` — классический круглый спидометр со стрелкой и числовым значением в центре. Скорость берётся из distance-сенсора (поле `speed`). Шкала выбирается из четырёх готовых вариантов: 40 / 80 / 160 / 320 km/h. Графика собирается из SVG-частей с настраиваемыми цветами; есть встроенный скин «night» для тёмной темы видео.

## Как работает

**Данные.** Через [`DistanceSensorProperty`][javadoc-DistanceSensorProperty] берётся [`DistanceSensorAtom`][javadoc-DistanceSensorAtom], из которого читается `atom.speed` (формат «1/1000 km/h»). Делим на 1000.0 → получаем km/h. Угол стрелки = `min(speed, scale) / scale × 360°` (выше шкалы — зажим до 360°, стрелка стоит на максимуме).

**Настройки.** Девять свойств: источник скорости, выбор шкалы (anonymous [`EnumArrayProperty`][javadoc-EnumArrayProperty] с четырьмя дефолтными значениями), [`FontColorProperty`][javadoc-FontColorProperty] числа в центре, [`TransparentColorProperty`][javadoc-TransparentColorProperty] фона (с alpha), четыре [`ColorProperty`][javadoc-ColorProperty] (цвет шкалы, заливка стрелки, обводка стрелки, цвет хвоста-сектора), [`TextTemplateProperty`][javadoc-TextTemplateProperty] для числовой подписи (один параметр `curr`). Графика — пять [`SvgProperty`][javadoc-SvgProperty] (`background`, `delimiter`, четыре варианта `scale`, `arrow`, `tail`), цвета биндятся через `.bind(selector, attr, color)` — runtime подставляет текущий цвет в SVG-атрибут при рендере.

**Рисование.** Слои рисуются строго в порядке: background → tail-arc → delimiter → scale numbers → arrow → text. Tail отдельная сложность — рисуется как pie-arc clip от 270° на длину `angleDeg`, затем под этим clip'ом рендерится `tail.svg` (получаем закрашенный сектор «прошедшего» диапазона). Стрелка `arrow.svg` рендерится с rotation = `angleDeg`. Числовое значение центрируется через `FontMetrics`.

## Особенности и ограничения

- **Скорость > выбранной шкалы** — стрелка стоит на максимуме (360°), число в центре остаётся реальным. Это намеренно: пользователь видит «зашкалило, реальное значение N».
- **Без атома скорость = 0** — индикатор всё равно рисует пустой циферблат (стрелка на нуле, число «0»). В отличие от текстовых индикаторов, которые при отсутствии данных полностью пропускают рендер.
- **`speed` в `DistanceSensorAtom`** хранится в «1/1000 km/h» — нужен `/1000.0` для km/h. Это специфика sensor-формата, не SDK.
- **Скин float** меняет format `curr` с `%.0f` на `%.1f` — пользователь видит «32.5» вместо «33». Базовая локализация `template.float` тоже подменяется, чтобы шаблон корректно обрабатывал дробное значение.
- Tail-arc clip использует радиус = `size` (двойной диаметр) — намеренный overshoot, чтобы pie точно покрыл всю видимую область даже при сложных SVG-формах.

[javadoc-DistanceSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/DistanceSensorProperty.html
[javadoc-DistanceSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/data/DistanceSensorAtom.html
[javadoc-EnumArrayProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/EnumArrayProperty.html
[javadoc-FontColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/FontColorProperty.html
[javadoc-TransparentColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TransparentColorProperty.html
[javadoc-ColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/ColorProperty.html
[javadoc-TextTemplateProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TextTemplateProperty.html
[javadoc-SvgProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/SvgProperty.html





