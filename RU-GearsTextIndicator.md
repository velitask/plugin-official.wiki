# GearsTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-BalanceTextIndicator) | [Следующий](RU-GradeTextIndicator) | [English](GearsTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GearsTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/GearsTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.GearsSensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.GearsAtomProperty;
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

/* Текст с текущей передачей: номера и число зубьев звёзд, передаточное число. */
public class GearsTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "gearsText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик передач (JSON-ключ Gears). */
    private final GearsAtomProperty mGears = new GearsAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final GearsTextTemplateProperty mTemplate = new GearsTextTemplateProperty();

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
            mGears,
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
        GearsTextContext ctx = (GearsTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Отсчёт передач на текущее время кадра: значения дискретные и не интерполируются; если данных нет, кадр остаётся пустым. */
        GearsSensorAtom atom = ctx.gears.queryAtom();
        if (atom == null) {
            return;
        }

        /* Порядок аргументов: front, rear, frontTeeth, rearTeeth, ratio (передаточное число — зубья передней звезды, делённые на зубья задней). */
        String text = ctx.template.makeText(atom.frontGearNum, atom.rearGearNum, atom.frontGear, atom.rearGear, atom.getRatio());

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
    static class GearsTextTemplateProperty extends TextTemplateProperty {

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
                new Var("front", "%d", localized(KEY_PROPERTY_VAR + ".front")),
                new Var("rear", "%d", localized(KEY_PROPERTY_VAR + ".rear")),
                new Var("frontTeeth", "%d", localized(KEY_PROPERTY_VAR + ".frontTeeth")),
                new Var("rearTeeth", "%d", localized(KEY_PROPERTY_VAR + ".rearTeeth")),
                new Var("ratio", "%.2f", localized(KEY_PROPERTY_VAR + ".ratio"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Текст с текущей передачей: номера и число зубьев звёзд, передаточное число. */
    public class GearsTextContext extends IndicatorContext {

        public final GearsAtomProperty.SensorContext gears;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public GearsTextContext(FrameContext frame) {
            super(frame);
            gears = mGears.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new GearsTextContext(frame);
    }
}
```

## Назначение

`GearsTextIndicator` показывает текущую передачу: номера и число зубьев передней и задней звезды и передаточное число. Данные берутся из датчика передач выбранного источника. Датчик есть только у электронных групп: значения восстанавливаются из FIT-событий переключений.

## Как работает

**Данные.** `GearsAtomProperty` создаёт `ctx.gears`. `queryAtom()` даёт `GearsSensorAtom` на время кадра: атом описывает передачу, действующую от одного переключения до следующего, значения дискретные и не интерполируются. Читаются `frontGearNum`, `rearGearNum`, `frontGear`, `rearGear` и `getRatio()`. Если атома нет (пауза или вне записи), `render` ничего не рисует.

**Настройки.** `GearsAtomProperty` (сенсор), `FontColorProperty`, `TextAlignProperty` (по умолчанию `CENTER`) и внутренний `GearsTextTemplateProperty`. Свойства единиц нет. Скин `compact` задаёт шаблон `{front}-{rear}`.

**Рисование.** Строка собирается через `ctx.template.makeText(front, rear, frontTeeth, rearTeeth, ratio)`, затем выставляется сглаживание, шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Нет атома передач (пауза, вне записи или у источника нет электронной группы) — слой пуст.
- Данные есть только у электронных групп, которые передают события переключений.
- Первые четыре переменные рассчитаны на целое (`%d`), `{ratio}` — на дробное (`%.2f`); несовпадение типа даёт пустую подстановку (ошибка форматирования гасится).
- Число переменных в `defineVars()` (пять) должно совпадать с числом аргументов `makeText(...)`.
