# AttitudeTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-OrientationTextIndicator) | [Следующий](RU-PedalEfficiencyTextIndicator) | [English](AttitudeTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [AttitudeTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/AttitudeTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.CurrentAtom;
import com.velitask.sdk.data.AttitudeSensorAtom;
import com.velitask.sdk.properties.AttitudeAtomProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import com.velitask.units.angle.Angle;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Текст с рысканием, тангажом и креном корпуса или подвеса дрона из сенсора углов ориентации. */
public class AttitudeTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "attitudeText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: сенсор углов ориентации; канал (корпус или подвес) выбирается в списке сенсоров (JSON-ключ Attitude). */
    private final AttitudeAtomProperty mAttitude = new AttitudeAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final AttitudeTextTemplateProperty mTemplate = new AttitudeTextTemplateProperty();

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
            mAttitude,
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
        AttitudeTextContext ctx = (AttitudeTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Текущий отсчёт на время кадра; внутри паузы — последний отсчёт перед ней. */
        CurrentAtom<AttitudeSensorAtom> current = ctx.attitude.queryCurrent();
        /* Сам отсчёт: null вне записи. */
        AttitudeSensorAtom atom = current.atom();
        /* Признак: значение взято из паузы, а не из отсчёта. */
        boolean fromGap = current.inPause();
        if (atom == null) {
            return;
        }

        /* Строка по шаблону из значений атома. */
        String text = makeText(ctx, atom, fromGap);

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

    /* Собирает строку: уточняет рыскание, тангаж и крен на время кадра, приводит каждый угол к диапазону (-180°, 180°] и подставляет их и подпись единицы в шаблон. */
    private String makeText(AttitudeTextContext ctx, AttitudeSensorAtom atom, boolean fromGap) {
        long time = fromGap ? atom.getNextTimeRaw() : ctx.attitude.rawTime;
        double yaw = Angle.normalizeDegSigned(atom.calcYaw(time));
        double pitch = Angle.normalizeDegSigned(atom.calcPitch(time));
        double roll = Angle.normalizeDegSigned(atom.calcRoll(time));
        String unit = localized(KEY + ".unit");

        return ctx.template.makeText(yaw, pitch, roll, unit);
    }

    /* Шаблон текста этого индикатора: значение по умолчанию, список переменных и скин. */
    static class AttitudeTextTemplateProperty extends TextTemplateProperty {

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
                new Var("yaw", "%.1f", localized(KEY_PROPERTY_VAR + ".yaw")),
                new Var("pitch", "%.1f", localized(KEY_PROPERTY_VAR + ".pitch")),
                new Var("roll", "%.1f", localized(KEY_PROPERTY_VAR + ".roll")),
                new Var("unit", "%s", localized(KEY_PROPERTY_VAR + ".unit"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Контекст кадра: снимок значений всех свойств на текущее время. */
    public class AttitudeTextContext extends IndicatorContext {

        public final AttitudeAtomProperty.SensorContext attitude;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public AttitudeTextContext(FrameContext frame) {
            super(frame);
            attitude = mAttitude.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new AttitudeTextContext(frame);
    }
}
```

## Назначение

`AttitudeTextIndicator` показывает углы ориентации корпуса или подвеса дрона: рыскание, тангаж и крен, в градусах. Данные берутся из сенсора углов ориентации выбранного источника (сейчас его создаёт импорт телеметрии DJI из файла `.SRT`); вид строки задаётся шаблоном.

## Как работает

**Данные.** `AttitudeAtomProperty` (таблица `sensors_attitude_data`) создаёт `ctx.attitude`. `queryCurrent()` возвращает `CurrentAtom<AttitudeSensorAtom>`: `atom()` — отсчёт на время кадра, `inPause()` — признак паузы. Углы в атоме хранятся в градусах, как записал прибор; `calcYaw`, `calcPitch`, `calcRoll` уточняют их по времени, интерполируя по приращению `*Delta` (кратчайшая дуга между соседними отсчётами, поэтому переход через границу круга не проходит весь круг). Перед показом каждый угол приводится функцией `Angle.normalizeDegSigned` из `velitask.units` к диапазону (−180°, 180°]. Внутри паузы берётся последний отсчёт перед ней, и углы считаются на момент `atom.getNextTimeRaw()` — конец окна этого отсчёта. Если отсчёта нет (вне записи), `render` ничего не рисует.

**Канал.** У сенсора углов несколько каналов: корпус (`aircraft`) и подвес (`gimbal`); основного канала у углов нет. Канал выбирается в списке сенсоров настроек индикатора; по умолчанию берётся первый — корпус, потому что его сенсор создаётся первым.

**Настройки.** Четыре свойства в порядке `Attitude`, `font`, `textAlign`, `textTemplate`. Свойства `measurement` нет: углы всегда в градусах. Скин `compact` задаёт шаблон `{yaw}`.

**Рисование.** Подпись единицы читается из локализации (`KEY + ".unit"`, это «°»), строка собирается через `ctx.template.makeText(yaw, pitch, roll, unit)`, затем выставляются сглаживание, шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Вне записи (нет отсчёта) слой пуст; в паузе показывается значение на конец последнего отсчёта до неё. Отдельной настройки поведения в паузе (как у `GForceTextIndicator`) нет.
- Показываемые углы лежат в диапазоне (−180°, 180°]; значение в базе при этом не меняется. Угол может скачком менять знак на границе диапазона.
- Подпись единицы нельзя изменить свойством; для другой подписи уберите `{unit}` из шаблона и напишите текст сами.
- Формат `%.1f` рассчитан на дробное число: формат `%d` для числовых переменных даст пустую подстановку (ошибка форматирования гасится).
- Число переменных в `defineVars()` (четыре) должно совпадать с числом аргументов `makeText(...)`.
