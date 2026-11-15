# LatLonTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-FileExtensionIndicator) | [Следующий](RU-GeoMapIndicator) | [English](LatLonTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [LatLonTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/LatLonTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.data.GeoSensorAtom;
import com.velitask.sdk.properties.ArrayProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.EnumArrayProperty;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.GeoSensorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TextAlignProperty;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.util.Locale;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Текст с широтой и долготой текущей точки трека в одном из трёх форматов. */
public class LatLonTextIndicator extends Indicator {

    /* Стабильное имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "latLonText";

    /* Префикс ключей локализации: Plugin.Indicator.latLonText. */
    private static final String KEY = _KEY + "." + NAME;

    /* Форматы вывода. В JSON хранится индекс (ordinal): 0, 1, 2. */
    public enum DisplayType {
        DECIMAL,
        DECIMAL_NSEW,
        DMS
    }

    /* Геосенсор (JSON-ключ "Geo"). */
    private final GeoSensorProperty mGeo = new GeoSensorProperty();

    /* Шрифт и цвет (JSON-ключ "font"), размер 48, цвет белый. */
    private final FontColorProperty mFont = new FontColorProperty();

    /* Выравнивание текста; по умолчанию CENTER (индекс 4). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Выбор формата (JSON-ключ "displayType"); по умолчанию DECIMAL (индекс 0). */
    private final EnumArrayProperty<DisplayType> mDisplayType = new EnumArrayProperty<>(DisplayType.class) {
        @Override
        public String getName() {
            return "displayType";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".displayType.title");
        }

