# GeoPlaceBoundaryFigure

[Вверх](RU-Code) | [Предыдущий](RU-GeoTrackFigure) | [Следующий](RU-GeoPlaceLabelsFigure) | [English](GeoPlaceBoundaryFigure)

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
import com.velitask.sdk.vector.OSMDataTypes;
import com.velitask.sdk.vector.OSMFeature;
import com.velitask.sdk.vector.OSMGeometryType;
import com.velitask.sdk.vector.OSMVectorTile;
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

/*
 * Figure для GeoMapIndicator: контуры (границы) населённых пунктов из векторных
 * OSM-данных. Полигоны строятся по слою PLACE_BOUNDARY; для НП, у которых есть
 * только нода (точка place), но нет площадного контура, контур синтезируется
 * кругом радиуса R(type) вокруг ноды.
 */
public class GeoPlaceBoundaryFigure extends Figure<GeoFigureContext> {

    public static final String NAME = "placeBoundary";

    private static final String KEY = GeoMapIndicator.KEY + "." + NAME;

    /* Векторные тайлы грузятся максимум до zoom 12; выше — те же данные с overzoom. */
    private static final int MAX_DATA_ZOOM = 12;

    /* В режиме NEAREST расширяем поиск по кольцам тайлов до этого радиуса. */
    private static final int NEAREST_MAX_RADIUS = 6;
    /* Доп. кольца после первого попадания — страховка от «обрезанного» соседа. */
    private static final int NEAREST_SAFETY_RINGS = 1;

    private static final Set<String> ALL_PLACE_TYPES = Set.of(
            OSMDataTypes.CITY, OSMDataTypes.TOWN, OSMDataTypes.VILLAGE, OSMDataTypes.HAMLET);

    /* Число вершин синтезированного круга-контура (радиус-фолбэк). */
    private static final int CIRCLE_POINTS = 24;

    /* Режим выбора полигонов: текущий НП, ближайший или все в кадре. */
    public enum DisplayMode {
        ACTIVE, NEAREST, ALL
    }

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

    /* Источник площадных контуров (PLACE_BOUNDARY). */
    private final MapVectorProperty mVector = new MapVectorProperty();
    /* Источник нод place (city/town/village/hamlet) для радиус-фолбэка. */
    private final MapPlacesProperty mPlaces = new MapPlacesProperty();

    /* Линия контура: по умолчанию тёмно-оранжевая, 2px, диапазон 1..20. */
    private final LineProperty mLine = new LineProperty();

    {
        mLine.getColor().setDefault(new Color(180, 80, 0));
        mLine.getColor().set(new Color(180, 80, 0));
        mLine.getThickness().setRange(1, 20);
        mLine.getThickness().setDefault(2);
        mLine.getThickness().set(2);
    }

    /* Заливка обычных контуров (полупрозрачная), включается mShowFill. */
    private static final String FILL_COLOR = "fillColor";
    private final ColorProperty mFillColor = new ColorProperty(
            new Color(255, 160, 60, 60), FILL_COLOR, localized(KEY + "." + FILL_COLOR + ".title"));

    private final VisibleProperty mShowFill = toggle("showFill", false);

    /* Подсветка текущего НП (заливка + утолщённая линия). По умолчанию вкл. */
    private final VisibleProperty mShowHighlight = toggle("showHighlight", true);

    private static final String HIGHLIGHT_COLOR = "highlightColor";
    private final ColorProperty mHighlightColor = new ColorProperty(
            new Color(255, 210, 70), HIGHLIGHT_COLOR, localized(KEY + "." + HIGHLIGHT_COLOR + ".title"));

    /* Прозрачность заливки подсветки (0..100), дефолт 55. */
    private final TransparencyProperty mHighlightTransparency = new TransparencyProperty() {
        @Override
        public Integer getDefault() {
            return 55;
        }
    };

    /* Тоглы и пороги зума по типам НП: с какого zoom-уровня показывать контур. */
    private final VisibleProperty mCityShow = toggle("cityShow", true);
    private final SizeProperty mCityZoom = zoomSpinner("cityZoom", 8);

