# DistanceTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SpeedometerIndicator) | [Следующий](RU-SlopeChartIndicator) | [English](DistanceTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [DistanceTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/DistanceTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.DistanceSensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DistanceSensorProperty;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.FontProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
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

/* Текст с пройденной дистанцией и полной дистанцией трека в выбранных единицах. */
public class DistanceTextIndicator extends Indicator {

    /* Стабильное имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "distanceText";

    /* Префикс ключей локализации: Plugin.Indicator.distanceText. */
    private static final String KEY = _KEY + "." + NAME;

    /* Сенсор дистанции (JSON-ключ "Distance"). */
    private final DistanceSensorProperty mDistanceSensor = new DistanceSensorProperty();

    /* Выравнивание текста в слое; по умолчанию CENTER (индекс 4). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шрифт и цвет всего текста (JSON-ключ "valueText"), размер 48. */
    private final FontColorProperty mValueText
            = new FontColorProperty("valueText", localized(KEY + ".valueFont.title"), 48);

    /* Шрифт единицы (JSON-ключ "unitFont"), размер 28. В render() не используется. */
    private final FontProperty mUnitFont
            = new FontProperty("unitFont", localized(KEY + ".unitFont.title"), 28);

    /* Система измерений, формат единицы и единица дистанции (JSON-ключ "measurement"). */
    private final MeasurementProperty mUnits = new MeasurementProperty(UnitKind.DISTANCE);

    /* Шаблон строки с четырьмя переменными. */
    private final DistanceTextTemplateProperty mTemplate = new DistanceTextTemplateProperty();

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