        /* Подписи пунктов выбора, порядок совпадает с DisplayType. */
        @Override
        protected String[] defineTitles() {
            return new String[]{
                localized(KEY + ".displayType.decimal"),
                localized(KEY + ".displayType.decimalNsew"),
                localized(KEY + ".displayType.dms")
            };
        }
    };

    /* Число знаков после запятой (JSON-ключ "precision"), диапазон 0..12. */
    private final IntegerProperty mPrecision = new IntegerProperty() {
        {
            /* Диапазон ограничивает значения, заданные через интерфейс или set(); при загрузке из JSON не проверяется. */
            setRange(0, 12);
        }

        @Override
        public String getName() {
            return "precision";
        }

        /* Значение по умолчанию 7. В сохранённом JSON до первого изменения ключ value может отсутствовать. */
        @Override
        public Integer getDefault() {
            return 7;
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".precision.title");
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

    /* Макет по умолчанию: слой 800 x 80, выравнивание снизу/по центру, отступы (left, top, right, bottom) = null, null, 50, null. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.CENTER);
        maket.setLayerMargin(null, null, 50d, null);
        maket.setLayerSize(800d, 80d);
    }

    /* Порядок свойств = порядок в панели настроек и в JSON. */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mGeo,
            mFont,
            mTextAlign,
            mDisplayType,
            mPrecision
        };
    }

    /* Выравнивание, формат и точность - в группе "Внешний вид". */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mDisplayType, PropertyGroup.APPEARANCE);
        config.set(mPrecision, PropertyGroup.APPEARANCE);
    }

    /* Рисование: атом геосенсора, форматирование координат, вывод текста. */
    @Override
    public void render(IndicatorContext indicatorContext) {
        LatLonTextContext ctx = (LatLonTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Атом на время кадра; в паузе записи - последний атом до паузы. Нет данных - кадр не рисуется. */
        GeoSensorAtom atom = ctx.geo.queryAtomOrBefore();
        if (atom == null) {
            return;
        }

        /* Широта и долгота, линейно интерполированные на время кадра внутри окна атома. */
        double lat = atom.calcLat(ctx.geo.rawTime);
        double lon = atom.calcLon(ctx.geo.rawTime);

        /* Строка собирается без шаблона текста и без настройки единиц. */
        String text = format(lat, lon, ctx.displayType.value, ctx.precision.value);

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.font.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.font.color.value);

        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /* Выбор формата; неизвестный или пустой тип трактуется как DECIMAL. */
    private static String format(double lat, double lon, DisplayType type, int precision) {
        if (type == null) {
            type = DisplayType.DECIMAL;
        }
        return switch (type) {
            case DECIMAL_NSEW ->
                formatDecimalNSEW(lat, lon, precision);
            case DMS ->
                formatDMS(lat, lon);
            default ->
                formatDecimal(lat, lon, precision);
        };
    }

    /* Вид "55.7558000, 37.6173000": знак у отрицательных значений, десятичная точка (Locale.US). */
    private static String formatDecimal(double lat, double lon, int precision) {
        int p = Math.max(0, precision);
        String fmt = "%." + p + "f, %." + p + "f";
        return String.format(Locale.US, fmt, lat, lon);
    }

    /* Вид "55.7558000°N, 37.6173000°E": модуль значения и буква стороны света. */
    private static String formatDecimalNSEW(double lat, double lon, int precision) {
        int p = Math.max(0, precision);
        String fmt = "%." + p + "f°%s, %." + p + "f°%s";
        return String.format(Locale.US, fmt,
                Math.abs(lat), lat >= 0 ? "N" : "S",
                Math.abs(lon), lon >= 0 ? "E" : "W");
    }

    /* Градусы-минуты-секунды; число знаков у секунд фиксировано (2), precision не учитывается. */
    private static String formatDMS(double lat, double lon) {
        return toDMS(lat, "N", "S") + ", " + toDMS(lon, "E", "W");
    }

    /* Вид 55°45'20.88"N: секунды с двумя знаками и ведущими нулями. */
    private static String toDMS(double v, String pos, String neg) {
        double abs = Math.abs(v);
        int deg = (int) abs;
        double minF = (abs - deg) * 60.0;
        int min = (int) minF;
        double sec = (minF - min) * 60.0;
        return String.format(Locale.US, "%d°%02d'%05.2f\"%s",
                deg, min, sec, v >= 0 ? pos : neg);
    }

    /* Контекст кадра: значения свойств на момент отрисовываемого кадра. */
    public class LatLonTextContext extends IndicatorContext {

        public final GeoSensorProperty.GeoSensorContext geo;
        public final FontColorProperty.FontColorContext font;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final ArrayProperty<DisplayType>.ArrayContext displayType;
        public final IntegerProperty.IntegerContext precision;

        /* Контексты свойств создаются по кадру (createContext(frame)). */
        public LatLonTextContext(FrameContext frame) {
            super(frame);
            geo = mGeo.createContext(frame);
            font = mFont.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
            displayType = mDisplayType.createContext(frame);
            precision = mPrecision.createContext(frame);
        }
    }

    /* Фабрика контекста, вызывается на каждый кадр. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new LatLonTextContext(frame);
    }
}
```

## Назначение

`LatLonTextIndicator` выводит текстом географические координаты текущей точки трека. Поддерживаются три формата: десятичный со знаком, десятичный с буквами сторон света и градусы-минуты-секунды. Для десятичных форматов настраивается число знаков после запятой.

## Как работает

**Данные.** `GeoSensorProperty` (JSON-ключ `Geo`) даёт `ctx.geo`. В `render` вызывается `ctx.geo.queryAtomOrBefore()`: атом, покрывающий время кадра, а в паузе записи — последний атом до паузы (координаты остаются на последней точке до паузы). Атом берётся точный, не упрощённая копия трека с мелкого масштаба. Если атома нет (вне записи), слой не рисуется. Широта и долгота вычисляются как `atom.calcLat(ctx.geo.rawTime)` и `atom.calcLon(ctx.geo.rawTime)` — линейная интерполяция внутри окна атома, значения в десятичных градусах.

**Настройки.** Пять свойств в порядке `Geo`, `font`, `textAlign`, `displayType`, `precision`.

- `font` — `FontColorProperty`, размер 48, белый цвет.
- `textAlign` — `TextAlignProperty`, по умолчанию `CENTER`.
- `displayType` — `EnumArrayProperty<DisplayType>` («Формат»): `DECIMAL` (0), `DECIMAL_NSEW` (1), `DMS` (2); по умолчанию `DECIMAL`.
- `precision` — `IntegerProperty` («Знаков после запятой») с диапазоном 0–12 и значением по умолчанию 7. Живое состояние свойства создаётся пустым, а значение 7 возвращает `getDefault()`, пока пользователь ничего не выбрал.

В `configureDisplay()` выравнивание, формат и число знаков вынесены в группу «Внешний вид».

**Форматирование.** Текст формируется методами `formatDecimal`, `formatDecimalNSEW` и `formatDMS` с `Locale.US`, поэтому разделитель всегда точка.

| Формат | Пример | Учёт `precision` |
|---|---|---|
| `DECIMAL` | `55.7558000, 37.6173000` | да |
| `DECIMAL_NSEW` | `55.7558000°N, 37.6173000°E` | да |
| `DMS` | `55°45'20.88"N, 37°37'02.28"E` | нет, секунды всегда с двумя знаками |

Знак координаты в формате `DECIMAL_NSEW` и `DMS` заменяется буквами `N`/`S` (широта) и `E`/`W` (долгота).

**Рисование.** Включается сглаживание, берётся шрифт с учётом `ctx.scale`, ставится цвет и текст выводится через `ctx.textAlign.drawText(...)`.

## Особенности и ограничения

- Вне записи слой пустой; в паузе записи показываются координаты последней точки до паузы.
- Шаблона текста и настройки единиц в индикаторе нет: порядок «широта, долгота» и разделитель `, ` зафиксированы в коде.
- В формате `DMS` настройка `precision` игнорируется.
- Диапазон `precision` (0–12) проверяется при установке значения в интерфейсе; значение, прочитанное из JSON, в диапазон не приводится. В формате обрабатывается `max(0, precision)`.
- Имена свойств (`Geo`, `font`, `textAlign`, `displayType`, `precision`) входят в сохранённый формат: переименование ломает загрузку проектов.
