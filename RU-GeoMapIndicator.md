# GeoMapIndicator

[Вверх](RU-Code) | [Предыдущий](RU-LatLonTextIndicator) | [Следующий](RU-CompassIndicator) | [English](GeoMapIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GeoMapIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/GeoMapIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.plugin.official.geo.GeoPlaceBoundaryFigure;
import com.velitask.plugin.official.geo.GeoPlaceLabelsFigure;
import com.velitask.plugin.official.geo.GeoPositionFigure;
import com.velitask.plugin.official.geo.GeoTrackFigure;
import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.MissingData;
import com.velitask.sdk.data.GeoSensorAtom;
import com.velitask.sdk.data.LandBounds;
import com.velitask.sdk.db.DataCacheRule;
import com.velitask.sdk.db.DataParams;
import com.velitask.sdk.figures.IFigure;
import com.velitask.sdk.properties.ArrayProperty;
import com.velitask.sdk.properties.BorderProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DisplayHint;
import com.velitask.sdk.properties.EnumArrayProperty;
import com.velitask.sdk.properties.FitTrackProperty;
import com.velitask.sdk.properties.GeoSensorProperty;
import com.velitask.sdk.properties.GeoZoomProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerProperty;
import com.velitask.sdk.properties.MapTilesProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TransparencyProperty;
import com.velitask.sdk.properties.VisibleProperty;
import com.velitask.units.angle.TrackBearing;
import java.awt.AlphaComposite;
import java.awt.BasicStroke;
import java.awt.Composite;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.awt.Shape;
import java.awt.geom.AffineTransform;
import java.awt.geom.RoundRectangle2D;
import java.util.List;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;
import org.abricos.geo.GeoUtils;
import org.abricos.geo.MapZoom;
import org.abricos.geo.tile.Tile;
import org.abricos.geo.tile.TilePixel;
import org.json.JSONObject;

public class GeoMapIndicator extends Indicator {

    /* Имя индикатора; входит в идентификатор слоя и в JSON. */
    public static final String NAME = "geoMap";

    /* Префикс ключей локализации индикатора и его фигур. */
    public static final String KEY = _KEY + "." + NAME;

    /* Режим поворота: север сверху, по направлению движения, вручную. В JSON хранится индекс. */
    public enum RotationMode {
        NORTH_UP, HEADING_UP, MANUAL
    }

    /* Где на карте стоит текущая позиция: по центру или в нижней трети. В JSON хранится индекс. */
    public enum VehicleAnchor {
        CENTER, BOTTOM_THIRD
    }

    /* Выбор гео-сенсора. Запрос track отдаёт точки трека для текущего зума, по времени. */
    private final GeoSensorProperty mGeoSensor = new GeoSensorProperty();

    {
        mGeoSensor.query("track")
                /* Трек читается из упрощённых копий на выбранном масштабе, а не из точных атомов. */
                .anyLevel()
                .where("zoom = {zoom}")
                .orderBy("timeRaw")
                .cache(DataCacheRule.byParams())
                .cacheSize(2)
                .buildList();
    }

    /* Доступ к растровым тайлам OSM; в JSON не сохраняется. */
    private final MapTilesProperty mTiles = new MapTilesProperty();

    /* Зум карты (8..19, по умолчанию 14); блокируется при «Уместить трек». */
    private final GeoZoomProperty mGeoZoom = new GeoZoomProperty();

    /* Прозрачность тайлов карты в процентах (0..100). */
    private final TransparencyProperty mMapTransparency = new TransparencyProperty();

    /* Видимость тайлов карты. Трек и другие фигуры от неё не зависят. */
    private final VisibleProperty mShowMap = new VisibleProperty();

    /* Рамка вокруг карты: цвет, толщина, стиль линии и радиус скругления. */
    private final BorderProperty mBorder = new BorderProperty();

    /* Угол наклона 0..85, по умолчанию 50; активен только при включённом 3D-виде. */
    private final IntegerProperty mTilt = new IntegerProperty() {
        {
            setRange(0, 85);
        }

        @Override
        public String getName() {
            return "tilt";
        }

        @Override
        public Integer getDefault() {
            return 50;
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".tilt.title");
        }
    };

    /* Включатель 3D-вида (по умолчанию выключен); включает и выключает поле наклона. */
    private final VisibleProperty mView3D = new VisibleProperty() {
        {
            setDefault(false);
            set(false);
        }

        @Override
        public String getName() {
            return "view3D";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".view3D.title");
        }

        @Override
        public IProperty[] dependents() {
            return new IProperty[]{mTilt};
        }

        @Override
        protected void onChanged(Object oldVal, Object newVal) {
            mTilt.setEnabled(Boolean.TRUE.equals(newVal));
        }

        @Override
        public void fromJSON(JSONObject json) {
            super.fromJSON(json);
            mTilt.setEnabled(get());
        }
    };

    /* Азимут для режима «Вручную», 0..359, по умолчанию 0. */
    private final IntegerProperty mManualBearing = new IntegerProperty() {
        {
            setRange(0, 359);
        }

        @Override
        public String getName() {
            return "manualBearing";
        }

        @Override
        public Integer getDefault() {
            return 0;
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".manualBearing.title");
        }
    };

    /* Минимальная скорость (км/ч, 0..50, по умолчанию 2), с которой в режиме «По направлению движения» обновляется азимут. */
    private final IntegerProperty mMinSpeedKmh = new IntegerProperty() {
        {
            setRange(0, 50);
        }

        @Override
        public String getName() {
            return "minSpeedKmh";
        }

        @Override
        public Integer getDefault() {
            return 2;
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".minSpeedKmh.title");
        }
    };

    /* Положение носителя: по центру (по умолчанию) или в нижней трети. */
    private final EnumArrayProperty<VehicleAnchor> mVehicleAnchor
            = new EnumArrayProperty<>(VehicleAnchor.class) {
        @Override
        public String getName() {
            return "vehicleAnchor";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".vehicleAnchor.title");
        }

        @Override
        protected String[] defineTitles() {
            return new String[]{
                localized(KEY + ".vehicleAnchor.center"),
                localized(KEY + ".vehicleAnchor.bottomThird")
            };
        }
    };

    /* Режим поворота; включает ручной азимут или минимальную скорость в зависимости от режима. */
    private final EnumArrayProperty<RotationMode> mRotation
            = new EnumArrayProperty<>(RotationMode.class) {
        @Override
        public String getName() {
            return "rotation";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".rotation.title");
        }

        @Override
        protected String[] defineTitles() {
            return new String[]{
                localized(KEY + ".rotation.northUp"),
                localized(KEY + ".rotation.headingUp"),
                localized(KEY + ".rotation.manual")
            };
        }

        @Override
        public IProperty[] dependents() {
            return new IProperty[]{mManualBearing, mMinSpeedKmh};
        }

        @Override
        protected void onChanged(Object oldVal, Object newVal) {
            applyRotationDependents();
        }

        @Override
        public void fromJSON(JSONObject json) {
            super.fromJSON(json);
            applyRotationDependents();
        }
    };

    /* «Уместить трек»: показывать весь трек, а не следовать за позицией; блокирует зум. */
    private final FitTrackProperty mFitTrack = new FitTrackProperty() {
        @Override
        public IProperty[] dependents() {
            return new IProperty[]{mGeoZoom};
        }

        @Override
        protected void onChanged(Object oldVal, Object newVal) {
            mGeoZoom.setEnabled(!Boolean.TRUE.equals(newVal));
        }

        @Override
        public void fromJSON(JSONObject json) {
            super.fromJSON(json);
            mGeoZoom.setEnabled(!get());
        }
    };

    /* Последний достоверный азимут движения: удерживается, пока скорость ниже порога. */
    private double mLastValidBearingDeg = 0;

    /* Включает ручной азимут только для режима «Вручную», порог скорости — только для «По направлению движения». */
    private void applyRotationDependents() {
        RotationMode m = mRotation.get();
        mManualBearing.setEnabled(m == RotationMode.MANUAL);
        mMinSpeedKmh.setEnabled(m == RotationMode.HEADING_UP);
    }

    /* Доступ к гео-свойству для кода вне индикатора. */
    public GeoSensorProperty getGeo() {
        return mGeoSensor;
    }

    public FitTrackProperty getFitTrack() {
        return mFitTrack;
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

    @Override
    /* Макет по умолчанию: слой 700×400, прижат к левому нижнему углу, отступ 50. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(50d, null, null, 50d);
        maket.setLayerSize(700d, 400d);
    }

    @Override
    /* Порядок свойств; сохраняются по именам, кроме mTiles (не Property). */
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mGeoSensor, mTiles, mShowMap, mFitTrack, mGeoZoom, mMapTransparency, mBorder,
            mView3D, mTilt, mRotation, mManualBearing, mMinSpeedKmh, mVehicleAnchor
        };
    }

    @Override
    /* Все настройки — в группе внешнего вида; наклон и ручной азимут — ползунки. */
    public void configureDisplay(DisplayConfig config) {
        config.set(mShowMap, PropertyGroup.APPEARANCE);
        config.set(mFitTrack, PropertyGroup.APPEARANCE);
        config.set(mGeoZoom, PropertyGroup.APPEARANCE);
        config.set(mMapTransparency, PropertyGroup.APPEARANCE);
        config.set(mBorder, PropertyGroup.APPEARANCE);
        config.set(mView3D, PropertyGroup.APPEARANCE);
        config.set(mTilt, PropertyGroup.APPEARANCE, DisplayHint.SLIDER);
        config.set(mRotation, PropertyGroup.APPEARANCE);
        config.set(mManualBearing, PropertyGroup.APPEARANCE, DisplayHint.SLIDER);
        config.set(mMinSpeedKmh, PropertyGroup.APPEARANCE);
        config.set(mVehicleAnchor, PropertyGroup.APPEARANCE);
    }

    @Override
    @SuppressWarnings("unchecked")
    /* Фигуры, которые пользователь может добавить на карту. */
    public Class<? extends IFigure>[] supportedFigures() {
        return (Class<? extends IFigure>[]) new Class<?>[]{
            GeoPlaceBoundaryFigure.class,
            GeoTrackFigure.class,
            GeoPositionFigure.class,
            GeoPlaceLabelsFigure.class
        };
    }

    @Override
    @SuppressWarnings("unchecked")
    /* Фигуры, добавляемые автоматически: трек и позиция. */
    public Class<? extends IFigure>[] defaultFigures() {
        return (Class<? extends IFigure>[]) new Class<?>[]{
            GeoTrackFigure.class,
            GeoPositionFigure.class
        };
    }

    @Override
    /* Два скина: «Полупрозрачный» (карта видна, прозрачность 60) и «Без карты». */
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("faded", localized(KEY + ".skin.faded"))
            .set(mShowMap.skin(true))
            .set(mMapTransparency.skin(60))
            .build(),
            IndicatorSkin.builder("hidden", localized(KEY + ".skin.hidden"))
            .set(mShowMap.skin(false))
            .build()
        };
    }

    @Override
    /* Рисует только тайлы и рамку; трек, позицию и подписи рисуют фигуры. */
    public void render(IndicatorContext indicatorContext) {
        GeoMapContext ctx = (GeoMapContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_INTERPOLATION,
                RenderingHints.VALUE_INTERPOLATION_BILINEAR);

        if (!ctx.showMap.value) {
            return;
        }

        renderMap(ctx);
    }

    /* Рисование тайлов: клип по скруглению, карта через mapTransform, затем рамка. */
    private void renderMap(GeoMapContext ctx) {
        Graphics2D g = ctx.graphics;
        int w = ctx.width, h = ctx.height;

        MapZoom zoom = ctx.zoom;
        if (zoom == null) {
            return;
        }

        Shape oldClip = g.getClip();
        int radius = (int) (ctx.border.radius * ctx.scale);
        if (radius > 0) {
            g.setClip(new RoundRectangle2D.Double(0, 0, w, h, radius * 2.0, radius * 2.0));
        }

        AffineTransform oldTransform = g.getTransform();
        g.transform(ctx.mapTransform);

        /* Половины видимой области в пикселях карты с учётом масштаба «уместить трек» и наклона. */
        double invExtra = 1.0 / Math.max(0.0001, ctx.extraScale);
        double halfW = w / 2.0 * invExtra;
        double halfH;
        if (ctx.tiltRad > 0) {
            double cosTilt = Math.cos(ctx.tiltRad);
            halfH = (h / 2.0 + ctx.anchorOffsetY) / Math.max(0.05, cosTilt) * invExtra;
        } else {
            halfH = h / 2.0 * invExtra;
        }

        double centerX = ctx.centerPx;
        double centerY = ctx.centerPy;

        int xIndexMin, yIndexMin, xIndexMax, yIndexMax;
        if (ctx.bearingRad == 0 && ctx.tiltRad == 0) {
            xIndexMin = Math.max(
                    (int) Math.floor((centerX - halfW) / GeoUtils.TILE_SIZE) - 1, 0);
            yIndexMin = Math.max(
                    (int) Math.floor((centerY - halfH) / GeoUtils.TILE_SIZE) - 1, 0);
            xIndexMax = (int) Math.floor((centerX + halfW) / GeoUtils.TILE_SIZE) + 1;
            yIndexMax = (int) Math.floor((centerY + halfH) / GeoUtils.TILE_SIZE) + 1;
        } else {
            double radiusPx = Math.hypot(halfW, halfH) + GeoUtils.TILE_SIZE;
            xIndexMin = Math.max(
                    (int) Math.floor((centerX - radiusPx) / GeoUtils.TILE_SIZE) - 1, 0);
            yIndexMin = Math.max(
                    (int) Math.floor((centerY - radiusPx) / GeoUtils.TILE_SIZE) - 1, 0);
            xIndexMax = (int) Math.floor((centerX + radiusPx) / GeoUtils.TILE_SIZE) + 1;
            yIndexMax = (int) Math.floor((centerY + radiusPx) / GeoUtils.TILE_SIZE) + 1;
        }

        /* Тайлы выше этой линии (за «горизонтом» в 3D) пропускаются. */
        double horizonCullY = -halfH * 1.5;

        Composite oldComp = g.getComposite();
        float alpha = Math.max(0, Math.min(1, 1f - ctx.mapTransparency.value / 100f));
        if (alpha < 1f) {
            g.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, alpha));
        }

        /* Цикл по тайлам: в предпросмотре — из кэша без ожидания, при экспорте — с ожиданием до 5 с. */
        int zoomValue = zoom.getLevel();
        for (int tx = xIndexMin; tx <= xIndexMax; tx++) {
            for (int ty = yIndexMin; ty <= yIndexMax; ty++) {
                double localY = ty * GeoUtils.TILE_SIZE - centerY;
                if (localY + GeoUtils.TILE_SIZE < horizonCullY) {
                    continue;
                }
                Tile tile = ctx.player.isPreview
                        ? mTiles.getTile(zoomValue, tx, ty)
                        : mTiles.getTileBlocking(zoomValue, tx, ty, 5_000);
                if (tile == null || tile.getImage() == null) {
                    /* Кадр нарисован без части фона: превью источника будет перерисовано, когда тайлы загрузятся. */
                    ctx.reportMissing(MissingData.MAP_TILES);
                    continue;
                }
                g.drawImage(tile.getImage(),
                        tx * GeoUtils.TILE_SIZE, ty * GeoUtils.TILE_SIZE, null);
            }
        }

        g.setComposite(oldComp);
        g.setTransform(oldTransform);

        if (radius > 0) {
            g.setClip(oldClip);
        }

        drawBorder(g, ctx, w, h, radius);
    }

    /* Рамка рисуется поверх карты в экранных координатах, без поворота. */
    private static void drawBorder(Graphics2D g, GeoMapContext ctx, int w, int h, int radius) {
        int bw = (int) (ctx.border.thickness * ctx.scale);
        if (bw <= 0) {
            return;
        }
        g.setColor(ctx.border.color);
        g.setStroke(new BasicStroke(bw));
        int bx = bw / 2, by = bw / 2;
        int bw2 = Math.max(1, w - bw);
        int bh2 = Math.max(1, h - bw);
        if (radius > 0) {
            g.drawRoundRect(bx, by, bw2, bh2, radius * 2, radius * 2);
        } else {
            g.drawRect(bx, by, bw2, bh2);
        }
    }

    /* Результат подбора: целый зум и дополнительный масштаб. */
    private record FitZoom(int intZoom, double extraScale) {

    }

    /* Порог √2: зум повышается, пока трек не выйдет за область более чем в √2 раза. */
    private static final double FIT_THRESHOLD = Math.sqrt(2.0);

    /* Подбирает зум и дробный масштаб, чтобы трек поместился с полями 5% (4..40 px). */
    private static FitZoom computeFitZoom(int baseWidth, int baseHeight, LandBounds b) {
        int padding = Math.max(4, Math.min(40,
                (int) Math.round(Math.min(baseWidth, baseHeight) * 0.05)));
        int innerW = Math.max(1, baseWidth - 2 * padding);
        int innerH = Math.max(1, baseHeight - 2 * padding);

        int intZoom = GeoUtils.ZOOM_MIN;
        double fitW = 0, fitH = 0;
        for (int i = GeoUtils.ZOOM_MIN; i <= GeoUtils.ZOOM_MAX; i++) {
            TilePixel px1 = GeoUtils.getTileX(b.lonMin(), i);
            TilePixel py1 = GeoUtils.getTileY(b.latMin(), i);
            TilePixel px2 = GeoUtils.getTileX(b.lonMax(), i);
            TilePixel py2 = GeoUtils.getTileY(b.latMax(), i);

            double figureWidth = Math.abs(px2.getPixelGlobal() - px1.getPixelGlobal());
            double figureHeight = Math.abs(py2.getPixelGlobal() - py1.getPixelGlobal());

            if (figureWidth > innerW * FIT_THRESHOLD
                    || figureHeight > innerH * FIT_THRESHOLD) {
                if (i == GeoUtils.ZOOM_MIN) {
                    double extra = Math.min(innerW / figureWidth, innerH / figureHeight);
                    return new FitZoom(GeoUtils.ZOOM_MIN, extra);
                }
                break;
            }
            intZoom = i;
            fitW = figureWidth;
            fitH = figureHeight;
        }

        if (fitW <= 0 || fitH <= 0) {
            return new FitZoom(intZoom, 1.0);
        }
        double extra = Math.min(innerW / fitW, innerH / fitH);
        return new FitZoom(intZoom, extra);
    }

    /* Окно точек трека для расчёта азимута движения. */
    private static final int BEARING_WINDOW = 16;

    /* Азимут по следующим 16 точкам трека от текущего времени; NaN, если точек мало. */
    private double computeHeadingBearing(MapZoom zm, GeoSensorProperty.GeoSensorContext position) {
        int actualZoom = position.approximateZoom(zm.getLevel());
        DataParams params = DataParams.of("sensorId", position.sensorId)
                .set("zoom", actualZoom);
        List<GeoSensorAtom> points = position.queryList("track", params);
        if (points == null || points.size() < 2) {
            return Double.NaN;
        }
        int from = lowerBoundByTimeRaw(points, position.rawTime);
        if (from >= points.size() - 1) {
            from = points.size() - 2;
        }
        int to = Math.min(from + BEARING_WINDOW, points.size());
        /* Окно азимута обрывается на паузе записи: точки после неё в расчёт не входят. */
        for (int i = from + 1; i < to; i++) {
            if (!points.get(i - 1).continuesWith(points.get(i))) {
                to = i;
                break;
            }
        }
        if (to - from < 2) {
            return Double.NaN;
        }
        double[] lats = new double[to - from];
        double[] lons = new double[to - from];
        for (int i = from; i < to; i++) {
            GeoSensorAtom p = points.get(i);
            lats[i - from] = p.lat;
            lons[i - from] = p.lon;
        }
        return TrackBearing.fromPoints(lats, lons);
    }

    /* Бинарный поиск последней точки с временем меньше t. */
    private static int lowerBoundByTimeRaw(List<GeoSensorAtom> points, long t) {
        int lo = 0;
        int hi = points.size();
        while (lo < hi) {
            int mid = (lo + hi) >>> 1;
            if (points.get(mid).timeRaw < t) {
                lo = mid + 1;
            } else {
                hi = mid;
            }
        }
        return Math.max(0, lo - 1);
    }

    /* Оценка скорости по приращению координат атома и его длительности. */
    private static double estimateSpeedKmh(GeoSensorAtom atom) {
        if (atom.duration <= 0) {
            return 0.0;
        }
        double latRad = Math.toRadians(atom.lat);
        double dyM = atom.latDelta * 111_320.0;
        double dxM = atom.lonDelta * 111_320.0 * Math.cos(latRad);
        double distM = Math.hypot(dxM, dyM);
        double seconds = atom.duration / 1000.0;
        return distM / seconds * 3.6;
    }

    /* Контекст кадра: значения свойств и вычисленная геометрия карты, общая для индикатора и фигур. */
    public class GeoMapContext extends IndicatorContext {

        /* Значения свойств на текущем кадре. */
        public final GeoSensorProperty.GeoSensorContext position;
        public final IntegerProperty.IntegerContext mapTransparency;
        public final BorderProperty.BorderContext border;
        public final VisibleProperty.BooleanContext showMap;
        public final FitTrackProperty.BooleanContext fitTrack;
        public final VisibleProperty.BooleanContext view3D;
        public final IntegerProperty.IntegerContext tilt;
        public final IntegerProperty.IntegerContext manualBearing;
        public final IntegerProperty.IntegerContext minSpeedKmh;
        public final ArrayProperty<RotationMode>.ArrayContext rotation;
        public final ArrayProperty<VehicleAnchor>.ArrayContext vehicleAnchor;

        /* Вычисленная геометрия: зум, центр в пикселях карты, азимут, наклон, смещение носителя, доп. масштаб, позиция и матрица. */
        public final MapZoom zoom;
        public final double centerPx;
        public final double centerPy;
        public final double bearingDeg;
        public final double bearingRad;
        public final double tiltRad;
        public final double anchorOffsetY;
        public final double extraScale;
        public final double posLat;
        public final double posLon;
        public final AffineTransform mapTransform;

        /* Конструктор считывает свойства кадра и строит матрицу карты. */
        public GeoMapContext(FrameContext frame) {
            super(frame);
            position = mGeoSensor.createContext(frame);
            fitTrack = mFitTrack.createContext(frame);
            mapTransparency = mMapTransparency.createContext(frame);
            border = mBorder.createContext(frame);
            showMap = mShowMap.createContext(frame);
            view3D = mView3D.createContext(frame);
            tilt = mTilt.createContext(frame);
            manualBearing = mManualBearing.createContext(frame);
            minSpeedKmh = mMinSpeedKmh.createContext(frame);
            rotation = mRotation.createContext(frame);
            vehicleAnchor = mVehicleAnchor.createContext(frame);

            MapZoom zm = null;
            double cPx = 0;
            double cPy = 0;
            double br = 0;
            double extra = 1.0;

            /* Без выбранного сенсора зум остаётся null и ничего не рисуется. */
            if (position.sensorId > 0) {
                /* Режим «Уместить трек»: центр — середина границ трека, зум подбирается. */
                if (fitTrack.value) {
                    LandBounds b = position.queryLandBounds();
                    if (b != null) {
                        FitZoom fz = computeFitZoom(width, height, b);
                        zm = new MapZoom(fz.intZoom());
                        extra = fz.extraScale();
                        double centerLat = (b.latMin() + b.latMax()) / 2.0;
                        double centerLon = (b.lonMin() + b.lonMax()) / 2.0;
                        cPx = zm.pixelX(centerLon);
                        cPy = zm.pixelY(centerLat);
                    }
                } else {
                    /* Режим следования: центр — интерполированная позиция на текущий момент (в паузе записи — на последней точке до паузы). */
                    GeoSensorAtom atom = position.queryAtomOrBefore();
                    if (atom != null) {
                        zm = new MapZoom(mGeoZoom.get(frame));
                        double lat = atom.calcLat(position.rawTime);
                        double lon = atom.calcLon(position.rawTime);
                        cPx = zm.pixelX(lon);
                        cPy = zm.pixelY(lat);

                        /* Азимут движения обновляется только при скорости не ниже порога. */
                        if (rotation.value == RotationMode.HEADING_UP) {
                            double speedKmh = estimateSpeedKmh(atom);
                            if (speedKmh >= minSpeedKmh.value) {
                                double deg = computeHeadingBearing(zm, position);
                                if (!Double.isNaN(deg)) {
                                    mLastValidBearingDeg = deg;
                                }
                            }
                            br = mLastValidBearingDeg;
                        }
                    }
                }
            }
            /* Позиция для фигур (границы населённых пунктов); NaN, если данных нет. */
            double pLat = Double.NaN;
            double pLon = Double.NaN;
            if (position.sensorId > 0) {
                GeoSensorAtom posAtom = position.queryAtomOrBefore();
                if (posAtom != null) {
                    pLat = posAtom.calcLat(position.rawTime);
                    pLon = posAtom.calcLon(position.rawTime);
                }
            }
            posLat = pLat;
            posLon = pLon;

            /* Присвоение вычисленных значений. */
            zoom = zm;
            centerPx = cPx;
            centerPy = cPy;
            bearingDeg = br;

            /* В режиме «Уместить трек» поворот, наклон и смещение носителя отключены. */
            boolean fit = fitTrack.value;
            boolean is3D = !fit && view3D.value;
            double bRad;
            if (fit) {
                bRad = 0;
            } else {
                bRad = switch (rotation.value) {
                    case NORTH_UP ->
                        0.0;
                    case MANUAL ->
                        Math.toRadians(manualBearing.value);
                    case HEADING_UP ->
                        Math.toRadians(br);
                };
            }
            bearingRad = bRad;
            tiltRad = is3D ? Math.toRadians(tilt.value) : 0.0;
            anchorOffsetY = (!fit && vehicleAnchor.value == VehicleAnchor.BOTTOM_THIRD)
                    ? height / 6.0 : 0.0;
            extraScale = extra;

            /* Матрица карты: сдвиг в центр, масштаб, сжатие по высоте для наклона, поворот, сдвиг центра карты в начало. */
            AffineTransform t = new AffineTransform();
            t.translate(width / 2.0, height / 2.0 + anchorOffsetY);
            if (extraScale != 1.0) {
                t.scale(extraScale, extraScale);
            }
            if (tiltRad > 0) {
                t.scale(1.0, Math.cos(tiltRad));
            }
            if (bearingRad != 0) {
                t.rotate(-bearingRad);
            }
            t.translate(-centerPx, -centerPy);
            mapTransform = t;
        }
    }

    @Override
    /* Создание контекста кадра. */
    public GeoMapContext createContext(FrameContext frame) {
        return new GeoMapContext(frame);
    }

}
```

## Назначение

`GeoMapIndicator` — карта на тайлах OpenStreetMap, которая следует за текущей позицией из гео-сенсора проекта (или показывает весь трек целиком). Поверх тайлов рисуются фигуры: по умолчанию трек и маркер позиции, дополнительно — границы и подписи населённых пунктов. Поддерживаются поворот карты (север сверху, по направлению движения, вручную), 3D-наклон и смещение позиции в нижнюю треть.

Страницы по теме: [JSON индикатора](RU-GeoMapIndicator-JSON), [описание для пользователя](RU-User-GeoMapIndicator), [JSON-шаблон для пользователя](RU-User-JSON-GeoMapIndicator). Фигуры: [GeoFigureContext](RU-GeoFigureContext), [GeoTrackFigure](RU-GeoTrackFigure), [GeoPositionFigure](RU-GeoPositionFigure), [GeoPlaceBoundaryFigure](RU-GeoPlaceBoundaryFigure), [GeoPlaceLabelsFigure](RU-GeoPlaceLabelsFigure).

## Как работает

**Данные.** `GeoSensorProperty` даёт `GeoSensorAtom` с координатами `lat` / `lon` и приращениями. Текущая точка берётся через `position.queryAtomOrBefore()` (атом на время кадра, а в паузе записи — последний атом до паузы, поэтому центр карты и позиция фигур остаются на последней точке до паузы) и интерполируется на момент кадра методами `calcLat(rawTime)` / `calcLon(rawTime)`. Для режима «Уместить трек» используется `position.queryLandBounds()` — прямоугольник границ всего трека (`LandBounds`). Запрос `track` объявлен с `anyLevel()`: трек читается из упрощённых копий на уровне `zoom`, а не только из точных атомов (атом позиции при этом берётся точный, поэтому позиция не сходит с трека на поворотах). Для азимута движения запрашивается список точек `track` для зума, ближайшего к доступному (`approximateZoom`), и берутся 16 точек начиная с текущего времени, но не дальше паузы записи (по `continuesWith`); азимут считает `TrackBearing.fromPoints`. Скорость для порога оценивается по `latDelta` / `lonDelta` и `duration` атома. Тайлы приходят через `MapTilesProperty` (`getTile` в предпросмотре, `getTileBlocking` с ожиданием 5 с при экспорте). Если тайл кадра ещё не загружен (нет картинки), индикатор вызывает `ctx.reportMissing(MissingData.MAP_TILES)`: превью источника с таким кадром не сохраняется и перерисовывается позже, когда тайлы подгрузятся. Плеер и экспорт эти отчёты игнорируют.

**Настройки.** Тринадцать свойств в `defineProperties()`: `Geo`, `mapTiles` (не сохраняется), `visible`, `fitTrack`, `geoZoom`, `transparency`, `border`, `view3D`, `tilt`, `rotation`, `manualBearing`, `minSpeedKmh`, `vehicleAnchor`. Зависимости между ними: «Уместить трек» блокирует масштаб; 3D-вид открывает угол наклона; режим «Вручную» открывает ручной азимут, режим «По направлению движения» — минимальную скорость. Скины: «Полупрозрачный» (`visible = true`, `transparency = 60`) и «Без карты» (`visible = false`). Фигуры задаются через `supportedFigures()` (четыре класса) и `defaultFigures()` (трек и позиция).

**Рисование.** Конструктор `GeoMapContext` вычисляет зум, центр карты в пикселях (`centerPx`, `centerPy`), азимут, наклон и матрицу `mapTransform`: сдвиг в точку носителя, масштаб `extraScale`, сжатие по вертикали на `cos(tilt)`, поворот на `-bearing`, сдвиг на центр карты. `render()` включает сглаживание, затем при включённой видимости `renderMap()` ограничивает область скруглённым прямоугольником, применяет `mapTransform`, перебирает тайлы вокруг центра (при повороте или наклоне — квадрат с радиусом по диагонали), рисует их с учётом прозрачности и в конце рисует рамку в экранных координатах. Фигуры рисует среда выполнения после индикатора, каждая получает [GeoFigureContext](RU-GeoFigureContext) с той же матрицей.

## Особенности и ограничения

- Незагруженные тайлы пропускаются (на их месте пусто) и заявляются как отсутствующие данные `MissingData.MAP_TILES`.
- В паузе записи карта и маркер остаются на последней точке до паузы; азимут «по направлению» считается по точкам до паузы.
- Пока гео-сенсор не выбран (`sensorId == 0`) или у него нет точек, зум равен `null`: тайлы и фигуры не рисуются.
- Режим «Уместить трек» игнорирует поворот, наклон и смещение носителя; масштаб карты при этом не используется. Целый зум подбирается от 8 до 19, остаток покрывается дробным `extraScale`.
- В режиме «По направлению движения» азимут обновляется только при скорости не ниже порога, иначе остаётся последним достоверным. Он хранится в поле индикатора (`mLastValidBearingDeg`), а не в кадре, поэтому при перемотке и повторном рендере результат зависит от порядка кадров.
- 3D-наклон — аффинное сжатие карты по вертикали, а не перспектива. Тайлы выше `horizonCullY` пропускаются.
- Тайлы запрашиваются на целом зуме, максимум зума 19 (`GeoUtils.ZOOM_MAX`), минимум 8 (`GeoUtils.ZOOM_MIN`).
- Рамка рисуется до фигур; сами фигуры скруглением рамки не обрезаются.
- Прозрачность применяется только к тайлам; рамка и фигуры рисуются непрозрачно.
