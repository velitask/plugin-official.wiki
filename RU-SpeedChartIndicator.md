# SpeedChartIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SlopeChartIndicator) | [Следующий](RU-SlopeTextIndicator) | [English](SpeedChartIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedChartIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SpeedChartIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.plugin.official.charts.MillimetersChart;
import com.velitask.sdk.FrameContext;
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

/* Индикатор «Скорость График»: график скорости вокруг текущей позиции с градиентной заливкой, средней скоростью и маркером. */
public class SpeedChartIndicator extends Indicator {

    /* Стабильное имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "speedChart";

    /* Префикс ключей локализации: Plugin.Indicator.speedChart. */
    private static final String KEY = _KEY + "." + NAME;

    /* Датчик дистанции (JSON "Distance"): из атомов берутся дистанция и скорость. */
    private final DistanceSensorProperty mDistance = new DistanceSensorProperty();

    {
        /*
         * Запрос "speedRange": атомы, пересекающие диапазон дистанций [minDistance, maxDistance),
         * в порядке времени. Без кэша.
         */
        mDistance.query("speedRange")
                .where("(distance + distanceDelta) >= {minDistance} "
                        + "AND distance < {maxDistance}")
                .orderBy("timeRaw")
                .cache(DataCacheRule.none())
                .cacheSize(2)
                .buildList();

        /*
         * Агрегат "avgSpeed": средняя ненулевая скорость по всему сенсору,
         * взвешенная по длительности атомов. Результат кэшируется отдельно для каждого сенсора.
         */
        mDistance.aggregate("avgSpeed")
                .select("SUM(speed * duration) * 1.0 / SUM(duration) AS avgSpeed")
                .where("speed > 0 AND duration > 0")
                .cache(ONCE_CACHE_RULE)
                .cacheSize(1)
                .build();
    }

    /* Горизонтальный масштаб (JSON "geoZoom"): уровень карты 8..19, по умолчанию 14. */
    private final GeoZoomProperty mGeoZoom = new GeoZoomProperty();

