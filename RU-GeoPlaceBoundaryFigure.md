# GeoPlaceBoundaryFigure

[Вверх](RU-Code) | [Предыдущий](RU-GeoPositionFigure) | [Следующий](RU-GeoPlaceLabelsFigure) | [English](GeoPlaceBoundaryFigure)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GeoPlaceBoundaryFigure.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/geo/GeoPlaceBoundaryFigure.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.geo;

import com.velitask.plugin.official.GeoMapIndicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.figures.Figure;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DisplayHint;
import com.velitask.sdk.properties.EnumArrayProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.LineProperty;
import com.velitask.sdk.properties.MapPlacesProperty;
import com.velitask.sdk.properties.MapVectorProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.SizeProperty;
import com.velitask.sdk.properties.TransparencyProperty;
import com.velitask.sdk.properties.VisibleProperty;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.awt.geom.Path2D;
import java.awt.geom.Point2D;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;
import org.abricos.geo.GeoUtils;
import org.abricos.geo.vector.Feature;
import org.abricos.geo.vector.GeometryType;
import org.abricos.geo.vector.VectorDataTypes;
import org.abricos.geo.vector.VectorTile;

/* Фигура «Границы населённых пунктов»: контур города, посёлка, села или деревни. */
public class GeoPlaceBoundaryFigure extends Figure<GeoFigureContext> {

    /* Имя фигуры (поле type в JSON фигуры). */
    public static final String NAME = "placeBoundary";

    /* Префикс ключей локализации. */
    private static final String KEY = GeoMapIndicator.KEY + "." + NAME;

    /* Векторные данные есть до зума 12; на больших зумах берётся тайл зума 12. */
    private static final int MAX_DATA_ZOOM = 12;

    /* Режим «Ближайший»: поиск расширяющимися кольцами тайлов, не дальше 6 колец. */
    private static final int NEAREST_MAX_RADIUS = 6;
    private static final int NEAREST_SAFETY_RINGS = 1;

    /* Все типы населённых пунктов. */
    private static final Set<String> ALL_PLACE_TYPES = Set.of(
            VectorDataTypes.CITY, VectorDataTypes.TOWN, VectorDataTypes.VILLAGE, VectorDataTypes.HAMLET);

    /* Число сегментов круга, заменяющего границу, если у пункта есть только точка. */
    private static final int CIRCLE_POINTS = 24;

    /* Режим: только активный (где сейчас позиция), ближайший, все полигоны. В JSON хранится индекс. */
    public enum DisplayMode {
        ACTIVE, NEAREST, ALL
    }

    /* Свойство режима отображения; по умолчанию «Только активный». */
    private final EnumArrayProperty<DisplayMode> mMode
            = new EnumArrayProperty<>(DisplayMode.class) {
        @Override
        public String getName() {
            return "mode";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".mode.title");
        }