    private final VisibleProperty mTownShow = toggle("townShow", true);
    private final SizeProperty mTownZoom = zoomSpinner("townZoom", 10);

    private final VisibleProperty mVillageShow = toggle("villageShow", true);
    private final SizeProperty mVillageZoom = zoomSpinner("villageZoom", 12);

    private final VisibleProperty mHamletShow = toggle("hamletShow", true);
    private final SizeProperty mHamletZoom = zoomSpinner("hamletZoom", 14);

    /* Фабрика VisibleProperty с локализованным title по имени. */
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

    /* Фабрика спиннера zoom-порога (1..19). */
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

    /*
     * Render: 1) собрать нужные типы НП по zoom-порогам; 2) собрать полигоны/ноды
     * нужным режимом (ACTIVE/NEAREST/ALL); 3) для нод без площади синтезировать
     * круг; 4) выбрать special-контур (текущий/ближайший) и нарисовать.
     */
    @Override
    public void render(GeoFigureContext baseCtx) {
        BoundaryContext ctx = (BoundaryContext) baseCtx;
        if (ctx.zoom == null) {
            return;
        }
        int z = ctx.zoom.getLevel();

        /* Какие типы показываем на текущем zoom (тогл + порог зума). */
        Set<String> required = new LinkedHashSet<>();
        if (ctx.cityShow && z >= ctx.cityZoom) {
            required.add(OSMDataTypes.CITY);
        }
        if (ctx.townShow && z >= ctx.townZoom) {
            required.add(OSMDataTypes.TOWN);
        }
        if (ctx.villageShow && z >= ctx.villageZoom) {
            required.add(OSMDataTypes.VILLAGE);
        }
        if (ctx.hamletShow && z >= ctx.hamletZoom) {
            required.add(OSMDataTypes.HAMLET);
        }

        boolean active = ctx.displayMode == DisplayMode.ACTIVE;
        boolean nearest = ctx.displayMode == DisplayMode.NEAREST;
        boolean hasPos = !Double.isNaN(ctx.indicator.posLat) && !Double.isNaN(ctx.indicator.posLon);
        /* Контур текущего НП нужен в ACTIVE или когда включена подсветка. */
        boolean needCurrent = hasPos && (active || ctx.showHighlight);
        if (active || nearest) {
            /* Эти режимы привязаны к позиции — без неё рисовать нечего. */
            if (!hasPos) {
                return;
            }
        } else if (required.isEmpty() && !ctx.showHighlight) {
            return;
        }

        /* dataZoom = реальный zoom тайла; shift = overzoom выше MAX_DATA_ZOOM. */
        int dataZoom = Math.min(z, MAX_DATA_ZOOM);
        int shift = z - dataZoom;
        int maxData = (1 << dataZoom) - 1;
        boolean preview = ctx.indicator.player.isPreview;

        Set<String> seenPoly = new HashSet<>();
        Set<String> seenNode = new HashSet<>();
        List<OSMFeature> polygons = new ArrayList<>();
        List<OSMFeature> nodes = new ArrayList<>();
        /* Ноды собираем только в ACTIVE/NEAREST (для радиус-фолбэка). */
        Set<String> nodeSubtypes = active
                ? ALL_PLACE_TYPES
                : (nearest ? (required.isEmpty() ? ALL_PLACE_TYPES : required) : null);

        if (active) {
            /* Один тайл под позицией. */
            int px = clamp(((int) (ctx.zoom.pixelX(ctx.indicator.posLon) / GeoUtils.TILE_SIZE)) >> shift, maxData);
            int py = clamp(((int) (ctx.zoom.pixelY(ctx.indicator.posLat) / GeoUtils.TILE_SIZE)) >> shift, maxData);
            collectTile(px, py, dataZoom, preview, seenPoly, polygons, nodeSubtypes, seenNode, nodes);
        } else if (nearest) {
            /* Кольцевой обход тайлов от позиции наружу до первого попадания. */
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
                /* В preview не ждём недокачанные тайлы — выходим раньше. */
                if (found < 0 && preview && pending) {
                    break;
                }
            }
        } else {
            /* ALL: все тайлы в видимом прямоугольнике карты. */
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
                    /* В ALL ноды не нужны — контуры берём только из площадей. */
                    collectTile(px, py, dataZoom, preview, seenPoly, polygons, null, seenNode, nodes);
                }
            }
        }

        if (active || nearest) {
            /*
             * Радиус-фолбэк: НП с нодой, но без площадного контура, получает
             * синтезированный круг радиуса R(type). Ноды, попавшие внутрь любой
             * уже загруженной площади, пропускаются — у них есть настоящий контур.
             */
            int areaCount = polygons.size();
            for (OSMFeature node : nodes) {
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

        Graphics2D g = ctx.graphics;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        float lw = (float) Math.max(1.0, ctx.line.thickness * ctx.scale);
        BasicStroke baseStroke = new BasicStroke(lw, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND);
        /* Подсветка текущего рисуется утолщённой линией (×1.6). */
        BasicStroke highlightStroke = new BasicStroke(lw * 1.6f, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND);

        Color baseFill = ctx.fillColor;
        /* Прозрачность подсветки → alpha заливки (transparency 0 = непрозрачно). */
        int hlAlpha = (int) Math.round(255.0 * (100 - ctx.highlightTransparency) / 100.0);
        Color highlightFill = new Color(ctx.highlightColor.getRed(), ctx.highlightColor.getGreen(),
                ctx.highlightColor.getBlue(), Math.max(0, Math.min(255, hlAlpha)));

        List<Path2D.Double> normal = new ArrayList<>();
        OSMFeature special = null;
        double bestDist = Double.MAX_VALUE;
        double cosLat = Math.cos(Math.toRadians(ctx.indicator.posLat));
        for (OSMFeature poly : polygons) {
            double[][][] rings = poly.rings();
            if (rings == null || rings.length == 0) {
                continue;
            }
            /* Безымянные контуры пропускаем. */
            if (poly.getName() == null || poly.getName().isBlank()) {
                continue;
            }
            if (nearest) {
                /* В NEAREST из всех контуров выбираем один с минимальной дистанцией. */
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
            /* special = контур, внутри которого находится текущая позиция. */
            if (special == null && needCurrent
                    && contains(rings, ctx.indicator.posLon, ctx.indicator.posLat)) {
                special = poly;
                continue;
            }
            if (active) {
                /* В ACTIVE обычные контуры не рисуем — только текущий. */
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
        Path2D.Double current = special != null ? buildPath(ctx, special.rings()) : null;

        /* Сначала обычные контуры. */
        for (Path2D.Double path : normal) {
            if (ctx.showFill) {
                g.setColor(baseFill);
                g.fill(path);
            }
            g.setColor(ctx.line.color);
            g.setStroke(baseStroke);
            g.draw(path);
        }
        /* Текущий/ближайший — поверх, с подсветкой или обычной заливкой. */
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

    /* Обходит одно «кольцо» тайлов на расстоянии rad (квадрат Чебышёва). */
    private boolean collectRing(int ptx, int pty, int rad, int dataZoom, int maxData, boolean preview,
            Set<Long> requested, Set<String> seenPoly, List<OSMFeature> polygons,
            Set<String> nodeSubtypes, Set<String> seenNode, List<OSMFeature> nodes) {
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

    /*
     * Загружает один тайл: площади PLACE_BOUNDARY всегда, ноды place — если задан
     * nodeSubtypes. В preview — неблокирующий getFeatures, иначе — *Blocking с
     * таймаутом 5с. Возвращает true, если тайл ещё не докачан.
     */
    private boolean collectTile(int px, int py, int dataZoom, boolean preview,
            Set<String> seenPoly, List<OSMFeature> polygons,
            Set<String> nodeSubtypes, Set<String> seenNode, List<OSMFeature> nodes) {
        OSMVectorTile bt = preview
                ? mVector.getFeatures(OSMDataTypes.PLACE_BOUNDARY, dataZoom, px, py)
                : mVector.getFeaturesBlocking(OSMDataTypes.PLACE_BOUNDARY, dataZoom, px, py, 5_000);
        boolean pending = !bt.isLoaded();
        if (bt.getFeatures() != null) {
            for (OSMFeature f : bt.getFeatures()) {
                /* Дедуп по id между соседними/overzoom-тайлами. */
                if (f.getId() != null && !seenPoly.add(f.getId())) {
                    continue;
                }
                polygons.add(f);
            }
        }
        if (nodeSubtypes != null && !nodeSubtypes.isEmpty()) {
            OSMVectorTile pt = preview
                    ? mPlaces.getPlaces(dataZoom, px, py, nodeSubtypes)
                    : mPlaces.getPlacesBlocking(dataZoom, px, py, nodeSubtypes, 5_000);
            if (pt.getFeatures() != null) {
                for (OSMFeature f : pt.getFeatures()) {
                    if (f.getId() != null && !seenNode.add(f.getId())) {
                        continue;
                    }
                    nodes.add(f);
                }
            }
        }
        return pending;
    }

    /*
     * Радиус-фолбэк: строит круг-полигон вокруг ноды. Радиус в метрах зависит от
     * типа НП; перевод метр→градус с поправкой долготы на cos(lat).
     */
    private static OSMFeature circleFeature(OSMFeature node) {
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
        return new OSMFeature(node.getId(), node.getName(), node.getSubtype(),
                OSMGeometryType.POLYGON, new double[][][]{ring});
    }

    /* Радиус круга-фолбэка по типу НП (метры). */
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

    private static int clamp(int v, int max) {
        return Math.max(0, Math.min(v, max));
    }

    /* Минимальная дистанция от точки до контура (0, если точка внутри). */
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

    /* Дистанция точка→отрезок в «выровненных» координатах (lon·cosLat). */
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

    /* Точка-в-полигоне (ray casting) по всем кольцам. */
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

    /* lat/lon-кольца → экранный Path2D через GeoFigureContext.toScreen. */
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
    public GeoFigureContext createContext(IndicatorContext indCtx) {
        return new BoundaryContext((GeoMapIndicator.GeoMapContext) indCtx);
    }

    /* Контекст со снимками всех свойств на момент создания. */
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
            displayMode = mMode.createContext().value;
            line = mLine.createContext();
            fillColor = mFillColor.createContext().value;
            showFill = mShowFill.createContext().value;
            showHighlight = mShowHighlight.createContext().value;
            highlightColor = mHighlightColor.createContext().value;
            highlightTransparency = mHighlightTransparency.createContext().value;

            cityShow = mCityShow.createContext().value;
            cityZoom = mCityZoom.createContext().value;
            townShow = mTownShow.createContext().value;
            townZoom = mTownZoom.createContext().value;
            villageShow = mVillageShow.createContext().value;
            villageZoom = mVillageZoom.createContext().value;
            hamletShow = mHamletShow.createContext().value;
            hamletZoom = mHamletZoom.createContext().value;
        }
    }
}
```

## Назначение

`GeoPlaceBoundaryFigure` — figure для [`GeoMapIndicator`](RU-GeoMapIndicator), рисующая контуры (границы) населённых пунктов поверх карты по векторным OSM-данным. Контуры берутся из площадного слоя `PLACE_BOUNDARY`; для НП, представленных в OSM только точкой (нода `place`) без площадного полигона, контур синтезируется кругом радиуса, зависящего от типа НП. Поддерживает три режима: подсветка текущего НП, ближайший НП или все контуры в кадре.

## Как работает

**Данные.** Два векторных источника: [`MapVectorProperty`][javadoc-MapVectorProperty] (слой `PLACE_BOUNDARY` — площадные контуры) и [`MapPlacesProperty`][javadoc-MapPlacesProperty] (ноды `place` по подтипам city/town/village/hamlet). Тайлы запрашиваются по `dataZoom = min(zoom, 12)` с overzoom выше; в режиме preview — неблокирующий `getFeatures`, при финальном рендере — `*Blocking` с таймаутом 5с. Каждый [`OSMFeature`][javadoc-OSMFeature] даёт `rings()` (lat/lon-кольца), `getSubtype()` (тип НП), `getName()`, `getId()`. Позиция (`posLat`/`posLon`) и `extraScale`/`tiltRad` читаются из [`GeoMapContext`](RU-GeoMapIndicator).

**Настройки.** `EnumArrayProperty<DisplayMode>` (ACTIVE/NEAREST/ALL); [`LineProperty`][javadoc-LineProperty] контура (тёмно-оранжевый, 2px, 1..20); [`ColorProperty`][javadoc-ColorProperty] заливки + тогл `showFill`; подсветка текущего — тогл `showHighlight`, цвет, [`TransparencyProperty`][javadoc-TransparencyProperty] (дефолт 55); для каждого из четырёх типов НП — тогл «показывать» и спиннер «с какого зума» (city 8, town 10, village 12, hamlet 14). Все значения снимаются в `BoundaryContext` на момент рендера.

**Рисование.** По zoom-порогам собирается набор `required` типов. Затем тайлы: ACTIVE — один тайл под позицией; NEAREST — кольцевой обход наружу до первого попадания (+ страховочное кольцо); ALL — все тайлы в видимом прямоугольнике. После сбора применяется радиус-фолбэк (см. ниже). Из полигонов выбирается `special` (текущий — по `contains`, ближайший — по `polyDistance`), остальные идут в `normal`. Контуры проецируются через [`GeoFigureContext.toScreen`](RU-GeoFigureContext) в `Path2D`; `normal` рисуются базовой линией (+ опциональная заливка), `special` — поверх, с подсветкой (заливка highlight-цветом + линия ×1.6) или обычной заливкой.

## Особенности и ограничения

- **Радиус-фолбэк.** Для НП, у которого есть нода `place`, но нет площадного контура, синтезируется круг радиуса `R(type)` вокруг ноды (city 2000м, town 1000м, village 500м, hamlet 250м, иначе 300м). Активен только в режимах ACTIVE/NEAREST. Ноды, попавшие внутрь любой уже загруженной площади, пропускаются — у них уже есть настоящий контур.
- **ACTIVE/NEAREST требуют позицию.** Без валидных `posLat`/`posLon` (NaN) фигура не рисует ничего. Режим ALL работает и без позиции (но подсветка текущего в нём невозможна).
- **NEAREST — кольцевой поиск.** Тайлы обходятся квадратными кольцами Чебышёва от позиции наружу до `NEAREST_MAX_RADIUS = 6`; после первого попадания добавляется `NEAREST_SAFETY_RINGS = 1` кольцо, чтобы не «обрезать» соседа на стыке тайлов. В preview поиск прекращается, если тайлы ещё не докачаны.
- **Overzoom.** Выше zoom 12 берутся те же тайлы 12-го уровня (`shift = z - dataZoom`), индексы тайлов сдвигаются битово — экономит загрузку при близком обзоре.
- **Безымянные контуры пропускаются** (`getName()` пустой) — рисуются только именованные НП.
- **Дедупликация по `getId()`** между соседними и overzoom-тайлами, чтобы один контур не рисовался дважды.
- **Подсветка vs заливка.** `showHighlight` имеет приоритет над `showFill` для текущего контура: при включённой подсветке текущий заливается highlight-цветом, иначе — base-заливкой (если включён `showFill`).

[javadoc-MapVectorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/MapVectorProperty.html
[javadoc-MapPlacesProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/MapPlacesProperty.html
[javadoc-OSMFeature]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/vector/OSMFeature.html
[javadoc-LineProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/LineProperty.html
[javadoc-ColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/ColorProperty.html
[javadoc-TransparencyProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/TransparencyProperty.html
