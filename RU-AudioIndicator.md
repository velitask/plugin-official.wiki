# AudioIndicator

[Вверх](RU-Code) | [Предыдущий](RU-VideoIndicator) | [Следующий](RU-ImageIndicator) | [English](AudioIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [AudioIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/AudioIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.TickContext;
import com.velitask.sdk.properties.AudioSourceProperty;
import com.velitask.sdk.properties.BooleanProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerSliderProperty;
import com.velitask.sdk.properties.PropertyGroup;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Аудио-индикатор: бегущая осциллограмма аудиоисточника вокруг текущего момента и звук этого источника. */
public class AudioIndicator extends Indicator {

    /* Стабильное имя индикатора. */
    public static final String NAME = "audio";

    /* Префикс ключей локализации индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Фиксированная палитра: фон, проигранная часть (пик и RMS), будущая часть (пик и RMS), линия текущего момента. */
    private static final Color BG = new Color(0x1E2024);
    private static final Color PK_PLAY = new Color(0x3E9E86);
    private static final Color RMS_PLAY = new Color(0x6FE0C2);
    private static final Color PK_FUT = new Color(0x37514B);
    private static final Color RMS_FUT = new Color(0x4E6E66);
    private static final Color HEAD = new Color(0xFFD166);

    /* Выбранный аудиоисточник; в шаблоне не сохраняется. */
    private final AudioSourceProperty mAudio = new AudioSourceProperty();

    /* Ширина окна осциллограммы в секундах: 2..60, по умолчанию 10. */
    private final IntegerSliderProperty mWindowSeconds
            = new IntegerSliderProperty(10, "windowSeconds", localized(KEY + ".windowSeconds.title")) {
        {
            setRange(2, 60);
        }
    };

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

    public AudioSourceProperty getAudio() {
        return mAudio;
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
    /* Размещение по умолчанию: левый нижний угол, отступ 50 справа и снизу, размер 480x120. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, null, 50d, 50d);
        maket.setLayerSize(480d, 120d);
    }

    @Override
    /* Порядок свойств = порядок в JSON и в панели настроек. */
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mAudio, mWindowSeconds, mAudioEnabled, mVolume
        };
    }

    @Override
    /* Окно — в группе «Внешний вид», звук и громкость — в группе «Звук». */
    public void configureDisplay(DisplayConfig config) {
        config.set(mWindowSeconds, PropertyGroup.APPEARANCE);
        config.set(mAudioEnabled, PropertyGroup.AUDIO);
        config.set(mVolume, PropertyGroup.AUDIO);
    }

    @Override
    /* Рисование: окно времени вокруг текущего момента, огибающая громкости столбиками, линия текущего момента. */
    public void render(IndicatorContext indicatorContext) {
        AudioContext ctx = (AudioContext) indicatorContext;
        /* Источник не выбран — ничего не рисуем. */
        if (ctx.audio.sourceId == 0) {
            return;
        }
        Graphics2D g = ctx.graphics;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        int width = Math.max(1, ctx.width);
        int height = Math.max(1, ctx.height);

        /* Границы источника во внутреннем времени и его полная длительность. */
        long startRaw = ctx.audio.clampRawToRange(Long.MIN_VALUE);
        long endRaw = ctx.audio.clampRawToRange(Long.MAX_VALUE) + 1;
        long total = Math.max(1, endRaw - startRaw);

        /* Окно не может быть длиннее самого источника. */
        long windowMs = Math.min((long) ctx.windowSeconds * 1000L, total);
        if (windowMs <= 0) {
            return;
        }

        /* Текущий момент по центру окна; у краёв источника окно сдвигается, и линия смещается от центра. */
        long rawCenter = ctx.audio.clampRawToRange(ctx.audio.convertToRawTime(ctx.player.time));
        long t0 = rawCenter - windowMs / 2;
        if (t0 < startRaw) {
            t0 = startRaw;
        }
        if (t0 + windowMs > endRaw) {
            t0 = endRaw - windowMs;
        }
        long t1 = t0 + windowMs;

        /* Число столбиков: не меньше 32, примерно один на 4 пикселя ширины. */
        int buckets = Math.max(32, width / 4);
        /* wave[0] — пиковая огибающая, wave[1] — среднеквадратичная (RMS), значения 0..1. */
        float[][] wave = ctx.audio.windowWaveform(t0, t1, buckets);
        float[] peak = wave[0];
        float[] rms = wave[1];

        /* Заливка фона. */
        g.setColor(BG);
        g.fillRect(0, 0, width, height);

        int cy = height / 2;
        float half = height * 0.45f;
        int slot = Math.max(1, width / buckets);
        int barW = Math.max(1, slot - 1);
        /* Положение линии текущего момента в пикселях. */
        int playheadX = (int) ((rawCenter - t0) * width / windowMs);

        /* Слева от линии — «проигранная» палитра, справа — «будущая»; сначала широкий пик, поверх него узкий RMS. */
        for (int i = 0; i < buckets; i++) {
            int x = i * width / buckets;
            boolean played = x <= playheadX;
            int ph = Math.round(peak[i] * half);
            int rh = Math.round(rms[i] * half);
            g.setColor(played ? PK_PLAY : PK_FUT);
            g.fillRect(x, cy - ph, barW, Math.max(1, ph * 2));
            g.setColor(played ? RMS_PLAY : RMS_FUT);
            g.fillRect(x, cy - rh, barW, Math.max(1, rh * 2));
        }

        /* Линия текущего момента шириной 2 пикселя. */
        g.setColor(HEAD);
        g.fillRect(Math.min(width - 2, Math.max(0, playheadX)), 0, 2, height);
    }

    /* Снимок значений на кадр: аудиоисточник и ширина окна. */
    public class AudioContext extends IndicatorContext {

        public final AudioSourceProperty.AudioSourceContext audio;
        final int windowSeconds;

        public AudioContext(FrameContext frame) {
            super(frame);
            windowSeconds = mWindowSeconds.get(frame);
            audio = mAudio.createContext(frame);
        }
    }

    @Override
    /* Звук: движок спрашивает голос на каждом такте; null — без звука. */
    public IndicatorContext.Voice resolveVoice(TickContext tick) {
        if (!mAudioEnabled.get(tick)) {
            return null;
        }
        long id = mAudio.createContext(tick).sourceId;
        return (id == 0) ? null : new IndicatorContext.Voice(id, mVolume.get(tick) / 100.0);
    }

    @Override
    /* Контекст создаётся из FrameContext текущего кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new AudioContext(frame);
    }
}
```

## Назначение

`AudioIndicator` показывает бегущую осциллограмму выбранного аудиоисточника (песня, голос, любой звуковой файл проекта) и воспроизводит его звук. В центре окна — текущий момент воспроизведения; слева звук уже прозвучавший, справа — предстоящий. Размещение по умолчанию — левый нижний угол, 480×120 с отступом 50 справа и снизу.

## Как работает

**Данные.** `AudioSourceProperty` даёт `AudioSourceContext` с `sourceId`, `convertToRawTime`, `clampRawToRange` и `windowWaveform(t0, t1, buckets)`. Последний возвращает пару массивов `[peak, rms]` длиной `buckets` со значениями 0..1 — огибающую громкости за окно времени. Время проекта `ctx.player.time` переводится во внутреннее время источника и зажимается в его границы.

**Настройки.** Четыре свойства в порядке `defineProperties()`:

- `audioSource` (`AudioSourceProperty`) — выбор аудиоисточника.
- `windowSeconds` (`IntegerSliderProperty`, 2..60, `10`) — ширина окна в секундах; группа `PropertyGroup.APPEARANCE`.
- `audioEnabled` (`BooleanProperty`, `true`) и `volume` (`IntegerSliderProperty`, 0..100, `100`) — группа `PropertyGroup.AUDIO`.

В отличие от видео, у индикатора нет флага адаптивного источника, рамки и скинов. Цвета осциллограммы заданы константами класса и настройками не меняются.

**Звук.** `resolveVoice(TickContext)` возвращает `IndicatorContext.Voice(sourceId, volume / 100.0)` либо `null` (звук выключен или источник не выбран). Воспроизведение и микширование выполняет движок. Флаг звука и громкость самого `AudioSourceProperty` помечены устаревшими и движком не читаются.

**Рисование.**

1. Если источник не выбран (`sourceId == 0`) — выход.
2. Границы источника `startRaw..endRaw`; длина окна `windowMs = min(windowSeconds × 1000, длительность)`.
3. Центр окна — текущее время источника; начало окна `t0` сдвигается так, чтобы окно не выходило за границы источника.
4. Число столбиков `buckets = max(32, ширина / 4)`; запрашивается огибающая `windowWaveform(t0, t1, buckets)`.
5. Заливается фон; для каждого столбика рисуются широкий столбик пика и поверх него более узкий столбик RMS, симметрично относительно средней линии. Высота ограничена 45% высоты слоя в обе стороны.
6. Столбики левее линии текущего момента рисуются «проигранной» палитрой (светлее), правее — «будущей» (темнее).
7. Поверх рисуется вертикальная линия текущего момента шириной 2 пикселя.

## Особенности и ограничения

- В начале и конце источника окно упирается в границу, поэтому линия текущего момента уходит от центра к краю.
- Если источник короче окна, окно равно всему источнику.
- Размер столбика и толщина линии заданы в пикселях слоя и не зависят от масштаба (`ctx.scale` не используется).
- Минимальная высота столбика — 1 пиксель, даже в тишине.
- Источник в шаблоне не хранится; после применения шаблона его нужно выбрать заново.
- Описание формата сохранения — [AudioIndicator JSON](RU-AudioIndicator-JSON); пользовательские страницы — [Аудио](RU-User-AudioIndicator) и [Аудио JSON](RU-User-JSON-AudioIndicator).