    /* Макет по умолчанию: слой 750 x 100, выравнивание снизу/слева, отступы (left, top, right, bottom) = 100, null, null, 100. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(100D, null, null, 100d);
        maket.setLayerSize(750d, 100d);
    }

    /* Порядок свойств = порядок в панели настроек и в JSON. */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mDistanceSensor,
            mValueText, mUnitFont,
            mTextAlign,
            mUnits,
            mTemplate
        };
    }

    /* Шрифт единицы - в группе "Шрифт", единицы измерения - в группе "Внешний вид". */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mUnitFont, PropertyGroup.FONT);
        config.set(mUnits, PropertyGroup.APPEARANCE);
    }

    /* Рисование: атом дистанции, перевод в единицы, подстановка в шаблон, вывод текста. */
    @Override
    public void render(IndicatorContext indicatorContext) {
        DistanceTextContext ctx = (DistanceTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Атом на время кадра; в паузе записи - последний атом до паузы. Нет данных - кадр не рисуется. */
        DistanceSensorAtom atom = ctx.distance.queryAtomOrBefore();
        if (atom == null) {
            return;
        }

        /* Последний атом сенсора: по нему определяется полная дистанция. */
        DistanceSensorAtom lastAtom = ctx.distance.queryLast();
        /* Полная дистанция - дистанция на конце окна последнего атома, в миллиметрах. */
        long distanceFullMm = lastAtom != null ? lastAtom.getNextDistance() : 0;

        /* Число и подпись единицы. Единица для curr и full выбирается независимо. */
        UnitValue curr = ctx.units.distanceParts(atom.distance);
        UnitValue full = ctx.units.distanceParts(distanceFullMm);

        /* Порядок значений совпадает с порядком переменных: currNum, currUnit, fullNum, fullUnit. */
        String text = ctx.template.makeText(
                curr.value(), curr.unit(),
                full.value(), full.unit()
        );

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setColor(ctx.valueText.color.value);

        Font font = ctx.valueText.toFont(ctx.scale);
        g.setFont(font);

        /* Весь текст рисуется одним шрифтом valueText. */
        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /* Скин "minimal" меняет только шаблон текста. */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("minimal", localized(KEY + ".skin.minimal"))
            .set(mTemplate.skinMinimal())
            .build()
        };
    }

    /* Шаблон. NAME внутри класса - унаследованное "textTemplate", поэтому ключи локализации ...distanceText.textTemplate.* */
    static class DistanceTextTemplateProperty extends TextTemplateProperty {

        private static final String KEY_PROPERTY = KEY + "." + NAME;
        private static final String KEY_PROPERTY_TEMPLATE = KEY_PROPERTY + ".template";
        private static final String KEY_PROPERTY_VAR = KEY_PROPERTY + ".var";

        /* Шаблон по умолчанию из локализации: {currNum} {currUnit} из {fullNum} {fullUnit} (в русской локали). */
        @Override
        protected String defineTemplate() {
            return localized(KEY_PROPERTY_TEMPLATE + ".default");
        }

        /* Четыре переменные и их форматы по умолчанию. */
        @Override
        protected Var[] defineVars() {
            return new Var[]{
                new Var("currNum", "%.2f", localized(KEY_PROPERTY_VAR + ".currNum")),
                new Var("currUnit", "%s", localized(KEY_PROPERTY_VAR + ".currUnit")),
                new Var("fullNum", "%.0f", localized(KEY_PROPERTY_VAR + ".fullNum")),
                new Var("fullUnit", "%s", localized(KEY_PROPERTY_VAR + ".fullUnit"))
            };
        }

        /* Шаблон скина: {currNum} {currUnit}, форматы переменных не меняются. */
        public IndicatorSkinTransfer skinMinimal() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".minimal"));
        }
    }

    /* Контекст кадра: значения свойств на момент отрисовываемого кадра. */
    public class DistanceTextContext extends IndicatorContext {

        public final DistanceSensorProperty.SensorContext distance;
        public final FontColorProperty.FontColorContext valueText;
        public final FontProperty.FontContext unitFont;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;
        public final MeasurementProperty.Context units;

        /* Контексты свойств создаются по кадру (createContext(frame)). */
        public DistanceTextContext(FrameContext frame) {
            super(frame);
            distance = mDistanceSensor.createContext(frame);
            valueText = mValueText.createContext(frame);
            unitFont = mUnitFont.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
            units = mUnits.createContext(frame);
        }
    }

    /* Фабрика контекста, вызывается на каждый кадр. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new DistanceTextContext(frame);
    }

}
```

## Назначение

`DistanceTextIndicator` выводит текстом дистанцию, пройденную к текущему кадру, и полную дистанцию трека. Единицы измерения выбираются отдельным свойством `measurement`, а вид строки задаётся шаблоном текста.

## Как работает

**Данные.** `DistanceSensorProperty` (JSON-ключ `Distance`) даёт `ctx.distance`. Текущая дистанция берётся из `ctx.distance.queryAtomOrBefore()` — поле `atom.distance` в миллиметрах. В паузе записи (остановка, автопауза прибора) это последний атом до паузы, поэтому счётчик не пропадает и показывает значение, достигнутое к началу паузы. Полная дистанция берётся из `ctx.distance.queryLast()` как `getNextDistance()`, то есть дистанция на конце окна последнего атома; если последнего атома нет, она равна 0. Если для кадра нет атома (вне записи), `render` ничего не рисует.

**Настройки.** Шесть свойств в порядке `Distance`, `valueText`, `unitFont`, `textAlign`, `measurement`, `textTemplate`.

- `valueText` — `FontColorProperty` («Шрифт значения»), размер 48; именно им рисуется весь текст.
- `unitFont` — `FontProperty` («Шрифт единицы»), размер 28. Значение сохраняется и показывается в панели, но `render()` его не использует: единица выводится тем же шрифтом, что и число.
- `textAlign` — `TextAlignProperty`, по умолчанию `CENTER`.
- `measurement` — `MeasurementProperty(UnitKind.DISTANCE)`: система измерений, формат единицы и единица дистанции. `ctx.units.distanceParts(мм)` возвращает пару «число, подпись». Если единица не выбрана (система «Из глобальных настроек»), единица подбирается автоматически под значение, поэтому `{currUnit}` и `{fullUnit}` могут различаться (например, «850,00 м из 10 км»).
- `textTemplate` — вложенный `DistanceTextTemplateProperty` с переменными `currNum` (`%.2f`), `currUnit` (`%s`), `fullNum` (`%.0f`), `fullUnit` (`%s`).

В `configureDisplay()` шрифт единицы относится к группе «Шрифт», а единицы измерения — к группе «Внешний вид».

**Скин.** `minimal` подменяет только текст шаблона на `{currNum} {currUnit}`; форматы переменных остаются прежними.

**Рисование.** Включается сглаживание, берётся шрифт `valueText` с учётом `ctx.scale`, ставится цвет шрифта, текст выводится через `ctx.textAlign.drawText(...)` в границах слоя.

## Особенности и ограничения

- Вне записи слой пустой, в паузе записи показывается значение до паузы (в отличие от `SpeedometerIndicator`, который рисует нулевое значение).
- `unitFont` пока не влияет на рисование; менять размер единицы отдельно от числа нельзя.
- Единицы `curr` и `full` подбираются независимо, если выбрана автоматическая единица.
- Значения шаблона форматируются через `String.format`; при ошибке формата (например, неверная строка в `vars`) переменная заменяется пустой строкой.
- Имена свойств (`Distance`, `valueText`, `unitFont` и т. д.) входят в сохранённый формат: переименование ломает загрузку проектов.
