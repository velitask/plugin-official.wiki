# SpeedChartIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SlopeSpeedIndicator) | [Следующий](RU-SlopeChartIndicator) | [English](SpeedChartIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedChartIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SpeedChartIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.plugin.official.charts.MillimetersChart;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.data.DistanceSensorAtom;
import com.velitask.sdk.db.DataCacheRule;
import com.velitask.sdk.db.DataCacheStorage;
import com.velitask.sdk.db.DataParams;
import com.velitask.sdk.db.SensorData;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DisplayHint;
import com.velitask.sdk.properties.DistanceSensorProperty;
import com.velitask.sdk.properties.GeoZoomProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerProperty;
import com.velitask.sdk.properties.LineProperty;
import com.velitask.sdk.properties.PropertyGroup;
import java.awt.AlphaComposite;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.Polygon;
import java.awt.RenderingHints;
import java.util.List;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;
import org.abricos.geo.GeoUtils;

/*
 * График скорости вдоль дистанции: окно вокруг текущей позиции,
 * заливка под графиком (цвет интерполируется от низкой до высокой скорости),
 * линия графика, средняя скорость пунктиром, текущая позиция кольцом-маркером.
 */
public class SpeedChartIndicator extends Indicator {

    public static final String NAME = "speedChart";

    private static final String KEY = _KEY + "." + NAME;

    /* Источник скорости и дистанции (одно и то же — DistanceSensorProperty). */
    private final DistanceSensorProperty mDistance = new DistanceSensorProperty();

    {
        /*
         * Range-query: атомы в окне distance ∈ [minDistance, maxDistance].
         * Cache: none — окно скользит за временем, кешировать бессмысленно.
         */
        mDistance.query("speedRange")
                .where("(distance + distanceDelta) >= {minDistance} "
                        + "AND distance < {maxDistance}")
                .orderBy("timeRaw")
                .cache(DataCacheRule.none())
                .cacheSize(2)
                .buildList();

        /*
         * Aggregate: средняя скорость по всему треку. Кешируется один раз
         * (ONCE_CACHE_RULE) — для этого sensor значение не меняется.
         */
        mDistance.aggregate("avgSpeed")
                .select("AVG(speed) AS avgSpeed")
                .where("speed > 0")
                .cache(ONCE_CACHE_RULE)
                .cacheSize(1)
                .build();
    }

    /* Геозум определяет масштаб по X (mm/pixel — через MillimetersChart). */
    private final GeoZoomProperty mGeoZoom = new GeoZoomProperty();

    /*
     * Множитель высоты графика, 1..20. Anonymous IntegerProperty с диапазоном
     * и отключённым skinnable (масштаб не зависит от темы).
     */
    private final IntegerProperty mSpeedScale = new IntegerProperty() {
        {
            setRange(1, 20);
            setSkinnable(false);
        }

        @Override public String getName() { return "SpeedScale"; }
        @Override public Integer getDefault() { return 1; }
        @Override public String getTitle() { return localized(KEY + ".speedScale.title"); }
    };

    /* Стиль линии графика (цвет, толщина). */
    private final LineProperty mLine = new LineProperty();

    /* Цвет заливки на низкой скорости. */
    private static final String FILL_COLOR_LOW = "fillColorLow";
    private final ColorProperty mFillColorLow = new ColorProperty(
            new Color(0, 200, 0, 60), FILL_COLOR_LOW,
            localized(KEY + "." + FILL_COLOR_LOW + ".title"));

    /* Цвет заливки на высокой скорости. */
    private static final String FILL_COLOR_HIGH = "fillColorHigh";
    private final ColorProperty mFillColorHigh = new ColorProperty(
            new Color(200, 0, 0, 60), FILL_COLOR_HIGH,
            localized(KEY + "." + FILL_COLOR_HIGH + ".title"));

    /* Цвет пунктирной линии средней скорости. */
    private static final String AVG_COLOR = "avgColor";
    private final ColorProperty mAvgColor = new ColorProperty(
            new Color(255, 255, 0, 180), AVG_COLOR,
            localized(KEY + "." + AVG_COLOR + ".title"));

