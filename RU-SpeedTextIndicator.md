# SpeedTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-LapTextIndicator) | [Следующий](RU-CadenceTextIndicator) | [English](SpeedTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SpeedTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.DistanceSensorAtom;
import com.velitask.sdk.data.SensorGap;
import com.velitask.sdk.data.SpeedSensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DistanceSensorProperty;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.SpeedAtomProperty;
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

/* Текстовая скорость из сенсора скорости в выбранных единицах. */
public class SpeedTextIndicator extends Indicator {

    /* Стабильное имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "speedText";

    /* Префикс ключей локализации: Plugin.Indicator.speedText. */
    private static final String KEY = _KEY + "." + NAME;

    /* Сенсор скорости (JSON-ключ "Speed"). */
    private final SpeedAtomProperty mSpeed = new SpeedAtomProperty();

    /* Запасной сенсор дистанции (JSON-ключ "Distance"): скорость берётся из него, если сенсор скорости не выбран. */
    private final DistanceSensorProperty mDistance = new DistanceSensorProperty();

    /* Шрифт и цвет (JSON-ключ "font"), размер 48, цвет белый. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Выравнивание текста; по умолчанию CENTER (индекс 4). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Система измерений, формат единицы и единица скорости (JSON-ключ "measurement"). */
    private final MeasurementProperty mUnits = new MeasurementProperty(UnitKind.SPEED);

    /* Шаблон строки с двумя переменными. */
    private final SpeedTextTemplateProperty mTemplate = new SpeedTextTemplateProperty();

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