        @Override
        protected String[] defineTitles() {
            return new String[]{
                localized(KEY + ".mode.active"),
                localized(KEY + ".mode.nearest"),
                localized(KEY + ".mode.all")
            };
        }
    };

    /* Источники векторных данных: границы и точки населённых пунктов; в JSON не сохраняются. */
    private final MapVectorProperty mVector = new MapVectorProperty();
    private final MapPlacesProperty mPlaces = new MapPlacesProperty();

    /* Линия контура: цвет по умолчанию (180, 80, 0), толщина 1..20, по умолчанию 2. */
    private final LineProperty mLine = new LineProperty();

    {
        mLine.getColor().setDefault(new Color(180, 80, 0));
        mLine.getColor().set(new Color(180, 80, 0));
        mLine.getThickness().setRange(1, 20);
        mLine.getThickness().setDefault(2);
        mLine.getThickness().set(2);
    }

    /* Имя свойства цвета заливки. */
    private static final String FILL_COLOR = "fillColor";
    /* Заливка контура (255, 160, 60, 60); рисуется при включённом «Показывать заливку». */
    private final ColorProperty mFillColor = new ColorProperty(
            new Color(255, 160, 60, 60), FILL_COLOR, localized(KEY + "." + FILL_COLOR + ".title"));

    /* Показывать заливку обычных контуров; по умолчанию выключено. */
    private final VisibleProperty mShowFill = toggle("showFill", false);

    /* Подсвечивать текущий (или ближайший) контур; по умолчанию включено. */
    private final VisibleProperty mShowHighlight = toggle("showHighlight", true);

    /* Имя свойства цвета подсветки. */
    private static final String HIGHLIGHT_COLOR = "highlightColor";
    /* Цвет подсветки (255, 210, 70). */
    private final ColorProperty mHighlightColor = new ColorProperty(
            new Color(255, 210, 70), HIGHLIGHT_COLOR, localized(KEY + "." + HIGHLIGHT_COLOR + ".title"));

    /* Прозрачность подсветки 0..100, по умолчанию 55. */
    private final TransparencyProperty mHighlightTransparency = new TransparencyProperty() {
        @Override
        public Integer getDefault() {
            return 55;
        }
    };

    /* Для каждого типа пункта — включатель и минимальный зум: города с 8, посёлки с 10, сёла с 12, деревни с 14. */
    private final VisibleProperty mCityShow = toggle("cityShow", true);
    private final SizeProperty mCityZoom = zoomSpinner("cityZoom", 8);

    private final VisibleProperty mTownShow = toggle("townShow", true);
    private final SizeProperty mTownZoom = zoomSpinner("townZoom", 10);

    private final VisibleProperty mVillageShow = toggle("villageShow", true);
    private final SizeProperty mVillageZoom = zoomSpinner("villageZoom", 12);

    private final VisibleProperty mHamletShow = toggle("hamletShow", true);
    private final SizeProperty mHamletZoom = zoomSpinner("hamletZoom", 14);

    /* Фабрика включателей: имя, значение по умолчанию. */
    private VisibleProperty toggle(String name, boolean def) {
        return new VisibleProperty() {
            {
                setDefault(def);
                set(def);
            }

            @Override
            public String getName() {
                return name;
            }

            @Override
            public String getTitle() {
                return localized(KEY + "." + name + ".title");
            }
        };
    }

    /* Фабрика счётчиков минимального зума: диапазон 1..19. */
    private SizeProperty zoomSpinner(String name, int def) {
        return new SizeProperty() {
            {
                setRange(1, 19);
            }

            @Override
            public Integer getDefault() {
                return def;
            }

            @Override
            public String getName() {
                return name;
            }

            @Override
            public String getTitle() {
                return localized(KEY + "." + name + ".title");
            }
        };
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
    /* Порядок и состав сохраняемых свойств фигуры. */
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mMode,
            mLine, mFillColor, mShowFill,
            mShowHighlight, mHighlightColor, mHighlightTransparency,
            mCityShow, mCityZoom,
            mTownShow, mTownZoom,
            mVillageShow, mVillageZoom,
            mHamletShow, mHamletZoom
        };
    }

    @Override
    /* Все настройки в группе внешнего вида; зумы — счётчики. */
    public void configureDisplay(DisplayConfig config) {
        config.set(mMode, PropertyGroup.APPEARANCE);
        config.set(mLine, PropertyGroup.APPEARANCE);
        config.set(mFillColor, PropertyGroup.APPEARANCE);
        config.set(mShowFill, PropertyGroup.APPEARANCE);
        config.set(mShowHighlight, PropertyGroup.APPEARANCE);
        config.set(mHighlightColor, PropertyGroup.APPEARANCE);
        config.set(mHighlightTransparency, PropertyGroup.APPEARANCE);
        for (SizeProperty s : new SizeProperty[]{mCityZoom, mTownZoom, mVillageZoom, mHamletZoom}) {
            config.set(s, PropertyGroup.APPEARANCE, DisplayHint.SPINNER);
        }
        for (VisibleProperty v : new VisibleProperty[]{mCityShow, mTownShow, mVillageShow, mHamletShow}) {
            config.set(v, PropertyGroup.APPEARANCE);
        }
    }

    @Override
    /* Выбор данных по режиму, затем отрисовка контуров. */
    public void render(GeoFigureContext baseCtx) {
        BoundaryContext ctx = (BoundaryContext) baseCtx;
        if (ctx.zoom == null) {
            return;
        }
        int z = ctx.zoom.getLevel();

        /* Типы пунктов, разрешённые включателями и текущим зумом. */
        Set<String> required = new LinkedHashSet<>();
        if (ctx.cityShow && z >= ctx.cityZoom) {
            required.add(VectorDataTypes.CITY);
        }
        if (ctx.townShow && z >= ctx.townZoom) {
            required.add(VectorDataTypes.TOWN);
        }
        if (ctx.villageShow && z >= ctx.villageZoom) {
            required.add(VectorDataTypes.VILLAGE);
        }
        if (ctx.hamletShow && z >= ctx.hamletZoom) {
            required.add(VectorDataTypes.HAMLET);
        }

        /* Для «Только активный» и «Ближайший» нужна позиция; без неё ничего не рисуется. */
        boolean active = ctx.displayMode == DisplayMode.ACTIVE;
        boolean nearest = ctx.displayMode == DisplayMode.NEAREST;
        boolean hasPos = !Double.isNaN(ctx.indicator.posLat) && !Double.isNaN(ctx.indicator.posLon);
        boolean needCurrent = hasPos && (active || ctx.showHighlight);
        if (active || nearest) {
            if (!hasPos) {
                return;
            }
        } else if (required.isEmpty() && !ctx.showHighlight) {
            return;
        }

        /* Номер тайла данных вычисляется со сдвигом, если зум карты выше 12. */
        int dataZoom = Math.min(z, MAX_DATA_ZOOM);
        int shift = z - dataZoom;
        int maxData = (1 << dataZoom) - 1;
        boolean preview = ctx.indicator.player.isPreview;

        Set<String> seenPoly = new HashSet<>();
        Set<String> seenNode = new HashSet<>();
        List<Feature> polygons = new ArrayList<>();
        List<Feature> nodes = new ArrayList<>();
        Set<String> nodeSubtypes = active
                ? ALL_PLACE_TYPES
                : (nearest ? (required.isEmpty() ? ALL_PLACE_TYPES : required) : null);

        /* Только активный: один тайл под позицией. */
        if (active) {
            int px = clamp(((int) (ctx.zoom.pixelX(ctx.indicator.posLon) / GeoUtils.TILE_SIZE)) >> shift, maxData);
            int py = clamp(((int) (ctx.zoom.pixelY(ctx.indicator.posLat) / GeoUtils.TILE_SIZE)) >> shift, maxData);
            collectTile(px, py, dataZoom, preview, seenPoly, polygons, nodeSubtypes, seenNode, nodes);
        /* Ближайший: кольца тайлов вокруг позиции, пока не найдены данные (плюс одно кольцо запаса). */
        } else if (nearest) {
            int ptx = ((int) (ctx.zoom.pixelX(ctx.indicator.posLon) / GeoUtils.TILE_SIZE)) >> shift;
            int pty = ((int) (ctx.zoom.pixelY(ctx.indicator.posLat) / GeoUtils.TILE_SIZE)) >> shift;
            Set<Long> requested = new HashSet<>();
            int found = -1;
            for (int rad = 0; rad <= NEAREST_MAX_RADIUS; rad++) {
                boolean pending = collectRing(ptx, pty, rad, dataZoom, maxData, preview,
                        requested, seenPoly, polygons, nodeSubtypes, seenNode, nodes);
                boolean any = !polygons.isEmpty() || !nodes.isEmpty();
                if (any && found < 0) {
                    found = rad;
                }
                if (found >= 0 && rad >= found + NEAREST_SAFETY_RINGS) {
                    break;
                }
                if (found < 0 && preview && pending) {
                    break;
                }
            }
        /* Все полигоны: тайлы в радиусе видимой области вокруг центра карты. */
        } else {
            double cx = ctx.centerPx;
            double cy = ctx.centerPy;
            double extra = Math.max(0.05, ctx.indicator.extraScale);
            double radiusPx = Math.hypot(ctx.width, ctx.height) / extra + GeoUtils.TILE_SIZE;
            int maxIndex = (1 << z) - 1;
            int xMin = Math.max((int) Math.floor((cx - radiusPx) / GeoUtils.TILE_SIZE) - 1, 0);
            int yMin = Math.max((int) Math.floor((cy - radiusPx) / GeoUtils.TILE_SIZE) - 1, 0);
            int xMax = Math.min((int) Math.floor((cx + radiusPx) / GeoUtils.TILE_SIZE) + 1, maxIndex);
            int yMax = Math.min((int) Math.floor((cy + radiusPx) / GeoUtils.TILE_SIZE) + 1, maxIndex);
            Set<Long> requested = new HashSet<>();
            for (int tx = xMin; tx <= xMax; tx++) {
                for (int ty = yMin; ty <= yMax; ty++) {
                    int px = tx >> shift;
                    int py = ty >> shift;
                    long pkey = (((long) px) << 32) | (py & 0xffffffffL);
                    if (!requested.add(pkey)) {
                        continue;
                    }
                    collectTile(px, py, dataZoom, preview, seenPoly, polygons, null, seenNode, nodes);
                }
            }
        }

        /* У пунктов без полигона контур заменяется кругом (город 2000 м, посёлок 1000 м, село 500 м, деревня 250 м). */
        if (active || nearest) {
            int areaCount = polygons.size();
            for (Feature node : nodes) {
                boolean inArea = false;
                for (int i = 0; i < areaCount; i++) {
                    if (contains(polygons.get(i).rings(), node.lon(), node.lat())) {
                        inArea = true;
                        break;
                    }
                }
                if (!inArea) {
                    polygons.add(circleFeature(node));
                }
            }
        }
        if (polygons.isEmpty()) {
            return;
        }

        /* Толщина контура и цвет подсветки: alpha = 255 × (100 − прозрачность) / 100. */
        Graphics2D g = ctx.graphics;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        float lw = (float) Math.max(1.0, ctx.line.thickness * ctx.scale);
        BasicStroke baseStroke = new BasicStroke(lw, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND);
        BasicStroke highlightStroke = new BasicStroke(lw * 1.6f, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND);

        Color baseFill = ctx.fillColor;
        int hlAlpha = (int) Math.round(255.0 * (100 - ctx.highlightTransparency) / 100.0);
        Color highlightFill = new Color(ctx.highlightColor.getRed(), ctx.highlightColor.getGreen(),
                ctx.highlightColor.getBlue(), Math.max(0, Math.min(255, hlAlpha)));

        /* Разбор полигонов: особый (текущий или ближайший) и обычные; безымянные пропускаются. */
        List<Path2D.Double> normal = new ArrayList<>();
        Feature special = null;
        double bestDist = Double.MAX_VALUE;
        double cosLat = Math.cos(Math.toRadians(ctx.indicator.posLat));
        for (Feature poly : polygons) {
            double[][][] rings = poly.rings();
            if (rings == null || rings.length == 0) {
                continue;
            }
            if (poly.getName() == null || poly.getName().isBlank()) {
                continue;
            }
            if (nearest) {
                String type = poly.getSubtype();
                if (!required.isEmpty() && (type == null || !required.contains(type))) {
                    continue;
                }
                double d = polyDistance(rings, ctx.indicator.posLon, ctx.indicator.posLat, cosLat);
                if (d < bestDist) {
                    bestDist = d;
                    special = poly;
                }
                continue;
            }
            if (special == null && needCurrent
                    && contains(rings, ctx.indicator.posLon, ctx.indicator.posLat)) {
                special = poly;
                continue;
            }
            if (active) {
                continue;
            }
            String type = poly.getSubtype();
            if (type == null || !required.contains(type)) {
                continue;
            }
            Path2D.Double path = buildPath(ctx, rings);
            if (path != null) {
                normal.add(path);
            }
        }
        /* Рисование обычных контуров, затем особого: подсветка, при её отсутствии — заливка. */
        Path2D.Double current = special != null ? buildPath(ctx, special.rings()) : null;

        for (Path2D.Double path : normal) {
            if (ctx.showFill) {
                g.setColor(baseFill);
                g.fill(path);
            }
            g.setColor(ctx.line.color);
            g.setStroke(baseStroke);
            g.draw(path);
        }
        if (current != null) {
            if (ctx.showHighlight) {
                g.setColor(highlightFill);
                g.fill(current);
            } else if (ctx.showFill) {
                g.setColor(baseFill);
                g.fill(current);
            }
            g.setColor(ctx.line.color);
            g.setStroke(ctx.showHighlight ? highlightStroke : baseStroke);
            g.draw(current);
        }
    }

    /* Собирает тайлы одного кольца вокруг позиции; возвращает true, если данные ещё грузятся. */
    private boolean collectRing(int ptx, int pty, int rad, int dataZoom, int maxData, boolean preview,
            Set<Long> requested, Set<String> seenPoly, List<Feature> polygons,
            Set<String> nodeSubtypes, Set<String> seenNode, List<Feature> nodes) {
        boolean pending = false;
        for (int dx = -rad; dx <= rad; dx++) {
            for (int dy = -rad; dy <= rad; dy++) {
                if (Math.max(Math.abs(dx), Math.abs(dy)) != rad) {
                    continue;
                }
                int px = clamp(ptx + dx, maxData);
                int py = clamp(pty + dy, maxData);
                long pkey = (((long) px) << 32) | (py & 0xffffffffL);
                if (!requested.add(pkey)) {
                    continue;
                }
                if (collectTile(px, py, dataZoom, preview, seenPoly, polygons,
                        nodeSubtypes, seenNode, nodes)) {
                    pending = true;
                }
            }
        }
        return pending;
    }

    /* Загрузка тайла: в предпросмотре — из кэша, при экспорте — с ожиданием до 5 с; дубликаты по id отбрасываются. */
    private boolean collectTile(int px, int py, int dataZoom, boolean preview,
            Set<String> seenPoly, List<Feature> polygons,
            Set<String> nodeSubtypes, Set<String> seenNode, List<Feature> nodes) {
        VectorTile bt = preview
                ? mVector.getFeatures(VectorDataTypes.PLACE_BOUNDARY, dataZoom, px, py)
                : mVector.getFeaturesBlocking(VectorDataTypes.PLACE_BOUNDARY, dataZoom, px, py, 5_000);
        boolean pending = !bt.isLoaded();
        if (bt.getFeatures() != null) {
            for (Feature f : bt.getFeatures()) {
                if (f.getId() != null && !seenPoly.add(f.getId())) {
                    continue;
                }
                polygons.add(f);
            }
        }
        if (nodeSubtypes != null && !nodeSubtypes.isEmpty()) {
            VectorTile pt = preview
                    ? mPlaces.getPlaces(dataZoom, px, py, nodeSubtypes)
                    : mPlaces.getPlacesBlocking(dataZoom, px, py, nodeSubtypes, 5_000);
            if (pt.getFeatures() != null) {
                for (Feature f : pt.getFeatures()) {
                    if (f.getId() != null && !seenNode.add(f.getId())) {
                        continue;
                    }
                    nodes.add(f);
                }
            }
        }
        return pending;
    }

    /* Круговой полигон вокруг точки пункта. */
    private static Feature circleFeature(Feature node) {
        double lon = node.lon();
        double lat = node.lat();
        double rMeters = radiusMeters(node.getSubtype());
        double latR = rMeters / 111_320.0;
        double lonR = rMeters / (111_320.0 * Math.cos(Math.toRadians(lat)));
        double[][] ring = new double[CIRCLE_POINTS + 1][];
        for (int i = 0; i <= CIRCLE_POINTS; i++) {
            double a = 2.0 * Math.PI * i / CIRCLE_POINTS;
            ring[i] = new double[]{lon + lonR * Math.cos(a), lat + latR * Math.sin(a)};
        }
        return new Feature(node.getId(), node.getName(), node.getSubtype(),
                GeometryType.POLYGON, new double[][][]{ring});
    }

    /* Радиус круга по типу пункта. */
    private static double radiusMeters(String subtype) {
        if (subtype == null) {
            return 300.0;
        }
        switch (subtype) {
            case "city":
                return 2000.0;
            case "town":
                return 1000.0;
            case "village":
                return 500.0;
            case "hamlet":
                return 250.0;
            default:
                return 300.0;
        }
    }

    /* Ограничение индекса тайла. */
    private static int clamp(int v, int max) {
        return Math.max(0, Math.min(v, max));
    }

    /* Расстояние от позиции до полигона (0, если позиция внутри). */
    private static double polyDistance(double[][][] rings, double lon, double lat, double cosLat) {
        if (contains(rings, lon, lat)) {
            return 0.0;
        }
        double min = Double.MAX_VALUE;
        for (double[][] ring : rings) {
            if (ring == null || ring.length < 2) {
                continue;
            }
            for (int i = 0, j = ring.length - 1; i < ring.length; j = i++) {
                double d = segDistance(lon, lat, ring[j][0], ring[j][1], ring[i][0], ring[i][1], cosLat);
                if (d < min) {
                    min = d;
                }
            }
        }
        return min;
    }

    /* Расстояние от точки до отрезка с поправкой долготы на косинус широты. */
    private static double segDistance(double plon, double plat,
            double alon, double alat, double blon, double blat, double cosLat) {
        double px = plon * cosLat;
        double ax = alon * cosLat;
        double bx = blon * cosLat;
        double dx = bx - ax;
        double dy = blat - alat;
        double len2 = dx * dx + dy * dy;
        double t = len2 > 0 ? ((px - ax) * dx + (plat - alat) * dy) / len2 : 0.0;
        t = Math.max(0.0, Math.min(1.0, t));
        double cxp = ax + t * dx;
        double cyp = alat + t * dy;
        double ex = px - cxp;
        double ey = plat - cyp;
        return Math.sqrt(ex * ex + ey * ey);
    }

    /* Проверка попадания точки в полигон (чётно-нечётное правило). */
    private static boolean contains(double[][][] rings, double lon, double lat) {
        boolean inside = false;
        for (double[][] ring : rings) {
            if (ring == null || ring.length < 3) {
                continue;
            }
            int n = ring.length;
            for (int i = 0, j = n - 1; i < n; j = i++) {
                double xi = ring[i][0];
                double yi = ring[i][1];
                double xj = ring[j][0];
                double yj = ring[j][1];
                boolean intersect = ((yi > lat) != (yj > lat))
                        && (lon < (xj - xi) * (lat - yi) / (yj - yi) + xi);
                if (intersect) {
                    inside = !inside;
                }
            }
        }
        return inside;
    }

    /* Контур в экранных координатах через toScreen. */
    private static Path2D.Double buildPath(BoundaryContext ctx, double[][][] rings) {
        Path2D.Double path = new Path2D.Double();
        for (double[][] ring : rings) {
            if (ring == null || ring.length < 2) {
                continue;
            }
            for (int i = 0; i < ring.length; i++) {
                Point2D.Double p = ctx.toScreen(ring[i][1], ring[i][0]);
                if (i == 0) {
                    path.moveTo(p.x, p.y);
                } else {
                    path.lineTo(p.x, p.y);
                }
            }
            path.closePath();
        }
        return path;
    }

    @Override
    /* Создание контекста по контексту индикатора. */
    public GeoFigureContext createContext(IndicatorContext indCtx) {
        return new BoundaryContext((GeoMapIndicator.GeoMapContext) indCtx);
    }

    /* Контекст фигуры: значения свойств на кадре. */
    public class BoundaryContext extends GeoFigureContext {

        public final DisplayMode displayMode;
        public final LineProperty.LineContext line;
        public final Color fillColor;
        public final boolean showFill;
        public final boolean showHighlight;
        public final Color highlightColor;
        public final int highlightTransparency;

        public final boolean cityShow;
        public final int cityZoom;
        public final boolean townShow;
        public final int townZoom;
        public final boolean villageShow;
        public final int villageZoom;
        public final boolean hamletShow;
        public final int hamletZoom;

        public BoundaryContext(GeoMapIndicator.GeoMapContext indCtx) {
            super(indCtx);
            displayMode = mMode.get(indCtx);
            line = mLine.createContext(indCtx);
            fillColor = mFillColor.get(indCtx);
            showFill = mShowFill.get(indCtx);
            showHighlight = mShowHighlight.get(indCtx);
            highlightColor = mHighlightColor.get(indCtx);
            highlightTransparency = mHighlightTransparency.get(indCtx);

            cityShow = mCityShow.get(indCtx);
            cityZoom = mCityZoom.get(indCtx);
            townShow = mTownShow.get(indCtx);
            townZoom = mTownZoom.get(indCtx);
            villageShow = mVillageShow.get(indCtx);
            villageZoom = mVillageZoom.get(indCtx);
            hamletShow = mHamletShow.get(indCtx);
            hamletZoom = mHamletZoom.get(indCtx);
        }
    }
}
```

## Назначение

`GeoPlaceBoundaryFigure` показывает на карте границы населённых пунктов — административные полигоны городов, посёлков, сёл и деревень. Фигура может подсвечивать пункт, в котором сейчас находится позиция, ближайший к ней пункт либо рисовать все пункты в видимой области. Поддерживается только в [GeoMapIndicator](RU-GeoMapIndicator) и по умолчанию не добавляется.

## Как работает

**Данные.** Векторные данные приходят через `MapVectorProperty` (типа `place-boundary`, `VectorDataTypes.PLACE_BOUNDARY`) и `MapPlacesProperty` (точки пунктов). Тайлы данных — `VectorTile` с набором `Feature`: у каждого есть `id`, имя, подтип (`city`, `town`, `village`, `hamlet`) и геометрия (`rings()`). Данные есть только до зума 12, поэтому на более высоких зумах индекс тайла сдвигается (`z - 12`). Позиция берётся из `posLat` / `posLon` контекста индикатора (`GeoMapContext`); если данных нет, они равны `NaN`.

**Настройки.** В JSON фигуры сохраняются 15 свойств: `mode`, `line`, `fillColor`, `showFill`, `showHighlight`, `highlightColor`, `transparency` и по паре `…Show` / `…Zoom` для `city`, `town`, `village`, `hamlet`. Режим `mode` — индекс `DisplayMode`: `0` активный, `1` ближайший, `2` все. Пункт рисуется, если его включатель включён и зум карты не ниже порога («с зума»). `MapVectorProperty` и `MapPlacesProperty` не сохраняются.

**Рисование.** По режиму собирается список полигонов:

- **Только активный** — один тайл под позицией; рисуется контур, внутри которого лежит позиция. Включатели типов и пороги зума на этот режим не влияют: пункт определяется только позицией.
- **Ближайший** — тайлы вокруг позиции кольцами (до шести), после первого найденного пункта проверяется ещё одно кольцо; выбирается полигон с минимальным расстоянием до позиции среди разрешённых типов.
- **Все полигоны** — все тайлы в радиусе видимой области; рисуются пункты разрешённых типов.

Если у пункта в данных только точка, вместо контура рисуется круг радиусом 2000, 1000, 500 или 250 м (город, посёлок, село, деревня). Безымянные полигоны пропускаются. Обычные контуры рисуются линией `line` и, при `showFill`, заливкой `fillColor`. Особый (текущий или ближайший) контур рисуется поверх: с `showHighlight` — залитым цветом `highlightColor` с прозрачностью `transparency` и линией в 1,6 раза толще; без подсветки — как обычный, но с заливкой при `showFill`.

## Особенности и ограничения

- Пока позиция неизвестна (`NaN`), режимы «Только активный» и «Ближайший» ничего не рисуют; режим «Все полигоны» работает без позиции.
- В режиме «Все полигоны» при выключенной подсветке и пустом наборе разрешённых типов рисовать нечего, и фигура сразу завершает работу.
- В предпросмотре данные берутся из кэша без ожидания: контуры могут появляться с задержкой, при экспорте тайлы запрашиваются с ожиданием до 5 секунд.
- Прозрачность подсветки применяется только к заливке подсветки; линия контура рисуется непрозрачной цветом `line`.
- Фигура зависит от внешних векторных данных; без них она ничего не рисует и не сообщает об ошибке.
- В режиме «Ближайший» при выключенных всех типах (или зуме ниже всех порогов) набор разрешённых типов пуст, и фигура рассматривает пункты любого типа.
