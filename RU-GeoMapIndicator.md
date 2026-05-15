# GeoMapIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SlopeChartIndicator) | [Следующий](RU-VideoIndicator) | [English](GeoMapIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GeoMapIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/GeoMapIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.plugin.official.geo.GeoPositionFigure;
import com.velitask.plugin.official.geo.GeoTrackFigure;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.data.GeoSensorAtom;
import com.velitask.sdk.data.LandBounds;
import com.velitask.sdk.figures.IFigure;
import com.velitask.sdk.osm.OSMTile;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FitTrackProperty;
import com.velitask.sdk.properties.GeoSensorProperty;
import com.velitask.sdk.properties.GeoZoomProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerProperty;
import com.velitask.sdk.properties.MapTilesProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TransparencyProperty;
import com.velitask.sdk.properties.VisibleProperty;
import java.awt.AlphaComposite;
import java.awt.Composite;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;
import org.abricos.geo.GeoUtils;
import org.abricos.geo.MapZoom;
import org.abricos.geo.tile.TilePixel;

/*
 * Карта OSM-тайлов с возможностью наложения figures (трек и текущая позиция).
 * Центрируется либо на текущей позиции (по геосенсору), либо на bounds трека
 * целиком (fitTrack). Поддерживает прозрачность карты и скрытие фона
 * полностью (когда нужны только фигуры на пустом канвасе).
 */
public class GeoMapIndicator extends Indicator {

    public static final String NAME = "geoMap";

    public static final String KEY = _KEY + "." + NAME;

    /* Источник геоданных (latitude/longitude). */
    private final GeoSensorProperty mGeoSensor = new GeoSensorProperty();

    /* Источник OSM-тайлов (URL шаблон, тайл-кеш). */
    private final MapTilesProperty mTiles = new MapTilesProperty();

    /* Уровень zoom карты, используется когда fitTrack=false. */
    private final GeoZoomProperty mGeoZoom = new GeoZoomProperty();

    /* Прозрачность OSM-тайлов 0..100; не влияет на figures. */
    private final TransparencyProperty mMapTransparency = new TransparencyProperty();

    /* Показывать ли OSM-фон вообще. False = пустой канвас, только figures. */
    private final VisibleProperty mShowMap = new VisibleProperty();

