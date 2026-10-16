# CadenceTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SpeedTextIndicator) | [Следующий](RU-TimeTextIndicator) | [English](CadenceTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [CadenceTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/CadenceTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.CadencSensorAtom;
import com.velitask.sdk.properties.CadenceAtomProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Текст с текущим каденсом педалей. */
public class CadenceTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "cadenceText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик каденса (JSON-ключ Cadence). */
    private final CadenceAtomProperty mCadence = new CadenceAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final CadenceTextTemplateProperty mTemplate = new CadenceTextTemplateProperty();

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

    /* Макет по умолчанию: снизу справа, отступы 100 сверху и справа, размер 320×120. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(320d, 120d);
    }

    /* Порядок свойств определяет порядок настроек и порядок ключей в JSON. */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mCadence,
            mText,
            mTextAlign,
            mTemplate
        };
    }

    /* Выравнивание текста показывается в группе «Внешний вид». */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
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
        CadenceTextContext ctx = (CadenceTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Отсчёт сенсора на текущее время кадра; если данных нет, кадр остаётся пустым. */
        CadencSensorAtom atom = ctx.cadence.queryAtom();
        if (atom == null) {
            return;
        }

        /* Каденс в оборотах в минуту, уточнённый между соседними отсчётами. */
        double rpm = atom.calcRpm(ctx.cadence.rawTime);
        /* Подпись единицы зависит от языка плагина. */
        String unit = localized(KEY + ".unit");
        /* Порядок аргументов: currNum, currUnit. */
        String text = ctx.template.makeText(rpm, unit);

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
    static class CadenceTextTemplateProperty extends TextTemplateProperty {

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
                new Var("currNum", "%.0f", localized(KEY_PROPERTY_VAR + ".currNum")),
                new Var("currUnit", "%s", localized(KEY_PROPERTY_VAR + ".currUnit"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Значения всех свойств, зафиксированные на один кадр. */
    public class CadenceTextContext extends IndicatorContext {

        public final CadenceAtomProperty.SensorContext cadence;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public CadenceTextContext(FrameContext frame) {
            super(frame);
            cadence = mCadence.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new CadenceTextContext(frame);
    }
}
```

## Назначение

`CadenceTextIndicator` показывает текущий каденс педалей в оборотах в минуту. Данные берутся из датчика каденса (`SensorType.CADENC`) выбранного источника. Подпись единицы («об/мин» / `rpm`) определяется языком плагина и не настраивается.

## Как работает

**Данные.** `CadenceAtomProperty` создаёт `ctx.cadence`. `queryAtom()` даёт `CadencSensorAtom` (в SDK класс называется именно так) на время кадра; `atom.calcRpm(ctx.cadence.rawTime)` возвращает `double`, линейно уточнённый между текущим и следующим отсчётом. Если отсчёта нет, `render` ничего не рисует.

**Настройки.** Четыре свойства: `CadenceAtomProperty`, `FontColorProperty`, `TextAlignProperty` (по умолчанию `CENTER`) и внутренний `CadenceTextTemplateProperty`. Свойства единиц нет. Формат `{currNum}` по умолчанию — `%.0f`. Скин `compact` задаёт шаблон `{currNum}{currUnit}`.

**Рисование.** Подпись единицы читается из локализации (`KEY + ".unit"`), строка собирается через `ctx.template.makeText(rpm, unit)`, затем выставляются сглаживание, шрифт (размер умножается на `ctx.scale`), цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Нет данных датчика — слой пуст.
- Значение — `double`: формат с плавающей точкой (`%.0f`, `%.1f`) работает, целочисленный `%d` даст пустую подстановку.
- Макет по умолчанию прижимает слой к нижнему краю (`VerticalAlign.BOTTOM`), в отличие от остальных текстовых датчиков.
- Число переменных в `defineVars()` (две) должно совпадать с числом аргументов `makeText(...)`.
