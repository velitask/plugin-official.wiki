# SlopeTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-DistanceTextIndicator) | [Следующий](RU-TemperatureTextIndicator) | [English](SlopeTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SlopeTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.plugin.official.slope.SlopeGroupAtom;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.SlopeSensorAtom;
import com.velitask.sdk.db.PluginDatabase;
import com.velitask.sdk.db.SensorDataManager;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.SlopeAtomProperty;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import com.velitask.sdk.properties.measurement.MeasurementProperty;
import com.velitask.units.UnitKind;
import com.velitask.units.angle.Angle;
import com.velitask.units.format.UnitValue;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/*
 * Текстовый индикатор уклона: показывает текущий тип уклона (подъём/спуск/равнина),
 * процент уклона, пройденную/полную длину сегмента, текущую/полную высоту,
 * и накопленные подъём/спуск трека. Использует и сенсорные данные slope,
 * и slope-группы, посчитанные плагином при импорте source.
 */
public class SlopeTextIndicator extends Indicator {

    public static final String NAME = "slopeText";

    private static final String KEY = _KEY + "." + NAME;

    /*
     * Источник slope-данных. По умолчанию SlopeAtomProperty не имеет manager'а
     * "slope" — добавляем его в init-блоке ниже, чтобы вызывать queryAtom("slope", ...).
     */
    private final SlopeAtomProperty mSlope = new SlopeAtomProperty();

    {
        mSlope.addManager(
                new SensorDataManager.Builder<>("slope", mSlope.getAtomClass())
                        .table(SlopeAtomProperty.TABLE_NAME)
                        .byTime()
                        .build()
        );
    }

    /* Шрифт + цвет основного текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Выравнивание готовой строки внутри слоя. */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /*
     * Две группы единиц: дистанция (метры/футы для length, curr) и
     * altitude (метры/футы для height, ele, eleCurr, up, down).
     */
    private final MeasurementProperty mUnits = new MeasurementProperty(
            UnitKind.DISTANCE, UnitKind.ALTITUDE
    );

    /* Шаблон строки с 14 переменными. Два встроенных скина: short и detailed. */
    private final SlopeTextTemplateProperty mTemplate = new SlopeTextTemplateProperty();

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