    /* Макет по умолчанию: слой 360 x 120, выравнивание снизу/слева, отступы (left, top, right, bottom) = null, 100, 100, null. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(360d, 120d);
    }

    /* Порядок свойств = порядок в панели настроек и в JSON. */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mSpeed,
            mDistance,
            mText,
            mTextAlign,
            mUnits,
            mTemplate
        };
    }

    /* Выравнивание и единицы измерения - в группе "Внешний вид". */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mUnits, PropertyGroup.APPEARANCE);
    }

    /* Скин "compact" меняет только шаблон текста. */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("compact", localized(KEY + ".skin.compact"))
            .set(mTemplate.skinCompact())
            .build()
        };
    }

    /* Рисование: атом скорости, перевод в единицы, подстановка в шаблон, вывод текста. */
    @Override
    public void render(IndicatorContext indicatorContext) {
        SpeedTextContext ctx = (SpeedTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /*
         * Скорость в 1/1000 км/ч. Если сенсор скорости выбран - берётся из него, иначе из сенсора дистанции.
         * Внутри паузы записи (атома нет, но есть пауза) показывается 0, вне записи кадр не рисуется.
         */
        int speedRaw = 0;
        if (ctx.speed.getSensor() != null) {
            SpeedSensorAtom atom = ctx.speed.queryAtom();
            if (atom == null) {
                SensorGap<SpeedSensorAtom> gap = ctx.speed.queryGap();
                if (gap == null) {
                    return;
                }
            } else {
                /* Скорость, линейно интерполированная на время кадра внутри окна атома. */
                speedRaw = atom.calcSpeed(ctx.speed.rawTime);
            }
        } else {
            DistanceSensorAtom atom = ctx.distance.queryAtom();
            if (atom == null) {
                SensorGap<DistanceSensorAtom> gap = ctx.distance.queryGap();
                if (gap == null) {
                    return;
                }
            } else {
                speedRaw = atom.calcSpeed(ctx.distance.rawTime);
            }
        }
        /* Число и подпись единицы по настройкам measurement. */
        UnitValue curr = ctx.units.speedParts(speedRaw * 1000);

        /* Порядок значений совпадает с порядком переменных: currNum, currUnit. */
        String text = ctx.template.makeText(curr.value(), curr.unit());

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.text.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.text.color.value);

        /* Текст выводится по выбранному выравниванию в границах слоя. */
        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /* Шаблон. NAME внутри класса - унаследованное "textTemplate", поэтому ключи локализации ...speedText.textTemplate.* */
    static class SpeedTextTemplateProperty extends TextTemplateProperty {

        private static final String KEY_PROPERTY = KEY + "." + NAME;
        private static final String KEY_PROPERTY_TEMPLATE = KEY_PROPERTY + ".template";
        private static final String KEY_PROPERTY_VAR = KEY_PROPERTY + ".var";

        /* Шаблон по умолчанию из локализации: {currNum} {currUnit}. */
        @Override
        protected String defineTemplate() {
            return localized(KEY_PROPERTY_TEMPLATE + ".default");
        }

        /* Две переменные и их форматы по умолчанию. */
        @Override
        protected Var[] defineVars() {
            return new Var[]{
                new Var("currNum", "%.1f", localized(KEY_PROPERTY_VAR + ".currNum")),
                new Var("currUnit", "%s", localized(KEY_PROPERTY_VAR + ".currUnit"))
            };
        }

        /* Шаблон скина: {currNum}{currUnit} без пробела, форматы не меняются. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Контекст кадра: значения свойств на момент отрисовываемого кадра. */
    public class SpeedTextContext extends IndicatorContext {

        public final SpeedAtomProperty.SensorContext speed;
        public final DistanceSensorProperty.SensorContext distance;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final MeasurementProperty.Context units;
        public final TextTemplateProperty.TextTemplateContext template;

        /* Контексты свойств создаются по кадру (createContext(frame)). */
        public SpeedTextContext(FrameContext frame) {
            super(frame);
            speed = mSpeed.createContext(frame);
            distance = mDistance.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            units = mUnits.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Фабрика контекста, вызывается на каждый кадр. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new SpeedTextContext(frame);
    }
}
```

## Назначение

`SpeedTextIndicator` выводит текущую скорость текстом. Данные берутся из отдельного сенсора скорости, а если он не выбран — из скорости сенсора дистанции (запасной датчик `Distance`). Единицы измерения выбираются свойством `measurement`, вид строки задаётся шаблоном.

## Как работает

**Данные.** `SpeedAtomProperty` (JSON-ключ `Speed`) даёт `ctx.speed`, `DistanceSensorProperty` (JSON-ключ `Distance`, в интерфейсе «Дистанция») — `ctx.distance`. Источник выбирается в `render`: если у `ctx.speed` есть сенсор (`getSensor() != null`), берётся атом `ctx.speed.queryAtom()`, иначе — атом `ctx.distance.queryAtom()` сенсора дистанции. Если атома нет, проверяется пауза записи (`queryGap()`): внутри паузы скорость равна 0 и текст рисуется, а если паузы нет (вне записи) — слой не рисуется. Скорость вычисляется как `atom.calcSpeed(rawTime)` — линейная интерполяция внутри окна атома на сырое время кадра. Результат, умноженный на 1000 (перевод из 1/1000 км/ч в мм/ч), передаётся в `ctx.units.speedParts(...)`, который возвращает пару «число, подпись единицы» (`UnitValue`).

**Настройки.** Шесть свойств в порядке `Speed`, `Distance`, `font`, `textAlign`, `measurement`, `textTemplate`.

- `Distance` — `DistanceSensorProperty`: запасной сенсор, из которого берётся скорость, пока сенсор `Speed` не выбран.
- `font` — `FontColorProperty`, размер 48, белый цвет.
- `textAlign` — `TextAlignProperty`, по умолчанию `CENTER`.
- `measurement` — `MeasurementProperty(UnitKind.SPEED)`: система измерений, формат единицы и единица скорости (км/ч, м/с, ми/ч, узлы, фт/с).
- `textTemplate` — вложенный `SpeedTextTemplateProperty` с переменными `currNum` (`%.1f`) и `currUnit` (`%s`); шаблон по умолчанию `{currNum} {currUnit}`.

В `configureDisplay()` выравнивание и единицы измерения вынесены в группу «Внешний вид».

**Скин.** `compact` подменяет шаблон на `{currNum}{currUnit}` (без пробела); форматы переменных остаются прежними.

**Рисование.** Включается сглаживание, берётся шрифт с учётом `ctx.scale`, ставится цвет шрифта и текст выводится через `ctx.textAlign.drawText(...)`.

## Особенности и ограничения

- Вне записи слой пустой; внутри паузы записи (остановка, автопауза прибора) показывается нулевая скорость, а не последнее значение до паузы.
- Сенсор дистанции используется только при пустом `Speed`: если выбраны оба, скорость берётся из `Speed`, а `Distance` игнорируется.
- Датчик скорости хранит `speed` в 1/1000 км/ч (метрах в час), а конвертер единиц `speedParts(...)` принимает миллиметры в час, поэтому значение перед передачей умножается на 1000.
- При системе измерений «Из глобальных настроек» единица скорости берётся из общих настроек приложения.
- Значения шаблона форматируются через `String.format`; при ошибке формата переменная заменяется пустой строкой.
- Имена свойств (`Speed`, `Distance`, `font`, `textAlign`, `measurement`, `textTemplate`) входят в сохранённый формат: переименование ломает загрузку проектов.
