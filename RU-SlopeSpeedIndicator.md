# SlopeSpeedIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SpeedometerIndicator) | [Следующий](RU-SpeedChartIndicator) | [English](SlopeSpeedIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeSpeedIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SlopeSpeedIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.data.DistanceSensorAtom;
import com.velitask.sdk.data.SlopeSensorAtom;
import com.velitask.sdk.db.SensorDataManager;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DistanceSensorProperty;
import com.velitask.sdk.properties.FontProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.SlopeAtomProperty;
import com.velitask.sdk.properties.TextAlignProperty;
import java.awt.Color;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/*
 * Двухстрочный индикатор: верхняя строка — текущий уклон с типом-стрелкой
 * и процентом, нижняя — текущая скорость. Цвет уклона зависит от типа
 * (UP/DOWN/PLAIN). Использует и slope, и distance-сенсоры одновременно.
 */
public class SlopeSpeedIndicator extends Indicator {

    public static final String NAME = "slopeSpeed";

    private static final String KEY = _KEY + "." + NAME;

    /* Источник slope-данных (тип уклона + процент). */
    private final SlopeAtomProperty mSlope = new SlopeAtomProperty();

    /* Источник скорости (distance-сенсор, поле speed). */
    private final DistanceSensorProperty mDistance = new DistanceSensorProperty();

    {
        /*
         * Кастомный manager "slope" с фильтром group_id > 0 — нужны только
         * атомы, привязанные к slope-группам (плагин их размечает в
         * VelitaskPlagin.onSourceImported). Без группы строка уклона пустая.
         */
        mSlope.addManager(
                new SensorDataManager.Builder<>("slope", mSlope.getAtomClass())
                        .table(SlopeAtomProperty.TABLE_NAME)
                        .where("group_id > 0")
                        .byTime()
                        .build()
        );
    }

