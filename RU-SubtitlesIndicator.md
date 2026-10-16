# SubtitlesIndicator

[Вверх](RU-Code) | [Предыдущий](RU-TimeTextIndicator) | [Следующий](RU-TextIndicator) | [English](SubtitlesIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SubtitlesIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SubtitlesIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.data.SubtitleSensorAtom;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.EnumArrayProperty;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.SubtitleSensorProperty;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TransparentColorProperty;
import java.awt.Color;
import java.awt.Font;
import java.awt.FontMetrics;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

public class SubtitlesIndicator extends Indicator {

    /* Имя индикатора; полное имя слоя в JSON: com.velitask.plagin.official.subtitles. */
    public static final String NAME = "subtitles";

    /* Префикс ключей локализации индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Сенсор субтитров (дорожка SRT/VTT/ASS из источника). */
    private final SubtitleSensorProperty mSensor = new SubtitleSensorProperty();

    /* Метод отображения: блок, по словам, по символам, караоке. */
    private final DisplayModeProperty mMode = new DisplayModeProperty();

    /* Шрифт и цвет основного текста; размер по умолчанию 48. */
    private final FontColorProperty mFont
            = new FontColorProperty("font", localized(KEY + ".font.title"), 48);

    /* Цвет подсветки для режима «Караоке»: F5C242. */
    private final ColorProperty mHighlight
            = new ColorProperty(new Color(0xF5, 0xC2, 0x42), "highlight", localized(KEY + ".highlight.title"));

    /* Подложка: цвет (чёрный) и прозрачность 0..100 (по умолчанию 45). */
    private final TransparentColorProperty mBackground
            = new TransparentColorProperty("bg", localized(KEY + ".bg.title"), Color.BLACK, 45);

    /* Выравнивание текста в слое: по умолчанию снизу по центру. */
    private final TextAlignProperty mTextAlign = new TextAlignProperty(TextAlignProperty.TextAlign.BOTTOM_CENTER);

    /* Детальность: «Компактно» сводит перенос строк к пробелам. */
    private final DetailLevelProperty mDetail = new DetailLevelProperty();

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
    /* Макет по умолчанию: снизу по центру, слой 1400 x 200. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.CENTER);
        maket.setLayerMargin(null, null, 80d, null);
        maket.setLayerSize(1400d, 200d);
    }

    @Override
    /* Порядок свойств определяет порядок в панели и в JSON. */
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mSensor,
            mMode,
            mFont,
            mHighlight,
            mBackground,
            mTextAlign,
            mDetail
        };
    }

    @Override
    /* Отрисовка одного кадра. */
    public void render(IndicatorContext indicatorContext) {
        SubtitlesContext ctx = (SubtitlesContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Нет данных или пустой текст — ничего не рисуем. */
        SubtitleSensorAtom atom = ctx.sensor.queryAtom();
        if (atom == null || atom.text == null || atom.text.isEmpty()) {
            return;
        }

        DisplayMode mode = ctx.mode.value;
        DetailLevel detail = ctx.detail.value;

        /* В компактном режиме переносы строк заменяются пробелами. */
        String base = atom.text;
        if (detail == DetailLevel.COMPACT) {
            base = base.replace('\n', ' ').trim();
        }

        /* Сколько символов (code point) уже должно быть показано в текущей реплике. */
        int revealCp = revealCodePoints(atom);

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);

        Font font = ctx.font.toFont(ctx.scale);
        g.setFont(font);

        Color baseColor = ctx.font.color.value;
        Color highlightColor = ctx.highlight.value;

        /* Текст, который виден на этом кадре, зависит от метода отображения. */
        String shown = switch (mode) {
            case BLOCK ->
                base;
            case REVEAL_CHARS ->
                cutByCodePoints(base, revealCp);
            case REVEAL_WORDS ->
                revealByWords(base, revealCp);
            case KARAOKE ->
                base;
        };
        if (shown.isEmpty()) {
            return;
        }

        /* Текст рисуется построчно. */
        String[] lines = shown.split("\n", -1);

        /* Сначала подложка, затем текст. */
        drawBackground(g, ctx, lines, font);

        if (mode == DisplayMode.KARAOKE) {
            drawKaraoke(g, ctx, lines, revealCp, baseColor, highlightColor, font);
        } else {
            drawBlock(g, ctx, lines, baseColor, font);
        }
    }

    /* Доля реплики, прошедшая к текущему времени, в символах. */
    private int revealCodePoints(SubtitleSensorAtom atom) {
        long span = atom.cueEndRaw - atom.cueStartRaw;
        double p = span <= 0 ? 1.0 : (double) (atom.timeRaw - atom.cueStartRaw) / span;
        p = Math.max(0.0, Math.min(1.0, p));
        return (int) Math.round(atom.charLength * p);
    }

    /* Обрезка строки по числу символов (с учётом суррогатных пар). */
    private static String cutByCodePoints(String s, int cpCount) {
        if (cpCount <= 0) {
            return "";
        }
        int total = s.codePointCount(0, s.length());
        if (cpCount >= total) {
            return s;
        }
        return s.substring(0, s.offsetByCodePoints(0, cpCount));
    }

    /* Показ по словам: незавершённое слово не показывается. */
    private static String revealByWords(String s, int cpCount) {
        String cut = cutByCodePoints(s, cpCount);
        if (cut.length() == s.length() || cut.isEmpty()) {
            return cut;
        }
        char next = s.charAt(cut.length());
        if (Character.isWhitespace(next)) {
            return cut;
        }
        int lastWs = -1;
        for (int i = cut.length() - 1; i >= 0; i--) {
            if (Character.isWhitespace(cut.charAt(i))) {
                lastWs = i;
                break;
            }
        }
        return lastWs < 0 ? "" : cut.substring(0, lastWs);
    }

    /* Скруглённая подложка по размеру текстового блока. */
    private void drawBackground(Graphics2D g, SubtitlesContext ctx, String[] lines, Font font) {
        if (ctx.background.alpha <= 0f) {
            return;
        }
        FontMetrics fm = g.getFontMetrics(font);
        int lineH = fm.getHeight();
        int blockH = lineH * lines.length;
        int maxW = 0;
        for (String line : lines) {
            maxW = Math.max(maxW, fm.stringWidth(line));
        }
        int pad = Math.round(fm.getAscent() * 0.4f);
        int boxW = Math.min(ctx.width, maxW + pad * 2);
        int boxH = Math.min(ctx.height, blockH + pad * 2);
        int x = anchorX(ctx.textAlign.value, ctx.width, boxW);
        int y = anchorY(ctx.textAlign.value, ctx.height, boxH);

        Color base = ctx.background.color;
        Color fill = new Color(base.getRed(), base.getGreen(), base.getBlue(),
                Math.round(ctx.background.alpha * 255));
        g.setColor(fill);
        g.fillRoundRect(x, y, boxW, boxH, pad, pad);
    }

    /* Простой вывод строк в выбранном выравнивании. */
    private void drawBlock(Graphics2D g, SubtitlesContext ctx, String[] lines, Color color, Font font) {
        FontMetrics fm = g.getFontMetrics(font);
        int lineH = fm.getHeight();
        int blockH = lineH * lines.length;
        int topY = anchorY(ctx.textAlign.value, ctx.height, blockH);
        g.setColor(color);
        for (int i = 0; i < lines.length; i++) {
            String line = lines[i];
            int lineW = fm.stringWidth(line);
            int x = anchorX(ctx.textAlign.value, ctx.width, lineW);
            int y = topY + i * lineH + fm.getAscent();
            g.drawString(line, x, y);
        }
    }

    /* Вывод с подсветкой уже «спетой» части цветом подсветки. */
    private void drawKaraoke(Graphics2D g, SubtitlesContext ctx, String[] lines,
            int revealCp, Color baseColor, Color highlightColor, Font font) {
        FontMetrics fm = g.getFontMetrics(font);
        int lineH = fm.getHeight();
        int blockH = lineH * lines.length;
        int topY = anchorY(ctx.textAlign.value, ctx.height, blockH);

        int consumedCp = 0;
        for (int i = 0; i < lines.length; i++) {
            String line = lines[i];
            int lineW = fm.stringWidth(line);
            int x = anchorX(ctx.textAlign.value, ctx.width, lineW);
            int y = topY + i * lineH + fm.getAscent();

            int lineCp = line.isEmpty() ? 0 : line.codePointCount(0, line.length());
            int revealInLine = Math.max(0, Math.min(lineCp, revealCp - consumedCp));

            if (revealInLine <= 0) {
                g.setColor(baseColor);
                g.drawString(line, x, y);
            } else if (revealInLine >= lineCp) {
                g.setColor(highlightColor);
                g.drawString(line, x, y);
            } else {
                int splitIdx = line.offsetByCodePoints(0, revealInLine);
                String revealed = line.substring(0, splitIdx);
                String rest = line.substring(splitIdx);
                g.setColor(highlightColor);
                g.drawString(revealed, x, y);
                g.setColor(baseColor);
                g.drawString(rest, x + fm.stringWidth(revealed), y);
            }

            consumedCp += lineCp + 1;
        }
    }

    /* Горизонтальная привязка по выравниванию. */
    private static int anchorX(TextAlignProperty.TextAlign align, int width, int contentW) {
        return switch (align) {
            case TOP_LEFT, CENTER_LEFT, BOTTOM_LEFT ->
                0;
            case TOP_CENTER, CENTER, BOTTOM_CENTER ->
                (width - contentW) / 2;
            case TOP_RIGHT, CENTER_RIGHT, BOTTOM_RIGHT ->
                width - contentW;
        };
    }

    /* Вертикальная привязка по выравниванию. */
    private static int anchorY(TextAlignProperty.TextAlign align, int height, int contentH) {
        return switch (align) {
            case TOP_LEFT, TOP_CENTER, TOP_RIGHT ->
                0;
            case CENTER_LEFT, CENTER, CENTER_RIGHT ->
                (height - contentH) / 2;
            case BOTTOM_LEFT, BOTTOM_CENTER, BOTTOM_RIGHT ->
                height - contentH;
        };
    }

    /* Методы отображения (порядок определяет индекс в JSON). */
    public enum DisplayMode {
        BLOCK,
        REVEAL_WORDS,
        REVEAL_CHARS,
        KARAOKE
    }

    /* Уровни детальности (порядок определяет индекс в JSON). */
    public enum DetailLevel {
        COMPACT,
        STANDARD,
        FULL
    }

    /* Перечисляемое свойство «Метод отображения» (по умолчанию «Весь блок»). */
    public static class DisplayModeProperty extends EnumArrayProperty<DisplayMode> {

        private static final String KEY_MODE = KEY + ".mode";

        public DisplayModeProperty() {
            super(DisplayMode.class);
        }

        @Override
        public String getName() {
            return "mode";
        }

        @Override
        public String getTitle() {
            return localized(KEY_MODE + ".title");
        }

        @Override
        protected String[] defineTitles() {
            DisplayMode[] vs = DisplayMode.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = switch (vs[i]) {
                    case BLOCK ->
                        localized(KEY_MODE + ".block");
                    case REVEAL_WORDS ->
                        localized(KEY_MODE + ".revealWords");
                    case REVEAL_CHARS ->
                        localized(KEY_MODE + ".revealChars");
                    case KARAOKE ->
                        localized(KEY_MODE + ".karaoke");
                };
            }
            return t;
        }
    }

    /* Перечисляемое свойство «Детальность» (по умолчанию «Стандартно»). */
    public static class DetailLevelProperty extends EnumArrayProperty<DetailLevel> {

        private static final String KEY_DETAIL = KEY + ".detail";

        public DetailLevelProperty() {
            super(DetailLevel.class);
            set(DetailLevel.STANDARD);
        }

        @Override
        public String getName() {
            return "detail";
        }

        @Override
        public String getTitle() {
            return localized(KEY_DETAIL + ".title");
        }

        @Override
        protected String[] defineTitles() {
            DetailLevel[] vs = DetailLevel.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = switch (vs[i]) {
                    case COMPACT ->
                        localized(KEY_DETAIL + ".compact");
                    case STANDARD ->
                        localized(KEY_DETAIL + ".standard");
                    case FULL ->
                        localized(KEY_DETAIL + ".full");
                };
            }
            return t;
        }
    }

    /* Снимок значений свойств для одного кадра. */
    public class SubtitlesContext extends IndicatorContext {

        public final SubtitleSensorProperty.SensorContext sensor;
        public final DisplayModeProperty.ArrayContext mode;
        public final FontColorProperty.FontColorContext font;
        public final ColorProperty.ColorContext highlight;
        public final TransparentColorProperty.TransparentColorContext background;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final DetailLevelProperty.ArrayContext detail;

        public SubtitlesContext(FrameContext frame) {
            super(frame);
            sensor = mSensor.createContext(frame);
            mode = mMode.createContext(frame);
            font = mFont.createContext(frame);
            highlight = mHighlight.createContext(frame);
            background = mBackground.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            detail = mDetail.createContext(frame);
        }
    }

    @Override
    /* Создание контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new SubtitlesContext(frame);
    }
}
```

## Назначение

`SubtitlesIndicator` рисует текущую реплику субтитров (SRT, VTT, ASS) поверх видео. Реплика может появляться целиком, по словам, по символам либо в режиме «караоке» с подсветкой уже произнесённой части. Под текстом может быть полупрозрачная подложка.

## Как работает

**Данные.** Через `SubtitleSensorProperty` (сенсор `SensorType.SUBTITLE`, таблица `sensors_subtitle_data`) запрашивается `SubtitleSensorAtom` на текущий момент. Используются поля `text` (текст реплики), `charLength` (длина в символах), `cueStartRaw` и `cueEndRaw` (границы реплики) и `timeRaw` (текущее время). Доля прошедшей реплики `p = (timeRaw - cueStartRaw) / (cueEndRaw - cueStartRaw)` зажимается в диапазон 0..1 (при нулевой или отрицательной длине реплики `p = 1`); число показанных символов `revealCp = round(charLength × p)`. Если атома нет или `text` пуст, индикатор ничего не рисует.

**Настройки.** Семь свойств в порядке `defineProperties()`:

- `Subtitle` — `SubtitleSensorProperty`;
- `mode` — `DisplayModeProperty` (`EnumArrayProperty<DisplayMode>`: `BLOCK`, `REVEAL_WORDS`, `REVEAL_CHARS`, `KARAOKE`; по умолчанию `BLOCK`);
- `font` — `FontColorProperty` с размером 48;
- `highlight` — `ColorProperty`, цвет подсветки `F5C242`;
- `bg` — `TransparentColorProperty`: цвет чёрный, прозрачность 45 (по шкале 0..100);
- `textAlign` — `TextAlignProperty`, по умолчанию `BOTTOM_CENTER`;
- `detail` — `DetailLevelProperty` (`EnumArrayProperty<DetailLevel>`: `COMPACT`, `STANDARD`, `FULL`; по умолчанию `STANDARD`).

Группы отображения через `configureDisplay` не заданы, скинов нет.

**Рисование.** Порядок такой: выбор текста по режиму → разбиение на строки → подложка (`drawBackground`, только если альфа подложки больше нуля) → текст. `BLOCK` и `KARAOKE` берут полный текст; `REVEAL_CHARS` обрезает его до `revealCp` символов (`cutByCodePoints`); `REVEAL_WORDS` делает то же, но незавершённое слово не показывает (`revealByWords`). В `KARAOKE` (`drawKaraoke`) каждая строка рисуется двумя цветами: уже «пройденная» часть цветом `highlight`, остальное — основным цветом шрифта; счётчик символов продолжается через перенос строки (каждый перенос считается за один символ). В остальных режимах (`drawBlock`) строки выводятся основным цветом. Координаты строк считают `anchorX` и `anchorY` по выбранному выравниванию.

Подложка — скруглённый прямоугольник по размеру текстового блока плюс поля `pad = 0.4 × ascent`, но не больше размера слоя; цвет и прозрачность: `alpha = (100 − transparency) / 100`.

## Особенности и ограничения

- **Свойство `detail` влияет только на `COMPACT`.** В этом режиме переводы строк в реплике заменяются пробелами и концы обрезаются. Для `STANDARD` и `FULL` код различий не делает.
- **Подложка считается по уже «открытому» тексту.** В режимах по словам и символам размер подложки растёт вместе с текстом.
- **Без реплики в данный момент** индикатор не рисует ничего, подложки тоже нет.
- **Размер шрифта не подгоняется**: длинная реплика, не помещающаяся в слой, обрезается границами слоя.
- **Караоке считает по символам, а не по словам**, поэтому подсветка идёт плавно по всей строке.
- Для режима `REVEAL_WORDS` при начале реплики (первое слово ещё не закончено) выводится пустая строка — индикатор не рисует ничего до конца первого слова.
