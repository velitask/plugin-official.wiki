# GForceTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-GForceIndicator) | [Следующий](RU-AccelerometerTextIndicator) | [English](GForceTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GForceTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/GForceTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.CurrentAtom;
import com.velitask.sdk.data.GForceSensorAtom;
import com.velitask.sdk.db.DataCacheRule;
import com.velitask.sdk.db.DataParams;
import com.velitask.sdk.db.SensorData;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.EnumArrayProperty;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.GForceAtomProperty;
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

/* Текстовый индикатор перегрузки: полное значение, продольная и поперечная составляющие, пик. */
public class GForceTextIndicator extends Indicator {

    /* Стабильное имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "gforceText";

    /* Префикс ключей локализации: Plugin.Indicator.gforceText. */
    private static final String KEY = _KEY + "." + NAME;

    /* Подписи вариантов паузы общие с круговым индикатором. */
    private static final String KEY_PAUSE = _KEY + ".gforce.pause";

    /* Прочерк для паузы с вариантом CENTER - тоже общий с круговым индикатором. */
    private static final String KEY_DASH = _KEY + ".gforce.dash";

    /* Сенсор перегрузки (JSON-ключ "GForce"). */
    private final GForceAtomProperty mGForce = new GForceAtomProperty();

    {
        /* Агрегат пика: максимум суммы квадратов продольной и поперечной составляющих среди записей до текущего времени. */
        mGForce.aggregate("peak")
                .select("MAX(longitudinal * longitudinal + lateral * lateral) AS peak2")
                .where("timeRaw <= {to}")
                .cache(DataCacheRule.none())
                .build();
    }

    /* Шрифт и цвет текста (JSON-ключ "font"), размер по умолчанию. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Положение текста внутри слоя; по умолчанию по центру. */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Система измерений и единица ускорения (JSON-ключ "measurement"). */
    private final MeasurementProperty mUnits = new MeasurementProperty(UnitKind.ACCELERATION);

    /* Шаблон строки с переменными. */
    private final GForceTextTemplateProperty mTemplate = new GForceTextTemplateProperty();

    /* Поведение в паузе записи; по умолчанию - прочерк (CENTER). */
    private final EnumArrayProperty<GForcePause> mPause
            = new EnumArrayProperty<>(GForcePause.class) {
        @Override
        public String getName() {
            return "pause";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".pause.title");
        }

