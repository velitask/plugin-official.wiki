# TimeTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-VelitaskPlagin) | [Следующий](RU-DistanceTextIndicator) | [English](TimeTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [TimeTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/TimeTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.StringProperty;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import com.velitask.sdk.properties.TimeZoneProperty;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.TextStyle;
import java.util.Locale;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/*
 * Текстовый индикатор времени: показывает текущее время плеера в выбранной зоне,
 * плюс прошедшее с начала проекта и оставшееся до конца. Формат настраивается
 * DateTimeFormatter-паттерном; шаблон комбинирует переменные.
 */
public class TimeTextIndicator extends Indicator {

    /* Стабильное техническое имя индикатора. */
    public static final String NAME = "timeText";

    /* Базовый ключ локализации для этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Шрифт + цвет основного текста. */
    private final FontColorProperty mFont = new FontColorProperty();

    /* Выравнивание готовой строки внутри слоя. */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Часовой пояс отображения; UTC из плеера → выбранная пользователем зона. */
    private final TimeZoneProperty mTimeZone = new TimeZoneProperty();

    /* Pattern для текущего времени, например "yyyy-MM-dd HH:mm:ss". */
    private final StringProperty mTimeFormat = new StringProperty(
            localized(KEY + ".timeFormat.default"),
            "timeFormat",
            localized(KEY + ".timeFormat.title")
    );

    /* Pattern для длительности (passed/left), например "HH:mm:ss". */
    private final StringProperty mDurationFormat = new StringProperty(
            localized(KEY + ".durationFormat.default"),
            "durationFormat",
            localized(KEY + ".durationFormat.title")
    );

    /* Шаблон строки: переменные curr / tzid / passed / left. */
    private final TimeTextTemplateProperty mTemplate = new TimeTextTemplateProperty();

