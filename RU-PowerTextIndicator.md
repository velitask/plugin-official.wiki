# PowerTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-HeartTextIndicator) | [Следующий](RU-BalanceTextIndicator) | [English](PowerTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [PowerTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/PowerTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.CyclingPowerSensorAtom;
import com.velitask.sdk.properties.CyclingPowerAtomProperty;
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

/* Текст с текущей мощностью райдера из датчика мощности. */
public class PowerTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "powerText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик мощности (JSON-ключ CyclingPower). */
    private final CyclingPowerAtomProperty mPower = new CyclingPowerAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final PowerTextTemplateProperty mTemplate = new PowerTextTemplateProperty();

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

    /* Макет по умолчанию: сверху справа, отступы 100 сверху и справа, размер 320×120. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(320d, 120d);
    }

    /* Порядок свойств определяет порядок настроек и порядок ключей в JSON. */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mPower,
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
        PowerTextContext ctx = (PowerTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Отсчёт сенсора на текущее время кадра; если данных нет, кадр остаётся пустым. */
        CyclingPowerSensorAtom atom = ctx.power.queryAtom();
        if (atom == null) {
            return;
        }

        /* Мощность в ваттах, уточнённая между соседними отсчётами (целое число). */
        int power = atom.calcPower(ctx.power.rawTime);
        /* Подпись единицы зависит от языка плагина. */
        String unit = localized(KEY + ".unit");
        /* Порядок аргументов: currNum, currUnit. */
        String text = ctx.template.makeText(power, unit);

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
    static class PowerTextTemplateProperty extends TextTemplateProperty {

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
    public class PowerTextContext extends IndicatorContext {

        public final CyclingPowerAtomProperty.SensorContext power;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public PowerTextContext(FrameContext frame) {
            super(frame);
            power = mPower.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new PowerTextContext(frame);
    }
}
```

## Назначение

`PowerTextIndicator` показывает текущую мощность райдера в ваттах. Данные берутся из датчика мощности (`SensorType.CYCLING_POWER`) выбранного источника. Подпись единицы («Вт» / `W`) определяется языком плагина и не настраивается.

## Как работает

**Данные.** `CyclingPowerAtomProperty` создаёт `ctx.power`. `queryAtom()` даёт `CyclingPowerSensorAtom` на время кадра; `atom.calcPower(ctx.power.rawTime)` возвращает целую мощность, линейно уточнённую между текущим и следующим отсчётом. Если отсчёта нет, `render` ничего не рисует.

**Настройки.** Четыре свойства: `CyclingPowerAtomProperty` (сенсор, JSON-ключ `CyclingPower`), `FontColorProperty`, `TextAlignProperty` (по умолчанию `CENTER`) и внутренний `PowerTextTemplateProperty`. Свойства единиц нет. Скин `compact` задаёт шаблон `{currNum}{currUnit}`.

**Рисование.** Подпись единицы читается из локализации (`KEY + ".unit"`), строка собирается через `ctx.template.makeText(power, unit)`, затем выставляются сглаживание, шрифт (размер умножается на `ctx.scale`), цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Нет данных датчика — слой пуст.
- Имя Java-поля свойства сенсора — `mPower`, а JSON-ключ — `CyclingPower` (имя берётся из SDK-свойства).
- Формат `%d` рассчитан на целое: форматы с плавающей точкой для `{currNum}` дадут пустую подстановку.
- Число переменных в `defineVars()` (две) должно совпадать с числом аргументов `makeText(...)`.
