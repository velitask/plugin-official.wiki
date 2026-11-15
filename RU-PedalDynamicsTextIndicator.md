# PedalDynamicsTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-PedalSmoothnessTextIndicator) | [Следующий](RU-LapTextIndicator) | [English](PedalDynamicsTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [PedalDynamicsTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/PedalDynamicsTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.PedalDynamicsSensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PedalDynamicsAtomProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Текст с динамикой педалирования одной ноги: смещение точки давления и углы фазы и пика мощности. */
public class PedalDynamicsTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "pedalDynamicsText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик динамики педалирования; нога определяется выбранным сенсором (JSON-ключ PedalDynamics). */
    private final PedalDynamicsAtomProperty mDynamics = new PedalDynamicsAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final PedalDynamicsTextTemplateProperty mTemplate = new PedalDynamicsTextTemplateProperty();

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
            mDynamics,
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
        PedalDynamicsTextContext ctx = (PedalDynamicsTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Отсчёт на текущее время кадра; если данных нет, кадр остаётся пустым. */
        PedalDynamicsSensorAtom atom = ctx.dynamics.queryAtom();
        if (atom == null) {
            return;
        }

        /* Смещение точки давления в миллиметрах, уточнённое между соседними отсчётами по времени кадра. */
        int pco = atom.calcPcoMm(ctx.dynamics.rawTime);
        /* Порядок аргументов: pco, phaseStart, phaseEnd, peakStart, peakEnd; углы фазы и пика — ступенчатые значения, округляются до целых градусов. */
        String text = ctx.template.makeText(pco, (int) Math.round(atom.phaseStartDeg), (int) Math.round(atom.phaseEndDeg), (int) Math.round(atom.peakStartDeg), (int) Math.round(atom.peakEndDeg));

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
    static class PedalDynamicsTextTemplateProperty extends TextTemplateProperty {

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
                new Var("pco", "%d", localized(KEY_PROPERTY_VAR + ".pco")),
                new Var("phaseStart", "%d", localized(KEY_PROPERTY_VAR + ".phaseStart")),
                new Var("phaseEnd", "%d", localized(KEY_PROPERTY_VAR + ".phaseEnd")),
                new Var("peakStart", "%d", localized(KEY_PROPERTY_VAR + ".peakStart")),
                new Var("peakEnd", "%d", localized(KEY_PROPERTY_VAR + ".peakEnd"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Текст с динамикой педалирования одной ноги: смещение точки давления и углы фазы и пика мощности. */
    public class PedalDynamicsTextContext extends IndicatorContext {

        public final PedalDynamicsAtomProperty.SensorContext dynamics;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public PedalDynamicsTextContext(FrameContext frame) {
            super(frame);
            dynamics = mDynamics.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new PedalDynamicsTextContext(frame);
    }
}
```

## Назначение

`PedalDynamicsTextIndicator` показывает динамику педалирования одной ноги: смещение точки давления (PCO) в миллиметрах, углы фазы мощности и углы её пика в градусах. Нога определяется выбранным сенсором. Данные есть только у педалей-измерителей мощности, которые записывают эти поля (FIT).

## Как работает

**Данные.** `PedalDynamicsAtomProperty` создаёт `ctx.dynamics`. `queryAtom()` даёт `PedalDynamicsSensorAtom` на время кадра: `atom.calcPcoMm(ctx.dynamics.rawTime)` линейно уточняет смещение между отсчётами, а углы `phaseStartDeg`, `phaseEndDeg`, `peakStartDeg`, `peakEndDeg` берутся как есть (углы не интерполируются, чтобы не получать ложных значений на переходе через 360°). Индикатор не знает про каналы ног: сенсор выбирается в свойстве. Если отсчёта нет (пауза или вне записи), `render` ничего не рисует.

**Настройки.** `PedalDynamicsAtomProperty` (сенсор), `FontColorProperty`, `TextAlignProperty` (по умолчанию `CENTER`) и внутренний `PedalDynamicsTextTemplateProperty`. Свойства единиц нет: «мм» и «°» входят в шаблон по умолчанию как обычный текст. Скин `compact` задаёт шаблон `{pco}`.

**Рисование.** Значения приводятся к целым числам, строка собирается через `ctx.template.makeText(pco, phaseStart, phaseEnd, peakStart, peakEnd)`, затем выставляется сглаживание, шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Нет данных датчика, пауза или вне записи — слой пуст.
- Данные есть только у педалей-измерителей мощности, которые записывают эти поля (FIT).
- Показывается одна нога — та, чей сенсор выбран; для второй ноги нужен второй индикатор.
- Форматы `%d` рассчитаны на целое: форматы с плавающей точкой (`%.1f`) дадут пустую подстановку (ошибка форматирования гасится).
- Подписи «мм» и «°» в шаблоне — обычный текст: шаблон по умолчанию зависит от языка, но уже сохранённый шаблон остаётся прежним.
- Число переменных в `defineVars()` (пять) должно совпадать с числом аргументов `makeText(...)`.
