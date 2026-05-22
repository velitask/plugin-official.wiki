# TemperatureTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SlopeTextIndicator) | [Следующий](RU-SpeedometerIndicator) | [JSON](RU-TemperatureTextIndicator-JSON) | [English](TemperatureTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [TemperatureTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/TemperatureTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.TemperatureSensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TemperatureAtomProperty;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import com.velitask.sdk.properties.measurement.MeasurementProperty;
import com.velitask.units.UnitKind;
import com.velitask.units.format.UnitValue;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/*
 * Текстовый индикатор температуры: берёт значение из temperature-сенсора,
 * переводит его в выбранную пользователем температурную шкалу и рисует строку.
 */
public class TemperatureTextIndicator extends Indicator {

    /* Стабильное имя индикатора для сохранённых проектов, шаблонов и локализации. */
    public static final String NAME = "temperatureText";

    /* Базовый ключ локализации для заголовка, описания, тегов, template и skin. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник temperature-данных. Атом хранит температуру в градусах Цельсия. */
    private final TemperatureAtomProperty mTemperature = new TemperatureAtomProperty();

    /* Шрифт и цвет итоговой текстовой строки. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Выравнивание текста внутри слоя. */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /*
     * Настройка единиц измерения только для температуры.
     * Конвертация C/F/K выполняется в библиотеке velitask.units.
     */
    private final MeasurementProperty mUnits = new MeasurementProperty(UnitKind.TEMPERATURE);

    /* Шаблон строки с переменными currNum, currUnit и celsius. */
    private final TemperatureTextTemplateProperty mTemplate = new TemperatureTextTemplateProperty();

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
     * Стартовый макет: верх-справа, отступ 100 px, размер 360 x 120.
     */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(360d, 120d);
    }

    /*
     * Регистрирует свойства в порядке показа в UI:
     * источник, шрифт, выравнивание, единицы, шаблон.
     */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mTemperature,
            mText,
            mTextAlign,
            mUnits,
            mTemplate
        };
    }

    /*
     * В панели свойств выравнивание и единицы относятся к группе appearance.
     */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mUnits, PropertyGroup.APPEARANCE);
    }

    /*
     * Compact skin меняет только template: убирает пробел между числом и единицей.
     */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("compact", localized(KEY + ".skin.compact"))
            .set(mTemplate.skinCompact())
            .build()
        };
    }

    /*
     * Render получает текущий temperature-атом, форматирует значение через
     * MeasurementProperty.Context и рисует итоговую строку.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        TemperatureTextContext ctx = (TemperatureTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /*
         * Время плеера хранится в UTC, а данные сенсора читаются по raw-time.
         * В preview время прижимается к диапазону выбранного сенсора.
         */
        long rawTime = mTemperature.convertToRawTime(ctx.player.time);
        if (ctx.player.isPreview) {
            rawTime = mTemperature.clampToSensorRange(rawTime);
        }
        TemperatureSensorAtom atom = mTemperature.queryAtom(rawTime);
        if (atom == null) {
            return;
        }

        /*
         * Атом интерполирует температуру на rawTime.
         * temperatureParts возвращает число и подпись выбранной единицы.
         */
        double celsius = atom.calcTemperature(rawTime);
        UnitValue curr = ctx.units.temperatureParts(celsius);

        /* Шаблон собирает итоговую строку из выбранной единицы и исходного Celsius. */
        String text = ctx.template.makeText(
                curr.value(), curr.unit(), celsius
        );

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.text.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.text.color.value);

        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /*
     * Вложенное свойство шаблона.
     * Переменные должны идти в том же порядке, что аргументы makeText.
     */
    static class TemperatureTextTemplateProperty extends TextTemplateProperty {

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
                new Var("currNum", "%.1f", localized(KEY_PROPERTY_VAR + ".currNum")),
                new Var("currUnit", "%s", localized(KEY_PROPERTY_VAR + ".currUnit")),
                new Var("celsius", "%.1f", localized(KEY_PROPERTY_VAR + ".celsius"))
            };
        }

        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Контекст фиксирует снимки свойств для конкретного кадра. */
    public class TemperatureTextContext extends IndicatorContext {

        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final MeasurementProperty.Context units;
        public final TextTemplateProperty.TextTemplateContext template;

        public TemperatureTextContext(Player player, Canvas canvas) {
            super(player, canvas);
            text = mText.createContext();
            textAlign = mTextAlign.createContext();
            units = mUnits.createContext();
            template = mTemplate.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new TemperatureTextContext(player, canvas);
    }
}
```

## Назначение

`TemperatureTextIndicator` — текстовый индикатор текущей температуры. Он берёт значение из выбранного temperature-сенсора, переводит его в выбранную шкалу измерения и выводит строку через настраиваемый шаблон. Основной сценарий — показать температуру из GPX/telemetry-источника как простой текстовый overlay.

## Как работает

**Данные.** Через [`TemperatureAtomProperty`][javadoc-TemperatureAtomProperty] индикатор читает текущий [`TemperatureSensorAtom`][javadoc-TemperatureSensorAtom]. Время плеера переводится в raw-time выбранного source через sensor property; в preview оно дополнительно прижимается к диапазону сенсора. Значение берётся через `atom.calcTemperature(rawTime)`, поэтому внутри атомного окна используется интерполяция.

**Настройки.** Пять свойств: temperature-сенсор, шрифт+цвет ([`FontColorProperty`][javadoc-FontColorProperty]), выравнивание ([`TextAlignProperty`][javadoc-TextAlignProperty]), единицы измерения ([`MeasurementProperty`][javadoc-MeasurementProperty] для `UnitKind.TEMPERATURE`) и шаблон ([`TextTemplateProperty`][javadoc-TextTemplateProperty]). Единицы и подписи приходят из `velitask.units`: Celsius, Fahrenheit или Kelvin.

**Рисование.** Температура в Celsius передаётся в `MeasurementProperty.Context.temperatureParts(celsius)`, который возвращает `UnitValue`: число в выбранной шкале и локализованную подпись единицы. Затем `TextTemplateProperty` собирает строку, а `TextAlignProperty.drawText` рисует её внутри слоя с antialiasing.

## Особенности и ограничения

- Если temperature-сенсор не выбран или в текущий момент нет атома, индикатор ничего не рисует.
- `0.0 C` является нормальным значением температуры и не трактуется как отсутствие данных.
- Skin `compact` меняет только шаблон: `{currNum}{currUnit}` вместо `{currNum} {currUnit}`.
- Шаблон получает и преобразованное значение (`currNum/currUnit`), и исходное значение в Celsius (`celsius`) для специальных подписей.

[javadoc-TemperatureAtomProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TemperatureAtomProperty.html
[javadoc-TemperatureSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/data/TemperatureSensorAtom.html
[javadoc-FontColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/FontColorProperty.html
[javadoc-TextAlignProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TextAlignProperty.html
[javadoc-TextTemplateProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TextTemplateProperty.html
[javadoc-MeasurementProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/measurement/MeasurementProperty.html
