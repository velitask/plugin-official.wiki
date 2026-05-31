# LatLonTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-GeoMapIndicator) | [Следующий](RU-CompassIndicator) | [English](LatLonTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [LatLonTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/LatLonTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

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

/*
 * Текстовый индикатор координат: берёт широту и долготу из geo-сенсора
 * и рисует строку в одном из трёх форматов (десятичный, десятичный с N/S/E/W, ГМС).
 */
public class LatLonTextIndicator extends Indicator {

    /* Стабильное имя индикатора для сохранённых проектов, шаблонов и локализации. */
    public static final String NAME = "latLonText";

    /* Базовый ключ локализации для заголовка, описания, тегов и настроек. */
    private static final String KEY = _KEY + "." + NAME;

    /* Три способа форматирования координат, выбираемых пользователем. */
    public enum DisplayType {
        DECIMAL,        // 55.751244, 37.618423
        DECIMAL_NSEW,   // 55.751244°N, 37.618423°E
        DMS             // 55°45'04.48"N, 37°37'06.32"E
    }

    /* Источник geo-данных. Атом хранит широту и долготу трека. */
    private final GeoSensorProperty mGeo = new GeoSensorProperty();

    /* Шрифт и цвет итоговой текстовой строки. */
    private final FontColorProperty mFont = new FontColorProperty();

    /* Выравнивание текста внутри слоя. */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Выбор формата координат; заголовки вариантов берутся из локализации. */
    private final EnumArrayProperty<DisplayType> mDisplayType = new EnumArrayProperty<>(DisplayType.class) {
        @Override
        public String getName() {
            return "displayType";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".displayType.title");
        }

