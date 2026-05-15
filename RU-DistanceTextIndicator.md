# DistanceTextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-TimeTextIndicator) | [Следующий](RU-SlopeTextIndicator) | [English](DistanceTextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [DistanceTextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/DistanceTextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.DistanceSensorAtom;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DistanceSensorProperty;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.FontProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.TextAlignProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import com.velitask.sdk.properties.measurement.MeasurementProperty;
import com.velitask.units.UnitKind;
import com.velitask.units.format.UnitValue;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/*
 * Текстовый индикатор дистанции: получает дистанцию из sensor source,
 * форматирует текущую и полную дистанцию и рисует строку на слое.
 */
public class DistanceTextIndicator extends Indicator {

    /* Стабильное техническое имя индикатора для SDK, локализации и сохранённых проектов. */
    public static final String NAME = "distanceText";

    /* Базовый ключ локализации для заголовка, описания, тегов, свойств и skin. */
    private static final String KEY = _KEY + "." + NAME;

    /* Источник данных дистанции: текущий атом и последний атом трека. */
    private final DistanceSensorProperty mDistanceSensor = new DistanceSensorProperty();

    /* Выравнивание готовой текстовой строки внутри слоя. */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

    /* Основной шрифт и цвет значения дистанции. */
    private final FontColorProperty mValueText
            = new FontColorProperty("valueText", localized(KEY + ".valueFont.title"), 48);

    /*
     * Шрифт единиц измерения.
     * Сейчас контекст создаётся, но render рисует всю строку одним шрифтом.
     */
    private final FontProperty mUnitFont
            = new FontProperty("unitFont", localized(KEY + ".unitFont.title"), 28);

    /* Пользовательский выбор единиц измерения для дистанции. */
    private final MeasurementProperty mUnits = new MeasurementProperty(UnitKind.DISTANCE);

    /* Шаблон строки: какие переменные вывести и в каком формате. */
    private final DistanceTextTemplateProperty mTemplate = new DistanceTextTemplateProperty();

    /*
     * Возвращает стабильное техническое имя индикатора.
     * SDK использует его как идентификатор типа при создании и загрузке проекта.
     */
    @Override
    public String getName() {
        return NAME;
    }

    /*
     * Возвращает локализованный пользовательский заголовок индикатора.
     * Строка берётся из пространства ключей distanceText.
     */
    @Override
    public String getTitle() {
        return localized(KEY + ".title");
    }

    /*
     * Возвращает локализованное описание индикатора.
     * Описание используется в UI выбора или справке по индикаторам.
     */
    @Override
    public String getDescription() {
        return localized(KEY + ".description");
    }

    /*
     * Возвращает локализованные теги.
     * Теги помогают искать индикатор в пользовательском интерфейсе.
     */
    @Override
    public String getTags() {
        return localized(KEY + ".tags");
    }