    /*
     * Авто-зум: при включении автоматически вычисляет zoom, чтобы весь трек
     * поместился в слой. dependents() сообщает SDK что mGeoZoom зависит
     * (надо перерисовать UI). onChanged disable'ит mGeoZoom, когда fitTrack=true.
     */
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
        public void fromJSON(org.json.JSONObject json) {
            super.fromJSON(json);
            mGeoZoom.setEnabled(!get());
        }
    };

    /* Доступ из figures: GeoPositionFigure / GeoTrackFigure читают этот sensor. */
    public GeoSensorProperty getGeo() {
        return mGeoSensor;
    }

    public FitTrackProperty getFitTrack() {
        return mFitTrack;
    }

    @Override public String getName() { return NAME; }
    @Override public String getTitle() { return localized(KEY + ".title"); }
    @Override public String getDescription() { return localized(KEY + ".description"); }
    @Override public String getTags() { return localized(KEY + ".tags"); }

    /* Стартовый макет: низ-слева, отступы 50/50, размер 700x400. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(50d, null, null, 50d);
        maket.setLayerSize(700d, 400d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{mGeoSensor, mTiles, mShowMap, mFitTrack, mGeoZoom, mMapTransparency};
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mShowMap, PropertyGroup.APPEARANCE);
        config.set(mFitTrack, PropertyGroup.APPEARANCE);
        config.set(mGeoZoom, PropertyGroup.APPEARANCE);
        config.set(mMapTransparency, PropertyGroup.APPEARANCE);
    }

    /*
     * Поддерживаемые figures: трек и точка текущей позиции.
     * defaultFigures = supportedFigures — обе создаются автоматически.
     */
    @Override
    @SuppressWarnings("unchecked")
    public Class<? extends IFigure>[] supportedFigures() {
        return (Class<? extends IFigure>[]) new Class<?>[]{
            GeoTrackFigure.class,
            GeoPositionFigure.class
        };
    }

    @Override
    @SuppressWarnings("unchecked")
    public Class<? extends IFigure>[] defaultFigures() {
        return (Class<? extends IFigure>[]) new Class<?>[]{
            GeoTrackFigure.class,
            GeoPositionFigure.class
        };
    }

    /*
     * Два встроенных скина:
     *   faded — карта показана, но прозрачность 60% (для наложения на видео);
     *   hidden — карта скрыта, остаются только figures.
     */
    @Override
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

    /*
     * Render: рисует только OSM-тайлы. Figures (track, position) рисуются
     * SDK отдельно поверх — этот класс их не трогает в render(), только
     * объявляет supportedFigures().
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        GeoMapContext ctx = (GeoMapContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        if (ctx.showMap.value) {
            renderMap(ctx);
        }
    }

    /*
     * Тайловый рендер: вычисляет какие OSM-tile нужны для покрытия слоя
     * вокруг текущего центра, рисует каждый. С запасом ±2 тайла, чтобы
     * не дёргалось при движении.
     */
    private void renderMap(GeoMapContext ctx) {
        Graphics2D g = ctx.graphics;
        int w = ctx.width, h = ctx.height;

        MapZoom zoom = ctx.zoom;
        if (zoom == null) {
            return;
        }
        double centerX = ctx.centerPx;
        double centerY = ctx.centerPy;
        double topLeftX = centerX - w / 2.0;
        double topLeftY = centerY - h / 2.0;

        /* Индексы тайлов: от topLeft минус 1 запаса слева/сверху. */
        int xIndexMin = Math.max((int) Math.floor(topLeftX / GeoUtils.TILE_SIZE) - 1, 0);
        int yIndexMin = Math.max((int) Math.floor(topLeftY / GeoUtils.TILE_SIZE) - 1, 0);

        /* +2 запаса справа/снизу — overshoot для плавности при панораме. */
        int xIndexMax = xIndexMin
                + (int) Math.max(Math.ceil((double) w / GeoUtils.TILE_SIZE), 1) + 2;
        int yIndexMax = yIndexMin
                + (int) Math.max(Math.ceil((double) h / GeoUtils.TILE_SIZE), 1) + 2;

        /* Сдвиг в пикселях от topLeft до начала первого тайла. */
        double dx = xIndexMin * GeoUtils.TILE_SIZE - topLeftX;
        double dy = yIndexMin * GeoUtils.TILE_SIZE - topLeftY;

        /* Прозрачность: 100 → полностью прозрачно (alpha=0). */
        Composite oldComp = g.getComposite();
        float alpha = Math.max(0, Math.min(1, 1f - ctx.mapTransparency.value / 100f));
        if (alpha < 1f) {
            g.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, alpha));
        }

        /*
         * В preview (live editor) — getTile (immediate, может вернуть null
         * для ещё не загруженного тайла, кеш заполняется async).
         * В финальном рендере — getTileBlocking с timeout 5 секунд:
         * экспорт ждёт пока тайл не загрузится.
         */
        int zoomValue = zoom.getLevel();
        for (int tx = xIndexMin; tx <= xIndexMax; tx++) {
            double x = (tx - xIndexMin) * GeoUtils.TILE_SIZE + dx;
            for (int ty = yIndexMin; ty <= yIndexMax; ty++) {
                OSMTile tile = ctx.player.isPreview
                        ? mTiles.getTile(zoomValue, tx, ty)
                        : mTiles.getTileBlocking(zoomValue, tx, ty, 5_000);
                if (tile == null || tile.getImage() == null) {
                    continue;
                }
                double y = (ty - yIndexMin) * GeoUtils.TILE_SIZE + dy;
                g.drawImage(tile.getImage(), (int) x, (int) y, null);
            }
        }

        g.setComposite(oldComp);
    }

    /*
     * Подбор zoom для fitTrack: проходим от ZOOM_MIN до ZOOM_MAX,
     * ищем максимальный уровень, при котором bounds трека ещё помещаются
     * целиком в (width, height). При первом превышении — break, возвращаем
     * предыдущий уровень.
     */
    private static int computeFitZoom(int width, int height, LandBounds b) {
        int zoom = GeoUtils.ZOOM_MIN;
        for (int i = GeoUtils.ZOOM_MIN; i <= GeoUtils.ZOOM_MAX; i++) {
            TilePixel px1 = GeoUtils.getTileX(b.lonMin(), i);
            TilePixel py1 = GeoUtils.getTileY(b.latMin(), i);
            TilePixel px2 = GeoUtils.getTileX(b.lonMax(), i);
            TilePixel py2 = GeoUtils.getTileY(b.latMax(), i);

            double figureWidth = Math.abs(px2.getPixelGlobal() - px1.getPixelGlobal());
            double figureHeight = Math.abs(py2.getPixelGlobal() - py1.getPixelGlobal());

            if (figureWidth > width || figureHeight > height) {
                break;
            }
            zoom = i;
        }
        return zoom;
    }

    /*
     * Контекст вычисляет центр и zoom прямо в конструкторе.
     * Logic: если fitTrack — bounds трека, иначе — текущая позиция атома.
     * Если sensor не привязан или данных нет — zoom=null, render выходит.
     */
    public class GeoMapContext extends IndicatorContext {

        public final IntegerProperty.IntegerContext mapTransparency;
        public final VisibleProperty.BooleanContext showMap;
        public final FitTrackProperty.BooleanContext fitTrack;

        public final MapZoom zoom;
        public double centerPx;
        public double centerPy;

        public GeoMapContext(Player player, Canvas canvas) {
            super(player, canvas);
            fitTrack = mFitTrack.createContext();
            mapTransparency = mMapTransparency.createContext();
            showMap = mShowMap.createContext();

            MapZoom zm = null;
            double cPx = 0;
            double cPy = 0;

            if (mGeoSensor.getSensorId() > 0) {
                if (fitTrack.value) {
                    /*
                     * fitTrack режим: центрируем на bounds, авто-выбор zoom
                     * чтобы весь трек влез.
                     */
                    LandBounds b = mGeoSensor.queryLandBounds();
                    if (b != null) {
                        zm = new MapZoom(
                                computeFitZoom(width, height, b)
                        );
                        double centerLat = (b.latMin() + b.latMax()) / 2.0;
                        double centerLon = (b.lonMin() + b.lonMax()) / 2.0;
                        cPx = zm.pixelX(centerLon);
                        cPy = zm.pixelY(centerLat);
                    }
                } else {
                    /* Manual режим: центрируем на текущей позиции, zoom от пользователя. */
                    long rawTime = mGeoSensor.convertToRawTime(player.time);
                    if (player.isPreview) {
                        rawTime = mGeoSensor.clampToSensorRange(rawTime);
                    }
                    GeoSensorAtom atom = mGeoSensor.queryAtom(rawTime);
                    if (atom != null) {
                        zm = new MapZoom(mGeoZoom.createContext().value);
                        cPx = zm.pixelX(atom.lon);
                        cPy = zm.pixelY(atom.lat);
                    }
                }
            }
            zoom = zm;
            centerPx = cPx;
            centerPy = cPy;
        }
    }

    @Override
    public GeoMapContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new GeoMapContext(player, canvas);
    }

}
```

## Назначение

`GeoMapIndicator` — слой OSM-карты с поддержкой figures (трек и текущая позиция). Центрируется либо на текущей позиции по [`GeoSensorProperty`][javadoc-GeoSensorProperty], либо на bounds всего трека (`fitTrack=true` — автоматически подбирает zoom). Поддерживает прозрачность тайлов (для наложения карты на видео) и полное скрытие OSM-фона (когда нужны только figures на пустом канвасе).

## Как работает

**Данные.** [`GeoSensorProperty`][javadoc-GeoSensorProperty] для текущей позиции ([`GeoSensorAtom`][javadoc-GeoSensorAtom] с lat/lon) и bounds всего трека через `queryLandBounds()`. OSM-тайлы — через [`MapTilesProperty`][javadoc-MapTilesProperty] (URL-шаблон + thread-safe тайл-кеш). Сам индикатор рисует только тайлы — figures (трек, маркер позиции) рисуются SDK отдельно поверх через `supportedFigures()`/`defaultFigures()`.

**Настройки.** Шесть свойств: источник geo, источник тайлов, [`VisibleProperty`][javadoc-VisibleProperty] `showMap` (показ OSM-фона), [`FitTrackProperty`][javadoc-FitTrackProperty] (авто-zoom по bounds; при включении disable'ит ручной `geoZoom` через `dependents()`+`onChanged`), [`GeoZoomProperty`][javadoc-GeoZoomProperty] (ручной zoom), [`TransparencyProperty`][javadoc-TransparencyProperty] (0..100%).

**Рисование.** В контексте сначала вычисляется центр+zoom (если `fitTrack` — `computeFitZoom` подбирает максимальный уровень, при котором track-bounds ещё помещаются в `(width, height)`; иначе — центр по текущему атому, zoom из настройки). В render() рассчитывается какие OSM-tile нужны для покрытия слоя (с запасом ±2 тайла для плавности), каждый рендерится через `g.drawImage`. Прозрачность тайлов через `AlphaComposite.SRC_OVER`. В preview — `getTile` (быстрый, может вернуть `null` для async-загружаемого), в финальном рендере — `getTileBlocking` с timeout 5 секунд (экспорт ждёт загрузки).

## Особенности и ограничения

- **Карта рисует только тайлы.** Трек и маркер позиции — отдельные [`IFigure`][javadoc-IFigure] классы ([`GeoTrackFigure`](RU-GeoTrackFigure), [`GeoPositionFigure`](RU-GeoPositionFigure)), управляются SDK через `figures` массив контекста. Если `showMap=false` и убрать figures — индикатор полностью пустой.
- **`computeFitZoom` использует мировые pixel-координаты тайлов** через `TilePixel.getPixelGlobal()`. Подходит только для треков, помещающихся в один уровень zoom; для треков на больших масштабах (континентальные) подход работает, но zoom = `ZOOM_MIN`.
- **`fitTrack` блокирует ручной zoom** — `mGeoZoom.setEnabled(false)` в `onChanged`. UI слушает `dependents()` и переотрисовывает property panel при переключении.
- **Preview vs final рендер** для тайлов разный: preview рисует placeholder тайлы пока кеш заполняется, финальный рендер ждёт реальные. Это критично для качества экспорта.
- **±2 тайла overshoot** в `xIndexMax/yIndexMax` — намеренный запас, чтобы при движении карты не было пустых краёв на 1 кадр пока новый тайл загружается.

[javadoc-GeoSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/GeoSensorProperty.html
[javadoc-GeoSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/data/GeoSensorAtom.html
[javadoc-MapTilesProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/MapTilesProperty.html
[javadoc-VisibleProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/VisibleProperty.html
[javadoc-FitTrackProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/FitTrackProperty.html
[javadoc-GeoZoomProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/GeoZoomProperty.html
[javadoc-TransparencyProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TransparencyProperty.html
[javadoc-IFigure]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/figures/IFigure.html





