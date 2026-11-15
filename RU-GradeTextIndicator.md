# GradeTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-GearsTextIndicator) | [Следующий](RU-GForceIndicator) | [English](GradeTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GradeTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/GradeTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.CurrentAtom;
import com.velitask.sdk.data.GradeSensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.GradeAtomProperty;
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

/* Текст с уклоном, который записал сам прибор (отдельный датчик, не вычисленный по высоте и дистанции). */
public class GradeTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "gradeText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик уклона прибора (JSON-ключ Grade). */
    private final GradeAtomProperty mGrade = new GradeAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final GradeTextTemplateProperty mTemplate = new GradeTextTemplateProperty();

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
            mGrade,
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
        GradeTextContext ctx = (GradeTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Текущий отсчёт на время кадра; внутри паузы — последний отсчёт перед ней. */
        CurrentAtom<GradeSensorAtom> current = ctx.grade.queryCurrent();
        /* Сам отсчёт: null вне записи. */
        GradeSensorAtom atom = current.atom();
        /* Признак: значение взято из паузы, а не из отсчёта. */
        boolean fromGap = current.inPause();
        if (atom == null) {
            return;
        }

        /* В паузе — значение в конце окна последнего отсчёта до паузы, иначе уклон, уточнённый по времени кадра. */
        double grade = fromGap
                ? atom.getNextGradePercent()
                : atom.calcGradePercent(ctx.grade.rawTime);
        /* Подпись единицы («%») зависит от языка плагина. */
        String unit = localized(KEY + ".unit");
        /* Порядок аргументов: currNum, currUnit. */
        String text = ctx.template.makeText(grade, unit);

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
    static class GradeTextTemplateProperty extends TextTemplateProperty {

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
                new Var("currUnit", "%s", localized(KEY_PROPERTY_VAR + ".currUnit"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Текст с уклоном, который записал сам прибор (отдельный датчик, не вычисленный по высоте и дистанции). */
    public class GradeTextContext extends IndicatorContext {

        public final GradeAtomProperty.SensorContext grade;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public GradeTextContext(FrameContext frame) {
            super(frame);
            grade = mGrade.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new GradeTextContext(frame);
    }
}
```

## Назначение

`GradeTextIndicator` показывает уклон, записанный самим прибором (отдельный датчик, не вычисленный по высоте и дистанции), в процентах. Данные берутся из датчика уклона прибора выбранного источника.

## Как работает

**Данные.** `GradeAtomProperty` создаёт `ctx.grade`. `queryCurrent()` возвращает `CurrentAtom<GradeSensorAtom>`: `atom()` — отсчёт уклона на время кадра, `inPause()` — признак паузы. Внутри записи это отсчёт, покрывающий время кадра, и `atom.calcGradePercent(ctx.grade.rawTime)` линейно уточняет уклон между текущим и следующим отсчётом. Внутри паузы это последний отсчёт перед ней, из него читается значение в конце его окна, `atom.getNextGradePercent()` (последнее значение перед паузой показывает так же `SlopeTextIndicator`). Если отсчёта нет (вне записи), `render` ничего не рисует.

**Настройки.** `GradeAtomProperty` (сенсор), `FontColorProperty`, `TextAlignProperty` (по умолчанию `CENTER`) и внутренний `GradeTextTemplateProperty`. Скин `compact` задаёт шаблон `{currNum}{currUnit}`.

**Рисование.** Подпись единицы читается из локализации (`KEY + ".unit"`, это «%»), строка собирается через `ctx.template.makeText(grade, unit)`, затем выставляется сглаживание, шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Вне записи (нет ни атома, ни паузы) — слой пуст; в паузе показывается значение в конце последнего отсчёта до неё.
- Уклон прибора — отдельный датчик: он не совпадает с уклоном, который вычисляется по высоте и дистанции.
- Формат `%.1f` рассчитан на дробное число: формат `%d` для `{currNum}` даст пустую подстановку (ошибка форматирования гасится).
- Подпись единицы нельзя изменить свойством; для другой подписи уберите `{currUnit}` из шаблона и напишите текст сами.
- Число переменных в `defineVars()` (две) должно совпадать с числом аргументов `makeText(...)`.
