# TemperatureTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SlopeSpeedIndicator) | [Следующий](RU-HeartTextIndicator) | [English](TemperatureTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [TemperatureTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/TemperatureTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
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

/* Текст с текущей температурой из температурного сенсора; единицы измерения настраиваются. */
public class TemperatureTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "temperatureText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: температурный сенсор (JSON-ключ Temperature). */
    private final TemperatureAtomProperty mTemperature = new TemperatureAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Единицы измерения температуры: система, формат подписи и шкала. */
    private final MeasurementProperty mUnits = new MeasurementProperty(UnitKind.TEMPERATURE);

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final TemperatureTextTemplateProperty mTemplate = new TemperatureTextTemplateProperty();

    @Override
    public String getName() {
        return NAME;
    }

    /* Название, описание и теги берутся из локализации плагина. */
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

    /* Макет по умолчанию: сверху справа, отступы 100 сверху и справа, размер 360×120. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(360d, 120d);
    }

    /* Порядок свойств определяет порядок настроек и порядок ключей в JSON. */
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

    /* Выравнивание текста и единицы измерения показываются в группе «Внешний вид». */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mUnits, PropertyGroup.APPEARANCE);
    }

    /* Единственный скин «compact» меняет только шаблон текста. */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("compact", localized(KEY + ".skin.compact"))
            .set(mTemplate.skinCompact())
            .build()
        };
    }

    /* Рисует один кадр: читает данные сенсора, собирает строку по шаблону и выводит её. */
    @Override
    public void render(IndicatorContext indicatorContext) {
        TemperatureTextContext ctx = (TemperatureTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Отсчёт сенсора на текущее время кадра; если данных нет, кадр остаётся пустым. */
        TemperatureSensorAtom atom = ctx.temperature.queryAtom();
        if (atom == null) {
            return;
        }

        /* Температура в градусах Цельсия, уточнённая между соседними отсчётами по времени кадра. */
        double celsius = atom.calcTemperature(ctx.temperature.rawTime);
        /* Перевод в выбранную шкалу и подпись единицы согласно формату. */
        UnitValue curr = ctx.units.temperatureParts(celsius);

        /* Порядок аргументов: currNum, currUnit, celsius. */
        String text = ctx.template.makeText(
                curr.value(), curr.unit(), celsius
        );

        /* Сглаживание текста. */
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

        /* Размер шрифта масштабируется вместе со слоем. */
        Font font = ctx.text.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.text.color.value);

        /* Текст размещается внутри слоя по выбранному выравниванию. */
        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /* Шаблон текста этого индикатора: значение по умолчанию, список переменных и скин. */
    static class TemperatureTextTemplateProperty extends TextTemplateProperty {

        private static final String KEY_PROPERTY = KEY + "." + NAME;
        private static final String KEY_PROPERTY_TEMPLATE = KEY_PROPERTY + ".template";
        private static final String KEY_PROPERTY_VAR = KEY_PROPERTY + ".var";

        /* Шаблон по умолчанию берётся из локализации. */
        @Override
        protected String defineTemplate() {
            return localized(KEY_PROPERTY_TEMPLATE + ".default");
        }

        /* Переменные шаблона: имя, формат по умолчанию и пояснение. Порядок должен совпадать с порядком аргументов makeText(...). */
        @Override
        protected Var[] defineVars() {
            return new Var[]{
                new Var("currNum", "%.1f", localized(KEY_PROPERTY_VAR + ".currNum")),
                new Var("currUnit", "%s", localized(KEY_PROPERTY_VAR + ".currUnit")),
                new Var("celsius", "%.1f", localized(KEY_PROPERTY_VAR + ".celsius"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Значения всех свойств, зафиксированные на один кадр. */
    public class TemperatureTextContext extends IndicatorContext {

        public final TemperatureAtomProperty.SensorContext temperature;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final MeasurementProperty.Context units;
        public final TextTemplateProperty.TextTemplateContext template;

        public TemperatureTextContext(FrameContext frame) {
            super(frame);
            temperature = mTemperature.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            units = mUnits.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new TemperatureTextContext(frame);
    }
}
```

## Назначение

`TemperatureTextIndicator` — текстовый индикатор текущей температуры. Значение берётся из температурного сенсора выбранного источника, переводится в выбранную шкалу (Цельсий, Фаренгейт, Кельвин) и вставляется в настраиваемый шаблон. Есть скин «Компактный» без пробела между числом и единицей.

## Как работает

**Данные.** Через `TemperatureAtomProperty` в контексте кадра доступен `ctx.temperature`. `queryAtom()` возвращает `TemperatureSensorAtom` на время кадра (`rawTime`; в режиме предпросмотра время ограничено диапазоном сенсора). Температура берётся как `atom.calcTemperature(ctx.temperature.rawTime)` — линейное уточнение между текущим отсчётом и следующим, в градусах Цельсия. Если отсчёта нет (`atom == null`), `render` ничего не рисует.

**Настройки.** Пять свойств: `TemperatureAtomProperty` (сенсор), `FontColorProperty` (шрифт и цвет), `TextAlignProperty` (выравнивание, по умолчанию `CENTER`), `MeasurementProperty(UnitKind.TEMPERATURE)` (система, формат и шкала температуры) и внутренний `TemperatureTextTemplateProperty` (шаблон). `configureDisplay` относит выравнивание и единицы к группе `PropertyGroup.APPEARANCE`. Единственный скин `compact` задаёт шаблон `{currNum}{currUnit}`.

**Рисование.** Из контекста берутся `Graphics2D` слоя, шрифт (размер умножается на `ctx.scale`) и цвет. Строка собирается через `ctx.template.makeText(curr.value(), curr.unit(), celsius)`, включается сглаживание, и `ctx.textAlign.drawText(...)` выводит текст в прямоугольник `ctx.width × ctx.height`.

## Особенности и ограничения

- Нет данных сенсора — слой пуст (не рисуется даже подпись единицы).
- Формат переменных `%.1f` применяется к `double`; формат целого типа (`%d`) для `{currNum}` и `{celsius}` приведёт к пустой подстановке: ошибка форматирования не бросается наружу, переменная заменяется пустой строкой.
- Количество переменных в `defineVars()` должно совпадать с числом аргументов `makeText(...)` (здесь три), иначе будет исключение.
- Класс шаблона и контекста — внутренние: шаблон `static class`, контекст `public class`.
- При системе измерений «Из глобальных настроек» шкала берётся из общих настроек единиц, а не из свойства температуры.