        @Override
        protected String[] defineTitles() {
            return new String[]{
                localized(KEY + ".displayType.decimal"),
                localized(KEY + ".displayType.decimalNsew"),
                localized(KEY + ".displayType.dms")
            };
        }
    };

    /* Число знаков после запятой для десятичных форматов: диапазон 0..12, по умолчанию 7. */
    private final IntegerProperty mPrecision = new IntegerProperty() {
        {
            setRange(0, 12);
        }

        @Override
        public String getName() {
            return "precision";
        }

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

    /*
     * Стартовый макет: низ по центру, отступ снизу 50 px, размер 800 x 80.
     */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.CENTER);
        maket.setLayerMargin(null, null, 50d, null);
        maket.setLayerSize(800d, 80d);
    }

    /*
     * Регистрирует свойства в порядке показа в UI:
     * источник, шрифт, выравнивание, формат, точность.
     */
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

    /*
     * В панели свойств выравнивание, формат и точность относятся к группе appearance.
     */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
        config.set(mDisplayType, PropertyGroup.APPEARANCE);
        config.set(mPrecision, PropertyGroup.APPEARANCE);
    }

    /*
     * Render получает текущий geo-атом, вычисляет lat/lon на rawTime,
     * форматирует строку по выбранному формату и точности и рисует её.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        LatLonTextContext ctx = (LatLonTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /*
         * Время плеера хранится в UTC, а данные сенсора читаются по raw-time.
         * В preview время прижимается к диапазону выбранного сенсора.
         */
        long rawTime = mGeo.convertToRawTime(ctx.player.time);
        if (ctx.player.isPreview) {
            rawTime = mGeo.clampToSensorRange(rawTime);
        }
        GeoSensorAtom atom = mGeo.queryAtom(rawTime);
        if (atom == null) {
            return;
        }

        /* Атом интерполирует координаты на rawTime. */
        double lat = atom.calcLat(rawTime);
        double lon = atom.calcLon(rawTime);

        /* Строка собирается по выбранному формату и числу знаков после запятой. */
        String text = format(lat, lon, ctx.displayType.value, ctx.precision.value);

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.font.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.font.color.value);

        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /* Диспетчер форматирования: выбирает реализацию по DisplayType. */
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

    /* Десятичный формат со знаком: "55.751244, 37.618423". */
    private static String formatDecimal(double lat, double lon, int precision) {
        int p = Math.max(0, precision);
        String fmt = "%." + p + "f, %." + p + "f";
        return String.format(Locale.US, fmt, lat, lon);
    }

    /* Десятичный формат с полушариями: "55.751244°N, 37.618423°E". */
    private static String formatDecimalNSEW(double lat, double lon, int precision) {
        int p = Math.max(0, precision);
        String fmt = "%." + p + "f°%s, %." + p + "f°%s";
        return String.format(Locale.US, fmt,
                Math.abs(lat), lat >= 0 ? "N" : "S",
                Math.abs(lon), lon >= 0 ? "E" : "W");
    }

    /* Формат градусы-минуты-секунды для широты и долготы. */
    private static String formatDMS(double lat, double lon) {
        return toDMS(lat, "N", "S") + ", " + toDMS(lon, "E", "W");
    }

    /*
     * Переводит десятичный угол в ГМС: целые градусы, минуты и
     * секунды с двумя знаками, плюс буква полушария.
     */
    private static String toDMS(double v, String pos, String neg) {
        double abs = Math.abs(v);
        int deg = (int) abs;
        double minF = (abs - deg) * 60.0;
        int min = (int) minF;
        double sec = (minF - min) * 60.0;
        return String.format(Locale.US, "%d°%02d'%05.2f\"%s",
                deg, min, sec, v >= 0 ? pos : neg);
    }

    /* Контекст фиксирует снимки свойств для конкретного кадра. */
    public class LatLonTextContext extends IndicatorContext {

        public final FontColorProperty.FontColorContext font;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final ArrayProperty<DisplayType>.ArrayContext displayType;
        public final IntegerProperty.IntegerContext precision;

        public LatLonTextContext(Player player, Canvas canvas) {
            super(player, canvas);
            font = mFont.createContext();
            textAlign = mTextAlign.createContext();
            displayType = mDisplayType.createContext();
            precision = mPrecision.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new LatLonTextContext(player, canvas);
    }
}
```

## Назначение

`LatLonTextIndicator` — текстовый индикатор текущих координат. Он берёт широту и долготу из выбранного geo-сенсора и выводит их строкой в одном из трёх форматов: десятичном со знаком, десятичном с буквами полушарий (N/S/E/W) или в виде градусы-минуты-секунды. Основной сценарий — показать положение из GPX-трека как простой текстовый overlay.

## Как работает

**Данные.** Через [`GeoSensorProperty`][javadoc-GeoSensorProperty] индикатор читает текущий [`GeoSensorAtom`][javadoc-GeoSensorAtom]. Время плеера переводится в raw-time выбранного source через sensor property; в preview оно дополнительно прижимается к диапазону сенсора. Координаты берутся через `atom.calcLat(rawTime)` и `atom.calcLon(rawTime)`, поэтому внутри атомного окна используется интерполяция.

**Настройки.** Пять свойств: geo-сенсор, шрифт+цвет ([`FontColorProperty`][javadoc-FontColorProperty]), выравнивание ([`TextAlignProperty`][javadoc-TextAlignProperty]), формат координат ([`EnumArrayProperty`][javadoc-EnumArrayProperty] над `DisplayType`) и число знаков после запятой ([`IntegerProperty`][javadoc-IntegerProperty], диапазон `0..12`, по умолчанию `7`). Формат и точность влияют только на способ сборки строки.

**Рисование.** Метод `format(lat, lon, type, precision)` выбирает одну из трёх реализаций. `formatDecimal` даёт `"lat, lon"` со знаком; `formatDecimalNSEW` использует модуль значения и букву полушария; `formatDMS` переводит угол в градусы, минуты и секунды. Все три используют `Locale.US`, поэтому десятичным разделителем всегда является точка. Затем `TextAlignProperty.drawText` рисует строку внутри слоя с antialiasing.

## Особенности и ограничения

- Если geo-сенсор не выбран или в текущий момент нет атома, индикатор ничего не рисует.
- Координаты `0.0, 0.0` являются валидным значением и не трактуются как отсутствие данных.
- Настройка точности влияет только на десятичные форматы (`DECIMAL`, `DECIMAL_NSEW`). Формат ГМС (`DMS`) всегда печатает секунды с двумя знаками после запятой и точность игнорирует.
- Отрицательные значения отбрасываются только в форматах с полушариями: для южной широты и западной долготы выводятся буквы `S` и `W`, а само число берётся по модулю.
- Строка всегда форматируется в `Locale.US` (десятичный разделитель — точка), независимо от языка интерфейса.

[javadoc-GeoSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/GeoSensorProperty.html
[javadoc-GeoSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/data/GeoSensorAtom.html
[javadoc-FontColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/FontColorProperty.html
[javadoc-TextAlignProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/TextAlignProperty.html
[javadoc-EnumArrayProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/EnumArrayProperty.html
[javadoc-IntegerProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/IntegerProperty.html
