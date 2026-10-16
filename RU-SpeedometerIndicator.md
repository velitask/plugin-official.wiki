# SpeedometerIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SliderIndicator) | [Следующий](RU-DistanceTextIndicator) | [English](SpeedometerIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedometerIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SpeedometerIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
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

/* Классический круглый спидометр: стрелка, шкала и число скорости в центре. */
public class SpeedometerIndicator extends Indicator {

    /* Стабильное имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "speedometer";

    /* Префикс ключей локализации: Plugin.Indicator.speedometer. */
    private static final String KEY = _KEY + "." + NAME;
    /* Папка SVG-ресурсов спидометра внутри ресурсов плагина. */
    private static final String SVG_PATH = "svg/speedometer/";

    /* Сенсор дистанции (JSON-ключ "Distance"). Из его атома берётся мгновенная скорость. */
    private final DistanceSensorProperty mDistance = new DistanceSensorProperty();

    /* Варианты шкалы. В JSON хранится индекс (ordinal), value - максимум шкалы в км/ч. */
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

    /* JSON-ключ и часть ключа локализации настройки шкалы. */
    private static final String SPEED_SCALE = "speedScale";
    /* Выбор шкалы. Начальное значение SCALE_160 задаётся в блоке инициализации (индекс 2). */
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

        /* Подписи пунктов выбора - сами числа шкалы. */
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

    /* Шрифт и цвет числа в центре (JSON-ключ "font"). Размер по умолчанию 120. */
    private final FontColorProperty mText = new FontColorProperty(120);

    /* JSON-ключ фона циферблата. */
    private static final String BACKGROUND = "background";
    /* Фон: цвет (204, 204, 204) и прозрачность 80 (из 100). */
    private final TransparentColorProperty mBackground = new TransparentColorProperty(
            BACKGROUND,
            localized(KEY + "." + BACKGROUND + ".title"),
            new Color(204, 204, 204), 80
    );

    private static final String SCALE_COLOR = "scaleColor";
    /* Цвет делений и чисел шкалы. По умолчанию белый. */
    private final ColorProperty mScaleColor = new ColorProperty(
            Color.WHITE,
            SCALE_COLOR,
            localized(KEY + "." + SCALE_COLOR + ".title")
    );

    private static final String ARROW_FILL_COLOR = "arrowFillColor";
    /* Заливка стрелки. По умолчанию (204, 88, 84). */
    private final ColorProperty mArrowFillColor = new ColorProperty(
            new Color(0xcc, 0x58, 0x54),
            ARROW_FILL_COLOR,
            localized(KEY + "." + ARROW_FILL_COLOR + ".title")
    );

    private static final String ARROW_STROKE_COLOR = "arrowStrokeColor";
    /* Обводка стрелки и центральной точки. По умолчанию белый. */
    private final ColorProperty mArrowStrokeColor = new ColorProperty(
            Color.WHITE,
            ARROW_STROKE_COLOR,
            localized(KEY + "." + ARROW_STROKE_COLOR + ".title")
    );

    private static final String TAIL_COLOR = "tailColor";
    /* Цвет "хвоста" - сектора, пройденного стрелкой. По умолчанию (103, 136, 166) с прозрачностью 178. */
    private final ColorProperty mTailColor = new ColorProperty(
            new Color(0x67, 0x88, 0xa6, 0xb2),
            TAIL_COLOR,
            localized(KEY + "." + TAIL_COLOR + ".title")
    );

    /* Шаблон числа в центре. */
    private final SpeedometerClassicTextTemplateProperty mTemplate = new SpeedometerClassicTextTemplateProperty();

    /* Шаблон как базовый тип; используется в списке свойств и в контексте. */
    private TextTemplateProperty getTemplate() {
        return mTemplate;
    }

    /* SVG-части циферблата. В JSON они не сохраняются; цвета подставляются в SVG по CSS-селектору через bind. */
    private final SvgProperty mBgSvg = new SvgProperty("bgSvg", SVG_PATH + "background.svg")
            .bind(".ring", "fill", mBackground.getColor());

    /* Деления шкалы (цвет шкалы). */
    private final SvgProperty mDelimiterSvg = new SvgProperty("delimiterSvg", SVG_PATH + "delimiter.svg")
            .bind(".tick", "fill", mScaleColor);

    /* Числа шкалы: по одному SVG на каждый SpeedScale, выбор по ordinal. */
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

    /* Стрелка: заливка и обводка берутся из настроек. */
    private final SvgProperty mArrowSvg = new SvgProperty("arrowSvg", SVG_PATH + "arrow.svg")
            .bind(".arrow-body", "fill", mArrowFillColor)
            .bind(".arrow-body", "stroke", mArrowStrokeColor);

    /* Хвост стрелки; рисуется под сектором-маской. */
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

    /* Макет по умолчанию: слой 400 x 400, выравнивание сверху/справа, отступы (left, top, right, bottom) = null, null, 50, 50. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, null, 50d, 50d);
        maket.setLayerSize(400d, 400d);
    }

    /* Порядок свойств = порядок в панели настроек и в JSON. */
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