    /* Стартовый макет: верх-слева, отступы 300/100, размер 600 x 300. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, 300d, 100d, null);
        maket.setLayerSize(600d, 300d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{mSlope, mText, mTextAlign, mUnits, getTemplate()};
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mUnits, PropertyGroup.APPEARANCE);
    }

    /*
     * Два скина:
     *   short — компактный шаблон только с типом и процентом;
     *   detailed — расширенный с длиной сегмента, текущей высотой, накопленными up/down.
     */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("short", localized(KEY + ".skin.short"))
            .set(mTemplate.skinShort())
            .build(),
            IndicatorSkin.builder("detailed", localized(KEY + ".skin.detailed"))
            .set(mTemplate.skinDetailed())
            .build()
        };
    }

    /*
     * Render: запрашивает текущий slope-атом и slope-группу, в которую он входит;
     * вычисляет относительные смещения внутри группы; форматирует через шаблон;
     * рисует строку.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        SlopeTextContext ctx = (SlopeTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* UTC → raw-time сенсора + clamp в preview. */
        long rawTime = mSlope.convertToRawTime(ctx.player.time);
        if (ctx.player.isPreview) {
            rawTime = mSlope.clampToSensorRange(rawTime);
        }
        SlopeSensorAtom atom = mSlope.queryAtom("slope", rawTime);
        if (atom == null) {
            return;
        }

        /*
         * Группа, в которую входит этот атом. Запрос идёт в БД плагина
         * (slope_groups), которая заполнялась VelitaskPlagin.onSourceImported.
         */
        SlopeGroupAtom group = queryGroupForAtom(ctx.db, mSlope.getSensorId(), atom);
        if (group == null) {
            return;
        }

        /* Относительные смещения текущего атома от начала группы. */
        long distanceSlope = atom.distance - group.distance;
        long elevationSlope = atom.elevation - group.elevation;

        /* Перевод в выбранные пользователем единицы. */
        UnitValue currV = ctx.units.distanceParts(distanceSlope);
        UnitValue lengthV = ctx.units.distanceParts(group.distanceDelta);
        UnitValue heightV = ctx.units.altitudeParts(group.elevationDelta);
        UnitValue eleV = ctx.units.altitudeParts(atom.elevation);
        UnitValue eleCurrV = ctx.units.altitudeParts(Math.abs(elevationSlope));
        UnitValue upV = ctx.units.altitudeParts(atom.eleUp);
        UnitValue downV = ctx.units.altitudeParts(Math.abs(atom.eleDown));

        /*
         * Локализованный тип уклона + ASCII-стрелка (↑ ↓ или пусто) +
         * процент уклона из internal-формата в обычный (slope% × 100).
         */
        String type = slopeTypeToString(group.slopeType);
        String typec = slopeTypeCToString(group.slopeType);
        double pc = Angle.slopePercentToPercent(group.slopePercent);

        /* Шаблон собирает финальную строку из 14 переменных. */
        String text = ctx.template.makeText(
                type, typec, pc,
                currV.value(), currV.unit(),
                lengthV.value(), lengthV.unit(),
                heightV.value(), heightV.unit(),
                eleV.value(), eleV.unit(),
                eleCurrV.value(),
                upV.value(),
                downV.value()
        );

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.text.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.text.color.value);

        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /*
     * Прямой SQL-запрос к БД плагина: ищет группу, в которую попадает текущая
     * дистанция (group.distance ≤ atom.distance < group.distance + delta).
     * LIMIT 1 — для корректных данных группы не пересекаются по distance.
     */
    private static SlopeGroupAtom queryGroupForAtom(PluginDatabase db, long sensorId, SlopeSensorAtom atom) {
        if (db == null) {
            return null;
        }
        return db.query(
                "SELECT * FROM ${table:slope_groups}"
                + " WHERE sensor_id = ?"
                + " AND distance <= ?"
                + " AND ? < (distance + distanceDelta)"
                + " LIMIT 1",
                SlopeGroupAtom.class,
                sensorId, atom.distance, atom.distance
        );
    }

    /* Локализованное название типа: «подъём» / «спуск» / «равнина». */
    private String slopeTypeToString(int type) {
        return switch (type) {
            case SlopeSensorAtom.TYPE_UP ->
                localized(KEY + ".type.up");
            case SlopeSensorAtom.TYPE_DOWN ->
                localized(KEY + ".type.down");
            default ->
                localized(KEY + ".type.plain");
        };
    }

    /* ASCII-стрелка для типа: ↑ для UP, ↓ для DOWN, пусто для PLAIN. */
    private String slopeTypeCToString(int type) {
        return switch (type) {
            case SlopeSensorAtom.TYPE_UP ->
                "↑";
            case SlopeSensorAtom.TYPE_DOWN ->
                "↓";
            default ->
                "";
        };
    }

    /*
     * Шаблон с 14 переменными:
     *   type/typec    — текст и стрелка типа уклона
     *   pc            — процент уклона
     *   curr/currUnit — пройденная длина внутри сегмента
     *   length/lengthUnit — полная длина сегмента
     *   height/heightUnit — изменение высоты на сегменте
     *   ele/eleUnit       — текущая абсолютная высота
     *   eleCurr           — пройденная высота внутри сегмента
     *   up/down           — накопленные подъём/спуск трека
     * Скины: short (минимум), detailed (всё).
     */
    static class SlopeTextTemplateProperty extends TextTemplateProperty {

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
                new Var("type", "%s", localized(KEY_PROPERTY_VAR + ".type")),
                new Var("typec", "%s", localized(KEY_PROPERTY_VAR + ".typec")),
                new Var("pc", "%.1f", localized(KEY_PROPERTY_VAR + ".pc")),
                new Var("curr", "%.3f", localized(KEY_PROPERTY_VAR + ".curr")),
                new Var("currUnit", "%s", localized(KEY_PROPERTY_VAR + ".currUnit")),
                new Var("length", "%.2f", localized(KEY_PROPERTY_VAR + ".length")),
                new Var("lengthUnit", "%s", localized(KEY_PROPERTY_VAR + ".lengthUnit")),
                new Var("height", "%.0f", localized(KEY_PROPERTY_VAR + ".height")),
                new Var("heightUnit", "%s", localized(KEY_PROPERTY_VAR + ".heightUnit")),
                new Var("ele", "%.0f", localized(KEY_PROPERTY_VAR + ".ele")),
                new Var("eleUnit", "%s", localized(KEY_PROPERTY_VAR + ".eleUnit")),
                new Var("eleCurr", "%.1f", localized(KEY_PROPERTY_VAR + ".eleCurr")),
                new Var("up", "%.0f", localized(KEY_PROPERTY_VAR + ".up")),
                new Var("down", "%.0f", localized(KEY_PROPERTY_VAR + ".down"))
            };
        }

        public IndicatorSkinTransfer skinShort() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".short"));
        }

        public IndicatorSkinTransfer skinDetailed() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".detailed"));
        }
    }

    /* Контекст с снимками всех свойств для текущего кадра. */
    public class SlopeTextContext extends IndicatorContext {

        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;
        public final MeasurementProperty.Context units;

        public SlopeTextContext(Player player, Canvas canvas) {
            super(player, canvas);
            text = mText.createContext();
            textAlign = mTextAlign.createContext();
            template = getTemplate().createContext();
            units = mUnits.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new SlopeTextContext(player, canvas);
    }
}
```

## Назначение

`SlopeTextIndicator` — текстовый индикатор уклона. На каждый момент проигрывания показывает: текущий тип уклона (подъём / спуск / равнина), его процент, длину сегмента и пройденную внутри него часть, изменение высоты, текущую абсолютную высоту, накопленные подъём/спуск всего трека. 14 переменных в шаблоне позволяют комбинировать их в нужном виде; два встроенных скина — `short` (компактный) и `detailed` (всё).

## Как работает

**Данные.** Через [`SlopeAtomProperty`][javadoc-SlopeAtomProperty] индикатор берёт текущий [`SlopeSensorAtom`][javadoc-SlopeSensorAtom] (с UTC → raw-time переводом и preview-clamp). Затем по `atom.distance` находит slope-группу в [`PluginDatabase`][javadoc-PluginDatabase] плагина (таблица `slope_groups`, заполняется [`VelitaskPlagin.onSourceImported`](RU-VelitaskPlagin)). Сенсор и группа — два разных уровня детализации: атом для текущей высоты/дистанции, группа для типа сегмента (UP/DOWN/PLAIN) и его границ.

**Настройки.** Пять свойств: источник slope, шрифт+цвет ([`FontColorProperty`][javadoc-FontColorProperty]), выравнивание ([`TextAlignProperty`][javadoc-TextAlignProperty]), система единиц ([`MeasurementProperty`][javadoc-MeasurementProperty] для DISTANCE и ALTITUDE — длина в метрах/футах, высота отдельно), шаблон с 14 переменными ([`TextTemplateProperty`][javadoc-TextTemplateProperty]).

**Рисование.** Считаются относительные смещения текущего атома от начала группы (`distanceSlope`, `elevationSlope`); все длинные/высотные значения переводятся в выбранные единицы; тип уклона локализуется в текст («подъём» / «спуск» / «равнина») плюс ASCII-стрелка `↑` / `↓` / пусто; процент уклона переводится из internal-формата (`slope% × 100`) через `Angle.slopePercentToPercent`. Шаблон собирает строку, рисуется через `TextAlign.drawText` с antialiasing.

## Особенности и ограничения

- **Зависит от БД плагина.** Без записанных slope-групп (`VelitaskPlagin.onSourceImported` не отрабатывал — например, source без slope-сенсора, или БД ещё не мигрирована) индикатор ничего не рисует.
- **`SlopeAtomProperty` не имеет встроенного `"slope"` manager'а** — добавлен через init-блок индикатора, чтобы можно было звать `queryAtom("slope", ...)`. Это namespace для возможных будущих manager'ов с другой логикой запроса.
- **Шаблон с 14 переменными.** В скине `short` большая часть переменных не используется — но они всегда формируются в render() (можно оптимизировать lazy-расчётом, если потребуется).
- Нет sensor → нет группа → нет показа: индикатор не показывает placeholder, как и `DistanceTextIndicator`.

[javadoc-SlopeAtomProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/SlopeAtomProperty.html
[javadoc-SlopeSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/data/SlopeSensorAtom.html
[javadoc-PluginDatabase]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/db/PluginDatabase.html
[javadoc-FontColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/FontColorProperty.html
[javadoc-TextAlignProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TextAlignProperty.html
[javadoc-MeasurementProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/measurement/MeasurementProperty.html
[javadoc-TextTemplateProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TextTemplateProperty.html





