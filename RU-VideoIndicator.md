# VideoIndicator

[Вверх](RU-Code) | [Предыдущий](RU-VelitaskPlagin) | [Следующий](RU-AudioIndicator) | [English](VideoIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [VideoIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/VideoIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.TickContext;
import com.velitask.sdk.geom.FitGeometry;
import com.velitask.sdk.geom.FitMode;
import com.velitask.sdk.properties.BooleanProperty;
import com.velitask.sdk.properties.BorderProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FitModeProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerSliderProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.VideoSourceProperty;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.awt.Shape;
import java.awt.geom.RoundRectangle2D;
import java.awt.image.BufferedImage;
import org.abricos.core.state.Size;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Видео-оверлей (картинка в картинке): кадры видеоисточника в рамке, плюс звук этого источника. */
public class VideoIndicator extends Indicator {

    /* Стабильное имя индикатора; вместе с UID плагина образует имя слоя в JSON. */
    public static final String NAME = "video";

    /* Префикс ключей локализации индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Адаптивный источник: по умолчанию выключен (false). */
    private final BooleanProperty mAdaptive
            = new BooleanProperty(false, "adaptive", localized(KEY + ".adaptive.title"));

    /* Выбранный видеоисточник; в шаблоне не сохраняется. */
    private final VideoSourceProperty mVideo = new VideoSourceProperty();

    /* Рамка: цвет, толщина, тип линии, паттерн, радиус скругления. */
    private final BorderProperty mBorder = new BorderProperty();

    /* Режим вписывания кадра в слой; по умолчанию COVER. */
    private final FitModeProperty mFit = new FitModeProperty();

    /* Звук источника включён по умолчанию. */
    private final BooleanProperty mAudioEnabled
            = new BooleanProperty(true, "audioEnabled", localized(KEY + ".audioEnabled.title"));

    /* Громкость в процентах: 0..100, по умолчанию 100. */
    private final IntegerSliderProperty mVolume
            = new IntegerSliderProperty(100, "volume", localized(KEY + ".volume.title")) {
        {
            setRange(0, 100);
        }
    };

    public VideoSourceProperty getVideo() {
        return mVideo;
    }

    public BorderProperty getBorder() {
        return mBorder;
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
    /* Размещение по умолчанию: правый нижний угол, отступ 50 справа и снизу, размер 480x270. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, null, 50d, 50d);
        maket.setLayerSize(480d, 270d);
    }

    @Override
    /* Порядок свойств = порядок в JSON и в панели настроек. */
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mVideo, mAdaptive, mFit, mBorder, mAudioEnabled, mVolume
        };
    }

    @Override
    /* Рамка уходит в группу «Внешний вид», звук и громкость — в группу «Звук»; остальное в основной группе. */
    public void configureDisplay(DisplayConfig config) {
        config.set(mBorder, PropertyGroup.APPEARANCE);
        config.set(mAudioEnabled, PropertyGroup.AUDIO);
        config.set(mVolume, PropertyGroup.AUDIO);
    }

    @Override
    /* Два скина меняют только рамку: «В рамке» (белая, 4, без скругления) и «Скруглённый» (без линии, радиус 30). */
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("framed", localized(KEY + ".skin.framed"))
            .set(mBorder.getColor().skin(Color.WHITE))
            .set(mBorder.getThickness().skin(4))
            .set(mBorder.getRadius().skin(0))
            .build(),
            IndicatorSkin.builder("rounded", localized(KEY + ".skin.rounded"))
            .set(mBorder.getColor().skin(Color.WHITE))
            .set(mBorder.getThickness().skin(0))
            .set(mBorder.getRadius().skin(30))
            .build()
        };
    }

    @Override
    /* Рисование кадра: расчёт геометрии, получение кадра, обрезка по рамке, обводка. */
    public void render(IndicatorContext indicatorContext) {
        VideoContext ctx = (VideoContext) indicatorContext;
        /* В адаптивном режиме без подходящего видео на текущем времени ничего не рисуем. */
        if (ctx.adaptive && ctx.video.sourceId == 0) {
            return;
        }
        Graphics2D g = ctx.graphics;

        /* Толщина и радиус рамки масштабируются вместе со слоем. */
        int bw = (int) (ctx.border.thickness * ctx.scale);
        int cr = (int) (ctx.border.radius * ctx.scale);
        int innerW = Math.max(1, ctx.width - bw);
        int innerH = Math.max(1, ctx.height - bw);

        Size nat = ctx.video.videoSize();
        int nw = nat != null ? nat.getWidthInt() : innerW;
        int nh = nat != null ? nat.getHeightInt() : innerH;
        /* d = {x, y, ширина, высота} кадра внутри внутренней области; размер кадра берётся из метаданных видео. */
        int[] d = FitGeometry.fit(ctx.fit, nw, nh, innerW, innerH);

        /* Время проекта (UTC) переводится во внутреннее время видеофайла. */
        long rawTime = ctx.video.convertToRawTime(ctx.player.time);
        /* В предпросмотре время зажимается в диапазон видео. */
        if (ctx.player.isPreview) {
            rawTime = ctx.video.clampRawToRange(rawTime);
        }
        /* Предпросмотр берёт ближайший готовый кадр без ожидания декодера; экспорт — точный кадр. */
        BufferedImage frame = ctx.player.isPreview
                ? ctx.video.frameAtBestEffort(rawTime, d[2], d[3])
                : ctx.video.frameAt(rawTime, d[2], d[3]);
        if (frame == null) {
            return;
        }

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_INTERPOLATION, RenderingHints.VALUE_INTERPOLATION_BILINEAR);

        int x = bw / 2;
        int y = bw / 2;
        /* Кадр рисуется внутри области отсечения (со скруглением при радиусе > 0). */
        Shape originalClip = g.getClip();
        if (cr > 0) {
            g.setClip(new RoundRectangle2D.Float(x, y, innerW, innerH, cr, cr));
        } else {
            g.setClip(x, y, innerW, innerH);
        }
        g.drawImage(frame, x + d[0], y + d[1], d[2], d[3], null);
        g.setClip(originalClip);

        /* Рамка рисуется поверх кадра только при ненулевой толщине; тип линии и паттерн здесь не используются. */
        if (bw > 0) {
            g.setColor(ctx.border.color);
            g.setStroke(new BasicStroke(bw));
            if (cr > 0) {
                g.drawRoundRect(bw / 2, bw / 2, innerW, innerH, cr, cr);
            } else {
                g.drawRect(bw / 2, bw / 2, innerW, innerH);
            }
        }
    }

    /* Снимок значений свойств на кадр: рамка, видеоисточник, режим вписывания, адаптивность. */
    public class VideoContext extends IndicatorContext {

        public final BorderProperty.BorderContext border;
        public final VideoSourceProperty.VideoSourceContext video;
        final FitMode fit;
        final boolean adaptive;

        public VideoContext(FrameContext frame) {
            super(frame);
            adaptive = mAdaptive.get(frame);
            /* Режим адаптивности передаётся свойству источника до создания контекста источника. */
            mVideo.setAdaptive(adaptive);
            fit = mFit.get(frame);
            border = mBorder.createContext(frame);
            video = mVideo.createContext(frame);
        }
    }

    @Override
    /* Звук: движок спрашивает голос на каждом такте; null — без звука. */
    public IndicatorContext.Voice resolveVoice(TickContext tick) {
        if (!mAudioEnabled.get(tick)) {
            return null;
        }
        mVideo.setAdaptive(mAdaptive.get(tick));
        long id = mVideo.createContext(tick).sourceId;
        return (id == 0) ? null : new IndicatorContext.Voice(id, mVolume.get(tick) / 100.0);
    }

    @Override
    /* Контекст создаётся из FrameContext текущего кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new VideoContext(frame);
    }
}
```

## Назначение

`VideoIndicator` — видео-оверлей («картинка в картинке»): показывает кадры одного из видеоисточников проекта внутри слоя, при необходимости в рамке со скруглёнными углами, и воспроизводит звук этого источника. Размещение по умолчанию — правый нижний угол, 480×270 с отступом 50 справа и снизу.

## Как работает

**Данные.** Источник задаётся `VideoSourceProperty` и хранится только в состоянии проекта (в шаблон не попадает). Для кадра движок собирает `VideoContext`; из него берутся `sourceId`, размер видео (`videoSize()`) и кадры (`frameAt`, `frameAtBestEffort`). Время проекта `ctx.player.time` переводится во внутреннее время файла через `convertToRawTime`. В предпросмотре (`ctx.player.isPreview`) оно дополнительно зажимается `clampRawToRange` в границы видео, а кадр берётся через `frameAtBestEffort` — ближайший доступный кадр без ожидания декодера. При экспорте используется `frameAt` без зажима: точный кадр по времени.

**Настройки.** Шесть свойств в порядке `defineProperties()`:

- `videoSource` (`VideoSourceProperty`) — выбор видеоисточника.
- `adaptive` (`BooleanProperty`, `false`) — при `true` источник каждый кадр подбирается автоматически: из видеоисточников проекта выбирается тот, чей интервал содержит текущее время, а при нескольких — начавшийся позже. Если подходящего нет, индикатор ничего не рисует. Флаг передаётся свойству вызовом `mVideo.setAdaptive(...)` и в `VideoContext`, и в `resolveVoice`.
- `fit` (`FitModeProperty`, `COVER`) — режим вписывания: `COVER`, `CONTAIN`, `FILL`, `NONE`; геометрию считает `FitGeometry.fit`.
- `border` (`BorderProperty`) — рамка; в группе `PropertyGroup.APPEARANCE`.
- `audioEnabled` (`BooleanProperty`, `true`) и `volume` (`IntegerSliderProperty`, 0..100, `100`) — группа `PropertyGroup.AUDIO`.

Два скина («framed» и «rounded») переопределяют только цвет, толщину и радиус рамки; текстовых шаблонов у индикатора нет.

**Звук.** Метод `resolveVoice(TickContext)` возвращает `IndicatorContext.Voice(sourceId, volume / 100.0)` либо `null`: если `audioEnabled` выключен или источник не определён (`sourceId == 0`). Микширование и воспроизведение выполняет движок; индикатор лишь объявляет, какой источник и с какой громкостью должен звучать. Это единственный способ управлять звуком: флаг звука и громкость самого `VideoSourceProperty` помечены устаревшими и движком не читаются.

**Рисование.**

1. Если режим адаптивный и источник не найден — выход.
2. Толщина и радиус рамки умножаются на `ctx.scale`; внутренняя область — слой минус толщина рамки.
3. `FitGeometry.fit` вычисляет положение и размер кадра по размеру видео (если метаданных нет, размер берётся равным внутренней области).
4. Запрашивается кадр нужного размера; `null` — выход без рисования.
5. Включаются сглаживание и билинейная интерполяция; ставится область отсечения (со скруглением при радиусе > 0), в неё рисуется кадр, затем область восстанавливается.
6. При толщине рамки > 0 поверх рисуется контур (прямоугольник или со скруглением) цветом рамки.

## Особенности и ограничения

- В шаблоне источник не хранится: после применения шаблона источник выбирается заново (или подбирается в адаптивном режиме).
- `style` и `dashPattern` рамки доступны в настройках, но при рисовании не используются: контур всегда сплошной.
- При режиме `NONE` кадр запрашивается в собственном размере и центрируется; часть кадра, выходящая за слой, отсекается.
- В предпросмотре кадр может немного отставать от запрошенного времени (best-effort); при экспорте кадр точный.
- Вне интервала видео при экспорте время не зажимается: поведение определяет источник кадров.
- Индикатор не использует сенсоры и данные датчиков.
- Описание формата сохранения — [VideoIndicator JSON](RU-VideoIndicator-JSON); пользовательские страницы — [Видео](RU-User-VideoIndicator) и [Видео JSON](RU-User-JSON-VideoIndicator).