    /* Шкала, цвета и фон вынесены в группу "Внешний вид". */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mSpeedScale, PropertyGroup.APPEARANCE);
        config.set(mScaleColor, PropertyGroup.APPEARANCE);
        config.set(mArrowFillColor, PropertyGroup.APPEARANCE);
        config.set(mArrowStrokeColor, PropertyGroup.APPEARANCE);
        config.set(mTailColor, PropertyGroup.APPEARANCE);
        config.set(mBackground, PropertyGroup.APPEARANCE);
    }

    /* Единственный зарегистрированный скин - "night" (тёмные цвета). */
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

    /* Рисование: фон, хвост, деления, числа шкалы, стрелка, число в центре. */
    @Override
    public void render(IndicatorContext indicatorContext) {
        SpeedometerClassicContext ctx = (SpeedometerClassicContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Циферблат - квадрат по меньшей стороне слоя, по центру. */
        int size = Math.min(ctx.width, ctx.height);
        int x = (ctx.width - size) / 2;
        int y = (ctx.height - size) / 2;

        ctx.bgSvg.render(g, x, y, size, size, ctx.background.alpha);

        /* Без атома скорость считается нулевой, циферблат всё равно рисуется. */
        double speedKmh = 0;
        DistanceSensorAtom atom = ctx.distance.queryAtom();
        if (atom != null) {
            /* Скорость в атоме хранится в тысячных долях км/ч. */
            speedKmh = atom.speed / 1000.0;
        }
        int scale = Math.max(1, ctx.speedScale.value);
        /* Полный оборот соответствует максимуму шкалы; выше максимума стрелка стоит на 360. */
        double angleDeg = Math.min(speedKmh, scale) * 360.0 / scale;

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        renderTailArc(g, ctx.tailSvg, x, y, size, angleDeg);

        ctx.delimiterSvg.render(g, x, y, size, size);

        ctx.scaleSvg.render(g, x, y, size, size);

        ctx.arrowSvg.render(g, x, y, size, size, angleDeg);

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        Font font = ctx.text.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.text.color.value);
        /* В шаблон передаётся одно значение - скорость в км/ч. */
        String text = ctx.template.makeText(speedKmh);
        FontMetrics fm = g.getFontMetrics(font);
        Rectangle2D r = fm.getStringBounds(text, g);
        int tx = (ctx.width - (int) r.getWidth()) / 2;
        int ty = (ctx.height - (int) r.getHeight()) / 2 + fm.getAscent();
        g.drawString(text, tx, ty);
    }

    /* Рисует хвост только в секторе от 270 градусов на угол стрелки, остальное отсекается clip. */
    private static void renderTailArc(Graphics2D g, SvgProperty.SvgContext tailSvg,
            int x, int y, int size, double angleDeg) {
        if (angleDeg <= 0) {
            return;
        }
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

    /* Шаблон числа. NAME внутри класса - унаследованное "textTemplate", поэтому ключи локализации ...speedometer.textTemplate.* */
    static class SpeedometerClassicTextTemplateProperty extends TextTemplateProperty {

        private static final String KEY_PROPERTY = KEY + "." + NAME;
        private static final String KEY_PROPERTY_TEMPLATE = KEY_PROPERTY + ".template";
        private static final String KEY_PROPERTY_VAR = KEY_PROPERTY + ".var";
        private static final String KEY_PROPERTY_VAR_CURR = KEY_PROPERTY_VAR + ".curr";

        /* Шаблон по умолчанию из локализации: {curr}. */
        @Override
        protected String defineTemplate() {
            return localized(KEY_PROPERTY_TEMPLATE + ".default");
        }

        /* Единственная переменная curr с форматом %.0f. */
        @Override
        protected Var[] defineVars() {
            return new Var[]{
                new Var("curr", "%.0f", localized(KEY_PROPERTY_VAR_CURR))
            };
        }

        /* Вариант шаблона с форматом %.1f. В defineSkins() не подключён, пользователю недоступен. */
        public IndicatorSkinTransfer skinFloat() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".float"),
                    new Var[]{new Var("curr", "%.1f", localized(KEY_PROPERTY_VAR_CURR))});
        }
    }

    /* Контекст кадра: значения всех свойств на момент отрисовываемого кадра. */
    public class SpeedometerClassicContext extends IndicatorContext {

        public final DistanceSensorProperty.SensorContext distance;
        public final SpeedScale speedScale;
        public final FontColorProperty.FontColorContext text;
        public final TextTemplateProperty.TextTemplateContext template;

        public final TransparentColorProperty.TransparentColorContext background;

        public final SvgProperty.SvgContext bgSvg;
        public final SvgProperty.SvgContext delimiterSvg;
        public final SvgProperty.SvgContext scaleSvg;
        public final SvgProperty.SvgContext arrowSvg;
        public final SvgProperty.SvgContext tailSvg;

        /* Контексты свойств создаются по кадру (createContext(frame)). */
        public SpeedometerClassicContext(FrameContext frame) {
            super(frame);
            distance = mDistance.createContext(frame);
            speedScale = mSpeedScale.get(frame);
            text = mText.createContext(frame);
            template = getTemplate().createContext(frame);
            background = mBackground.createContext(frame);

            bgSvg = mBgSvg.createContext(frame);
            delimiterSvg = mDelimiterSvg.createContext(frame);
            scaleSvg = scaleSvgFor(speedScale).createContext(frame);
            arrowSvg = mArrowSvg.createContext(frame);
            tailSvg = mTailSvg.createContext(frame);
        }

        /* SVG с числами выбирается по порядковому номеру шкалы. */
        private SvgProperty scaleSvgFor(SpeedScale scale) {
            return mScaleSvgs[scale.ordinal()];
        }
    }

    /* Фабрика контекста, вызывается на каждый кадр. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new SpeedometerClassicContext(frame);
    }
}
```

## Назначение

`SpeedometerIndicator` рисует круглый аналоговый спидометр: циферблат со шкалой, стрелку, закрашенный сектор («хвост») от нуля до стрелки и число скорости в центре. Скорость берётся из сенсора дистанции. Максимум шкалы выбирается из четырёх вариантов: 40, 80, 160 или 320 км/ч. Зарегистрирован единственный скин `night`.

## Как работает

**Данные.** `DistanceSensorProperty` (JSON-ключ `Distance`) даёт `ctx.distance`. В `render` вызывается `ctx.distance.queryAtom()` — атом сенсора на время текущего кадра. Скорость берётся из поля `atom.speed` без интерполяции и делится на `1000.0`: в атоме она хранится в тысячных долях км/ч. Если атома нет, скорость считается нулевой, но циферблат всё равно рисуется.

**Настройки.** В `defineProperties()` девять свойств в порядке: `Distance`, `speedScale`, `font`, `textTemplate`, `scaleColor`, `arrowFillColor`, `arrowStrokeColor`, `tailColor`, `background`.

- `speedScale` — анонимный `EnumArrayProperty<SpeedScale>`; начальное значение `SCALE_160` (индекс 2).
- `font` — `FontColorProperty` с начальным размером 120.
- `textTemplate` — вложенный `SpeedometerClassicTextTemplateProperty` с одной переменной `curr` (формат `%.0f`, шаблон `{curr}`).
- `scaleColor`, `arrowFillColor`, `arrowStrokeColor`, `tailColor` — четыре `ColorProperty`.
- `background` — `TransparentColorProperty`: цвет и прозрачность (начальные значения: цвет `204, 204, 204`, прозрачность 80).

SVG-части (`bgSvg`, `delimiterSvg`, четыре `scale*`, `arrowSvg`, `tailSvg`) — это `SvgProperty`, которые не входят в `defineProperties()` и в JSON не сохраняются. Цвета подставляются в SVG через `bind(селектор, атрибут, свойство)`: цвет фона — в `.ring`, цвет шкалы — в `.tick` и `.number`, заливка и обводка стрелки — в `.arrow-body`, цвет хвоста — в `.tail`.

В `configureDisplay()` шкала, четыре цвета и фон вынесены в группу «Внешний вид»; шрифт, шаблон и сенсор остаются в основной группе.

**Скин.** `defineSkins()` возвращает один скин `night`: цвет текста `170, 170, 170`, цвет фона `17, 17, 17` с прозрачностью 33, цвет шкалы `136, 136, 136`, заливка стрелки `85, 43, 42`, обводка стрелки `170, 170, 170`, хвост `51, 68, 85` с прозрачностью 170. Шаблон текста скин не меняет.

**Рисование.** Циферблат — квадрат со стороной `min(width, height)`, по центру слоя. Порядок слоёв:

1. фон (`bgSvg`) с непрозрачностью `(100 - transparency) / 100`;
2. хвост: `renderTailArc` рисует `tailSvg` через `clip` по сектору, который начинается на 270° и идёт на угол стрелки;
3. деления (`delimiterSvg`);
4. числа шкалы (SVG выбирается по `speedScale.ordinal()`);
5. стрелка (`arrowSvg`), повёрнутая на угол;
6. число: шаблон `makeText(speedKmh)`, шрифт с учётом `ctx.scale`, центрирование по `FontMetrics`.

Угол стрелки считается как `min(speedKmh, scale) * 360 / scale`, то есть полный оборот соответствует максимуму шкалы.

## Особенности и ограничения

- Скорость выше максимума шкалы ограничивает только угол: стрелка стоит на максимуме, а число в центре остаётся реальным.
- Без атома индикатор показывает нулевую скорость (число по шаблону для `0`), а не пропускает отрисовку, как текстовые индикаторы.
- Число в центре всегда в км/ч: настройка единиц измерения (`MeasurementProperty`) в индикаторе не используется.
- Метод `skinFloat()` у шаблона существует (формат `%.1f`), но в `defineSkins()` не подключён, поэтому пользователю недоступен.
- Свойства SVG не сохраняются: внешний вид циферблата меняется только через цвета и шкалу.
- Угол хвоста рисуется с радиусом сектора, равным `size`, чтобы маска гарантированно покрывала весь циферблат.
- Правка имён свойств (`speedScale`, `scaleColor` и др.) ломает загрузку сохранённых проектов: загрузка идёт по именам.
