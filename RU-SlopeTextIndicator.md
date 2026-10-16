# SlopeTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SpeedChartIndicator) | [Следующий](RU-SlopeSpeedIndicator) | [English](SlopeTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SlopeTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.plugin.official.slope.SlopeGroupAtom;
import com.velitask.sdk.FrameContext;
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

/* Индикатор «Уклон Текст»: текст о текущем участке уклона по настраиваемому шаблону. */
public class SlopeTextIndicator extends Indicator {

    /* Стабильное имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "slopeText";

    /* Префикс ключей локализации: Plugin.Indicator.slopeText. */
    private static final String KEY = _KEY + "." + NAME;

    /* Датчик уклона (JSON "Slope"). */
    private final SlopeAtomProperty mSlope = new SlopeAtomProperty();

    {
        /* Менеджер "slope": атом уклона, окно которого содержит заданное время. */
        mSlope.addManager(
                new SensorDataManager.Builder<>("slope", mSlope.getAtomClass())
                        .table(SlopeAtomProperty.TABLE_NAME)
                        .byTime()
                        .build()
        );
    }

    /* Шрифт и цвет текста (JSON "font"). */
    private final FontColorProperty mText = new FontColorProperty();

    /* Выравнивание текста в слое (JSON "textAlign"), по умолчанию по центру. */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Единицы расстояния и высоты (JSON "measurement"). */
    private final MeasurementProperty mUnits = new MeasurementProperty(
            UnitKind.DISTANCE, UnitKind.ALTITUDE
    );

    /* Шаблон текста (JSON "textTemplate"). */
    private final SlopeTextTemplateProperty mTemplate = new SlopeTextTemplateProperty();

    /* Шаблон как базовый TextTemplateProperty. */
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
    /* Макет по умолчанию: слой 600x300 у левого верхнего угла, отступы сверху 300 и справа 100. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, 300d, 100d, null);
        maket.setLayerSize(600d, 300d);
    }

    @Override
    /* Порядок свойств совпадает с порядком в JSON. */
    public IProperty[] defineProperties() {
        return new IProperty[]{mSlope, mText, mTextAlign, mUnits, getTemplate()};
    }

