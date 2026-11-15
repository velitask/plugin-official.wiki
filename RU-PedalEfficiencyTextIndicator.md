# PedalEfficiencyTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-AttitudeTextIndicator) | [Следующий](RU-PedalSmoothnessTextIndicator) | [English](PedalEfficiencyTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [PedalEfficiencyTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/PedalEfficiencyTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.PedalEfficiencySensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PedalEfficiencyAtomProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Текст с эффективностью усилия и плавностью педалирования одной ноги. */
public class PedalEfficiencyTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "pedalEfficiencyText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик эффективности педалирования; нога определяется выбранным сенсором (JSON-ключ PedalEfficiency). */
    private final PedalEfficiencyAtomProperty mEfficiency = new PedalEfficiencyAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final PedalEfficiencyTextTemplateProperty mTemplate = new PedalEfficiencyTextTemplateProperty();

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

    /* Макет по умолчанию: сверху слева, отступы 100 сверху и справа, размер 320×120. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(320d, 120d);
    }

    /* Порядок свойств определяет порядок настроек и порядок ключей в JSON. */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mEfficiency,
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
        PedalEfficiencyTextContext ctx = (PedalEfficiencyTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Отсчёт на текущее время кадра; если данных нет, кадр остаётся пустым. */
        PedalEfficiencySensorAtom atom = ctx.efficiency.queryAtom();
        if (atom == null) {
            return;
        }

        /* Эффективность усилия, уточнённая по времени кадра и округлённая до целых процентов. */
        int te = (int) Math.round(atom.calcEffectivenessPercent(ctx.efficiency.rawTime));
        /* Плавность педалирования, уточнённая по времени кадра и округлённая до целых процентов. */
        int ps = (int) Math.round(atom.calcSmoothnessPercent(ctx.efficiency.rawTime));
        /* Порядок аргументов: te, ps. */
        String text = ctx.template.makeText(te, ps);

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
    static class PedalEfficiencyTextTemplateProperty extends TextTemplateProperty {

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
                new Var("te", "%d", localized(KEY_PROPERTY_VAR + ".te")),
                new Var("ps", "%d", localized(KEY_PROPERTY_VAR + ".ps"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Текст с эффективностью усилия и плавностью педалирования одной ноги. */
    public class PedalEfficiencyTextContext extends IndicatorContext {

        public final PedalEfficiencyAtomProperty.SensorContext efficiency;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public PedalEfficiencyTextContext(FrameContext frame) {
            super(frame);
            efficiency = mEfficiency.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new PedalEfficiencyTextContext(frame);
    }
}
```

## Назначение

`PedalEfficiencyTextIndicator` показывает эффективность педалирования одной ноги: эффективность усилия и плавность в процентах. Нога определяется выбранным сенсором. Данные есть только у педалей-измерителей мощности, которые записывают эти поля (FIT).

## Как работает

**Данные.** `PedalEfficiencyAtomProperty` создаёт `ctx.efficiency`. `queryAtom()` даёт `PedalEfficiencySensorAtom` на время кадра; `calcEffectivenessPercent(...)` и `calcSmoothnessPercent(...)` линейно уточняют значения между текущим и следующим отсчётом. Индикатор не знает про каналы ног: нога выбирается выбором сенсора в свойстве. Если отсчёта нет (пауза или вне записи), `render` ничего не рисует.

**Настройки.** `PedalEfficiencyAtomProperty` (сенсор), `FontColorProperty`, `TextAlignProperty` (по умолчанию `CENTER`) и внутренний `PedalEfficiencyTextTemplateProperty`. Свойства единиц нет. Скин `compact` задаёт шаблон `{te}/{ps}`.

**Рисование.** Значения приводятся к целым числам, строка собирается через `ctx.template.makeText(te, ps)`, затем выставляется сглаживание, шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Нет данных датчика, пауза или вне записи — слой пуст.
- Данные есть только у педалей-измерителей мощности, которые записывают эти поля (FIT).
- Показывается одна нога — та, чей сенсор выбран; для второй ноги нужен второй индикатор.
- Форматы `%d` рассчитаны на целое: форматы с плавающей точкой (`%.1f`) дадут пустую подстановку (ошибка форматирования гасится).
- Число переменных в `defineVars()` (две) должно совпадать с числом аргументов `makeText(...)`.
