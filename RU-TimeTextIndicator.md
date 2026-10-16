# TimeTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-CadenceTextIndicator) | [Следующий](RU-SubtitlesIndicator) | [English](TimeTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [TimeTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/TimeTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.LongestDurationStrategy;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.SourceProperty;
import com.velitask.sdk.properties.StringProperty;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import com.velitask.sdk.properties.TimeZoneProperty;
import com.velitask.units.duration.Duration;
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

public class TimeTextIndicator extends Indicator {

    /* Имя индикатора; полное имя слоя в JSON: com.velitask.plagin.official.timeText. */
    public static final String NAME = "timeText";

    /* Префикс ключей локализации индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Опорный источник: по его началу и концу считаются {passed} и {left}. */
    /* Принимает только источники с положительной длительностью. */
    private final SourceProperty mReferenceSource = new SourceProperty(
            null,
            src -> src != null && src.getDuration() > 0L
    ) {
        @Override
        public String getName() {
            return "referenceSource";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".referenceSource.title");
        }
    };

    /* Шрифт и цвет текста. */
    private final FontColorProperty mFont = new FontColorProperty();

    /* Выравнивание текста внутри слоя (по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Часовой пояс для {curr}; по умолчанию системный. */
    private final TimeZoneProperty mTimeZone = new TimeZoneProperty();

    /* Формат даты и времени для {curr} (шаблон DateTimeFormatter). */
    private final StringProperty mTimeFormat = new StringProperty(
            localized(KEY + ".timeFormat.default"),
            "timeFormat",
            localized(KEY + ".timeFormat.title")
    );

    /* Формат длительности для {passed} и {left} (токены d, H, m, s). */
    private final StringProperty mDurationFormat = new StringProperty(
            localized(KEY + ".durationFormat.default"),
            "durationFormat",
            localized(KEY + ".durationFormat.title")
    );

    /* Шаблон текста с переменными curr, tzid, passed, left. */
    private final TimeTextTemplateProperty mTemplate = new TimeTextTemplateProperty();

    /* Если пользователь не выбрал источник, опорным становится источник с наибольшей длительностью. */
    public TimeTextIndicator() {
        mReferenceSource.setStrategy(new LongestDurationStrategy());
    }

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

    @Override
    /* Макет по умолчанию: слева сверху, слой 600 x 300. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, 300d, 100d, null);
        maket.setLayerSize(600d, 300d);
    }

    @Override
    /* Порядок свойств определяет порядок в панели и в JSON. */
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mReferenceSource,
            mFont, mTextAlign,
            mTimeZone, mTimeFormat, mDurationFormat,
            getTemplate()
        };
    }

    @Override
    /* Четыре свойства выводятся в группе «Внешний вид». */
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mTimeZone, PropertyGroup.APPEARANCE);
        config.set(mTimeFormat, PropertyGroup.APPEARANCE);
        config.set(mDurationFormat, PropertyGroup.APPEARANCE);
    }

    @Override
    /* Оба скина меняют только шаблон текста. */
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

    @Override
    /* Отрисовка одного кадра. */
    public void render(IndicatorContext indicatorContext) {
        TimeTextContext ctx = (TimeTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        long time = ctx.player.time;
        long periodStart;
        long periodEnd;
        /* Опорный источник выбран и имеет длительность: период берётся из него, иначе из периода проекта. */
        if (ctx.refSource.sourceId != 0L && ctx.refSource.duration > 0L) {
            periodStart = ctx.refSource.startTime;
            periodEnd = ctx.refSource.endTime;
        } else {
            periodStart = ctx.player.period.start;
            periodEnd = ctx.player.period.end;
        }
        /* passed — от начала периода, left — до его конца. */
        long passed = time - periodStart;
        long left = periodEnd - time;

        ZoneId zone = ctx.timeZone.zoneId;
        /* Неверный формат времени заменяется запасным. */
        DateTimeFormatter timeFmt = parseFormatter(ctx.timeFormat.value, "yyyy-MM-dd HH:mm:ss");

        String currStr = timeFmt.format(
                LocalDateTime.ofInstant(Instant.ofEpochMilli(time), zone)
        );
        /* Полное название зоны на языке системы. */
        String tzidStr = zone.getDisplayName(TextStyle.FULL, Locale.getDefault());
        /* Длительности форматирует Duration.format: отрицательные значения считаются нулём. */
        String passedStr = Duration.format(passed, ctx.durationFormat.value);
        String leftStr = Duration.format(left, ctx.durationFormat.value);

        /* Порядок значений соответствует порядку переменных в defineVars(). */
        String text = ctx.template.makeText(currStr, tzidStr, passedStr, leftStr);

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.text.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.text.color.value);

        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /* Разбор формата с запасным вариантом при ошибке. */
    private static DateTimeFormatter parseFormatter(String pattern, String fallback) {
        try {
            return DateTimeFormatter.ofPattern(pattern);
        } catch (Exception ex) {
            return DateTimeFormatter.ofPattern(fallback);
        }
    }

    /* Свойство «Шаблон текста» с четырьмя переменными. */
    static class TimeTextTemplateProperty extends TextTemplateProperty {

        private static final String KEY_PROPERTY = KEY + "." + NAME;
        private static final String KEY_PROPERTY_TEMPLATE = KEY_PROPERTY + ".template";
        private static final String KEY_PROPERTY_VAR = KEY_PROPERTY + ".var";

        @Override
        /* Шаблон по умолчанию — локализованная строка. */
        protected String defineTemplate() {
            return localized(KEY_PROPERTY_TEMPLATE + ".default");
        }

        @Override
        /* Все переменные — строки, формат «%s». */
        protected Var[] defineVars() {
            return new Var[]{
                new Var("curr", "%s", localized(KEY_PROPERTY_VAR + ".curr")),
                new Var("tzid", "%s", localized(KEY_PROPERTY_VAR + ".tzid")),
                new Var("passed", "%s", localized(KEY_PROPERTY_VAR + ".passed")),
                new Var("left", "%s", localized(KEY_PROPERTY_VAR + ".left"))
            };
        }

        /* Скин «Компактный» подставляет шаблон {curr}. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }

        /* Скин «С зоной» подставляет шаблон {curr} ({tzid}). */
        public IndicatorSkinTransfer skinWithZone() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".withZone"));
        }
    }

    /* Снимок значений свойств для одного кадра. */
    public class TimeTextContext extends IndicatorContext {

        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;
        public final TimeZoneProperty.TimeZoneContext timeZone;
        public final StringProperty.StringContext timeFormat;
        public final StringProperty.StringContext durationFormat;
        public final SourceProperty.SourceContext refSource;

        public TimeTextContext(FrameContext frame) {
            super(frame);
            text = mFont.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = getTemplate().createContext(frame);
            timeZone = mTimeZone.createContext(frame);
            timeFormat = mTimeFormat.createContext(frame);
            durationFormat = mDurationFormat.createContext(frame);
            refSource = mReferenceSource.createContext(frame);
        }
    }

    @Override
    /* Создание контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new TimeTextContext(frame);
    }
}
```

## Назначение

`TimeTextIndicator` выводит текстом текущее время кадра, название часового пояса и два интервала: сколько времени прошло от начала периода и сколько осталось до его конца. Период берётся либо из выбранного «опорного» источника, либо из периода всего проекта. Внешний вид текста задаётся шаблоном с переменными `{curr}`, `{tzid}`, `{passed}`, `{left}`.

## Как работает

**Данные.** Сенсоры не используются. Из контекста кадра берётся время плеера `ctx.player.time` (UTC, миллисекунды) и период `ctx.player.period`. Если опорный источник выбран (`ctx.refSource.sourceId != 0`) и его длительность больше нуля, то `periodStart` и `periodEnd` берутся из его `startTime` и `endTime`; иначе — из периода проекта. `passed = time - periodStart`, `left = periodEnd - time`. Время `{curr}` переводится в выбранный часовой пояс (`LocalDateTime.ofInstant`) и форматируется `DateTimeFormatter`; название зоны для `{tzid}` — `zone.getDisplayName(TextStyle.FULL, Locale.getDefault())`. Длительности `{passed}` и `{left}` форматирует `com.velitask.units.duration.Duration.format(ms, pattern)`, а не `DateTimeFormatter`: поддерживаются токены `d`, `H`, `m`, `s` (удвоенный токен добавляет ведущий нуль), литералы берутся в одинарные кавычки, отрицательные значения считаются нулём.

**Настройки.** Семь свойств в порядке `defineProperties()`:

- `referenceSource` — `SourceProperty` с фильтром «длительность больше нуля»; стратегия `LongestDurationStrategy` выбирает источник с наибольшей длительностью, если пользователь не указал другой;
- `font` — `FontColorProperty`;
- `textAlign` — `TextAlignProperty` (по умолчанию центр);
- `timeZone` — `TimeZoneProperty` (по умолчанию системный пояс);
- `timeFormat` — `StringProperty`, шаблон `DateTimeFormatter` (по умолчанию `dd.MM.yyyy HH:mm:ss`);
- `durationFormat` — `StringProperty`, шаблон `Duration.format` (по умолчанию `HH:mm:ss`);
- `textTemplate` — `TimeTextTemplateProperty` (`TextTemplateProperty` с четырьмя переменными).

Свойства `textAlign`, `timeZone`, `timeFormat`, `durationFormat` выведены в группу `PropertyGroup.APPEARANCE`. Два скина (`compact`, `withZone`) меняют только шаблон текста.

**Рисование.** Включается сглаживание, ставится шрифт и цвет из `ctx.text`, затем готовая строка выводится через `ctx.textAlign.drawText(g, text, ctx.width, ctx.height)`. Одна строка, без переносов.

## Особенности и ограничения

- **Опорный источник влияет только на `{passed}` и `{left}`.** Значение `{curr}` всегда берётся из времени плеера.
- **Если опорный источник не найден** (в проекте нет источников с положительной длительностью), используется период проекта. То же происходит, если у выбранного источника длительность равна нулю.
- **Часы в `Duration.format`.** Токен `H` отдаёт час внутри суток (0–23), а полные сутки выводит отдельный токен `d`. Комментарий в `Duration.format` обещает «полные часы, может быть ≥ 24», но код считает `hours = (total % 86400) / 3600`: чтобы увидеть «27:00:00», нужен шаблон с `d`, например `d 'д' HH:mm:ss`.
- **Неверный формат времени** (`timeFormat`) не вызывает ошибку: подставляется запасной `yyyy-MM-dd HH:mm:ss`. Формат длительности такой проверки не требует: незнакомые символы выводятся как есть.
- **Название зоны зависит от языка системы**, а не от языка интерфейса Velitask.
- **Скины** «Компактный» и «С зоной» заменяют шаблон текста целиком; форматы переменных остаются `%s`.
- Если шаблон не содержит переменной, её значение просто не выводится, но вычисляется.
