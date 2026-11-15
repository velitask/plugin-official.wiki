# SlopeSpeedIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SlopeTextIndicator) | [Следующий](RU-TemperatureTextIndicator) | [English](SlopeSpeedIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeSpeedIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SlopeSpeedIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.data.DistanceSensorAtom;
import com.velitask.sdk.data.SlopeSensorAtom;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DistanceSensorProperty;
import com.velitask.sdk.properties.FontProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.SlopeAtomProperty;
import com.velitask.sdk.properties.TextAlignProperty;
import java.awt.Color;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Индикатор «Уклон и скорость»: две строки текста - уклон со стрелкой и скорость. */
public class SlopeSpeedIndicator extends Indicator {

    /* Стабильное имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "slopeSpeed";

    /* Префикс ключей локализации: Plugin.Indicator.slopeSpeed. */
    private static final String KEY = _KEY + "." + NAME;

    /* Датчик уклона (JSON "Slope"). */
    private final SlopeAtomProperty mSlope = new SlopeAtomProperty();

    /* Датчик дистанции (JSON "Distance"): из него берётся скорость. */
    private final DistanceSensorProperty mDistance = new DistanceSensorProperty();

    /* Шрифт обеих строк (JSON "Font"), без цвета: цвета заданы отдельно. */
    private final FontProperty mFont = new FontProperty() {
        @Override
        public String getName() {
            return "Font";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".font.title");
        }
    };

    /* JSON-имя свойства «Цвет уклона (подъём)». */
    private static final String SLOPE_COLOR_UP = "slopeColorUp";
    /* Цвет строки уклона на подъёме (по умолчанию 220, 80, 80). */
    private final ColorProperty mSlopeColorUp = new ColorProperty(
            new Color(220, 80, 80),
            SLOPE_COLOR_UP,
            localized(KEY + "." + SLOPE_COLOR_UP + ".title")
    );

    /* JSON-имя свойства «Цвет уклона (спуск)». */
    private static final String SLOPE_COLOR_DOWN = "slopeColorDown";
    /* Цвет строки уклона на спуске (по умолчанию 80, 220, 80). */
    private final ColorProperty mSlopeColorDown = new ColorProperty(
            new Color(80, 220, 80),
            SLOPE_COLOR_DOWN,
            localized(KEY + "." + SLOPE_COLOR_DOWN + ".title")
    );

    /* JSON-имя свойства «Цвет уклона (равнина)». */
    private static final String SLOPE_COLOR_PLAIN = "slopeColorPlain";
    /* Цвет строки уклона на равнине (по умолчанию серый). */
    private final ColorProperty mSlopeColorPlain = new ColorProperty(
            Color.GRAY,
            SLOPE_COLOR_PLAIN,
            localized(KEY + "." + SLOPE_COLOR_PLAIN + ".title")
    );

    /* JSON-имя свойства «Цвет скорости». */
    private static final String SPEED_COLOR = "speedColor";
    /* Цвет строки скорости (по умолчанию белый). */
    private final ColorProperty mSpeedColor = new ColorProperty(
            Color.WHITE,
            SPEED_COLOR,
            localized(KEY + "." + SPEED_COLOR + ".title")
    );

    /* Выравнивание обеих строк (JSON "TextAlign"), по умолчанию по центру. */
    private final TextAlignProperty mTextAlign = new TextAlignProperty() {
        @Override
        public String getName() {
            return "TextAlign";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".textAlign.title");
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

    @Override
    /* Макет по умолчанию: слой 400x200 у правого верхнего угла, отступы сверху 100 и справа 100. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(400d, 200d);
    }

    @Override
    /* Порядок свойств совпадает с порядком в JSON. */
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mSlope,
            mDistance,
            mFont,
            mSlopeColorUp,
            mSlopeColorDown,
            mSlopeColorPlain,
            mSpeedColor,
            mTextAlign
        };
    }

    @Override
    /* Шрифт - в группе «Шрифт», цвета и выравнивание - в «Внешний вид». */
    public void configureDisplay(DisplayConfig config) {
        config.set(mFont, PropertyGroup.FONT);
        config.set(mSlopeColorUp, PropertyGroup.APPEARANCE);
        config.set(mSlopeColorDown, PropertyGroup.APPEARANCE);
        config.set(mSlopeColorPlain, PropertyGroup.APPEARANCE);
        config.set(mSpeedColor, PropertyGroup.APPEARANCE);
        config.set(mTextAlign, PropertyGroup.APPEARANCE);
    }

    @Override
    /* Скин «Нейтральный»: все цвета становятся белыми. */
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("neutral", localized(KEY + ".skin.neutral"))
            .set(mSlopeColorUp.skin(Color.WHITE))
            .set(mSlopeColorDown.skin(Color.WHITE))
            .set(mSlopeColorPlain.skin(Color.WHITE))
            .set(mSpeedColor.skin(Color.WHITE))
            .build()
        };
    }

    @Override
    /* Рисование кадра: верхняя половина слоя - уклон, нижняя - скорость. */
    public void render(IndicatorContext indicatorContext) {
        SlopeSpeedContext ctx = (SlopeSpeedContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Уклон - на время кадра или последний до паузы; дистанция - только на время кадра. */
        SlopeSensorAtom slope = ctx.slope.queryAtomOrBefore();
        DistanceSensorAtom dist = ctx.distance.queryAtom();
        /* Кадр внутри паузы дистанции: скорость показывается как 0. */
        boolean distanceGap = dist == null && ctx.distance.queryGap() != null;

        /* Нет ни того, ни другого - ничего не рисуем. */
        if (slope == null && dist == null && !distanceGap) {
            return;
        }

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.font.toFont(ctx.scale);
        g.setFont(font);

        /* Каждая строка занимает половину высоты слоя. */
        int halfHeight = ctx.height / 2;

        /* Верхняя строка: стрелка и процент уклона текущего атома, цвет по типу. */
        if (slope != null) {
            /* Стрелка по типу уклона: спуск, подъём, равнина. */
            String arrow = switch (slope.slopeType) {
                case SlopeSensorAtom.TYPE_DOWN ->
                    "▼";
                case SlopeSensorAtom.TYPE_UP ->
                    "▲";
                default ->
                    "—";
            };

            /* Процент считается по приращениям атома (высота / дистанция * 100). */
            float percent = slope.getElevationPercent();
            String text = String.format("%s %.1f%%", arrow, percent);

            /* Цвет строки уклона по типу. */
            Color color = switch (slope.slopeType) {
                case SlopeSensorAtom.TYPE_UP ->
                    ctx.slopeColorUp.value;
                case SlopeSensorAtom.TYPE_DOWN ->
                    ctx.slopeColorDown.value;
                default ->
                    ctx.slopeColorPlain.value;
            };
            g.setColor(color);

            ctx.textAlign.drawText(g, text, ctx.width, halfHeight);
        }

        /* Нижняя строка: скорость. */
        if (dist != null || distanceGap) {
            /* Скорость атома хранится в 1/1000 км/ч; деление на тысячу даёт км/ч. В паузе - 0. */
            double speedKmH = dist == null ? 0 : dist.speed / 1000.0;
            String text = String.format(localized(KEY + ".speedText.format"), speedKmH);

            g.setColor(ctx.speedColor.value);
            /* Сдвиг вниз на половину высоты, затем возврат. */
            g.translate(0, halfHeight);
            ctx.textAlign.drawText(g, text, ctx.width, halfHeight);
            g.translate(0, -halfHeight);
        }
    }

    /* Значения свойств на текущий кадр. Создаётся в createContext(frame). */
    public class SlopeSpeedContext extends IndicatorContext {

        public final SlopeAtomProperty.SensorContext slope;
        public final DistanceSensorProperty.SensorContext distance;
        public final FontProperty.FontContext font;
        public final ColorProperty.ColorContext slopeColorUp;
        public final ColorProperty.ColorContext slopeColorDown;
        public final ColorProperty.ColorContext slopeColorPlain;
        public final ColorProperty.ColorContext speedColor;
        public final TextAlignProperty.TextAlignContext textAlign;

        public SlopeSpeedContext(FrameContext frame) {
            super(frame);
            slope = mSlope.createContext(frame);
            distance = mDistance.createContext(frame);
            font = mFont.createContext(frame);
            slopeColorUp = mSlopeColorUp.createContext(frame);
            slopeColorDown = mSlopeColorDown.createContext(frame);
            slopeColorPlain = mSlopeColorPlain.createContext(frame);
            speedColor = mSpeedColor.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
        }
    }

    @Override
    /* Фабрика контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new SlopeSpeedContext(frame);
    }
}
```

Формат сохранения индикатора описан на странице [SlopeSpeedIndicator JSON](RU-SlopeSpeedIndicator-JSON). Руководство для пользователя: [Уклон и скорость](RU-User-SlopeSpeedIndicator).

## Назначение

`SlopeSpeedIndicator` (имя в JSON `slopeSpeed`, название в интерфейсе «Уклон и скорость») показывает две строки текста: сверху уклон со стрелкой и процентом (цвет зависит от подъёма, спуска или равнины), снизу текущую скорость в км/ч.

## Как работает

### Данные

- Два датчика: `SlopeAtomProperty` (JSON-ключ `Slope`, «Уклон») и `DistanceSensorProperty` (JSON-ключ `Distance`, «Дистанция»). Оба запрашиваются на время кадра и могут быть пустыми независимо друг от друга.
- Уклон: `ctx.slope.queryAtomOrBefore()` — атом уклона на время кадра, а в паузе записи последний атом до паузы (строка уклона не пропадает). Собственный менеджер данных индикатор больше не регистрирует.
- Скорость: `ctx.distance.queryAtom()`; поле `speed` хранится в 1/1000 км/ч, поэтому км/ч получается делением на 1000. Если атома нет, но кадр попадает в паузу дистанции (`ctx.distance.queryGap() != null`), строка скорости остаётся и показывает `0,0 км/ч`; вне записи (ни атома, ни паузы) строки скорости нет.
- Процент уклона берётся у атома: `slope.getElevationPercent()` — отношение приращения высоты к приращению дистанции в окне атома, умноженное на 100; при нулевом приращении — 0. Группы уклона (`slope_groups`) индикатор не использует.

### Настройки

| JSON-ключ | Тип SDK | По умолчанию | Роль |
|---|---|---|---|
| `Slope` | `SlopeAtomProperty` | не выбран | Датчик уклона. |
| `Distance` | `DistanceSensorProperty` | не выбран | Датчик скорости. |
| `Font` | `FontProperty` | `Dialog`, обычный, 48 | Шрифт обеих строк; цвета заданы отдельно. |
| `slopeColorUp` | `ColorProperty` | 220, 80, 80 | Цвет строки уклона на подъёме. |
| `slopeColorDown` | `ColorProperty` | 80, 220, 80 | Цвет строки уклона на спуске. |
| `slopeColorPlain` | `ColorProperty` | 128, 128, 128 | Цвет строки уклона на равнине. |
| `speedColor` | `ColorProperty` | 255, 255, 255 | Цвет строки скорости. |
| `TextAlign` | `TextAlignProperty` | 4 (по центру) | Положение обеих строк в своей половине слоя (0..8). |

`Font` вынесен в группу «Шрифт», остальные настройки (кроме датчиков) — в «Внешний вид». Скин «Нейтральный» (`neutral`) делает все четыре цвета белыми.

Формат строки скорости берётся из локализации `speedText.format` (в русской локали `%.1f км/ч`); строка уклона всегда `"<стрелка> <процент с одним знаком>%"`.

### Рисование

1. Нет ни атома уклона, ни атома дистанции, и кадр не попадает в паузу дистанции — слой остаётся пустым.
2. Слой делится на две половины по высоте.
3. Если атом уклона есть: стрелка `▼` (спуск), `▲` (подъём) или `—` (равнина), процент `%.1f%%`, цвет по типу; текст выводится `textAlign.drawText` в верхней половине.
4. Если атом дистанции есть или кадр внутри паузы дистанции (тогда скорость 0): строка скорости цветом `speedColor`; контекст сдвигается на половину высоты вниз, строка выводится в нижней половине, сдвиг возвращается.

## Особенности и ограничения

- **Не зависит от групп.** Тип и процент берутся из самого атома, а не из `slope_groups`.
- **Паузы.** Уклон в паузе записи остаётся последним значением до паузы, а скорость в паузе дистанции показывается нулём.
- **Знак процента.** Для спуска процент отрицателен.
- **Единицы фиксированы.** Скорость всегда в км/ч, настройки единиц измерения нет.
- **Одна строка на половину.** Длинный текст при крупном шрифте может выходить за границы своей половины слоя.