    private TextTemplateProperty getTemplate() {
        return mTemplate;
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

    /*
     * Стартовый макет: индикатор появляется сверху-слева, отступ справа 300 / снизу 100,
     * базовый размер 600 x 300.
     */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, 300d, 100d, null);
        maket.setLayerSize(600d, 300d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mFont, mTextAlign,
            mTimeZone, mTimeFormat, mDurationFormat,
            getTemplate()
        };
    }

    /*
     * Группировка свойств в UI: выравнивание, зона и оба формата идут в APPEARANCE.
     * Шрифт+цвет и шаблон используют свои стандартные группы.
     */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mTimeZone, PropertyGroup.APPEARANCE);
        config.set(mTimeFormat, PropertyGroup.APPEARANCE);
        config.set(mDurationFormat, PropertyGroup.APPEARANCE);
    }

    /*
     * Два встроенных скина:
     *   compact — короткий шаблон без подписей;
     *   withZone — расширенный, добавляет название часового пояса.
     */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("compact", localized(KEY + ".skin.compact"))
            .set(mTemplate.skinCompact())
            .build(),
            IndicatorSkin.builder("withZone", localized(KEY + ".skin.withZone"))
            .set(mTemplate.skinWithZone())
            .build()
        };
    }

    /*
     * Render: вычисляет текущее время, прошедшее, оставшееся; форматирует через
     * DateTimeFormatter; собирает строку через template; рисует с antialiasing.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        TimeTextContext ctx = (TimeTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Время плеера и границы периода — все в UTC миллисекундах. */
        long time = ctx.player.time;
        long passed = time - ctx.player.period.start;
        long left = ctx.player.period.end - time;

        /*
         * Часовой пояс из настроек + парсеры обоих pattern.
         * parseFormatter молча падает на fallback при невалидном вводе.
         */
        ZoneId zone = ctx.timeZone.zoneId;
        DateTimeFormatter timeFmt = parseFormatter(ctx.timeFormat.value, "yyyy-MM-dd HH:mm:ss");
        DateTimeFormatter durFmt = parseFormatter(ctx.durationFormat.value, "HH:mm:ss");

        /* Форматируем три значения и человекочитаемое имя зоны. */
        String currStr = timeFmt.format(
                LocalDateTime.ofInstant(Instant.ofEpochMilli(time), zone)
        );
        String tzidStr = zone.getDisplayName(TextStyle.FULL, Locale.getDefault());
        String passedStr = formatDuration(passed, durFmt);
        String leftStr = formatDuration(left, durFmt);

        /* Шаблон собирает финальную строку из четырёх переменных. */
        String text = ctx.template.makeText(currStr, tzidStr, passedStr, leftStr);

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        /* Шрифт со scale, цвет из FontColorContext, отрисовка через TextAlign. */
        Font font = ctx.text.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.text.color.value);

        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /*
     * Длительность форматируется как UTC-LocalDateTime от 0:
     * pattern "HH:mm:ss" даёт "00:01:23" для 83000 ms.
     * Math.max(0, ...) защищает от отрицательных значений.
     */
    private static String formatDuration(long durationMs, DateTimeFormatter fmt) {
        LocalDateTime dt = LocalDateTime.ofInstant(
                Instant.ofEpochMilli(Math.max(0, durationMs)),
                ZoneId.of("UTC"));
        return fmt.format(dt);
    }

    /* Безопасный парсер pattern: при IllegalArgumentException возвращает fallback. */
    private static DateTimeFormatter parseFormatter(String pattern, String fallback) {
        try {
            return DateTimeFormatter.ofPattern(pattern);
        } catch (Exception ex) {
            return DateTimeFormatter.ofPattern(fallback);
        }
    }

    /*
     * Шаблон с переменными curr / tzid / passed / left.
     * Два skin'а: compact (минимум полей), withZone (с названием зоны).
     */
    static class TimeTextTemplateProperty extends TextTemplateProperty {

        private static final String KEY_PROPERTY = KEY + "." + NAME;
        private static final String KEY_PROPERTY_TEMPLATE = KEY_PROPERTY + ".template";
        private static final String KEY_PROPERTY_VAR = KEY_PROPERTY + ".var";

        @Override
        protected String defineTemplate() {
            return localized(KEY_PROPERTY_TEMPLATE + ".default");
        }

        @Override
        protected Var[] defineVars() {
            return new Var[]{
                new Var("curr", "%s", localized(KEY_PROPERTY_VAR + ".curr")),
                new Var("tzid", "%s", localized(KEY_PROPERTY_VAR + ".tzid")),
                new Var("passed", "%s", localized(KEY_PROPERTY_VAR + ".passed")),
                new Var("left", "%s", localized(KEY_PROPERTY_VAR + ".left"))
            };
        }

        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }

        public IndicatorSkinTransfer skinWithZone() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".withZone"));
        }
    }

    /*
     * Runtime-контекст с снимками всех свойств для текущего кадра.
     * Render использует context, не читает property напрямую — обеспечивает
     * консистентность кадра при параллельных правках.
     */
    public class TimeTextContext extends IndicatorContext {

        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;
        public final TimeZoneProperty.TimeZoneContext timeZone;
        public final StringProperty.StringContext timeFormat;
        public final StringProperty.StringContext durationFormat;

        public TimeTextContext(Player player, Canvas canvas) {
            super(player, canvas);
            text = mFont.createContext();
            textAlign = mTextAlign.createContext();
            template = getTemplate().createContext();
            timeZone = mTimeZone.createContext();
            timeFormat = mTimeFormat.createContext();
            durationFormat = mDurationFormat.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new TimeTextContext(player, canvas);
    }
}
```

## Назначение

`TimeTextIndicator` — текстовый индикатор времени. Показывает текущее время плеера в выбранной пользователем timezone, плюс прошедшее с начала проекта и оставшееся до конца. Форматы времени и длительности настраиваются через `DateTimeFormatter`-паттерны; шаблон позволяет смешивать в произвольной композиции четыре переменные (`curr`, `tzid`, `passed`, `left`).

## Как работает

**Данные.** Сенсор не используется — все три величины берутся из [`IndicatorContext`][javadoc-IndicatorContext]: `ctx.player.time` (UTC ms) для текущего, `time - period.start` для прошедшего, `period.end - time` для оставшегося. Имя timezone — стандартный JDK `ZoneId.getDisplayName`.

**Настройки.** Шесть свойств: [`FontColorProperty`][javadoc-FontColorProperty] (шрифт+цвет), [`TextAlignProperty`][javadoc-TextAlignProperty] (выравнивание), [`TimeZoneProperty`][javadoc-TimeZoneProperty] (timezone отображения), два [`StringProperty`][javadoc-StringProperty] с `DateTimeFormatter`-pattern (отдельно для текущего времени и для длительности), [`TextTemplateProperty`][javadoc-TextTemplateProperty] с переменными `curr / tzid / passed / left` и двумя скинами (`compact`, `withZone`).

**Рисование.** Текущее время форматируется как `LocalDateTime` в timezone пользователя; passed/left — через `formatDuration`, которая интерпретирует millis как UTC-based `LocalDateTime` от 0 (паттерн `HH:mm:ss` даёт `00:01:23` для 83000 ms). Все четыре строки подставляются в шаблон, итог рисуется через `TextAlign.drawText` с antialiasing.

## Особенности и ограничения

- **Невалидный pattern не валит индикатор.** `parseFormatter` молча падает на fallback (`yyyy-MM-dd HH:mm:ss` для времени, `HH:mm:ss` для длительности) — пользователь видит «неправильный, но рабочий» формат вместо пустого слоя.
- **Длительности > 24ч рендерятся неверно** при паттерне `HH:mm:ss` — день обрезается. Для длинных проектов нужен явный numeric pattern.
- **Отрицательные длительности зажимаются в 0** через `Math.max(0, ...)` — например, когда `time` за пределами `period`.
- Сенсорные источники не используются — индикатор не привязан к конкретному source, работает в любом проекте.

[javadoc-IndicatorContext]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/IndicatorContext.html
[javadoc-FontColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/FontColorProperty.html
[javadoc-TextAlignProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/TextAlignProperty.html
[javadoc-TimeZoneProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/TimeZoneProperty.html
[javadoc-StringProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/StringProperty.html
[javadoc-TextTemplateProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/TextTemplateProperty.html





