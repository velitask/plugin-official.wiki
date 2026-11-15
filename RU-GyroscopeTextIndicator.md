# GyroscopeTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-AccelerometerTextIndicator) | [Следующий](RU-OrientationTextIndicator) | [English](GyroscopeTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GyroscopeTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/GyroscopeTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.CurrentAtom;
import com.velitask.sdk.data.GyroscopeSensorAtom;
import com.velitask.sdk.properties.GyroscopeAtomProperty;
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

/* Текст с угловой скоростью вокруг трёх осей камеры и модулем вектора из датчика гироскопа. */
public class GyroscopeTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "gyroscopeText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик гироскопа (угловая скорость вокруг осей камеры) (JSON-ключ Gyroscope). */
    private final GyroscopeAtomProperty mGyroscope = new GyroscopeAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final GyroscopeTextTemplateProperty mTemplate = new GyroscopeTextTemplateProperty();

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
            mGyroscope,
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
        GyroscopeTextContext ctx = (GyroscopeTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Текущий отсчёт на время кадра; внутри паузы — последний отсчёт перед ней. */
        CurrentAtom<GyroscopeSensorAtom> current = ctx.gyroscope.queryCurrent();
        /* Сам отсчёт: null вне записи. */
        GyroscopeSensorAtom atom = current.atom();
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

    /* Собирает строку: берёт x, y, z (в °/с), считает модуль и подставляет значения и подпись единицы в шаблон. */
    private String makeText(GyroscopeTextContext ctx, GyroscopeSensorAtom atom, boolean fromGap) {
        long time = ctx.gyroscope.rawTime;
        double x = fromGap ? atom.getNextX() : atom.calcX(time);
        double y = fromGap ? atom.getNextY() : atom.calcY(time);
        double z = fromGap ? atom.getNextZ() : atom.calcZ(time);

        double total = Math.sqrt(x * x + y * y + z * z);
        String unit = localized(KEY + ".unit");

        return ctx.template.makeText(total, x, y, z, unit);
    }

    /* Шаблон текста этого индикатора: значение по умолчанию, список переменных и скин. */
    static class GyroscopeTextTemplateProperty extends TextTemplateProperty {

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
                new Var("total", "%.1f", localized(KEY_PROPERTY_VAR + ".total")),
                new Var("x", "%.1f", localized(KEY_PROPERTY_VAR + ".x")),
                new Var("y", "%.1f", localized(KEY_PROPERTY_VAR + ".y")),
                new Var("z", "%.1f", localized(KEY_PROPERTY_VAR + ".z")),
                new Var("unit", "%s", localized(KEY_PROPERTY_VAR + ".unit"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Контекст кадра: снимок значений всех свойств на текущее время. */
    public class GyroscopeTextContext extends IndicatorContext {

        public final GyroscopeAtomProperty.SensorContext gyroscope;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;

        public GyroscopeTextContext(FrameContext frame) {
            super(frame);
            gyroscope = mGyroscope.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new GyroscopeTextContext(frame);
    }
}
```

## Назначение

`GyroscopeTextIndicator` показывает угловую скорость вращения камеры вокруг трёх осей (X, Y, Z) и модуль этого вектора в градусах в секунду. Данные берутся из датчика гироскопа выбранного источника (сейчас его создаёт импорт телеметрии GoPro); вид строки задаётся шаблоном.

## Как работает

**Данные.** `GyroscopeAtomProperty` (таблица `sensors_gyro_data`) создаёт `ctx.gyroscope`. `queryCurrent()` возвращает `CurrentAtom<GyroscopeSensorAtom>`: `atom()` — отсчёт на время кадра, `inPause()` — признак паузы. Внутри записи это отсчёт, покрывающий время кадра, и `calcX/calcY/calcZ(rawTime)` линейно уточняют значения между текущим и следующим отсчётом. Оси хранятся вещественными числами в градусах в секунду. Внутри паузы это последний отсчёт перед ней, из него читаются значения в конце его окна: `getNextX/Y/Z()`. Если отсчёта нет (вне записи), `render` ничего не рисует.

**Настройки.** Четыре свойства в порядке `Gyroscope`, `font`, `textAlign`, `textTemplate`. Свойства `measurement` нет: единица угловой скорости одна. Скин `compact` задаёт шаблон `{total}`.

**Рисование.** Модуль считается как `sqrt(x² + y² + z²)`. Подпись единицы читается из локализации (`KEY + ".unit"`, это «°/с»), строка собирается через `ctx.template.makeText(total, x, y, z, unit)`, затем выставляются сглаживание, шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Вне записи (нет отсчёта) слой пуст; в паузе показывается значение в конце последнего отсчёта до неё. Отдельной настройки поведения в паузе (как у `GForceTextIndicator`) нет.
- Оси X, Y, Z связаны с камерой.
- Единица угловой скорости одна («°/с»); выбор единиц не предусмотрен, в отличие от `AccelerometerTextIndicator`.
- Подпись единицы нельзя изменить свойством; для другой подписи уберите `{unit}` из шаблона и напишите текст сами.
- Формат `%.1f` рассчитан на дробное число: формат `%d` для числовых переменных даст пустую подстановку (ошибка форматирования гасится).
- Число переменных в `defineVars()` (пять) должно совпадать с числом аргументов `makeText(...)`.