    /* Шрифт обеих строк, anonymous override для своего localization-key. */
    private final FontProperty mFont = new FontProperty() {
        @Override
        public String getName() {
            return "Font";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".font.title");
        }
    };

    /* Цвета для трёх типов уклона. */
    private static final String SLOPE_COLOR_UP = "slopeColorUp";
    private final ColorProperty mSlopeColorUp = new ColorProperty(
            new Color(220, 80, 80), SLOPE_COLOR_UP,
            localized(KEY + "." + SLOPE_COLOR_UP + ".title"));

    private static final String SLOPE_COLOR_DOWN = "slopeColorDown";
    private final ColorProperty mSlopeColorDown = new ColorProperty(
            new Color(80, 220, 80), SLOPE_COLOR_DOWN,
            localized(KEY + "." + SLOPE_COLOR_DOWN + ".title"));

    private static final String SLOPE_COLOR_PLAIN = "slopeColorPlain";
    private final ColorProperty mSlopeColorPlain = new ColorProperty(
            Color.GRAY, SLOPE_COLOR_PLAIN,
            localized(KEY + "." + SLOPE_COLOR_PLAIN + ".title"));

    /* Цвет нижней строки (скорость). */
    private static final String SPEED_COLOR = "speedColor";
    private final ColorProperty mSpeedColor = new ColorProperty(
            Color.WHITE, SPEED_COLOR,
            localized(KEY + "." + SPEED_COLOR + ".title"));

    /* Выравнивание обеих строк (одинаковое для всего слоя). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty() {
        @Override
        public String getName() {
            return "TextAlign";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".textAlign.title");
        }
    };

    @Override public String getName() { return NAME; }
    @Override public String getTitle() { return localized(KEY + ".title"); }
    @Override public String getDescription() { return localized(KEY + ".description"); }
    @Override public String getTags() { return localized(KEY + ".tags"); }

    /* Стартовый макет: верх-справа, отступ 100/100, размер 400 x 200. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(400d, 200d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mSlope, mDistance, mFont,
            mSlopeColorUp, mSlopeColorDown, mSlopeColorPlain,
            mSpeedColor, mTextAlign
        };
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mFont, PropertyGroup.FONT);
        config.set(mSlopeColorUp, PropertyGroup.APPEARANCE);
        config.set(mSlopeColorDown, PropertyGroup.APPEARANCE);
        config.set(mSlopeColorPlain, PropertyGroup.APPEARANCE);
        config.set(mSpeedColor, PropertyGroup.APPEARANCE);
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
    }

    /*
     * Один скин "neutral": все три цвета уклона + скорости — белые.
     * Используется когда раскраска по типу уклона не нужна.
     */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("neutral", localized(KEY + ".skin.neutral"))
            .set(mSlopeColorUp.skin(Color.WHITE))
            .set(mSlopeColorDown.skin(Color.WHITE))
            .set(mSlopeColorPlain.skin(Color.WHITE))
            .set(mSpeedColor.skin(Color.WHITE))
            .build()
        };
    }

    /*
     * Render: рисует две строки. Верх — slope (если slope-атом есть),
     * низ — speed (если distance-атом есть). Если оба null — индикатор
     * полностью пустой.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        SlopeSpeedContext ctx = (SlopeSpeedContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Время для slope и distance переводится отдельно — у них могут быть разные источники. */
        long slopeRawTime = mSlope.convertToRawTime(ctx.player.time);
        long distRawTime = mDistance.convertToRawTime(ctx.player.time);
        if (ctx.player.isPreview) {
            slopeRawTime = mSlope.clampToSensorRange(slopeRawTime);
            distRawTime = mDistance.clampToSensorRange(distRawTime);
        }
        SlopeSensorAtom slope = mSlope.queryAtom("slope", slopeRawTime);
        DistanceSensorAtom dist = mDistance.queryAtom(distRawTime);

        if (slope == null && dist == null) {
            return;
        }

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.font.toFont(ctx.scale);
        g.setFont(font);

        /* Слой делится пополам: верхняя половина — slope, нижняя — скорость. */
        int halfHeight = ctx.height / 2;

        if (slope != null) {
            /* Стрелка по типу уклона: ▲ (UP), ▼ (DOWN), — (PLAIN/прочее). */
            String arrow = switch (slope.slopeType) {
                case SlopeSensorAtom.TYPE_DOWN -> "▼";
                case SlopeSensorAtom.TYPE_UP -> "▲";
                default -> "—";
            };

            /* Процент уклона из высоты (а не из distance, как в SlopeText). */
            float percent = slope.getElevationPercent();
            String text = String.format("%s %.1f%%", arrow, percent);

            /* Цвет по типу уклона. */
            Color color = switch (slope.slopeType) {
                case SlopeSensorAtom.TYPE_UP -> ctx.slopeColorUp.value;
                case SlopeSensorAtom.TYPE_DOWN -> ctx.slopeColorDown.value;
                default -> ctx.slopeColorPlain.value;
            };
            g.setColor(color);

            ctx.textAlign.drawText(g, text, ctx.width, halfHeight);
        }

        if (dist != null) {
            /*
             * Скорость: speed хранится в "1/1 000 000 km/h" → /1_000_000.0
             * (отличается от Speedometer, где /1000.0; разные единицы данных).
             */
            double speedKmH = dist.speed / 1_000_000.0;
            String text = String.format(localized(KEY + ".speedText.format"), speedKmH);

            g.setColor(ctx.speedColor.value);
            /* Translate в нижнюю половину, drawText, отмена translate. */
            g.translate(0, halfHeight);
            ctx.textAlign.drawText(g, text, ctx.width, halfHeight);
            g.translate(0, -halfHeight);
        }
    }

    /* Контекст с снимками всех свойств. */
    public class SlopeSpeedContext extends IndicatorContext {

        public final FontProperty.FontContext font;
        public final ColorProperty.ColorContext slopeColorUp;
        public final ColorProperty.ColorContext slopeColorDown;
        public final ColorProperty.ColorContext slopeColorPlain;
        public final ColorProperty.ColorContext speedColor;
        public final TextAlignProperty.TextAlignContext textAlign;

        public SlopeSpeedContext(Player player, Canvas canvas) {
            super(player, canvas);
            font = mFont.createContext();
            slopeColorUp = mSlopeColorUp.createContext();
            slopeColorDown = mSlopeColorDown.createContext();
            slopeColorPlain = mSlopeColorPlain.createContext();
            speedColor = mSpeedColor.createContext();
            textAlign = mTextAlign.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new SlopeSpeedContext(player, canvas);
    }
}
```

## Назначение

`SlopeSpeedIndicator` — компактный двухстрочный индикатор: сверху — текущий уклон с типом-стрелкой (▲ / ▼ / —) и процентом, снизу — текущая скорость. Цвет уклона зависит от типа (UP/DOWN/PLAIN), цвет скорости настраивается отдельно. Один скин «neutral» обнуляет цветовое кодирование (всё белое).

## Как работает

**Данные.** Два сенсора одновременно: [`SlopeAtomProperty`][javadoc-SlopeAtomProperty] для текущего [`SlopeSensorAtom`][javadoc-SlopeSensorAtom] и [`DistanceSensorProperty`][javadoc-DistanceSensorProperty] для [`DistanceSensorAtom`][javadoc-DistanceSensorAtom]. Кастомный slope-manager `"slope"` фильтрует `WHERE group_id > 0` — берутся только атомы, размеченные в slope-группы при импорте source ([`VelitaskPlagin.onSourceImported`](RU-VelitaskPlagin)). Если оба атома `null` — индикатор пустой.

**Настройки.** Восемь свойств: два источника (slope + distance), [`FontProperty`][javadoc-FontProperty], три [`ColorProperty`][javadoc-ColorProperty] (для UP/DOWN/PLAIN), [`ColorProperty`][javadoc-ColorProperty] для скорости, [`TextAlignProperty`][javadoc-TextAlignProperty] (одно выравнивание для обеих строк).

**Рисование.** Слой делится на две половины (`halfHeight`). Верх: стрелка по типу уклона + процент через `slope.getElevationPercent()` (процент по высоте, в отличие от `SlopeTextIndicator`, где из `slopePercent` группы), цвет по типу. Низ: скорость, формат `speed / 1_000_000.0` (sensor-формат «1/1 000 000 km/h»; отличается от Speedometer, где /1000), нижняя строка через `g.translate(0, halfHeight)` + drawText + восстановление translate.

## Особенности и ограничения

- **`speed` делится на 1_000_000.0**, а в [`SpeedometerIndicator`](RU-SpeedometerIndicator) — на 1000.0. Разные единицы у того же поля атома — потенциальный источник ошибок при копировании кода. Смотрите формат в строке локализации `speedText.format`.
- **`slopeType.PLAIN` и неизвестные типы** оба отображаются как «—» — намеренное упрощение для двухстрочного формата.
- **`slope.getElevationPercent()`** считается из изменения высоты конкретного атома, а не из `slopePercent` группы (как в `SlopeTextIndicator`). Поэтому может быть «дёрганным» по сравнению с group-aware версией.
- Если у source нет slope-сенсора, верхняя строка пустая (но скорость всё равно показывается).

[javadoc-SlopeAtomProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/SlopeAtomProperty.html
[javadoc-SlopeSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/data/SlopeSensorAtom.html
[javadoc-DistanceSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/DistanceSensorProperty.html
[javadoc-DistanceSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/data/DistanceSensorAtom.html
[javadoc-FontProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/FontProperty.html
[javadoc-ColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/ColorProperty.html
[javadoc-TextAlignProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/TextAlignProperty.html





