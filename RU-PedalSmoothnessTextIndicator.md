# PedalSmoothnessTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-PedalEfficiencyTextIndicator) | [Следующий](RU-PedalDynamicsTextIndicator) | [English](PedalSmoothnessTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [PedalSmoothnessTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/PedalSmoothnessTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.PedalSmoothnessSensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PedalSmoothnessAtomProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Текст с общей плавностью педалирования. */
public class PedalSmoothnessTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "pedalSmoothnessText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик плавности педалирования (JSON-ключ PedalSmoothness). */
    private final PedalSmoothnessAtomProperty mSmoothness = new PedalSmoothnessAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final PedalSmoothnessTextTemplateProperty mTemplate = new PedalSmoothnessTextTemplateProperty();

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
            mSmoothness,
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
        PedalSmoothnessTextContext ctx = (PedalSmoothnessTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Отсчёт на текущее время кадра; если данных нет, кадр остаётся пустым. */
        PedalSmoothnessSensorAtom atom = ctx.smoothness.queryAtom();
        if (atom == null) {
            return;
        }

        /* Плавность педалирования, уточнённая по времени кадра и округлённая до целых процентов. */
        int ps = (int) Math.round(atom.calcSmoothnessPercent(ctx.smoothness.rawTime));
        /* Порядок аргументов: ps. */
        String text = ctx.template.makeText(ps);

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
    static class PedalSmoothnessTextTemplateProperty extends TextTemplateProperty {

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
                new Var("ps", "%d", localized(KEY_PROPERTY_VAR + ".ps"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Текст с общей плавностью педалирования. */
    public class PedalSmoothnessTextContext extends IndicatorContext {

        public final PedalSmoothnessAtomProperty.SensorContext smoothness;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public PedalSmoothnessTextContext(FrameContext frame) {
            super(frame);
            smoothness = mSmoothness.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new PedalSmoothnessTextContext(frame);
    }
}
```

## Назначение

`PedalSmoothnessTextIndicator` показывает общую плавность педалирования в процентах. Датчик плавности один на источник и отдельных каналов ног не имеет. Данные есть только у педалей-измерителей мощности, которые записывают эти поля (FIT).

## Как работает

**Данные.** `PedalSmoothnessAtomProperty` создаёт `ctx.smoothness`. `queryAtom()` даёт `PedalSmoothnessSensorAtom` на время кадра; `atom.calcSmoothnessPercent(ctx.smoothness.rawTime)` линейно уточняет значение между текущим и следующим отсчётом. Датчик плавности без каналов ног: показывается общая плавность выбранного сенсора. Если отсчёта нет (пауза или вне записи), `render` ничего не рисует.

**Настройки.** `PedalSmoothnessAtomProperty` (сенсор), `FontColorProperty`, `TextAlignProperty` (по умолчанию `CENTER`) и внутренний `PedalSmoothnessTextTemplateProperty`. Свойства единиц нет. Скин `compact` задаёт шаблон `{ps}%`.

**Рисование.** Значение приводится к целому числу, строка собирается через `ctx.template.makeText(ps)`, затем выставляется сглаживание, шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Нет данных датчика, пауза или вне записи — слой пуст.
- Данные есть только у педалей-измерителей мощности, которые записывают эти поля (FIT).
- Формат `%d` рассчитан на целое: форматы с плавающей точкой (`%.1f`) дадут пустую подстановку (ошибка форматирования гасится).
- Знак процента в шаблоне — обычный текст, его нужно писать самому (`{ps}%`).
- Число переменных в `defineVars()` (одна) должно совпадать с числом аргументов `makeText(...)`.
