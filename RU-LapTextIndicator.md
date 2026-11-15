# LapTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-PedalDynamicsTextIndicator) | [Следующий](RU-SpeedTextIndicator) | [English](LapTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [LapTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/LapTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.LapSensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.LapAtomProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Текст с номером текущего круга; доступны общее число кругов и остаток. */
public class LapTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "lapText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик кругов (JSON-ключ Lap). */
    private final LapAtomProperty mLap = new LapAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final LapTextTemplateProperty mTemplate = new LapTextTemplateProperty();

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
            mLap,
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

    /* Единственный скин «full» («Круг N из M») меняет только шаблон текста. */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("full", localized(KEY + ".skin.full"))
            .set(mTemplate.skinFull())
            .build()
        };
    }

    /* Рисует один кадр: читает данные сенсора, собирает строку по шаблону и выводит её. */
    @Override
    public void render(IndicatorContext indicatorContext) {
        LapTextContext ctx = (LapTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Отсчёт сенсора на текущее время кадра; если данных нет, кадр остаётся пустым. */
        LapSensorAtom atom = ctx.lap.queryAtom();
        if (atom == null) {
            return;
        }

        /* Индекс текущего круга в момент кадра. */
        int lap = atom.lapIndex;
        /* Последний круг датчика — отсюда общее число и остаток. */
        LapSensorAtom last = ctx.lap.queryLast();
        int lastIndex = last != null ? last.lapIndex : lap;
        /* Всего кругов = индекс последнего + 1. */
        int total = lastIndex + 1;
        /* Осталось кругов; не бывает отрицательным. */
        int left = Math.max(0, lastIndex - lap);
        /* Порядок аргументов: lap, total, left. */
        String text = ctx.template.makeText(lap, total, left);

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
    static class LapTextTemplateProperty extends TextTemplateProperty {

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
                new Var("lap", "%d", localized(KEY_PROPERTY_VAR + ".lap")),
                new Var("total", "%d", localized(KEY_PROPERTY_VAR + ".total")),
                new Var("left", "%d", localized(KEY_PROPERTY_VAR + ".left"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinFull() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".full"));
        }
    }

    /* Значения всех свойств, зафиксированные на один кадр. */
    public class LapTextContext extends IndicatorContext {

        public final LapAtomProperty.SensorContext lap;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public LapTextContext(FrameContext frame) {
            super(frame);
            lap = mLap.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new LapTextContext(frame);
    }
}
```

## Назначение

`LapTextIndicator` показывает номер текущего круга и, по желанию, общее число кругов и остаток. Данные берутся из датчика кругов выбранного источника. По умолчанию выводится только `{lap}`; скин «Круг N из M» задаёт `Круг {lap} из {total}`.

## Как работает

**Данные.** `LapAtomProperty` создаёт `ctx.lap`. `queryAtom()` возвращает `LapSensorAtom`, действующий на время кадра, из него читается `lapIndex`. `queryLast()` возвращает последний круг датчика (`LAST`-менеджер с кэшем из одного значения). Из них считаются `total = lastIndex + 1` и `left = max(0, lastIndex - lap)`; если последнего круга нет, `lastIndex` равен текущему индексу. Дробных значений нет — все данные целые.

**Настройки.** Четыре свойства: `LapAtomProperty`, `FontColorProperty`, `TextAlignProperty` (по умолчанию `CENTER`) и внутренний `LapTextTemplateProperty` с тремя переменными. Свойства единиц нет. Скин называется `full` и задаёт шаблон `Круг {lap} из {total}`.

**Рисование.** Строка собирается через `ctx.template.makeText(lap, total, left)`, затем выставляются сглаживание, шрифт (размер умножается на `ctx.scale`), цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Нет отсчёта круга в данный момент — слой пуст.
- Нумерация зависит от данных: в загрузчиках FIT/TCX индекс круга начинается с нуля (`mLapCounter++`), как и в детекторе кругов по геоданным. Расчёт `total = lastIndex + 1` предполагает ту же нумерацию с нуля, поэтому `{lap}` для первого круга равен `0`, а в скине «Круг N из M» первый круг выглядит как «Круг 0 из N». Это поведение кода, а не настройки.
- Форматы переменных — только целые (`%d`): форматы с плавающей точкой дают пустую подстановку.
- Число переменных в `defineVars()` (три) должно совпадать с числом аргументов `makeText(...)`.
- Единственный индикатор этой группы, где скин называется `full`, а не `compact`.
