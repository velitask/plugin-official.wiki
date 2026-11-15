# GForceIndicator

[Вверх](RU-Code) | [Предыдущий](RU-GradeTextIndicator) | [Следующий](RU-GForceTextIndicator) | [English](GForceIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GForceIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/GForceIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.data.CurrentAtom;
import com.velitask.sdk.data.GForceSensorAtom;
import com.velitask.sdk.db.DataCacheRule;
import com.velitask.sdk.db.DataParams;
import com.velitask.sdk.properties.BooleanProperty;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DisplayHint;
import com.velitask.sdk.properties.EnumArrayProperty;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.GForceAtomProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerProperty;
import com.velitask.sdk.properties.IntegerSliderProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TransparentColorProperty;
import com.velitask.sdk.properties.measurement.MeasurementProperty;
import com.velitask.units.UnitKind;
import com.velitask.units.acceleration.Acceleration;
import com.velitask.units.acceleration.AccelerationSystem;
import com.velitask.units.format.UnitValue;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Font;
import java.awt.FontMetrics;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.awt.geom.AffineTransform;
import java.awt.geom.Ellipse2D;
import java.awt.geom.Line2D;
import java.awt.geom.Path2D;
import java.util.List;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Круглая диаграмма перегрузки: точка, след, необязательная метка пика и подписи значений. */
public class GForceIndicator extends Indicator {

    /* Предел круга в g. В JSON хранится индекс (ordinal), value - предел. */
    public static enum Scale {
        G1(1.0),
        G1_5(1.5),
        G2(2.0),
        G3(3.0);

        public final double value;

        Scale(double value) {
            this.value = value;
        }
    }

    /* Куда смещается точка: по ощущаемой силе (FELT) или по направлению ускорения (ACCELERATION). */
    public static enum Direction {
        FELT,
        ACCELERATION
    }

    /* Стабильное имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "gforce";

    /* Префикс ключей локализации: Plugin.Indicator.gforce. */
    private static final String KEY = _KEY + "." + NAME;

    private static final String KEY_PAUSE = KEY + ".pause";

    /* Рисунок строится в базовой сетке 360 x 420; при другом размере слоя масштабируется целиком. */
    private static final double BASE_WIDTH = 360d;
    private static final double BASE_HEIGHT = 420d;
    /* Центр круга, радиус и число колец; дальше - размеры и позиции подписей в базовой сетке. */
    private static final double CENTER_X = 180d;
    private static final double CENTER_Y = 190d;
    private static final double RADIUS = 130d;
    private static final int RING_COUNT = 3;
    private static final double RING_LABEL_OFFSET = 4.6;
    private static final double POINT_RADIUS = 9.8;
    private static final double PEAK_SIDE = 12d;
    private static final double TRAIL_WIDTH = 3d;
    private static final double LABEL_SIZE = 12d;
    private static final double COMPONENT_SIZE_RATIO = 13d / 30d;
    private static final double AXIS_TOP_Y = 52d;
    private static final double AXIS_BOTTOM_Y = 338d;
    private static final double AXIS_SIDE_Y = 194d;
    private static final double AXIS_LEFT_X = 42d;
    private static final double AXIS_RIGHT_X = 318d;
    private static final double TOTAL_Y = 384d;
    private static final double COMPONENT_LEFT_X = 24d;
    private static final double COMPONENT_RIGHT_X = 336d;
    private static final double COMPONENT_Y = 406d;
    /* Фиксированные цвета: обводка круга и точки; цвет текста также служит значением шрифта по умолчанию. */
    private static final Color BACKGROUND_STROKE = new Color(0x3A3D44);
    private static final Color POINT_STROKE = new Color(0xE6E7EA);
    private static final Color TEXT_COLOR = new Color(0xE6E7EA);

    /* Сенсор перегрузки (JSON-ключ "GForce"). Из его записей берутся продольная, поперечная и вертикальная составляющие. */
    private final GForceAtomProperty mGForce = new GForceAtomProperty();

    {
        /* Запрос пика: запись с наибольшей суммой квадратов продольной и поперечной составляющих до текущего времени. */
        mGForce.query("peak")
                .where("timeRaw <= {to}")
                .orderBy("(longitudinal * longitudinal + lateral * lateral) DESC")
                .limit(1)
                .cache(DataCacheRule.none())
                .buildAtom();

        /* Запрос следа: записи, окна которых пересекают последние trailSec секунд. */
        mGForce.query("trail")
                .where("timeRaw < {to} AND (timeRaw + duration) > {from}")
                .orderBy("timeRaw")
                .cache(DataCacheRule.none())
                .cacheSize(2)
                .buildList();
    }

    /* Система измерений и единица ускорения (JSON-ключ "measurement"). */
    private final MeasurementProperty mUnits = new MeasurementProperty(UnitKind.ACCELERATION);

    /* Предел круга; по умолчанию 1,5 g (индекс 1). */
    private final EnumArrayProperty<Scale> mScale
            = new EnumArrayProperty<>(Scale.class) {
        {
            set(Scale.G1_5);
        }

        @Override
        public Scale getDefault() {
            return Scale.G1_5;
        }

        @Override
        public String getName() {
            return "scale";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".scale.title");
        }

        @Override
        protected String[] defineTitles() {
            Scale[] vs = Scale.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = localized(KEY + ".scale." + vs[i].name().toLowerCase());
            }
            return t;
        }
    };

    /* Направление точки; по умолчанию - ощущаемая сила (индекс 0). */
    private final EnumArrayProperty<Direction> mDirection
            = new EnumArrayProperty<>(Direction.class) {
        @Override
        public String getName() {
            return "direction";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".direction.title");
        }

        @Override
        protected String[] defineTitles() {
            Direction[] vs = Direction.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = localized(KEY + ".direction." + vs[i].name().toLowerCase());
            }
            return t;
        }
    };

    /* Длина следа в секундах, диапазон 0..10, по умолчанию 2; 0 отключает след. */
    private final IntegerSliderProperty mTrailSec
            = new IntegerSliderProperty(2, "trailSec", localized(KEY + ".trailSec.title")) {
        {
            setRange(0, 10);
        }
    };

    /* Поведение в паузе записи; варианты описаны на странице GForcePause. По умолчанию - центр и прочерк. */
    private final EnumArrayProperty<GForcePause> mPause
            = new EnumArrayProperty<>(GForcePause.class) {
        @Override
        public String getName() {
            return "pause";
        }

        @Override
        public String getTitle() {
            return localized(KEY_PAUSE + ".title");
        }

        @Override
        protected String[] defineTitles() {
            GForcePause[] vs = GForcePause.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = localized(KEY_PAUSE + "." + vs[i].name().toLowerCase());
            }
            return t;
        }
    };

    /* Метка пика; по умолчанию выключена. */
    private final BooleanProperty mShowPeak
            = new BooleanProperty(false, "showPeak", localized(KEY + ".showPeak.title"));

    /* Знаков после запятой в подписях, диапазон 0..3, по умолчанию 2. */
    private final IntegerSliderProperty mFractionDigits
            = new IntegerSliderProperty(2, "fractionDigits", localized(KEY + ".fractionDigits.title")) {
        {
            setRange(0, 3);
        }
    };

    /* Фон круга: чёрный цвет, прозрачность 65. */
    private final TransparentColorProperty mBackground = new TransparentColorProperty(
            "background",
            localized(KEY + ".background.title"),
            new Color(0x000000), 65
    );

    /* Кольца, оси и подписи: цвет (167, 171, 179), прозрачность 55. */
    private final TransparentColorProperty mRings = new TransparentColorProperty(
            "rings",
            localized(KEY + ".rings.title"),
            new Color(0xA7ABB3), 55
    );

    /* Цвета точки и следа - (74, 144, 226), цвет метки пика - (245, 194, 66). */
    private final ColorProperty mPoint = new ColorProperty(new Color(0x4A90E2)) {
        @Override
        public String getName() {
            return "point";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".point.title");
        }
    };

    private final ColorProperty mTrail = new ColorProperty(new Color(0x4A90E2)) {
        @Override
        public String getName() {
            return "trail";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".trail.title");
        }
    };

    private final ColorProperty mPeak = new ColorProperty(new Color(0xF5C242)) {
        @Override
        public String getName() {
            return "peak";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".peak.title");
        }
    };

    /* Шрифт и цвет подписей; размер по умолчанию 30. */
    private final FontColorProperty mText = new FontColorProperty(30);

    /* Цвет текста по умолчанию (230, 231, 234) задаётся в конструкторе. */
    public GForceIndicator() {
        mText.getColor().setDefault(TEXT_COLOR);
        mText.getColor().set(TEXT_COLOR);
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

    /* Макет по умолчанию: слой 360 x 420, выравнивание снизу/слева, отступы (left, top, right, bottom) = null, 100, 100, null. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(BASE_WIDTH, BASE_HEIGHT);
    }

    /* Порядок свойств = порядок в панели настроек и в JSON. */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mGForce,
            mUnits,
            mScale,
            mDirection,
            mTrailSec,
            mPause,
            mShowPeak,
            mFractionDigits,
            mBackground,
            mRings,
            mPoint,
            mTrail,
            mPeak,
            mText
        };
    }

    /* Все свойства, кроме сенсора и шрифта, вынесены в группу "Внешний вид". */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mUnits, PropertyGroup.APPEARANCE);
        config.set(mScale, PropertyGroup.APPEARANCE);
        config.set(mDirection, PropertyGroup.APPEARANCE);
        config.set(mTrailSec, PropertyGroup.APPEARANCE, DisplayHint.SLIDER);
        config.set(mPause, PropertyGroup.APPEARANCE);
        config.set(mShowPeak, PropertyGroup.APPEARANCE);
        config.set(mFractionDigits, PropertyGroup.APPEARANCE, DisplayHint.SLIDER);
        config.set(mBackground, PropertyGroup.APPEARANCE);
        config.set(mRings, PropertyGroup.APPEARANCE);
        config.set(mPoint, PropertyGroup.APPEARANCE);
        config.set(mTrail, PropertyGroup.APPEARANCE);
        config.set(mPeak, PropertyGroup.APPEARANCE);
    }

    /* Рисование: фон, кольца, оси, след, пик, точка, тексты. */
    @Override
    public void render(IndicatorContext indicatorContext) {
        GForceContext ctx = (GForceContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        CurrentAtom<GForceSensorAtom> current = ctx.gforce.queryCurrent();
        GForceSensorAtom atom = current.atom();
        boolean fromGap = current.inPause();
        /* Вне записи и в паузе без предшествующей записи слой остаётся пустым. */
        if (atom == null) {
            return;
        }

        /* В паузе при варианте CENTER точка стоит в центре, а значения заменяются прочерками. */
        boolean centered = fromGap && ctx.pause.value == GForcePause.CENTER;
        long time = ctx.gforce.rawTime;
        int longitudinal = 0;
        int lateral = 0;
        Integer vertical = null;
        if (!centered) {
            longitudinal = fromGap ? atom.getNextLongitudinal() : atom.calcLongitudinal(time);
            lateral = fromGap ? atom.getNextLateral() : atom.calcLateral(time);
            vertical = fromGap ? atom.getNextVertical() : atom.calcVertical(time);
        }

        /* Предел круга в мм/с². */
        int limit = Acceleration.fromUnit(ctx.limit.value.value, AccelerationSystem.G);
        /* Единый масштаб: рисунок вписывается в слой по меньшей стороне и центрируется. */
        double u = Math.min(ctx.width / BASE_WIDTH, ctx.height / BASE_HEIGHT);

        AffineTransform saved = g.getTransform();
        g.translate((ctx.width - BASE_WIDTH * u) / 2d, (ctx.height - BASE_HEIGHT * u) / 2d);
        g.scale(u, u);
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);

        Font base = ctx.text.toFont();
        renderBackground(g, ctx);
        renderRings(g, ctx, base, limit);
        renderAxes(g, ctx, base);
        /* След рисуется только внутри записи, в паузе - нет. */
        if (!fromGap && ctx.trailSec.value > 0) {
            renderTrail(g, ctx, atom, longitudinal, lateral, limit);
        }
        if (ctx.showPeak.value) {
            renderPeak(g, ctx, limit);
        }
        renderPoint(g, ctx, centered, longitudinal, lateral, limit);
        renderTexts(g, ctx, base, centered, longitudinal, lateral, vertical);

        g.setTransform(saved);
    }

    /* Умножает прозрачность цвета на коэффициент 0..1. */
    private static Color withAlpha(Color color, double alpha) {
        int a = (int) Math.round(color.getAlpha() * Math.max(0d, Math.min(1d, alpha)));
        return new Color(color.getRed(), color.getGreen(), color.getBlue(), a);
    }

    /* Смещение точки от центра в пикселях базовой сетки; за пределом круга точка прижимается к границе. */
    private static double[] offset(Direction direction, int longitudinal, int lateral, int limit) {
        double a = longitudinal / (double) limit;
        double b = lateral / (double) limit;
        double x = direction == Direction.ACCELERATION ? -b : b;
        double yUp = direction == Direction.ACCELERATION ? a : -a;
        double length = Math.hypot(x, yUp);
        if (length > 1d) {
            x /= length;
            yUp /= length;
        }
        return new double[]{RADIUS * x, -RADIUS * yUp};
    }

    /* Число со знаком: всегда "+" или "-". */
    private static String signed(UnitValue value, int fractionDigits) {
        String number = new UnitValue(Math.abs(value.value()), value.unit()).number(fractionDigits);
        return (value.value() < 0d ? "-" : "+") + number;
    }

    /* Вывод строки с привязкой: 0 - от левого края, 0,5 - по центру, 1 - по правому краю. */
    private static void drawString(Graphics2D g, String text, double x, double y, double anchor) {
        FontMetrics metrics = g.getFontMetrics();
        double width = metrics.stringWidth(text);
        g.drawString(text, (float) (x - width * anchor), (float) y);
    }

    private void renderBackground(Graphics2D g, GForceContext ctx) {
        Ellipse2D circle = new Ellipse2D.Double(
                CENTER_X - RADIUS, CENTER_Y - RADIUS, RADIUS * 2d, RADIUS * 2d);
        g.setColor(withAlpha(ctx.background.color, ctx.background.alpha));
        g.fill(circle);
        g.setColor(BACKGROUND_STROKE);
        g.setStroke(new BasicStroke(2f));
        g.draw(circle);
    }

    /* Три пунктирных кольца на 1/3, 2/3 и полном пределе; подписи колец - в выбранных единицах. */
    private void renderRings(Graphics2D g, GForceContext ctx, Font base, int limit) {
        Color ringColor = withAlpha(ctx.rings.color, ctx.rings.alpha);
        float[] dash = {4f, 4f};
        double diagonal = Math.sqrt(0.5);
        g.setFont(base.deriveFont(Font.PLAIN, (float) LABEL_SIZE));
        for (int k = 1; k <= RING_COUNT; k++) {
            double r = RADIUS * k / RING_COUNT;
            g.setColor(ringColor);
            g.setStroke(new BasicStroke(1.5f, BasicStroke.CAP_BUTT, BasicStroke.JOIN_MITER, 10f, dash, 0f));
            g.draw(new Ellipse2D.Double(CENTER_X - r, CENTER_Y - r, r * 2d, r * 2d));

            UnitValue parts = ctx.units.accelerationParts((int) Math.round((double) limit * k / RING_COUNT));
            g.setColor(ctx.rings.color);
            drawString(g, parts.number() + " " + parts.unit(),
                    CENTER_X + r * diagonal + RING_LABEL_OFFSET,
                    CENTER_Y - r * diagonal - RING_LABEL_OFFSET, 0d);
        }
    }

    /* Крест осей и четыре подписи; при смене направления подписи меняются местами. */
    private void renderAxes(Graphics2D g, GForceContext ctx, Font base) {
        g.setColor(withAlpha(ctx.rings.color, ctx.rings.alpha));
        g.setStroke(new BasicStroke(1f));
        g.draw(new Line2D.Double(CENTER_X - RADIUS, CENTER_Y, CENTER_X + RADIUS, CENTER_Y));
        g.draw(new Line2D.Double(CENTER_X, CENTER_Y - RADIUS, CENTER_X, CENTER_Y + RADIUS));

        boolean felt = ctx.direction.value == Direction.FELT;
        g.setFont(base.deriveFont(Font.PLAIN, (float) LABEL_SIZE));
        g.setColor(ctx.rings.color);
        String accel = localized(KEY + ".axis.accel");
        String brake = localized(KEY + ".axis.brake");
        String left = localized(KEY + ".axis.left");
        String right = localized(KEY + ".axis.right");
        drawString(g, felt ? brake : accel, CENTER_X, AXIS_TOP_Y, 0.5);
        drawString(g, felt ? accel : brake, CENTER_X, AXIS_BOTTOM_Y, 0.5);
        drawString(g, felt ? right : left, AXIS_LEFT_X, AXIS_SIDE_Y, 1d);
        drawString(g, felt ? left : right, AXIS_RIGHT_X, AXIS_SIDE_Y, 0d);
    }

    /* След: отрезки между соседними записями внутри одного сегмента; чем старше отрезок, тем он прозрачнее. */
    private void renderTrail(Graphics2D g, GForceContext ctx, GForceSensorAtom atom,
            int longitudinal, int lateral, int limit) {
        long time = ctx.gforce.rawTime;
        long from = time - ctx.trailSec.value * 1000L;
        List<GForceSensorAtom> window = ctx.gforce.queryList("trail",
                DataParams.of("sensorId", ctx.gforce.sensorId).set("from", from).set("to", time));
        if (window == null || window.isEmpty()) {
            return;
        }

        g.setStroke(new BasicStroke((float) TRAIL_WIDTH, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND));
        double span = Math.max(1d, time - from);

        GForceSensorAtom previous = null;
        double[] previousOffset = null;
        for (GForceSensorAtom item : window) {
            double[] current = offset(ctx.direction.value, item.longitudinal, item.lateral, limit);
            if (previous != null && previous.continuesWith(item)) {
                drawTrailSegment(g, ctx, previousOffset, current, (item.timeRaw - from) / span);
            }
            previous = item;
            previousOffset = current;
        }

        if (previous.segmentStart == atom.segmentStart) {
            double[] current = offset(ctx.direction.value, longitudinal, lateral, limit);
            drawTrailSegment(g, ctx, previousOffset, current, 1d);
        }
    }

    private void drawTrailSegment(Graphics2D g, GForceContext ctx, double[] from, double[] to, double alpha) {
        g.setColor(withAlpha(ctx.trailColor.value, alpha));
        g.draw(new Line2D.Double(
                CENTER_X + from[0], CENTER_Y + from[1],
                CENTER_X + to[0], CENTER_Y + to[1]));
    }

    /* Метка пика - ромб в точке записи с максимальной величиной до текущего времени. */
    private void renderPeak(Graphics2D g, GForceContext ctx, int limit) {
        GForceSensorAtom peak = ctx.gforce.queryAtom("peak",
                DataParams.of("sensorId", ctx.gforce.sensorId).set("to", ctx.gforce.rawTime));
        if (peak == null) {
            return;
        }
        double[] position = offset(ctx.direction.value, peak.longitudinal, peak.lateral, limit);
        double x = CENTER_X + position[0];
        double y = CENTER_Y + position[1];
        double half = PEAK_SIDE * Math.sqrt(0.5);
        Path2D diamond = new Path2D.Double();
        diamond.moveTo(x, y - half);
        diamond.lineTo(x + half, y);
        diamond.lineTo(x, y + half);
        diamond.lineTo(x - half, y);
        diamond.closePath();
        g.setColor(ctx.peakColor.value);
        g.fill(diamond);
    }

    /* Точка: центр круга при паузе с прочерком, иначе положение по текущим значениям. */
    private void renderPoint(Graphics2D g, GForceContext ctx, boolean centered,
            int longitudinal, int lateral, int limit) {
        double[] position = centered
                ? new double[]{0d, 0d}
                : offset(ctx.direction.value, longitudinal, lateral, limit);
        Ellipse2D point = new Ellipse2D.Double(
                CENTER_X + position[0] - POINT_RADIUS, CENTER_Y + position[1] - POINT_RADIUS,
                POINT_RADIUS * 2d, POINT_RADIUS * 2d);
        g.setColor(ctx.pointColor.value);
        g.fill(point);
        g.setColor(POINT_STROKE);
        g.setStroke(new BasicStroke(2f));
        g.draw(point);
    }

    /* Полное значение внизу по центру, продольная и поперечная составляющие со знаком - по краям. */
    private void renderTexts(Graphics2D g, GForceContext ctx, Font base, boolean centered,
            int longitudinal, int lateral, Integer vertical) {
        int digits = ctx.fractionDigits.value;
        String dash = localized(KEY + ".dash");
        String totalText = dash;
        String longitudinalText = dash;
        String lateralText = dash;
        if (!centered) {
            double total = Acceleration.magnitude(longitudinal, lateral, vertical);
            UnitValue totalParts = ctx.units.accelerationParts((int) Math.round(total));
            totalText = totalParts.number(digits) + " " + totalParts.unit();
            longitudinalText = signed(ctx.units.accelerationParts(longitudinal), digits);
            lateralText = signed(ctx.units.accelerationParts(lateral), digits);
        }

        g.setColor(ctx.text.color.value);
        g.setFont(base.deriveFont(Font.BOLD));
        drawString(g, totalText, CENTER_X, TOTAL_Y, 0.5);

        g.setColor(ctx.rings.color);
        g.setFont(base.deriveFont(Font.PLAIN, (float) (base.getSize2D() * COMPONENT_SIZE_RATIO)));
        drawString(g, localized(KEY + ".longitudinal") + " " + longitudinalText,
                COMPONENT_LEFT_X, COMPONENT_Y, 0d);
        drawString(g, localized(KEY + ".lateral") + " " + lateralText,
                COMPONENT_RIGHT_X, COMPONENT_Y, 1d);
    }

    /* Контекст кадра: значения всех свойств на момент отрисовываемого кадра. */
    public class GForceContext extends IndicatorContext {

        public final GForceAtomProperty.SensorContext gforce;
        public final MeasurementProperty.Context units;
        public final EnumArrayProperty<Scale>.ArrayContext limit;
        public final EnumArrayProperty<Direction>.ArrayContext direction;
        public final IntegerProperty.IntegerContext trailSec;
        public final EnumArrayProperty<GForcePause>.ArrayContext pause;
        public final BooleanProperty.BooleanContext showPeak;
        public final IntegerProperty.IntegerContext fractionDigits;
        public final TransparentColorProperty.TransparentColorContext background;
        public final TransparentColorProperty.TransparentColorContext rings;
        public final ColorProperty.ColorContext pointColor;
        public final ColorProperty.ColorContext trailColor;
        public final ColorProperty.ColorContext peakColor;
        public final FontColorProperty.FontColorContext text;

        public GForceContext(FrameContext frame) {
            super(frame);
            gforce = mGForce.createContext(frame);
            units = mUnits.createContext(frame);
            limit = mScale.createContext(frame);
            direction = mDirection.createContext(frame);
            trailSec = mTrailSec.createContext(frame);
            pause = mPause.createContext(frame);
            showPeak = mShowPeak.createContext(frame);
            fractionDigits = mFractionDigits.createContext(frame);
            background = mBackground.createContext(frame);
            rings = mRings.createContext(frame);
            pointColor = mPoint.createContext(frame);
            trailColor = mTrail.createContext(frame);
            peakColor = mPeak.createContext(frame);
            text = mText.createContext(frame);
        }
    }

    /* Фабрика контекста, вызывается на каждый кадр. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new GForceContext(frame);
    }
}
```

## Назначение

`GForceIndicator` рисует круг с точкой текущей перегрузки: чем больше продольная и поперечная составляющие, тем дальше точка от центра. Вокруг центра три пунктирных кольца с подписями в выбранных единицах, четыре подписи осей (разгон, торможение, влево, вправо), за точкой тянется след за последние секунды, а по желанию на круге отмечается пик. Под кругом выводятся полное значение и обе составляющие со знаком. Скинов у индикатора нет.

## Как работает

**Данные.** `GForceAtomProperty` (JSON-ключ `GForce`, таблица `sensors_gforce_data`) создаёт `ctx.gforce`. `queryCurrent()` возвращает пару «запись, признак паузы»: внутри записи — запись на время кадра, в паузе — последняя запись перед паузой, вне записи записи нет (тогда `render` ничего не рисует). Составляющие хранятся целыми в мм/с² относительно направления движения. Внутри записи значения линейно уточняются через `calcLongitudinal(rawTime)`, `calcLateral(rawTime)`, `calcVertical(rawTime)`; в паузе берутся значения в конце окна последней записи (`getNext...`). Вертикальная составляющая может быть `null`, тогда в модуль она не входит.

Два дополнительных запроса объявлены в блоке инициализации. `peak` возвращает одну запись с наибольшим `longitudinal² + lateral²` среди записей с `timeRaw <= {to}`, то есть пик с начала записи до текущего кадра. `trail` возвращает записи, окна которых пересекают отрезок от «`to` минус длина следа» до `to`. Оба запроса объявлены без кэша (`DataCacheRule.none()`); для `trail` дополнительно задан `cacheSize(2)`.

**Настройки.** В `defineProperties()` четырнадцать свойств в порядке: `GForce`, `measurement`, `scale`, `direction`, `trailSec`, `pause`, `showPeak`, `fractionDigits`, `background`, `rings`, `point`, `trail`, `peak`, `font`.

- `measurement` — `MeasurementProperty(UnitKind.ACCELERATION)`: система измерений, формат подписи и единица ускорения; применяется ко всем подписям, включая кольца.
- `scale` — предел круга: 1, 1,5, 2 или 3 g (индекс 0..3), по умолчанию 1,5 g. Кольца стоят на трети, двух третях и полном значении предела.
- `direction` — `FELT` (ощущаемая сила, по умолчанию) или `ACCELERATION` (ускорение). Меняет знак смещения по обеим осям и подписи осей.
- `trailSec` — длина следа, `IntegerSliderProperty` с диапазоном 0..10 секунд, по умолчанию 2.
- `pause` — `EnumArrayProperty<GForcePause>`: `CENTER` (по умолчанию) или `LAST`, см. [GForcePause](RU-GForcePause).
- `showPeak` — `BooleanProperty`, по умолчанию `false`.
- `fractionDigits` — знаков после запятой в подписях, диапазон 0..3, по умолчанию 2.
- `background`, `rings` — `TransparentColorProperty`: цвет и прозрачность. Фон — чёрный, прозрачность 65; кольца, оси и подписи — цвет `167, 171, 179`, прозрачность 55.
- `point`, `trail` — `ColorProperty`, оба `74, 144, 226`; `peak` — `ColorProperty` `245, 194, 66`.
- `font` — `FontColorProperty` с размером 30; конструктор класса задаёт цвет по умолчанию `230, 231, 234`.

В `configureDisplay()` в группу «Внешний вид» вынесены все свойства, кроме сенсора и шрифта; длина следа и число знаков показываются ползунками (`DisplayHint.SLIDER`).

**Рисование.** Рисунок строится в базовой сетке 360 x 420 (центр круга `180, 190`, радиус 130). Масштаб `u = min(width / 360, height / 420)`, рисунок центрируется в слое; шрифт берётся через `ctx.text.toFont()` без `ctx.scale`, так как масштабирует сам холст. Порядок:

1. фон: круг с заливкой по цвету и прозрачности `background` и серой обводкой `#3A3D44`;
2. кольца `rings` (пунктир) с подписями вида «число единица» у правого верхнего края каждого кольца; затем оси-крест и четыре подписи сторон;
3. след — только если запись идёт (не пауза) и `trailSec > 0`;
4. метка пика — если включён `showPeak`: закрашенный ромб цвета `peak`;
5. точка: круг радиусом 9,8 с заливкой `point` и светлой обводкой `#E6E7EA`;
6. тексты: полное значение жирным по центру внизу, под кругом слева «продольная ±число», справа «поперечная ±число» мелким шрифтом (13/30 размера шрифта).

Смещение точки считается в `offset(...)`: составляющие делятся на предел круга; в режиме `FELT` положительная продольная составляющая смещает точку вниз, а положительная поперечная — вправо, в режиме `ACCELERATION` продольная смещает вверх, а поперечная — влево. Если длина вектора больше единицы, он нормируется, и точка остаётся на границе круга. Подписи сторон меняются местами вместе с режимом.

След строится из отрезков между соседними записями, которые лежат в одном сегменте записи (`continuesWith`); прозрачность отрезка растёт линейно от 0 у старого конца окна до 1 у текущего времени. Последний отрезок ведёт от последней записи окна до текущей точки, если они из одного сегмента.

Полное значение — `Acceleration.magnitude(продольная, поперечная, вертикальная)`, округлённое до целого мм/с² и переведённое в выбранную единицу; в нём вертикальная составляющая учитывается. Составляющие показываются со знаком (`+` или `-`) и тем же числом знаков.

## Особенности и ограничения

- Метка пика считается только по продольной и поперечной составляющим и по значениям записей без интерполяции, а полное значение в подписи учитывает ещё и вертикальную составляющую и интерполяцию; поэтому «полное» может превышать значение, соответствующее метке пика.
- В паузе при `CENTER` точка стоит в центре, а полное значение и составляющие заменяются прочерком `—`; при `LAST` показывается последнее значение перед паузой. Метка пика (если включена) рисуется и в паузе, след — нет.
- Вне записи и в паузе без предшествующей записи индикатор ничего не рисует.
- За пределом круга нормируется только положение точки; в подписях значения остаются реальными.
- Размер слоя по умолчанию 360 x 420, выравнивание снизу слева; пропорции рисунка фиксированы, при другой пропорции слоя он вписывается по меньшей стороне.
- Свойства `scale`, `direction`, `pause` хранят индекс варианта, а не название: перестановка вариантов в enum сломает сохранённые проекты.
- Переименование свойств (`scale`, `trailSec` и др.) ломает загрузку сохранённых проектов: загрузка идёт по именам.
