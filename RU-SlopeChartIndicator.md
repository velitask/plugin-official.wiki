# SlopeChartIndicator

[Вверх](RU-Code) | [Предыдущий](RU-DistanceTextIndicator) | [Следующий](RU-SpeedChartIndicator) | [English](SlopeChartIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeChartIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SlopeChartIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.plugin.official.charts.MillimetersChart;
import com.velitask.plugin.official.slope.SlopeGroupAtom;
import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.data.SlopeSensorAtom;
import com.velitask.sdk.db.DataCacheRule;
import com.velitask.sdk.db.DataParams;
import com.velitask.sdk.db.PluginDatabase;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DisplayHint;
import com.velitask.sdk.properties.GeoZoomProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerProperty;
import com.velitask.sdk.properties.LineProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.SlopeAtomProperty;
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

/* Индикатор «Высота График»: профиль высоты вокруг текущей позиции, цветная заливка участков и маркер. */
public class SlopeChartIndicator extends Indicator {

    /* Стабильное имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "slopeChart";

    /* Префикс ключей локализации: Plugin.Indicator.slopeChart. */
    private static final String KEY = _KEY + "." + NAME;

    /* Минимальный шаг по X (в пикселях) между точками линии: более близкие атомы сливаются в один отрезок. */
    private static final int MIN_PX_BETWEEN_POINTS = 5;

    /* Цвет заливки равнинных участков (JSON "fillPlain"), по умолчанию белый. Его альфа заменяется на «Прозрачность заливки». */
    private final ColorProperty mFillPlain = new ColorProperty(
            Color.WHITE, "fillPlain", localized(KEY + ".fillPlain.title"));

    /* Цвет заливки подъёмов (JSON "fillUp"), по умолчанию красный. */
    private final ColorProperty mFillUp = new ColorProperty(
            Color.RED, "fillUp", localized(KEY + ".fillUp.title"));

    /* Цвет заливки спусков (JSON "fillDown"), по умолчанию зелёный. */
    private final ColorProperty mFillDown = new ColorProperty(
            Color.GREEN, "fillDown", localized(KEY + ".fillDown.title"));

    /*
     * Альфа-канал заливки (JSON "fillTransparency"): 0..255, по умолчанию 30.
     * В скины не входит (setSkinnable(false)).
     */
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
            return 30;
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".fillTransparency.title");
        }
    };

    /* Датчик уклона (JSON "Slope"): источник и сенсор выбираются в проекте. */
    private final SlopeAtomProperty mSlope = new SlopeAtomProperty();

    {
        /*
         * Запрос "slopeRange": атомы, пересекающие диапазон дистанций [minDistance, maxDistance),
         * в порядке времени. Без кэша.
         */
        mSlope.query("slopeRange")
                .where("(distance + distanceDelta) >= {minDistance} "
                        + "AND distance < {maxDistance}")
                .orderBy("timeRaw")
                .cache(DataCacheRule.none())
                .cacheSize(2)
                .buildList();
    }

    /* Горизонтальный масштаб (JSON "geoZoom"): уровень карты 8..19, по умолчанию 14. Задаёт, сколько миллиметров трека в пикселе. */
    private final GeoZoomProperty mGeoZoom = new GeoZoomProperty();

    /*
     * Вертикальное преувеличение высот (JSON "EleChartScale"): 1..50, по умолчанию 10.
     * В скины не входит.
     */
    private final IntegerProperty mEleChartScale = new IntegerProperty() {
        {
            setRange(1, 50);
            setSkinnable(false);
        }

        @Override
        public String getName() {
            return "EleChartScale";
        }

        @Override
        public Integer getDefault() {
            return 10;
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".eleChartScale.title");
        }
    };

    /* Линия профиля (JSON "line"): используются цвет и толщина; тип линии и паттерн штриха в рисовании не участвуют. */
    private final LineProperty mLine = new LineProperty();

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
    /* Макет по умолчанию: слой 600x300 у левого верхнего угла, отступы сверху 300 и справа 100. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, 300d, 100d, null);
        maket.setLayerSize(600d, 300d);
    }

    @Override
    /* Порядок свойств совпадает с порядком в панели настроек и в JSON. */
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mSlope,
            mGeoZoom, mEleChartScale,
            mLine,
            mFillPlain, mFillUp, mFillDown, mFillTransparency
        };
    }

    @Override
    /* Все настройки внешнего вида в группе «Внешний вид»; масштаб высоты и прозрачность - ползунками. */
    public void configureDisplay(DisplayConfig config) {
        config.set(mGeoZoom, PropertyGroup.APPEARANCE);
        config.set(mEleChartScale, PropertyGroup.APPEARANCE, DisplayHint.SLIDER);
        config.set(mLine, PropertyGroup.APPEARANCE);
        config.set(mFillPlain, PropertyGroup.APPEARANCE);
        config.set(mFillUp, PropertyGroup.APPEARANCE);
        config.set(mFillDown, PropertyGroup.APPEARANCE);
        config.set(mFillTransparency, PropertyGroup.APPEARANCE, DisplayHint.SLIDER);
    }

    @Override
    /* Скин "bold" («Жирная»): белая линия толщиной 10. */
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("bold", localized(KEY + ".skin.bold"))
            .set(mLine.getColor().skin(Color.WHITE))
            .set(mLine.getThickness().skin(10))
            .build()
        };
    }

    @Override
    /* Рисование одного кадра: окно графика, запрос данных, заливка, линия, маркер. */
    public void render(IndicatorContext indicatorContext) {
        SlopeChartContext ctx = (SlopeChartContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Атом уклона на текущий момент; в паузе записи - последний атом до паузы. Нет данных - ничего не рисуем. */
        SlopeSensorAtom currAtom = ctx.slope.queryAtomOrBefore();
        if (currAtom == null) {
            return;
        }

        /*
         * Окно графика: центр - дистанция и высота текущей точки, масштаб X - по geoZoom, Y - по EleChartScale.
         * Широта передаётся, но в расчёте не участвует (см. MillimetersChart).
         */
        MillimetersChart chart = new MillimetersChart(
                ctx.width, ctx.height,
                ctx.geoZoom.value, GeoUtils.LAT_EQUATOR,
                currAtom.distance, currAtom.elevation,
                1, ctx.eleChartScale.value
        );

        /* Запас в 50 пикселей с каждой стороны окна, чтобы линия не обрывалась на краях. */
        long margin = chart.getMmPerPixel() * 50;
        long minDist = chart.getMinMmX() - margin;
        long maxDist = chart.getMaxMmX() + margin;

        /* Параметры запроса: сенсор и границы диапазона дистанций. */
        DataParams rangeParams = DataParams
                .of("sensorId", ctx.slope.sensorId)
                .set("minDistance", minDist)
                .set("maxDistance", maxDist);

        /* Атомы уклона в окне и группы уклона из БД плагина (таблица считается при импорте источника). */
        List<SlopeSensorAtom> atoms = ctx.slope.queryList("slopeRange", rangeParams);
        List<SlopeGroupAtom> groups = queryGroups(ctx.db, ctx.slope.sensorId, minDist, maxDist);

        /* Нет атомов в окне - рисовать нечего. */
        if (atoms == null || atoms.isEmpty()) {
            return;
        }

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        /* Заливка под профилем рисуется, только если для сенсора посчитаны группы. */
        if (groups != null && !groups.isEmpty()) {
            renderGroupFills(g, chart, groups, atoms, ctx);
        }

        /* Линия профиля высоты. */
        renderLine(g, chart, atoms, ctx);

        /* Маркер текущей позиции. */
        renderMarker(g, chart, currAtom, ctx);
    }

    /* Группы уклона сенсора, пересекающие диапазон дистанций, по возрастанию дистанции. Без БД - пустой список. */
    private static List<SlopeGroupAtom> queryGroups(PluginDatabase db,
            long sensorId, long minDistance, long maxDistance) {
        if (db == null) {
            return List.of();
        }
        return db.queryList(
                "SELECT * FROM ${table:slope_groups}"
                + " WHERE sensor_id = ?"
                + " AND (distance + distanceDelta) >= ?"
                + " AND distance < ?"
                + " ORDER BY distance",
                SlopeGroupAtom.class,
                sensorId, minDistance, maxDistance
        );
    }

    /*
     * Заливка: для каждой группы строится многоугольник от низа графика по точкам профиля группы;
     * цвет зависит от типа уклона.
     */
    private void renderGroupFills(Graphics2D g, MillimetersChart chart,
            List<SlopeGroupAtom> groups,
            List<SlopeSensorAtom> atoms,
            SlopeChartContext ctx) {
        /* Один альфа-канал на все три цвета заливки. */
        int alpha = ctx.fillTransparency.value;
        Color fillDown = setAlpha(ctx.fillDown.value, alpha);
        Color fillUp = setAlpha(ctx.fillUp.value, alpha);
        Color fillPlain = setAlpha(ctx.fillPlain.value, alpha);

        for (SlopeGroupAtom groupAtom : groups) {
            long groupEndDistance = groupAtom.distance + groupAtom.distanceDelta;
            /* Группа целиком левее окна - пропустить; правее - выйти (группы отсортированы по дистанции). */
            if (groupEndDistance < chart.getMinMmX()) {
                continue;
            }
            if (groupAtom.distance > chart.getMaxMmX()) {
                break;
            }

            /* Начало многоугольника: нижняя и верхняя точки на левом краю группы. */
            Polygon polygon = new Polygon();

            int x1 = chart.convertMmToPxX(groupAtom.distance);

            polygon.addPoint(x1, chart.getHeight());
            polygon.addPoint(x1, chart.convertMmToPxY(groupAtom.elevation));

            /* Добавляем конец каждого атома группы; точки с тем же X пропускаем. */
            SlopeSensorAtom item = null;
            for (SlopeSensorAtom point : atoms) {
                if (point.distance < groupAtom.distance || point.distance >= groupEndDistance) {
                    continue;
                }
                int x2 = chart.convertMmToPxX(point.getNextDistance());
                if (x2 == x1) {
                    continue;
                }
                x1 = x2;
                item = point;
                polygon.addPoint(x2, chart.convertMmToPxY(point.getNextElevation()));
            }
            if (item == null) {
                continue;
            }
            polygon.addPoint(x1, chart.getHeight());

            g.setColor(groupFill(groupAtom, fillDown, fillUp, fillPlain));
            g.fillPolygon(polygon);
        }
    }

    /* Цвет заливки по типу группы: спуск, подъём или равнина. */
    private static Color groupFill(SlopeGroupAtom groupAtom,
            Color fillDown, Color fillUp, Color fillPlain) {
        if (groupAtom.slopeType < 0) {
            return fillDown;
        }
        if (groupAtom.slopeType > 0) {
            return fillUp;
        }
        return fillPlain;
    }

    /* Линия: подряд идущие атомы ближе 5 пикселей по X объединяются в один отрезок. */
    private void renderLine(Graphics2D g, MillimetersChart chart,
            List<SlopeSensorAtom> atoms, SlopeChartContext ctx) {
        float depth = (float) (ctx.line.thickness * ctx.scale);
        g.setStroke(new BasicStroke(depth, BasicStroke.CAP_SQUARE, BasicStroke.JOIN_ROUND));
        g.setColor(ctx.line.color);

        for (int i = 0; i < atoms.size(); i++) {
            SlopeSensorAtom item = atoms.get(i);

            int x1 = chart.convertMmToPxX(item.distance);
            int y1 = chart.convertMmToPxY(item.elevation);

            int x2, y2;
            boolean hasItem2 = false;
            for (int j = i + 1; j < atoms.size(); j++) {
                SlopeSensorAtom item2 = atoms.get(j);
                x2 = chart.convertMmToPxX(item2.getNextDistance());
                y2 = chart.convertMmToPxY(item2.getNextElevation());
                if ((x2 - x1) > MIN_PX_BETWEEN_POINTS) {
                    hasItem2 = true;
                    /* Внешний цикл продолжится после атома, на котором закончился отрезок. */
                    i = j;
                    g.drawLine(x1, y1, x2, y2);
                    break;
                }
            }
            if (!hasItem2) {
                x2 = chart.convertMmToPxX(item.getNextDistance());
                y2 = chart.convertMmToPxY(item.getNextElevation());
                g.drawLine(x1, y1, x2, y2);
                /* Слияние до конца списка: дальше обходить нечего. */
                i = atoms.size();
            }
        }
    }

    /* Маркер - кольцо: внешний круг цветом линии, внутренний вырезается в прозрачность. Радиусы зависят от толщины линии. */
    private void renderMarker(Graphics2D g, MillimetersChart chart,
            SlopeSensorAtom atom, SlopeChartContext ctx) {
        float depth = (float) (ctx.line.thickness * ctx.scale);
        int rOut = (int) (depth * 6);
        int rIn = (int) (depth * 4);

        int x = chart.convertMmToPxX(atom.distance);
        int y = chart.convertMmToPxY(atom.elevation);

        g.setColor(ctx.line.color);
        g.fillOval(x - rOut / 2, y - rOut / 2, rOut, rOut);

        g.setComposite(AlphaComposite.Clear);
        g.fillOval(x - rIn / 2, y - rIn / 2, rIn, rIn);
        g.setComposite(AlphaComposite.SrcOver);
    }

    /* Цвет с заданным альфа-каналом (ограничивается 0..255). */
    private static Color setAlpha(Color c, int alpha) {
        alpha = Math.max(0, Math.min(255, alpha));
        return new Color(c.getRed(), c.getGreen(), c.getBlue(), alpha);
    }

    /* Значения свойств на текущий кадр. Создаётся в createContext(frame). */
    public class SlopeChartContext extends IndicatorContext {

        public final SlopeAtomProperty.SensorContext slope;
        public final IntegerProperty.IntegerContext geoZoom;
        public final IntegerProperty.IntegerContext eleChartScale;
        public final LineProperty.LineContext line;
        public final ColorProperty.ColorContext fillPlain;
        public final ColorProperty.ColorContext fillUp;
        public final ColorProperty.ColorContext fillDown;
        public final IntegerProperty.IntegerContext fillTransparency;

        public SlopeChartContext(FrameContext frame) {
            super(frame);
            slope = mSlope.createContext(frame);
            geoZoom = mGeoZoom.createContext(frame);
            eleChartScale = mEleChartScale.createContext(frame);
            line = mLine.createContext(frame);
            fillPlain = mFillPlain.createContext(frame);
            fillUp = mFillUp.createContext(frame);
            fillDown = mFillDown.createContext(frame);
            fillTransparency = mFillTransparency.createContext(frame);
        }
    }

    @Override
    /* Фабрика контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new SlopeChartContext(frame);
    }
}
```

Формат сохранения индикатора описан на странице [SlopeChartIndicator JSON](RU-SlopeChartIndicator-JSON). Руководство для пользователя: [Высота График](RU-User-SlopeChartIndicator).

## Назначение

`SlopeChartIndicator` (имя в JSON `slopeChart`, название в интерфейсе «Высота График») рисует профиль высоты трека вокруг текущей позиции: линию высоты, цветную заливку под ней (отдельный цвет для подъёмов, спусков и равнинных участков) и кольцевой маркер текущей точки. Маркер всегда стоит в центре слоя, а график «едет» мимо него по мере воспроизведения.

## Как работает

### Данные

- Единственный датчик — `SlopeAtomProperty` (JSON-ключ `Slope`, в интерфейсе «Уклон»). Он читает проектную таблицу `sensors_slope_data`, а атом — `SlopeSensorAtom`: накопленные `distance` и `elevation` в миллиметрах и приращения `distanceDelta` / `elevationDelta` на окно атома.
- Текущий атом запрашивается стандартным методом SDK `ctx.slope.queryAtomOrBefore()`: атом, покрывающий время кадра, а в паузе записи (остановка, автопауза прибора) — последний атом до паузы, поэтому маркер и график не пропадают. Собственный менеджер данных `slope` индикатор больше не регистрирует. Идентификатор сенсора берётся из `ctx.slope.sensorId`.
- Атомы окна запрашиваются менеджером `slopeRange`: все атомы, пересекающие диапазон дистанций `[minDistance, maxDistance)` (условие `(distance + distanceDelta) >= {minDistance} AND distance < {maxDistance}`), в порядке `timeRaw`. Кэш отключён (`DataCacheRule.none()`), так как диапазон меняется каждый кадр.
- Группы уклона читаются прямым SQL-запросом через `ctx.db` из таблицы плагина `slope_groups` (см. [SlopeGroupAtom](RU-SlopeGroupAtom)). Таблицу заполняет `VelitaskPlagin.onSourceImported` при импорте источника с сенсором уклона. Если `db` равен `null` или групп нет, заливка пропускается, линия и маркер рисуются.
- Единицы: все расстояния и высоты хранятся в миллиметрах; преобразования единиц в этом индикаторе нет, масштаб задают настройки.

### Настройки

| JSON-ключ | Тип SDK | По умолчанию | Диапазон | Роль |
|---|---|---|---|---|
| `Slope` | `SlopeAtomProperty` | не выбран | — | Источник и сенсор уклона. |
| `geoZoom` | `GeoZoomProperty` | 14 | 8..19 | Горизонтальный масштаб: сколько миллиметров дистанции приходится на пиксель. |
| `EleChartScale` | `IntegerProperty` | 10 | 1..50 | Вертикальное преувеличение высот относительно горизонтального масштаба. |
| `line` | `LineProperty` | белая, толщина 1, сплошная | толщина 0..50 | Линия профиля и маркер; используются только цвет и толщина. |
| `fillPlain` | `ColorProperty` | белый | 0..255 по каналам | Заливка равнинных участков. |
| `fillUp` | `ColorProperty` | красный | 0..255 по каналам | Заливка подъёмов. |
| `fillDown` | `ColorProperty` | зелёный | 0..255 по каналам | Заливка спусков. |
| `fillTransparency` | `IntegerProperty` | 30 | 0..255 | Альфа-канал всех трёх заливок. |

`geoZoom`, `EleChartScale`, `fillTransparency` объявлены нескиннируемыми. Скин `bold` («Жирная») меняет только цвет линии (белый) и её толщину (10).

### Рисование

1. Атом текущего момента не найден (вне записи) — кадр остаётся пустым; в паузе записи берётся последний атом до паузы.
2. Строится `MillimetersChart` шириной и высотой слоя с центром в точке (`distance`, `elevation`) текущего атома, масштабом X по `geoZoom` и масштабом Y по `EleChartScale`.
3. Диапазон запроса — окно графика плюс запас `50 * mmPerPixel` с каждой стороны.
4. Если атомов в окне нет — выход.
5. Заливка групп (если они есть): для каждой группы, пересекающей окно, строится многоугольник от низа слоя вверх до высоты начала группы, далее по концам атомов группы (точки с одинаковым X пропускаются) и обратно вниз. Цвет выбирает вспомогательный метод `groupFill` по `slopeType` группы: спуск — `fillDown`, подъём — `fillUp`, иначе — `fillPlain`; альфа-канал любого из цветов заменяется значением `fillTransparency`.
6. Линия: атомы обходятся по порядку; следующая точка берётся с первого атома, конец которого отстоит от начала отрезка больше чем на 5 пикселей по X, так что мелкие атомы сливаются. Перо — `BasicStroke` толщиной `thickness * scale`, окончание `CAP_SQUARE`, соединение `JOIN_ROUND`.
7. Маркер: внешний круг диаметром `6 * толщина` цветом линии, затем внутренний круг диаметром `4 * толщина` вырезается режимом `AlphaComposite.Clear` — получается кольцо с прозрачной серединой.

## Особенности и ограничения

- **Широта не учитывается.** В `MillimetersChart` передаётся `GeoUtils.LAT_EQUATOR`, и сам класс широту в расчёте не использует (см. [MillimetersChart](RU-MillimetersChart)), поэтому масштаб не зависит от места на Земле.
- **Масштаб по вертикали.** Размер одного пикселя по высоте равен `mmPerPixel / EleChartScale`. На уровне 14 один пиксель по горизонтали — около 9,55 м дистанции, а по вертикали при значении 10 — около 0,95 м высоты.
- **Тип и паттерн линии не работают.** `LineProperty` показывает в интерфейсе тип линии и паттерн штриха, но перо создаётся без штриха: линия всегда сплошная.
- **Альфа заливки.** Альфа-канал, заданный в самих цветах `fillPlain`, `fillUp`, `fillDown`, игнорируется: везде применяется `fillTransparency`.
- **Нулевая толщина.** При толщине 0 диаметры маркера обнуляются и он не виден.
- **Паузы.** Линия, заливка и маркер рисуются сплошными, пауза записи их не разрывает: окно данных `slopeRange` берётся по диапазону дистанций без учёта пауз, а при паузе маркер стоит на последней точке до неё.
- **Зависимость от групп.** Без строк в `slope_groups` (например, источник импортирован до появления плагина или у него нет сенсора уклона) заливки нет.
- **Прозрачное отверстие маркера.** Вырез делается в самом слое, поэтому отверстие прозрачно даже поверх заливки.
- **Фиксированный размер.** Окно графика всегда равно размеру слоя в пикселях; охват по дистанции зависит от размера слоя и `geoZoom`.