    @Override public String getName() { return NAME; }
    @Override public String getTitle() { return localized(KEY + ".title"); }
    @Override public String getDescription() { return localized(KEY + ".description"); }
    @Override public String getTags() { return localized(KEY + ".tags"); }

    /* Стартовый макет: низ-слева, отступ 100/100, размер 600 x 300. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(100D, null, null, 100d);
        maket.setLayerSize(600d, 300d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mDistance, mGeoZoom, mSpeedScale, mLine,
            mFillColorLow, mFillColorHigh, mAvgColor
        };
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mGeoZoom, PropertyGroup.APPEARANCE);
        /* SLIDER hint — UI рендерит speedScale как ползунок 1..20, не spinner. */
        config.set(mSpeedScale, PropertyGroup.APPEARANCE, DisplayHint.SLIDER);
        config.set(mLine, PropertyGroup.APPEARANCE);
        config.set(mFillColorLow, PropertyGroup.APPEARANCE);
        config.set(mFillColorHigh, PropertyGroup.APPEARANCE);
        config.set(mAvgColor, PropertyGroup.APPEARANCE);
    }

    /* Один скин "neon": зелёная неоновая линия, светящиеся заливка и avg. */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("neon", localized(KEY + ".skin.neon"))
            .set(mLine.getColor().skin(0, 255, 100))
            .set(mLine.getThickness().skin(4))
            .set(mFillColorLow.skin(0, 100, 0, 40))
            .set(mFillColorHigh.skin(0, 255, 0, 80))
            .set(mAvgColor.skin(0, 200, 200, 150))
            .build()
        };
    }

    /*
     * Once-cache rule: кешируется одно значение (ключ "avg") навсегда —
     * до явной инвалидации. Подходит для агрегатов по всему треку.
     */
    private static final DataCacheRule ONCE_CACHE_RULE = new DataCacheRule() {
        @Override public boolean isCached(DataParams p, DataCacheStorage c) { return c.has("avg"); }
        @Override public Object getFromCache(DataParams p, DataCacheStorage c) { return c.get("avg"); }
        @Override public void store(DataParams p, Object data, DataCacheStorage c) { c.put("avg", data); }
    };

    /*
     * Render: четыре слоя — заливка под кривой, сама линия, пунктир средней,
     * круглый маркер текущей позиции в центре.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        SpeedChartContext ctx = (SpeedChartContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        long rawTime = mDistance.convertToRawTime(ctx.player.time);
        if (ctx.player.isPreview) {
            rawTime = mDistance.clampToSensorRange(rawTime);
        }
        DistanceSensorAtom currAtom = mDistance.queryAtom(rawTime);
        if (currAtom == null) {
            return;
        }

        /*
         * Окно отображения: центр = текущая дистанция, ширина по mGeoZoom.
         * MillimetersChart переводит миллиметры в пиксели по выбранному zoom
         * на широте экватора (LAT_EQUATOR — упрощение для chart-сценария).
         */
        MillimetersChart chart = new MillimetersChart(
                ctx.width, ctx.height,
                ctx.geoZoom.value, GeoUtils.LAT_EQUATOR,
                currAtom.distance, 0,
                1, 1
        );

        /* Расширяем диапазон на 50px — чтобы график не обрезался по краям. */
        long margin = chart.getMmPerPixel() * 50;
        long minDist = chart.getMinMmX() - margin;
        long maxDist = chart.getMaxMmX() + margin;

        /* Range-query через зарегистрированный manager "speedRange". */
        DataParams rangeParams = DataParams
                .of("sensorId", mDistance.getSensorId())
                .set("minDistance", minDist)
                .set("maxDistance", maxDist);

        List<DistanceSensorAtom> atoms = mDistance.queryList("speedRange", rangeParams);
        if (atoms == null || atoms.isEmpty()) {
            return;
        }

        /* maxSpeed нужен для нормализации Y-оси и для интерполяции цвета заливки. */
        int maxSpeed = 0;
        for (DistanceSensorAtom atom : atoms) {
            int s = Math.max(atom.speed, atom.speed + atom.speedDelta);
            if (s > maxSpeed) {
                maxSpeed = s;
            }
        }
        if (maxSpeed == 0) {
            return;
        }

        /* yScale: пиксели на единицу скорости. *1.1 даёт 10% воздуха сверху. */
        double yScale = (double) ctx.height * ctx.speedScale.value / (maxSpeed * 1.1);

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        renderFill(g, chart, atoms, maxSpeed, yScale, ctx);
        renderLine(g, chart, atoms, yScale, ctx);
        renderAvgLine(g, chart, yScale, ctx);
        renderMarker(g, chart, currAtom, yScale, ctx);
    }

    /* Скорость → пиксельная Y-координата (snapped к высоте слоя). */
    private int speedToPixelY(int speed, double yScale, int height) {
        return height - (int) (speed * yScale);
    }

    /*
     * Заливка под графиком трапециями. Между точками шире MIN_PX_BETWEEN_POINTS
     * рисуется одна трапеция; цвет интерполируется между fillColorLow и
     * fillColorHigh пропорционально средней скорости в этом сегменте.
     * Группировка соседних точек уменьшает количество полигонов на плотных треках.
     */
    private void renderFill(Graphics2D g, MillimetersChart chart,
            List<DistanceSensorAtom> atoms, int maxSpeed,
            double yScale, SpeedChartContext ctx) {
        int height = ctx.height;
        Color cLow = ctx.fillColorLow.value;
        Color cHigh = ctx.fillColorHigh.value;

        for (int i = 0; i < atoms.size(); i++) {
            DistanceSensorAtom atom = atoms.get(i);
            int x1 = chart.convertMmToPxX(atom.distance);
            int y1 = speedToPixelY(atom.speed, yScale, height);

            int x2, y2;
            int speedSum = atom.speed;
            int speedCount = 1;

            boolean found = false;
            /* Ищем «следующую» точку, сдвинутую минимум на MIN_PX_BETWEEN_POINTS. */
            for (int j = i + 1; j < atoms.size(); j++) {
                DistanceSensorAtom next = atoms.get(j);
                x2 = chart.convertMmToPxX(next.getNextDistance());
                if ((x2 - x1) >= MIN_PX_BETWEEN_POINTS) {
                    y2 = speedToPixelY(next.getNextSpeed(), yScale, height);
                    speedSum += next.getNextSpeed();
                    speedCount++;
                    i = j;
                    found = true;

                    double ratio = (double) speedSum / speedCount / maxSpeed;
                    ratio = Math.max(0, Math.min(1, ratio));

                    Polygon polygon = new Polygon();
                    polygon.addPoint(x1, height);
                    polygon.addPoint(x1, y1);
                    polygon.addPoint(x2, y2);
                    polygon.addPoint(x2, height);

                    g.setColor(lerpColor(cLow, cHigh, ratio));
                    g.fillPolygon(polygon);
                    break;
                }
                speedSum += next.speed;
                speedCount++;
            }
            if (!found) {
                /* Hatch path: рисуем последний opended сегмент. */
                x2 = chart.convertMmToPxX(atom.getNextDistance());
                y2 = speedToPixelY(atom.getNextSpeed(), yScale, height);
                if (x2 - x1 < 1) continue;

                double ratio = (double) (atom.speed + atom.getNextSpeed()) / 2.0 / maxSpeed;
                ratio = Math.max(0, Math.min(1, ratio));

                Polygon polygon = new Polygon();
                polygon.addPoint(x1, height);
                polygon.addPoint(x1, y1);
                polygon.addPoint(x2, y2);
                polygon.addPoint(x2, height);

                g.setColor(lerpColor(cLow, cHigh, ratio));
                g.fillPolygon(polygon);
            }
        }
    }

    /* Минимальное расстояние в пикселях между двумя соседними точками графика. */
    private static final int MIN_PX_BETWEEN_POINTS = 2;

    /* Линия графика поверх заливки — ROUND-stroke по той же логике группировки. */
    private void renderLine(Graphics2D g, MillimetersChart chart,
            List<DistanceSensorAtom> atoms,
            double yScale, SpeedChartContext ctx) {
        int height = ctx.height;
        float depth = (float) (ctx.line.thickness * ctx.scale);
        g.setStroke(new BasicStroke(depth, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND));
        g.setColor(ctx.line.color);

        int x1, y1, x2, y2;
        for (int i = 0; i < atoms.size(); i++) {
            DistanceSensorAtom atom = atoms.get(i);
            x1 = chart.convertMmToPxX(atom.distance);
            y1 = speedToPixelY(atom.speed, yScale, height);

            boolean hasNext = false;
            i++;
            for (; i < atoms.size(); i++) {
                DistanceSensorAtom next = atoms.get(i);
                x2 = chart.convertMmToPxX(next.getNextDistance());
                y2 = speedToPixelY(next.getNextSpeed(), yScale, height);
                if ((x2 - x1) >= MIN_PX_BETWEEN_POINTS) {
                    hasNext = true;
                    g.drawLine(x1, y1, x2, y2);
                    break;
                }
            }
            if (!hasNext) {
                x2 = chart.convertMmToPxX(atom.getNextDistance());
                y2 = speedToPixelY(atom.getNextSpeed(), yScale, height);
                g.drawLine(x1, y1, x2, y2);
            }
        }
    }

    /* Горизонтальный пунктир средней скорости по всему треку. Пропускается, если avg = 0. */
    private void renderAvgLine(Graphics2D g, MillimetersChart chart,
            double yScale, SpeedChartContext ctx) {
        DataParams avgParams = DataParams.of("sensorId", mDistance.getSensorId());
        SensorData avgData = mDistance.queryItem("avgSpeed", avgParams);
        if (avgData == null || !avgData.has("avgSpeed")) return;

        Object avgValue = avgData.get("avgSpeed");
        if (avgValue == null) return;
        int avgSpeed = ((Number) avgValue).intValue();
        if (avgSpeed <= 0) return;

        int y = speedToPixelY(avgSpeed, yScale, ctx.height);

        float[] dash = {10f, 8f};
        g.setStroke(new BasicStroke(
                2f, BasicStroke.CAP_SQUARE, BasicStroke.JOIN_ROUND,
                10f, dash, 0f
        ));
        g.setColor(ctx.avgColor.value);
        g.drawLine(0, y, ctx.width, y);
    }

    /*
     * Маркер текущей позиции — кольцо в центре графика.
     * AlphaComposite.Clear «вырезает» внутренний круг, давая эффект кольца.
     */
    private void renderMarker(Graphics2D g, MillimetersChart chart,
            DistanceSensorAtom currAtom,
            double yScale, SpeedChartContext ctx) {
        float depth = (float) (ctx.line.thickness * ctx.scale);
        int rOut = (int) (depth * 6);
        int rIn = (int) (depth * 4);

        int x = ctx.width / 2;
        int y = speedToPixelY(currAtom.speed, yScale, ctx.height);

        g.setColor(ctx.line.color);
        g.fillOval(x - rOut / 2, y - rOut / 2, rOut, rOut);

        g.setComposite(AlphaComposite.Clear);
        g.fillOval(x - rIn / 2, y - rIn / 2, rIn, rIn);
        g.setComposite(AlphaComposite.SrcOver);
    }

    /* Линейная интерполяция между двумя цветами по t ∈ [0,1] (включая alpha). */
    private static Color lerpColor(Color a, Color b, double t) {
        return new Color(
                (int) (a.getRed() + (b.getRed() - a.getRed()) * t),
                (int) (a.getGreen() + (b.getGreen() - a.getGreen()) * t),
                (int) (a.getBlue() + (b.getBlue() - a.getBlue()) * t),
                (int) (a.getAlpha() + (b.getAlpha() - a.getAlpha()) * t)
        );
    }

    /* Контекст с снимками всех свойств. */
    public class SpeedChartContext extends IndicatorContext {

        public final IntegerProperty.IntegerContext geoZoom;
        public final IntegerProperty.IntegerContext speedScale;
        public final LineProperty.LineContext line;
        public final ColorProperty.ColorContext fillColorLow;
        public final ColorProperty.ColorContext fillColorHigh;
        public final ColorProperty.ColorContext avgColor;

        public SpeedChartContext(Player player, Canvas canvas) {
            super(player, canvas);
            geoZoom = mGeoZoom.createContext();
            speedScale = mSpeedScale.createContext();
            line = mLine.createContext();
            fillColorLow = mFillColorLow.createContext();
            fillColorHigh = mFillColorHigh.createContext();
            avgColor = mAvgColor.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new SpeedChartContext(player, canvas);
    }
}
```

## Назначение

`SpeedChartIndicator` — график скорости вдоль дистанции. Показывает «окно» вокруг текущей позиции (ширина задаётся geoZoom): сама кривая скорости, заливка под ней с интерполированным цветом (зелёный → красный по уровню скорости), горизонтальный пунктир средней скорости трека и круглый маркер «вы здесь» в центре. Заточено под обзорный мониторинг — видно где ускорение, где торможение, как текущая скорость соотносится со средней.

## Как работает

**Данные.** [`DistanceSensorProperty`][javadoc-DistanceSensorProperty] с двумя кастомными query-manager'ами: `"speedRange"` — атомы в окне `distance ∈ [minDistance, maxDistance]` (без кеша — окно скользит), `"avgSpeed"` — `AVG(speed) WHERE speed > 0` по всему треку (cached once-forever, агрегат по треку не меняется). Текущий атом для маркера через стандартный `queryAtom(rawTime)`.

**Настройки.** Семь свойств: источник, [`GeoZoomProperty`][javadoc-GeoZoomProperty] (масштаб X через [`MillimetersChart`](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/charts/MillimetersChart.java) — конвертер mm↔px на широте экватора), [`IntegerProperty`][javadoc-IntegerProperty] `speedScale` (множитель Y, 1..20, рендерится как [`SLIDER`][javadoc-DisplayHint] hint), [`LineProperty`][javadoc-LineProperty] (цвет+толщина кривой), три [`ColorProperty`][javadoc-ColorProperty] (заливка низкая, заливка высокая, цвет средней).

**Рисование.** Окно вокруг текущей дистанции, range-query даёт массив атомов, считается `maxSpeed` для Y-нормализации (`yScale = height × speedScale / (maxSpeed × 1.1)` — 10% запас сверху). Четыре слоя в порядке: (1) **заливка** трапециями, цвет интерполируется `lerpColor(low, high, mean/max)` — точки группируются по `MIN_PX_BETWEEN_POINTS=2` чтобы не рисовать тысячи микро-полигонов на плотных треках; (2) **линия** графика — `BasicStroke` ROUND, та же group-логика; (3) **пунктир средней** — горизонтальная линия через всю ширину; (4) **маркер позиции** — кольцо в центре, внутренний круг «вырезается» через `AlphaComposite.Clear`.

## Особенности и ограничения

- **`MillimetersChart` использует `LAT_EQUATOR`** — упрощение для chart-сценария (масштабирование по X не зависит от реальной широты трека). Для треков на больших широтах это даёт небольшое искажение масштаба, но визуально на графике скорости незаметно.
- **`MIN_PX_BETWEEN_POINTS = 2`** — на плотных GPS-треках сотни атомов попадают в одну точку графика, грубая группировка обязательна. Без неё — тысячи полигонов на кадр.
- **Avg-кеш — once-forever** через `ONCE_CACHE_RULE` (ключ `"avg"`). При повторном импорте source кеш не инвалидируется автоматически — это OK, потому что новый импорт создаёт новый sensorId.
- **Маркер через `AlphaComposite.Clear`** — кольцо рисуется как «filled большой круг − filled маленький круг через clear». В альтернативу можно было `g.drawOval` со stroke, но clear даёт ровный border без stroke-внутренней анти-алиаса.
- Если `maxSpeed == 0` (трек со всеми нулевыми скоростями) — индикатор не рисует ничего, чтобы избежать делений на ноль.

[javadoc-DistanceSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/DistanceSensorProperty.html
[javadoc-GeoZoomProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/GeoZoomProperty.html
[javadoc-IntegerProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/IntegerProperty.html
[javadoc-DisplayHint]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/DisplayHint.html
[javadoc-LineProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/LineProperty.html
[javadoc-ColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/ColorProperty.html