    @Override
    /* В группу «Внешний вид» вынесены выравнивание и единицы. */
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mUnits, PropertyGroup.APPEARANCE);
    }

    @Override
    /* Скины «Краткий» и «Подробный» меняют только шаблон текста. */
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

    @Override
    /* Рисование кадра: атом уклона, его группа, значения в выбранных единицах, текст. */
    public void render(IndicatorContext indicatorContext) {
        SlopeTextContext ctx = (SlopeTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Атом уклона на текущий момент. Нет данных - ничего не рисуем. */
        SlopeSensorAtom atom = ctx.slope.queryAtom("slope", ctx.slope.rawTime);
        if (atom == null) {
            return;
        }

        /* Группа уклона, в которую попадает текущая дистанция. Группы нет - ничего не рисуем. */
        SlopeGroupAtom group = queryGroupForAtom(ctx.db, ctx.slope.sensorId, atom);
        if (group == null) {
            return;
        }

        /* Пройдено внутри группы: от начала группы до текущей точки (в мм). */
        long distanceSlope = atom.distance - group.distance;
        long elevationSlope = atom.elevation - group.elevation;

        /*
         * Значения для шаблона, переведённые в выбранные единицы:
         * расстояния - distanceParts, высоты - altitudeParts.
         */
        UnitValue currV = ctx.units.distanceParts(distanceSlope);
        UnitValue lengthV = ctx.units.distanceParts(group.distanceDelta);
        UnitValue heightV = ctx.units.altitudeParts(group.elevationDelta);
        UnitValue eleV = ctx.units.altitudeParts(atom.elevation);
        UnitValue eleCurrV = ctx.units.altitudeParts(Math.abs(elevationSlope));
        UnitValue upV = ctx.units.altitudeParts(atom.eleUp);
        UnitValue downV = ctx.units.altitudeParts(Math.abs(atom.eleDown));

        /* Тип участка: словом и стрелкой. */
        String type = slopeTypeToString(group.slopeType);
        String typec = slopeTypeCToString(group.slopeType);
        /* Процент уклона группы (в группе хранится x100). */
        double pc = Angle.slopePercentToPercent(group.slopePercent);

        /*
         * Порядок значений строго совпадает с порядком переменных в defineVars().
         * Переменные up и down берутся из накопленных значений атома.
         */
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

        /* Сглаживание текста. */
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

        /* Шрифт масштабируется вместе с кадром. */
        Font font = ctx.text.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.text.color.value);

        /* Вывод текста с учётом выравнивания. */
        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /* Одна группа, чей диапазон дистанций [distance, distance + distanceDelta) содержит дистанцию атома. */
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

    /* Тип уклона словом: «Подъём», «Спуск», «Равнина» (локализуется). */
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

    /* Тип уклона стрелкой; для равнины - пустая строка. */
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

    /* Шаблон текста индикатора: значение по умолчанию и список переменных с форматами. */
    static class SlopeTextTemplateProperty extends TextTemplateProperty {

        private static final String KEY_PROPERTY = KEY + "." + NAME;
        private static final String KEY_PROPERTY_TEMPLATE = KEY_PROPERTY + ".template";
        private static final String KEY_PROPERTY_VAR = KEY_PROPERTY + ".var";

        @Override
        /* Шаблон по умолчанию берётся из локализации. */
        protected String defineTemplate() {
            return localized(KEY_PROPERTY_TEMPLATE + ".default");
        }

        @Override
        /* Переменные шаблона и их форматы по умолчанию. Порядок = порядок аргументов makeText. */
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

        /* Шаблон скина «Краткий». */
        public IndicatorSkinTransfer skinShort() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".short"));
        }

        /* Шаблон скина «Подробный». */
        public IndicatorSkinTransfer skinDetailed() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".detailed"));
        }
    }

    /* Значения свойств на текущий кадр. Создаётся в createContext(frame). */
    public class SlopeTextContext extends IndicatorContext {

        public final SlopeAtomProperty.SensorContext slope;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;
        public final MeasurementProperty.Context units;

        public SlopeTextContext(FrameContext frame) {
            super(frame);
            slope = mSlope.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = getTemplate().createContext(frame);
            units = mUnits.createContext(frame);
        }
    }

    @Override
    /* Фабрика контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new SlopeTextContext(frame);
    }
}
```

Формат сохранения индикатора описан на странице [SlopeTextIndicator JSON](RU-SlopeTextIndicator-JSON). Руководство для пользователя: [Уклон Текст](RU-User-SlopeTextIndicator).

## Назначение

`SlopeTextIndicator` (имя в JSON `slopeText`, название в интерфейсе «Уклон Текст») выводит текст о текущем участке уклона по шаблону: тип участка (подъём, спуск, равнина), процент уклона, пройденное расстояние внутри участка, его длину, перепад и текущую высоту, набор и сброс.

## Как работает

### Данные

- Датчик — `SlopeAtomProperty` (JSON-ключ `Slope`, в интерфейсе «Уклон»). Текущий атом запрашивается менеджером `slope` (`byTime`): `ctx.slope.queryAtom("slope", ctx.slope.rawTime)`; он интерполирован на момент кадра. Сенсор — `ctx.slope.sensorId`.
- Участок уклона — строка таблицы плагина `slope_groups` (см. [SlopeGroupAtom](RU-SlopeGroupAtom)). Запрос `queryGroupForAtom` ищет группу сенсора, у которой `distance <= atom.distance < distance + distanceDelta`. Группы строит `VelitaskPlagin.onSourceImported` через [SlopeDetector](RU-SlopeDetector) при импорте источника.
- Из атома берутся: `distance`, `elevation`, `eleUp`, `eleDown`. Из группы: `distance`, `elevation`, `distanceDelta`, `elevationDelta`, `slopeType`, `slopePercent`.
- Единицы: все длины хранятся в миллиметрах. Расстояния переводятся `ctx.units.distanceParts(мм)`, высоты — `ctx.units.altitudeParts(мм)`; обе функции возвращают пару «значение, подпись единицы». При системе измерений «из глобальных настроек» единица расстояния подбирается автоматически под величину, высота выводится в метрах или футах по глобальной настройке.

### Настройки

| JSON-ключ | Тип SDK | По умолчанию | Роль |
|---|---|---|---|
| `Slope` | `SlopeAtomProperty` | не выбран | Источник и сенсор уклона. |
| `font` | `FontColorProperty` | `Dialog`, обычный, 48, белый | Шрифт и цвет текста. |
| `textAlign` | `TextAlignProperty` | 4 (по центру) | Положение текста в слое (0..8). |
| `measurement` | `MeasurementProperty` (расстояние, высота) | система 0 (из глобальных настроек) | Единицы расстояния и высоты. |
| `textTemplate` | `SlopeTextTemplateProperty` | локализованный шаблон | Текст и форматы переменных. |

В `configureDisplay` в группу «Внешний вид» вынесены только `textAlign` и `measurement`.

Шаблон по умолчанию берётся из ключа локализации `textTemplate.template.default`; в русской локали это `{type} {pc}% ({curr}{currUnit} / {length}{lengthUnit})`.

Скины меняют только шаблон текста (форматы переменных остаются по умолчанию):

| Скин | Шаблон (русская локаль) |
|---|---|
| «Краткий» (`short`) | `{typec} {pc}%` |
| «Подробный» (`detailed`) | `{type} {pc}% выс:{ele}{eleUnit} набор:{up}{eleUnit} спуск:{down}{eleUnit}` |

Переменные шаблона — порядок строго совпадает с порядком аргументов `makeText`:

| Переменная | Формат | Значение |
|---|---|---|
| `type` | `%s` | Тип участка словом: «Подъём», «Спуск», «Равнина». |
| `typec` | `%s` | `↑`, `↓` или пустая строка для равнины. |
| `pc` | `%.1f` | `group.slopePercent / 100` — процент уклона группы со знаком. |
| `curr` | `%.3f` | Пройденное расстояние от начала группы до текущей точки. |
| `currUnit` | `%s` | Подпись единицы для `curr`. |
| `length` | `%.2f` | Длина группы (`distanceDelta`). |
| `lengthUnit` | `%s` | Подпись единицы для `length`. |
| `height` | `%.0f` | Перепад высоты группы (`elevationDelta`), со знаком. |
| `heightUnit` | `%s` | Подпись единицы для `height`. |
| `ele` | `%.0f` | Высота текущей точки. |
| `eleUnit` | `%s` | Подпись единицы высоты. |
| `eleCurr` | `%.1f` | Модуль изменения высоты от начала группы до текущей точки. |
| `up` | `%.0f` | Накопленный набор высоты атома (`eleUp`). |
| `down` | `%.0f` | Накопленный сброс высоты атома (`abs(eleDown)`), без знака минус. |

### Рисование

1. Нет атома или нет группы — кадр остаётся пустым.
2. Значения собираются и передаются в `ctx.template.makeText(...)`.
3. Включается сглаживание, устанавливаются шрифт (`ctx.text.toFont(ctx.scale)`) и цвет (`ctx.text.color.value`).
4. Текст выводится `ctx.textAlign.drawText(g, text, ctx.width, ctx.height)` — одной строкой, без переноса.

## Особенности и ограничения

- **Зависимость от групп.** Если для сенсора нет записей в `slope_groups` (источник импортирован до появления плагина или без сенсора уклона), индикатор ничего не рисует.
- **Однострочный текст.** Перенос строк шаблоном не поддерживается; длинный текст может выйти за границы слоя.
- **Переменные `up` и `down`** берутся из накопленных значений атома, а не из группы, и отдельной переменной единицы не имеют: в подробном скине используется `{eleUnit}`.
- **Разные единицы у `curr` и `length`.** Единица каждой величины подбирается отдельно, поэтому подписи `currUnit` и `lengthUnit` могут отличаться.
- **Знак `pc` и `height`.** На спуске обе величины отрицательны; `eleCurr` и `down` всегда положительны.
- **Смена скина** перезаписывает шаблон текста; ранее введённый собственный шаблон теряется.
