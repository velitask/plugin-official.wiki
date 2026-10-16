# HeartTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-TemperatureTextIndicator) | [Следующий](RU-PowerTextIndicator) | [English](HeartTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [HeartTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/HeartTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.HeartSensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.HeartAtomProperty;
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

/* Текст с текущим пульсом из пульсометра. */
public class HeartTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "heartText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик пульса (JSON-ключ Heart). */
    private final HeartAtomProperty mHeart = new HeartAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final HeartTextTemplateProperty mTemplate = new HeartTextTemplateProperty();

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
            mHeart,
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
        HeartTextContext ctx = (HeartTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Отсчёт сенсора на текущее время кадра; если данных нет, кадр остаётся пустым. */
        HeartSensorAtom atom = ctx.heart.queryAtom();
        if (atom == null) {
            return;
        }

        /* Пульс, уточнённый между соседними отсчётами по времени кадра (целое число). */
        int hr = atom.calcHr(ctx.heart.rawTime);
        /* Подпись единицы зависит от языка плагина. */
        String unit = localized(KEY + ".unit");
        /* Порядок аргументов: currNum, currUnit. */
        String text = ctx.template.makeText(hr, unit);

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
    static class HeartTextTemplateProperty extends TextTemplateProperty {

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
                new Var("currNum", "%d", localized(KEY_PROPERTY_VAR + ".currNum")),
                new Var("currUnit", "%s", localized(KEY_PROPERTY_VAR + ".currUnit"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Значения всех свойств, зафиксированные на один кадр. */
    public class HeartTextContext extends IndicatorContext {

        public final HeartAtomProperty.SensorContext heart;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public HeartTextContext(FrameContext frame) {
            super(frame);
            heart = mHeart.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new HeartTextContext(frame);
    }
}
```

## Назначение

`HeartTextIndicator` показывает текущий пульс числом с подписью единицы. Данные берутся из датчика пульса выбранного источника. Единицы не настраиваются: подпись «уд/мин» (или `bpm`) определяется языком плагина.

## Как работает

**Данные.** `HeartAtomProperty` создаёт `ctx.heart`. `queryAtom()` даёт `HeartSensorAtom` на время кадра; `atom.calcHr(ctx.heart.rawTime)` возвращает целый пульс, линейно уточнённый между текущим и следующим отсчётом (дробная часть отбрасывается). Если отсчёта нет, `render` ничего не рисует.

**Настройки.** Четыре свойства: `HeartAtomProperty` (сенсор), `FontColorProperty`, `TextAlignProperty` (по умолчанию `CENTER`) и внутренний `HeartTextTemplateProperty`. В отличие от температуры, свойства единиц нет. Скин `compact` задаёт шаблон `{currNum}{currUnit}`.

**Рисование.** Подпись единицы читается из локализации (`KEY + ".unit"`), строка собирается через `ctx.template.makeText(hr, unit)`, затем выставляется сглаживание, шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Нет данных датчика — слой пуст.
- Формат `%d` рассчитан на целое: форматы с плавающей точкой (`%.1f`) для `{currNum}` дадут пустую подстановку (ошибка форматирования гасится).
- Подпись единицы нельзя изменить свойством; для другой подписи уберите `{currUnit}` из шаблона и напишите текст сами.
- Число переменных в `defineVars()` (две) должно совпадать с числом аргументов `makeText(...)`.