    /*
     * Задаёт стартовый макет слоя.
     * Индикатор появляется снизу слева с базовым размером 750 x 100.
     */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.BOTTOM);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(100D, null, null, 100d);
        maket.setLayerSize(750d, 100d);
    }

    /*
     * Регистрирует свойства индикатора для SDK.
     * Порядок массива определяет порядок отображения свойств в панели настроек.
     */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mDistanceSensor,
            mValueText, mUnitFont,
            mTextAlign,
            mUnits,
            mTemplate
        };
    }

    /*
     * Уточняет группы отображения отдельных свойств в UI.
     * Шрифт единиц идёт в группу FONT, выбор единиц — в APPEARANCE.
     */
    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mUnitFont, PropertyGroup.FONT);
        config.set(mUnits, PropertyGroup.APPEARANCE);
    }

    /*
     * Выполняет отрисовку индикатора для текущего кадра.
     * Метод получает данные дистанции, форматирует текст и рисует его с выбранным выравниванием.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        DistanceTextContext ctx = (DistanceTextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /*
         * Время плеера хранится в UTC. SensorProperty.queryAtom ждёт raw-time
         * сенсора, поэтому UTC сначала переводится в шкалу выбранного источника.
         */
        long rawTime = mDistanceSensor.convertToRawTime(ctx.player.time);
        /*
         * В preview редактора пользователь может скраббить timeline за границы
         * сенсорного диапазона. clampToSensorRange прижимает время к ближайшей
         * записи, чтобы редактор всё равно показал значение. В финальном рендере
         * clamp не применяется: за пределами данных индикатор честно ничего не рисует.
         */
        if (ctx.player.isPreview) {
            rawTime = mDistanceSensor.clampToSensorRange(rawTime);
        }
        /* Если на этот момент в источнике нет атома, индикатор ничего не рисует. */
        DistanceSensorAtom atom = mDistanceSensor.queryAtom(rawTime);
        if (atom == null) {
            return;
        }

        /* Последний атом используется как источник полной дистанции трека. */
        DistanceSensorAtom lastAtom = mDistanceSensor.queryLast();
        long distanceFullMm = lastAtom != null ? lastAtom.getNextDistance() : 0;

        /* Базовые значения переводятся в выбранные пользователем единицы. */
        UnitValue curr = ctx.units.distanceParts(atom.distance);
        UnitValue full = ctx.units.distanceParts(distanceFullMm);

        /* Шаблон собирает итоговую строку из текущей и полной дистанции. */
        String text = ctx.template.makeText(
                curr.value(), curr.unit(),
                full.value(), full.unit()
        );

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setColor(ctx.valueText.color.value);

        Font font = ctx.valueText.toFont(ctx.scale);
        g.setFont(font);

        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /*
     * Объявляет доступные skin-пресеты индикатора.
     * Сейчас есть один preset: minimal, который меняет шаблон текста.
     */
    @Override
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("minimal", localized(KEY + ".skin.minimal"))
            .set(mTemplate.skinMinimal())
            .build()
        };
    }

    /*
     * Вложенное свойство шаблона.
     * Оно объявляет default/minimal текст и доступные переменные.
     */
    static class DistanceTextTemplateProperty extends TextTemplateProperty {

        private static final String KEY_PROPERTY = KEY + "." + NAME;
        private static final String KEY_PROPERTY_TEMPLATE = KEY_PROPERTY + ".template";
        private static final String KEY_PROPERTY_VAR = KEY_PROPERTY + ".var";

        /*
         * Возвращает локализованный шаблон по умолчанию.
         * Именно он используется, пока пользователь не изменил текстовый формат.
         */
        @Override
        protected String defineTemplate() {
            return localized(KEY_PROPERTY_TEMPLATE + ".default");
        }

        /*
         * Объявляет переменные шаблона.
         * Порядок переменных должен совпадать с порядком аргументов makeText в render.
         */
        @Override
        protected Var[] defineVars() {
            return new Var[]{
                new Var("currNum", "%.2f", localized(KEY_PROPERTY_VAR + ".currNum")),
                new Var("currUnit", "%s", localized(KEY_PROPERTY_VAR + ".currUnit")),
                new Var("fullNum", "%.0f", localized(KEY_PROPERTY_VAR + ".fullNum")),
                new Var("fullUnit", "%s", localized(KEY_PROPERTY_VAR + ".fullUnit"))
            };
        }

        /*
         * Создаёт transfer для minimal skin.
         * Он подменяет только текстовый шаблон, не меняя остальные свойства.
         */
        public IndicatorSkinTransfer skinMinimal() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".minimal"));
        }
    }

    /*
     * Runtime-контекст фиксирует снимки свойств для конкретного кадра рендера.
     * Render использует подготовленные context-объекты вместо прямого чтения property.
     */
    public class DistanceTextContext extends IndicatorContext {

        public final FontColorProperty.FontColorContext valueText;
        public final FontProperty.FontContext unitFont;
        public final TextAlignProperty.TextAlignContext textAlign;
        public final TextTemplateProperty.TextTemplateContext template;
        public final MeasurementProperty.Context units;

        /*
         * Создаёт контекст рендера.
         * Внутри подготавливаются context-объекты всех свойств, нужных render.
         */
        public DistanceTextContext(Player player, Canvas canvas) {
            super(player, canvas);
            valueText = mValueText.createContext();
            unitFont = mUnitFont.createContext();
            textAlign = mTextAlign.createContext();
            template = mTemplate.createContext();
            units = mUnits.createContext();
        }
    }

    /*
     * Создаёт специализированный контекст индикатора.
     * SDK вызывает этот метод перед рендером слоя.
     */
    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new DistanceTextContext(player, canvas);
    }

}
```

## Назначение

`DistanceTextIndicator` — текстовый индикатор пройденной дистанции. Берёт значение из выбранного пользователем источника, переводит в его систему единиц измерения, форматирует через шаблон и рисует строку на слое. Подходит для оверлеев вида «текущая дистанция / полная дистанция трека».

## Как работает

**Данные.** Через [`DistanceSensorProperty`][javadoc-DistanceSensorProperty] индикатор берёт два [`DistanceSensorAtom`][javadoc-DistanceSensorAtom]: текущий (на момент `ctx.player.time`, переведённый в raw-time сенсора) и `queryLast()` для расчёта полной дистанции трека. В preview редактора время прижимается к диапазону сенсора (`clampToSensorRange`) — в финальных рендерах нет.

**Настройки.** Шесть пользовательских свойств: источник данных, шрифт+цвет основного текста ([`FontColorProperty`][javadoc-FontColorProperty]), шрифт единиц измерения (зарезервирован, см. ниже), выравнивание ([`TextAlignProperty`][javadoc-TextAlignProperty]), система единиц ([`MeasurementProperty`][javadoc-MeasurementProperty] для `UnitKind.DISTANCE`) и шаблон строки ([`TextTemplateProperty`][javadoc-TextTemplateProperty] с переменными `currNum / currUnit / fullNum / fullUnit`).

**Рисование.** Текущая и полная дистанции переводятся в выбранные единицы через `MeasurementProperty.Context.distanceParts(mm)` → пара `value + unit`. Эти пары подставляются в шаблон, итоговая строка рисуется через `TextAlignProperty.drawText` с включённым antialiasing. Без рамок и фона — только текст.

## Особенности и ограничения

- `mUnitFont` объявлен и попадает в context, но в текущем `render()` не используется: вся строка рисуется одним шрифтом из `mValueText`. Если понадобится отдельный стиль единиц — render надо разбить на части.
- Без атома (`queryAtom == null`) индикатор полностью пропускает отрисовку — без placeholder и без последнего известного значения.
- Без последнего атома (`queryLast == null`) полная дистанция считается равной `0`; текущая дистанция всё равно показывается.
- Скин `minimal` меняет только шаблон текста; шрифт, цвет, источник, единицы — не трогает.

[javadoc-DistanceSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/DistanceSensorProperty.html
[javadoc-DistanceSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/data/DistanceSensorAtom.html
[javadoc-FontColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/FontColorProperty.html
[javadoc-TextAlignProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TextAlignProperty.html
[javadoc-TextTemplateProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TextTemplateProperty.html
[javadoc-MeasurementProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/measurement/MeasurementProperty.html





