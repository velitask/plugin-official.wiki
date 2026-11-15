# OrientationTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-GyroscopeTextIndicator) | [Следующий](RU-AttitudeTextIndicator) | [English](OrientationTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [OrientationTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/OrientationTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.CurrentAtom;
import com.velitask.sdk.data.OrientationSensorAtom;
import com.velitask.sdk.properties.OrientationAtomProperty;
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

/* Текст с креном, тангажом и рысканием камеры, рассчитанными из датчика ориентации. */
public class OrientationTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "orientationText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик ориентации (кватернион поворота камеры) (JSON-ключ Orientation). */
    private final OrientationAtomProperty mOrientation = new OrientationAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final OrientationTextTemplateProperty mTemplate = new OrientationTextTemplateProperty();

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
            mOrientation,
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
        OrientationTextContext ctx = (OrientationTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Текущий отсчёт на время кадра; внутри паузы — последний отсчёт перед ней. */
        CurrentAtom<OrientationSensorAtom> current = ctx.orientation.queryCurrent();
        /* Сам отсчёт: null вне записи. */
        OrientationSensorAtom atom = current.atom();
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

    /* Собирает строку: переводит кватернион в углы крена, тангажа и рыскания (градусы) и подставляет их и подпись единицы в шаблон. */
    private String makeText(OrientationTextContext ctx, OrientationSensorAtom atom, boolean fromGap) {
        long time = fromGap ? atom.getNextTimeRaw() : ctx.orientation.rawTime;
        double[] angles = OrientationAtomProperty.anglesDeg(atom, time);
        String unit = localized(KEY + ".unit");

        return ctx.template.makeText(angles[0], angles[1], angles[2], unit);
    }

    /* Шаблон текста этого индикатора: значение по умолчанию, список переменных и скин. */
    static class OrientationTextTemplateProperty extends TextTemplateProperty {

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
                new Var("roll", "%.1f", localized(KEY_PROPERTY_VAR + ".roll")),
                new Var("pitch", "%.1f", localized(KEY_PROPERTY_VAR + ".pitch")),
                new Var("yaw", "%.1f", localized(KEY_PROPERTY_VAR + ".yaw")),
                new Var("unit", "%s", localized(KEY_PROPERTY_VAR + ".unit"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Контекст кадра: снимок значений всех свойств на текущее время. */
    public class OrientationTextContext extends IndicatorContext {

        public final OrientationAtomProperty.SensorContext orientation;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public OrientationTextContext(FrameContext frame) {
            super(frame);
            orientation = mOrientation.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new OrientationTextContext(frame);
    }
}
```

## Назначение

`OrientationTextIndicator` показывает пространственное положение камеры тремя углами: крен, тангаж и рыскание, в градусах. Данные берутся из датчика ориентации выбранного источника (сейчас его создаёт импорт телеметрии GoPro), где поворот хранится кватернионом; вид строки задаётся шаблоном.

## Как работает

**Данные.** `OrientationAtomProperty` (таблица `sensors_orient_data`) создаёт `ctx.orientation`. `queryCurrent()` возвращает `CurrentAtom<OrientationSensorAtom>`: `atom()` — отсчёт на время кадра, `inPause()` — признак паузы. Компоненты кватерниона `w, x, y, z` уточняются по времени через `calcW/calcX/calcY/calcZ`, кватернион нормируется, после чего статический метод `OrientationAtomProperty.anglesDeg(atom, time)` переводит его в углы: `roll = atan2(2(wx + yz), 1 - 2(x² + y²))`, `pitch = asin(2(wy - zx))` (аргумент ограничен `-1..1`), `yaw = atan2(2(wz + xy), 1 - 2(y² + z²))`; результат переводится из радиан в градусы. Внутри паузы берётся последний отсчёт перед ней, и углы считаются на момент `atom.getNextTimeRaw()` — конец окна этого отсчёта. Если отсчёта нет (вне записи), `render` ничего не рисует.

**Настройки.** Четыре свойства в порядке `Orientation`, `font`, `textAlign`, `textTemplate`. Свойства `measurement` нет: углы всегда в градусах. Скин `compact` задаёт шаблон `{roll}`.

**Рисование.** Подпись единицы читается из локализации (`KEY + ".unit"`, это «°»), строка собирается через `ctx.template.makeText(roll, pitch, yaw, unit)`, затем выставляются сглаживание, шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Вне записи (нет отсчёта) слой пуст; в паузе показывается ориентация на конец последнего отсчёта до неё. Отдельной настройки поведения в паузе (как у `GForceTextIndicator`) нет.
- Диапазоны углов следуют из формул: `roll` и `yaw` — `-180..180`, `pitch` — `-90..90`. Углы могут скачком менять знак на границе диапазона.
- Нулевой кватернион (норма 0) не нормируется и даёт нулевые углы.
- Подпись единицы нельзя изменить свойством; для другой подписи уберите `{unit}` из шаблона и напишите текст сами.
- Формат `%.1f` рассчитан на дробное число: формат `%d` для числовых переменных даст пустую подстановку (ошибка форматирования гасится).
- Число переменных в `defineVars()` (четыре) должно совпадать с числом аргументов `makeText(...)`.
