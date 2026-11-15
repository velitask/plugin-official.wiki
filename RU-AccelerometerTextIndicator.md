# AccelerometerTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-GForceTextIndicator) | [Следующий](RU-GyroscopeTextIndicator) | [English](AccelerometerTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [AccelerometerTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/AccelerometerTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.CurrentAtom;
import com.velitask.sdk.data.AccelerometerSensorAtom;
import com.velitask.sdk.properties.AccelerometerAtomProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import com.velitask.sdk.properties.measurement.MeasurementProperty;
import com.velitask.units.UnitKind;
import com.velitask.units.acceleration.Acceleration;
import com.velitask.units.format.UnitValue;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Текст с ускорением по трём осям камеры и модулем вектора из датчика акселерометра. */
public class AccelerometerTextIndicator extends Indicator {

    /* Стабильное имя индикатора: входит в идентификатор слоя в проекте, менять нельзя. */
    public static final String NAME = "accelerometerText";

    /* Префикс ключей локализации этого индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных: датчик акселерометра (ускорение по осям камеры) (JSON-ключ Accelerometer). */
    private final AccelerometerAtomProperty mAccelerometer = new AccelerometerAtomProperty();

    /* Шрифт и цвет текста. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя (девять вариантов, по умолчанию по центру). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Единицы ускорения: система измерений, формат подписи и единица (JSON-ключ "measurement"). */
    private final MeasurementProperty mUnits = new MeasurementProperty(UnitKind.ACCELERATION);

    /* Шаблон итоговой строки с переменными в фигурных скобках. */
    private final AccelerometerTextTemplateProperty mTemplate = new AccelerometerTextTemplateProperty();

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
            mAccelerometer,
            mText,
            mTextAlign,
            mUnits,
            mTemplate
        };
    }

    /* Выравнивание текста и единицы измерения показываются в группе «Внешний вид». */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mUnits, PropertyGroup.APPEARANCE);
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
        AccelerometerTextContext ctx = (AccelerometerTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Текущий отсчёт на время кадра; внутри паузы — последний отсчёт перед ней. */
        CurrentAtom<AccelerometerSensorAtom> current = ctx.accelerometer.queryCurrent();
        /* Сам отсчёт: null вне записи. */
        AccelerometerSensorAtom atom = current.atom();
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

    /* Собирает строку: берёт x, y, z (в мм/с²), считает модуль, переводит значения в выбранную единицу и подставляет в шаблон. */
    private String makeText(AccelerometerTextContext ctx, AccelerometerSensorAtom atom, boolean fromGap) {
        long time = ctx.accelerometer.rawTime;
        int x = fromGap ? atom.getNextX() : atom.calcX(time);
        int y = fromGap ? atom.getNextY() : atom.calcY(time);
        int z = fromGap ? atom.getNextZ() : atom.calcZ(time);

        double total = Acceleration.magnitude(x, y, z);
        UnitValue totalParts = ctx.units.accelerationParts((int) Math.round(total));

        return ctx.template.makeText(
                totalParts.value(),
                ctx.units.accelerationParts(x).value(),
                ctx.units.accelerationParts(y).value(),
                ctx.units.accelerationParts(z).value(),
                totalParts.unit());
    }

    /* Шаблон текста этого индикатора: значение по умолчанию, список переменных и скин. */
    static class AccelerometerTextTemplateProperty extends TextTemplateProperty {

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
                new Var("total", "%.2f", localized(KEY_PROPERTY_VAR + ".total")),
                new Var("x", "%.2f", localized(KEY_PROPERTY_VAR + ".x")),
                new Var("y", "%.2f", localized(KEY_PROPERTY_VAR + ".y")),
                new Var("z", "%.2f", localized(KEY_PROPERTY_VAR + ".z")),
                new Var("unit", "%s", localized(KEY_PROPERTY_VAR + ".unit"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Контекст кадра: снимок значений всех свойств на текущее время. */
    public class AccelerometerTextContext extends IndicatorContext {

        public final AccelerometerAtomProperty.SensorContext accelerometer;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final MeasurementProperty.Context units;
        public final TextTemplateProperty.TextTemplateContext template;

        public AccelerometerTextContext(FrameContext frame) {
            super(frame);
            accelerometer = mAccelerometer.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            units = mUnits.createContext(frame);
            template = mTemplate.createContext(frame);
        }
    }

    /* Создаёт контекст кадра для индикатора. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new AccelerometerTextContext(frame);
    }
}
```

## Назначение

`AccelerometerTextIndicator` показывает ускорение по трём осям камеры (X, Y, Z) и модуль этого вектора. Данные берутся из датчика акселерометра выбранного источника (сейчас его создаёт импорт телеметрии GoPro); единицы — g или м/с² — задаёт свойство `measurement`, вид строки задаётся шаблоном.

## Как работает

**Данные.** `AccelerometerAtomProperty` (таблица `sensors_accel_data`) создаёт `ctx.accelerometer`. `queryCurrent()` возвращает `CurrentAtom<AccelerometerSensorAtom>`: `atom()` — отсчёт на время кадра, `inPause()` — признак паузы. Внутри записи это отсчёт, покрывающий время кадра, и `calcX/calcY/calcZ(rawTime)` линейно уточняют значения между текущим и следующим отсчётом. Оси хранятся целыми в мм/с². Внутри паузы это последний отсчёт перед ней, из него читаются значения в конце его окна: `getNextX/Y/Z()`. Если отсчёта нет (вне записи), `render` ничего не рисует.

**Настройки.** Пять свойств в порядке `Accelerometer`, `font`, `textAlign`, `measurement`, `textTemplate`. `measurement` — `MeasurementProperty(UnitKind.ACCELERATION)`: система измерений, формат подписи и единица ускорения (`g`, м/с²). В `configureDisplay()` выравнивание и единицы вынесены в группу «Внешний вид». Скин `compact` задаёт шаблон `{total}`.

**Рисование.** Модуль считается как `Acceleration.magnitude(x, y, z)` по целым значениям в мм/с² и округляется до целого, затем `ctx.units.accelerationParts(...)` переводит его в выбранную единицу и возвращает пару «число, подпись» (`UnitValue`). Оси X, Y, Z переводятся в ту же единицу каждая отдельно. Строка собирается через `ctx.template.makeText(total, x, y, z, unit)`, затем выставляются сглаживание, шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит текст.

## Особенности и ограничения

- Вне записи (нет отсчёта) слой пуст; в паузе показывается значение в конце последнего отсчёта до неё. Отдельной настройки поведения в паузе (как у `GForceTextIndicator`) нет.
- Оси X, Y, Z связаны с камерой, а не с направлением движения.
- При системе измерений «Из глобальных настроек» единица ускорения берётся из общих настроек приложения.
- Подпись `{unit}` зависит от единицы и выбранного формата подписи и не задаётся отдельно; для другой подписи уберите `{unit}` из шаблона и напишите текст сами.
- Формат `%.2f` рассчитан на дробное число: формат `%d` для числовых переменных даст пустую подстановку (ошибка форматирования гасится).
- Число переменных в `defineVars()` (пять) должно совпадать с числом аргументов `makeText(...)`.