    /*
     * Вертикальный масштаб скорости (JSON "SpeedScale"): 1..20, по умолчанию 1.
     * В скины не входит.
     */
    private final IntegerProperty mSpeedScale = new IntegerProperty() {
        {
            setRange(1, 20);
            setSkinnable(false);
        }

        @Override
        public String getName() {
            return "SpeedScale";
        }

        @Override
        public Integer getDefault() {
            return 1;
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".speedScale.title");
        }
    };

    /* Линия графика (JSON "line"): используются цвет и толщина; тип линии и паттерн штриха в рисовании не участвуют. */
    private final LineProperty mLine = new LineProperty();

    /* JSON-имя свойства «Заливка (мин)». */
    private static final String FILL_COLOR_LOW = "fillColorLow";
    /* Цвет заливки при малой скорости (по умолчанию зелёный, альфа 60). */
    private final ColorProperty mFillColorLow = new ColorProperty(
            new Color(0, 200, 0, 60),
            FILL_COLOR_LOW,
            localized(KEY + "." + FILL_COLOR_LOW + ".title")
    );

    /* JSON-имя свойства «Заливка (макс)». */
    private static final String FILL_COLOR_HIGH = "fillColorHigh";
    /* Цвет заливки при максимальной скорости окна (по умолчанию красный, альфа 60). */
    private final ColorProperty mFillColorHigh = new ColorProperty(
            new Color(200, 0, 0, 60),
            FILL_COLOR_HIGH,
            localized(KEY + "." + FILL_COLOR_HIGH + ".title")
    );

    /* JSON-имя свойства «Цвет средней скорости». */
    private static final String AVG_COLOR = "avgColor";
    /* Цвет пунктирной линии средней скорости (по умолчанию жёлтый, альфа 180). */
    private final ColorProperty mAvgColor = new ColorProperty(
            new Color(255, 255, 0, 180),
            AVG_COLOR,
            localized(KEY + "." + AVG_COLOR + ".title")
    );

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
    /* Макет по умолчанию: слой 600x300 у левого нижнего угла, отступы слева 100 и снизу 100. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(100D, null, null, 100d);
        maket.setLayerSize(600d, 300d);
    }

    @Override
    /* Порядок свойств совпадает с порядком в панели настроек и в JSON. */
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mDistance,
            mGeoZoom, mSpeedScale,
            mLine,
            mFillColorLow, mFillColorHigh, mAvgColor
        };
    }

    @Override
    /* Все настройки внешнего вида в группе «Внешний вид»; масштаб скорости - ползунком. */
    public void configureDisplay(DisplayConfig config) {
        config.set(mGeoZoom, PropertyGroup.APPEARANCE);
        config.set(mSpeedScale, PropertyGroup.APPEARANCE, DisplayHint.SLIDER);
        config.set(mLine, PropertyGroup.APPEARANCE);
        config.set(mFillColorLow, PropertyGroup.APPEARANCE);
        config.set(mFillColorHigh, PropertyGroup.APPEARANCE);
        config.set(mAvgColor, PropertyGroup.APPEARANCE);
    }

    @Override
    /* Скин "neon" («Неоновый зелёный»): зелёная линия толщиной 4 и зелёные заливки. */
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
     * Правило кэша «один раз на сенсор»: результат агрегата хранится под ключом
     * "avg:<sensorId>" и отдаётся при любых прочих параметрах запроса.
     */
    private static final DataCacheRule ONCE_CACHE_RULE = new DataCacheRule() {
        @Override
        public boolean isCached(DataParams params, DataCacheStorage cache) {
            return cache.has(avgKey(params));
        }

        @Override
        public Object getFromCache(DataParams params, DataCacheStorage cache) {
            return cache.get(avgKey(params));
        }

        @Override
        public void store(DataParams params, Object data, DataCacheStorage cache) {
            cache.put(avgKey(params), data);
        }

        /* Ключ кэша включает идентификатор сенсора. */
        private String avgKey(DataParams params) {
            return "avg:" + ((Number) params.get("sensorId")).longValue();
        }
    };

    @Override
    /* Рисование одного кадра: окно графика, масштаб по вертикали, заливка, линия, средняя скорость, маркер. */
    public void render(IndicatorContext indicatorContext) {
        SpeedChartContext ctx = (SpeedChartContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Атом дистанции на текущий момент; в паузе записи - последний атом до паузы. Нет данных - ничего не рисуем. */
        DistanceSensorAtom currAtom = ctx.distance.queryAtomOrBefore();
        if (currAtom == null) {
            return;
        }

        /*
         * Окно графика по горизонтали: центр - дистанция текущей точки, масштаб X - по geoZoom.
         * По вертикали масштаб считается отдельно (yScale), поэтому центр и масштаб Y здесь не используются.
         */
        MillimetersChart chart = new MillimetersChart(
                ctx.width, ctx.height,
                ctx.geoZoom.value, GeoUtils.LAT_EQUATOR,
                currAtom.distance, 0,
                1, 1
        );

        /* Запас в 50 пикселей с каждой стороны окна. */
        long margin = chart.getMmPerPixel() * 50;
        long minDist = chart.getMinMmX() - margin;
        long maxDist = chart.getMaxMmX() + margin;

        /* Параметры запроса: сенсор и границы диапазона дистанций. */
        DataParams rangeParams = DataParams
                .of("sensorId", ctx.distance.sensorId)
                .set("minDistance", minDist)
                .set("maxDistance", maxDist);

        /* Атомы дистанции в окне. */
        List<DistanceSensorAtom> atoms = ctx.distance.queryList("speedRange", rangeParams);
        if (atoms == null || atoms.isEmpty()) {
            return;
        }

        /* Максимальная скорость среди атомов окна (начало или конец атома). Нулевая - рисовать нечего. */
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

        /*
         * Пикселей на единицу скорости: максимум окна занимает высоту слоя / 1,1 (запас 10%),
         * умноженную на «Масштаб скорости».
         */
        double yScale = (double) ctx.height * ctx.speedScale.value / (maxSpeed * 1.1);

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        /* Заливка под графиком. */
        renderFill(g, chart, atoms, maxSpeed, yScale, ctx);
        /* Линия скорости. */
        renderLine(g, chart, atoms, yScale, ctx);
        /* Пунктирная линия средней скорости. */
        renderAvgLine(g, chart, yScale, ctx);
        /* Маркер текущей скорости по центру слоя. */
        renderMarker(g, chart, currAtom, yScale, ctx);
    }

    /* Скорость в координату Y: ноль - низ слоя, больше скорость - выше. */
    private int speedToPixelY(int speed, double yScale, int height) {
        return height - (int) (speed * yScale);
    }

    /*
     * Заливка трапециями между точками; цвет - линейная смесь «мин» и «макс»
     * по отношению средней скорости участка к максимуму окна.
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
            for (int j = i + 1; j < atoms.size(); j++) {
                DistanceSensorAtom next = atoms.get(j);
                /* Заливка не переходит через паузу записи. */
                if (!atoms.get(j - 1).continuesWith(next)) {
                    break;
                }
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
                x2 = chart.convertMmToPxX(atom.getNextDistance());
                y2 = speedToPixelY(atom.getNextSpeed(), yScale, height);
                if (x2 - x1 < 1) {
                    continue;
                }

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

    /* Минимальный шаг по X (в пикселях) для объединения близких точек. */
    private static final int MIN_PX_BETWEEN_POINTS = 2;

    /* Линия: близкие по X атомы объединяются в один отрезок. */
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
            /* Индекс паузы записи, на которой оборвалось объединение атомов; -1 - паузы не было. */
            int gapAt = -1;
            for (int j = i + 1; j < atoms.size(); j++) {
                DistanceSensorAtom next = atoms.get(j);
                /* Линия не переходит через паузу записи. */
                if (!atoms.get(j - 1).continuesWith(next)) {
                    gapAt = j;
                    break;
                }
                x2 = chart.convertMmToPxX(next.getNextDistance());
                y2 = speedToPixelY(next.getNextSpeed(), yScale, height);
                if ((x2 - x1) >= MIN_PX_BETWEEN_POINTS) {
                    hasNext = true;
                    i = j;
                    g.drawLine(x1, y1, x2, y2);
                    break;
                }
            }
            if (!hasNext) {
                x2 = chart.convertMmToPxX(atom.getNextDistance());
                y2 = speedToPixelY(atom.getNextSpeed(), yScale, height);
                g.drawLine(x1, y1, x2, y2);
                /* Продолжаем с атома после паузы или завершаем обход. */
                i = gapAt < 0 ? atoms.size() : gapAt - 1;
            }
        }
    }

    /*
     * Средняя скорость по всему сенсору (агрегат "avgSpeed"); нулевая или отсутствующая - не рисуется.
     * Линия фиксированной толщины 2 с пунктиром 10/8.
     */
    private void renderAvgLine(Graphics2D g, MillimetersChart chart,
            double yScale, SpeedChartContext ctx) {
        DataParams avgParams = DataParams.of("sensorId", ctx.distance.sensorId);
        SensorData avgData = ctx.distance.queryItem("avgSpeed", avgParams);
        if (avgData == null || !avgData.has("avgSpeed")) {
            return;
        }

        Object avgValue = avgData.get("avgSpeed");
        if (avgValue == null) {
            return;
        }
        int avgSpeed = ((Number) avgValue).intValue();
        if (avgSpeed <= 0) {
            return;
        }

        int y = speedToPixelY(avgSpeed, yScale, ctx.height);

        float[] dash = {10f, 8f};
        g.setStroke(new BasicStroke(
                2f, BasicStroke.CAP_SQUARE, BasicStroke.JOIN_ROUND,
                10f, dash, 0f
        ));
        g.setColor(ctx.avgColor.value);
        g.drawLine(0, y, ctx.width, y);
    }

    /* Маркер - кольцо: по X в центре слоя, по Y на текущей скорости; внутренний круг вырезается в прозрачность. */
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

    /* Покомпонентная линейная смесь двух цветов (включая альфа-канал). */
    private static Color lerpColor(Color a, Color b, double t) {
        return new Color(
                (int) (a.getRed() + (b.getRed() - a.getRed()) * t),
                (int) (a.getGreen() + (b.getGreen() - a.getGreen()) * t),
                (int) (a.getBlue() + (b.getBlue() - a.getBlue()) * t),
                (int) (a.getAlpha() + (b.getAlpha() - a.getAlpha()) * t)
        );
    }

    /* Значения свойств на текущий кадр. Создаётся в createContext(frame). */
    public class SpeedChartContext extends IndicatorContext {

        public final DistanceSensorProperty.SensorContext distance;
        public final IntegerProperty.IntegerContext geoZoom;
        public final IntegerProperty.IntegerContext speedScale;
        public final LineProperty.LineContext line;
        public final ColorProperty.ColorContext fillColorLow;
        public final ColorProperty.ColorContext fillColorHigh;
        public final ColorProperty.ColorContext avgColor;

        public SpeedChartContext(FrameContext frame) {
            super(frame);
            distance = mDistance.createContext(frame);
            geoZoom = mGeoZoom.createContext(frame);
            speedScale = mSpeedScale.createContext(frame);
            line = mLine.createContext(frame);
            fillColorLow = mFillColorLow.createContext(frame);
            fillColorHigh = mFillColorHigh.createContext(frame);
            avgColor = mAvgColor.createContext(frame);
        }
    }

    @Override
    /* Фабрика контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new SpeedChartContext(frame);
    }
}
```

Формат сохранения индикатора описан на странице [SpeedChartIndicator JSON](RU-SpeedChartIndicator-JSON). Руководство для пользователя: [Скорость График](RU-User-SpeedChartIndicator).

## Назначение

`SpeedChartIndicator` (имя в JSON `speedChart`, название в интерфейсе «Скорость График») рисует график скорости вдоль трека вокруг текущей позиции: линию скорости, заливку под ней с плавным переходом цвета от «мин» к «макс», пунктирную линию средней скорости и кольцевой маркер текущей скорости в центре слоя.

## Как работает

### Данные

- Единственный датчик — `DistanceSensorProperty` (JSON-ключ `Distance`, в интерфейсе «Дистанция»). Атом `DistanceSensorAtom` несёт накопленную дистанцию `distance` в миллиметрах и скорость `speed` в мм/ч с приращениями `speedDelta` и `distanceDelta`.
- Текущий атом берётся без аргументов: `ctx.distance.queryAtomOrBefore()` — атом на время кадра, а в паузе записи (остановка, автопауза прибора) последний атом до паузы, поэтому график и маркер не пропадают. Сенсор — `ctx.distance.sensorId`.
- Менеджер `speedRange` возвращает атомы, пересекающие диапазон дистанций `[minDistance, maxDistance)`, в порядке `timeRaw`, без кэша.
- Агрегат `avgSpeed` — средняя скорость по всему сенсору, взвешенная по длительности: `SUM(speed * duration) / SUM(duration)` по атомам с `speed > 0` и `duration > 0` (простое среднее `AVG(speed)` больше не используется). Правило кэша `ONCE_CACHE_RULE` сохраняет результат под ключом `avg:<идентификатор сенсора>`, то есть считает один раз для каждого сенсора.
- Абсолютные единицы скорости на графике не показываются: важны только соотношения значений.

### Настройки

| JSON-ключ | Тип SDK | По умолчанию | Диапазон | Роль |
|---|---|---|---|---|
| `Distance` | `DistanceSensorProperty` | не выбран | — | Источник и сенсор дистанции и скорости. |
| `geoZoom` | `GeoZoomProperty` | 14 | 8..19 | Горизонтальный масштаб: сколько миллиметров дистанции приходится на пиксель. |
| `SpeedScale` | `IntegerProperty` | 1 | 1..20 | Растяжение графика по вертикали. |
| `line` | `LineProperty` | белая, толщина 1, сплошная | толщина 0..50 | Линия скорости и маркер; используются только цвет и толщина. |
| `fillColorLow` | `ColorProperty` | 0, 200, 0, 60 | 0..255 по каналам | Цвет заливки при малой скорости. |
| `fillColorHigh` | `ColorProperty` | 200, 0, 0, 60 | 0..255 по каналам | Цвет заливки при максимальной скорости окна. |
| `avgColor` | `ColorProperty` | 255, 255, 0, 180 | 0..255 по каналам | Цвет линии средней скорости. |

`geoZoom` и `SpeedScale` объявлены нескиннируемыми. Скин `neon` («Неоновый зелёный») задаёт линию (0, 255, 100) толщиной 4, `fillColorLow` (0, 100, 0, 40), `fillColorHigh` (0, 255, 0, 80) и `avgColor` (0, 200, 200, 150).

### Рисование

1. Атом текущего момента не найден (вне записи) — кадр остаётся пустым; в паузе записи берётся последний атом до паузы.
2. Строится `MillimetersChart` с центром по X в дистанции текущего атома и множителями масштаба 1 и 1. По Y этот объект не используется: вертикальный масштаб считается отдельно.
3. Запрашиваются атомы окна плюс запас `50 * mmPerPixel` с каждой стороны. Нет атомов — выход.
4. `maxSpeed` — максимум `max(speed, speed + speedDelta)` по атомам окна. Нулевой максимум — выход.
5. Вертикальный масштаб: `yScale = высота_слоя * SpeedScale / (maxSpeed * 1.1)`. Нулевая скорость лежит на нижнем краю слоя; при `SpeedScale = 1` максимум окна занимает около 91% высоты.
6. Заливка: трапеции от нижнего края слоя до линии скорости между соседними точками (близкие по X точки объединяются при шаге меньше 2 пикселей; объединение прекращается на паузе записи — между атомами, которые не продолжают друг друга, заливка не строится). Цвет — линейная смесь `fillColorLow` и `fillColorHigh` по отношению средней скорости участка к `maxSpeed` (от 0 до 1), включая альфа-канал.
7. Линия скорости: `BasicStroke` толщиной `thickness * scale`, окончание и соединение скруглены. Атомы объединяются только внутри одного отрезка записи (`continuesWith`): на паузе объединение обрывается, и следующий отрезок линии начинается с атома после паузы.
8. Средняя скорость: горизонтальная линия на высоте агрегата `avgSpeed`; не рисуется при отсутствии значения или нуле. Перо фиксировано: толщина 2, пунктир 10/8 пикселей, цвет `avgColor`.
9. Маркер: по X в центре слоя, по Y на текущей скорости; внешний круг диаметром `6 * толщина`, внутренний диаметром `4 * толщина` вырезается режимом `AlphaComposite.Clear`.

## Особенности и ограничения

- **Автомасштаб по окну.** Вертикальный масштаб пересчитывается каждый кадр по максимуму скорости в видимом окне, поэтому высота графика «дышит» при проезде быстрых и медленных участков. `SpeedScale` лишь усиливает этот масштаб.
- **Средняя скорость глобальная.** Линия считается по всему сенсору (с весом по длительности атомов; нулевая скорость не учитывается), а масштаб — только по окну, поэтому средняя может оказаться выше верхнего края слоя.
- **Кэш средней скорости.** Результат кэшируется один раз для каждого сенсора под ключом `avg:<идентификатор сенсора>`, поэтому смена сенсора даёт новое значение, а не старое.
- **Широта не учитывается.** `MillimetersChart` получает `GeoUtils.LAT_EQUATOR` и широту в расчёте не использует (см. [MillimetersChart](RU-MillimetersChart)).
- **Тип и паттерн линии не работают.** Перо создаётся без штриха, линия всегда сплошная.
- **Нулевая толщина.** При толщине 0 диаметры маркера обнуляются и он не виден.
- **Маркер по центру.** Позиция маркера по X — середина слоя, а не пересчёт дистанции.
- **Минимальный шаг по X** здесь 2 пикселя (в [SlopeChartIndicator](RU-SlopeChartIndicator) — 5).
