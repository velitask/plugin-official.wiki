# BalanceTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-PowerTextIndicator) | [Следующий](RU-GearsTextIndicator) | [English](BalanceTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [BalanceTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/BalanceTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.PowerBalanceSensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PowerBalanceAtomProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Текст с балансом мощности между левой и правой ногой из датчика баланса мощности. */
public class BalanceTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "balanceText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик баланса мощности (JSON-ключ PowerBalance). */
    private final PowerBalanceAtomProperty mBalance = new PowerBalanceAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final BalanceTextTemplateProperty mTemplate = new BalanceTextTemplateProperty();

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
            mBalance,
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
        BalanceTextContext ctx = (BalanceTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Отсчёт баланса на текущее время кадра; если данных нет, кадр остаётся пустым. */
        PowerBalanceSensorAtom atom = ctx.balance.queryAtom();
        if (atom == null) {
            return;
        }

        /* Доля правой ноги, уточнённая между соседними отсчётами по времени кадра. */
        double right = atom.calcRightPercent(ctx.balance.rawTime);
        /* Проценты округляются до целых; доля левой ноги — 100 минус доля правой. */
        int rightPct = (int) Math.round(right);
        int leftPct = (int) Math.round(100d - right);
        /* Порядок аргументов: left, right. */
        String text = ctx.template.makeText(leftPct, rightPct);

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
    static class BalanceTextTemplateProperty extends TextTemplateProperty {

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
                new Var("left", "%d", localized(KEY_PROPERTY_VAR + ".left")),
                new Var("right", "%d", localized(KEY_PROPERTY_VAR + ".right"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Текст с балансом мощности между левой и правой ногой из датчика баланса мощности. */
    public class BalanceTextContext extends IndicatorContext {

        public final PowerBalanceAtomProperty.SensorContext balance;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public BalanceTextContext(FrameContext frame) {
            super(frame);
            balance = mBalance.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new BalanceTextContext(frame);
    }
}
```

## Назначение

`BalanceTextIndicator` показывает баланс мощности между ногами: долю левой и правой ноги в процентах. Данные берутся из датчика баланса мощности выбранного источника. Значение приходит только от измерителей мощности, которые передают баланс (FIT).

## Как работает

**Данные.** `PowerBalanceAtomProperty` создаёт `ctx.balance`. `queryAtom()` даёт `PowerBalanceSensorAtom` на время кадра; в атоме хранится доля правой ноги, а `atom.calcRightPercent(ctx.balance.rawTime)` линейно уточняет её между текущим и следующим отсчётом. Доля левой ноги вычисляется как 100 минус доля правой. Если отсчёта нет (пауза или вне записи), `render` ничего не рисует.

**Настройки.** `PowerBalanceAtomProperty` (сенсор), `FontColorProperty`, `TextAlignProperty` (по умолчанию `CENTER`) и внутренний `BalanceTextTemplateProperty`. Свойства единиц нет. Скин `compact` задаёт шаблон `{left}/{right}`.

**Рисование.** Доли правой и левой ноги приводятся к целым числам, строка собирается через `ctx.template.makeText(left, right)`, затем выставляется сглаживание, шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Нет данных датчика, пауза или вне записи — слой пуст.
- Данные есть только у педалей-измерителей мощности, которые передают баланс; у остальных датчика баланса нет.
- Форматы `%d` рассчитаны на целое: форматы с плавающей точкой (`%.1f`) дадут пустую подстановку (ошибка форматирования гасится).
- Число переменных в `defineVars()` (две) должно совпадать с числом аргументов `makeText(...)`.