        @Override
        protected String[] defineTitles() {
            GForcePause[] vs = GForcePause.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = localized(KEY_PAUSE + "." + vs[i].name().toLowerCase());
            }
            return t;
        }
    };

    @Override
    public String getName() {
        return NAME;
    }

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

    /* Макет по умолчанию: слой 320 x 120, выравнивание сверху/слева, отступы (left, top, right, bottom) = null, 100, 100, null. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(320d, 120d);
    }

    /* Порядок свойств = порядок в панели настроек и в JSON. */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mGForce,
            mText,
            mTextAlign,
            mUnits,
            mTemplate,
            mPause
        };
    }

    /* Выравнивание и единицы вынесены в группу "Внешний вид". */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mUnits, PropertyGroup.APPEARANCE);
    }

    /* Единственный скин "compact" заменяет шаблон на {total}. */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("compact", localized(KEY + ".skin.compact"))
            .set(mTemplate.skinCompact())
            .build()
        };
    }

    /* Рисование: выбор текста, шрифт и вывод по выравниванию. */
    @Override
    public void render(IndicatorContext indicatorContext) {
        GForceTextContext ctx = (GForceTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        CurrentAtom<GForceSensorAtom> current = ctx.gforce.queryCurrent();
        GForceSensorAtom atom = current.atom();
        boolean fromGap = current.inPause();
        /* Вне записи и в паузе без предшествующей записи слой остаётся пустым. */
        if (atom == null) {
            return;
        }

        String text;
        /* В паузе с вариантом CENTER вместо шаблона выводится прочерк. */
        if (fromGap && ctx.pause.value == GForcePause.CENTER) {
            text = localized(KEY_DASH);
        } else {
            text = makeText(ctx, atom, fromGap);
        }

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.text.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.text.color.value);

        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /* Собирает значения для шаблона: полное, составляющие и пик переводятся в выбранную единицу. */
    private String makeText(GForceTextContext ctx, GForceSensorAtom atom, boolean fromGap) {
        long time = ctx.gforce.rawTime;
        int longitudinal = fromGap ? atom.getNextLongitudinal() : atom.calcLongitudinal(time);
        int lateral = fromGap ? atom.getNextLateral() : atom.calcLateral(time);
        Integer vertical = fromGap ? atom.getNextVertical() : atom.calcVertical(time);

        double total = Acceleration.magnitude(longitudinal, lateral, vertical);
        UnitValue totalParts = ctx.units.accelerationParts((int) Math.round(total));
        UnitValue longitudinalParts = ctx.units.accelerationParts(longitudinal);
        UnitValue lateralParts = ctx.units.accelerationParts(lateral);

        /* Пик: корень из максимума суммы квадратов, переведённый в выбранную единицу; без данных - 0. */
        double peak = 0d;
        SensorData data = ctx.gforce.queryItem("peak",
                DataParams.of("sensorId", ctx.gforce.sensorId).set("to", time));
        if (data != null && data.has("peak2") && data.get("peak2") != null) {
            double peak2 = ((Number) data.get("peak2")).doubleValue();
            peak = ctx.units.accelerationParts((int) Math.round(Math.sqrt(peak2))).value();
        }

        /* Порядок аргументов совпадает с порядком переменных в defineVars(): total, longitudinal, lateral, peak, unit. */
        return ctx.template.makeText(
                totalParts.value(),
                longitudinalParts.value(),
                lateralParts.value(),
                peak,
                totalParts.unit());
    }

    /* Шаблон текста этого индикатора: значение по умолчанию, список переменных и скин. */
    static class GForceTextTemplateProperty extends TextTemplateProperty {

        private static final String KEY_PROPERTY = KEY + "." + NAME;
        private static final String KEY_PROPERTY_TEMPLATE = KEY_PROPERTY + ".template";
        private static final String KEY_PROPERTY_VAR = KEY_PROPERTY + ".var";

        /* Шаблон по умолчанию берётся из локализации: {total} {unit}. */
        @Override
        protected String defineTemplate() {
            return localized(KEY_PROPERTY_TEMPLATE + ".default");
        }

        /* Переменные: имя, формат по умолчанию и пояснение. Порядок - как у аргументов makeText(...). */
        @Override
        protected Var[] defineVars() {
            return new Var[]{
                new Var("total", "%.2f", localized(KEY_PROPERTY_VAR + ".total")),
                new Var("longitudinal", "%.2f", localized(KEY_PROPERTY_VAR + ".longitudinal")),
                new Var("lateral", "%.2f", localized(KEY_PROPERTY_VAR + ".lateral")),
                new Var("peak", "%.2f", localized(KEY_PROPERTY_VAR + ".peak")),
                new Var("unit", "%s", localized(KEY_PROPERTY_VAR + ".unit"))
            };
        }

        /* Скин меняет только текст шаблона, форматы переменных остаются прежними. */
        public IndicatorSkinTransfer skinCompact() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".compact"));
        }
    }

    /* Контекст кадра: значения всех свойств на момент отрисовываемого кадра. */
    public class GForceTextContext extends IndicatorContext {

        public final GForceAtomProperty.SensorContext gforce;
        public final FontColorProperty.FontColorContext text;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final MeasurementProperty.Context units;
        public final TextTemplateProperty.TextTemplateContext template;
        public final EnumArrayProperty<GForcePause>.ArrayContext pause;

        public GForceTextContext(FrameContext frame) {
            super(frame);
            gforce = mGForce.createContext(frame);
            text = mText.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            units = mUnits.createContext(frame);
            template = mTemplate.createContext(frame);
            pause = mPause.createContext(frame);
        }
    }

    /* Фабрика контекста, вызывается на каждый кадр. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new GForceTextContext(frame);
    }
}
```

## Назначение

`GForceTextIndicator` показывает перегрузку строкой по шаблону: полное значение, продольную и поперечную составляющие и пик с начала записи. Данные берутся из сенсора перегрузки выбранного источника; единицы (g или м/с²) задаёт свойство `measurement`. Зарегистрирован один скин `compact`. Круговую диаграмму той же перегрузки рисует [GForceIndicator](RU-GForceIndicator).

## Как работает

**Данные.** `GForceAtomProperty` (JSON-ключ `GForce`) создаёт `ctx.gforce`. `queryCurrent()` возвращает запись на время кадра и признак паузы (в паузе — последняя запись перед ней). Внутри записи составляющие уточняются линейно (`calcLongitudinal/Lateral/Vertical(rawTime)`), в паузе берутся значения в конце окна записи (`getNext...`). Вне записи, а также в паузе без предшествующей записи, `render` ничего не рисует.

Пик получается агрегатом `peak` из блока инициализации: `MAX(longitudinal * longitudinal + lateral * lateral) AS peak2` по записям с `timeRaw <= {to}`. В `makeText` из `peak2` извлекается корень, значение округляется до целого мм/с² и переводится в выбранную единицу. Если данных нет, пик равен 0.

**Настройки.** В `defineProperties()` шесть свойств в порядке: `GForce`, `font`, `textAlign`, `measurement`, `textTemplate`, `pause`.

- `font` — `FontColorProperty` с размером по умолчанию (48, белый).
- `textAlign` — `TextAlignProperty`, по умолчанию по центру (`4`).
- `measurement` — `MeasurementProperty(UnitKind.ACCELERATION)`: система измерений, формат подписи и единица ускорения.
- `textTemplate` — вложенный `GForceTextTemplateProperty` с пятью переменными; шаблон по умолчанию `{total} {unit}`.
- `pause` — `EnumArrayProperty<GForcePause>`: `CENTER` (по умолчанию) или `LAST`, см. [GForcePause](RU-GForcePause). Подписи вариантов берутся из ключей кругового индикатора (`gforce.pause.*`), заголовок — собственный.

В `configureDisplay()` выравнивание и единицы вынесены в группу «Внешний вид».

**Скин.** `compact` заменяет шаблон на `{total}`; форматы переменных не меняются.

**Рисование.** Выбирается текст: при `CENTER` в паузе это прочерк `—`, иначе строка из `ctx.template.makeText(total, longitudinal, lateral, peak, unit)`. Дальше включается сглаживание, ставятся шрифт (размер умножается на `ctx.scale`) и цвет, и `ctx.textAlign.drawText(...)` выводит строку.

Все числа в `makeText` — уже в выбранной единице: `total` — `Acceleration.magnitude(продольная, поперечная, вертикальная)` с округлением до целого мм/с², `longitudinal` и `lateral` — составляющие со своим знаком, `unit` — подпись единицы.

## Особенности и ограничения

- Пик учитывает только продольную и поперечную составляющие и значения записей без интерполяции, а `total` — ещё и вертикальную и интерполяцию, поэтому `{peak}` может оказаться меньше `{total}`.
- Составляющие передаются в шаблон со знаком, но без явного `+`: знак виден только у отрицательных значений.
- В паузе при `CENTER` шаблон не применяется совсем: выводится только `—`, независимо от текста шаблона.
- Формат `%d` для числовых переменных даст пустую подстановку (ошибка форматирования гасится); для `{unit}` используйте `%s`.
- Число переменных в `defineVars()` (пять) должно совпадать с числом аргументов `makeText(...)`.
- Свойство `pause` хранит индекс варианта: порядок значений `GForcePause` менять нельзя.
