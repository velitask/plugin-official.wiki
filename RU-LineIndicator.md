# LineIndicator

[Вверх](RU-Code) | [Предыдущий](RU-EllipseIndicator) | [Следующий](RU-GeoFigureContext) | [English](LineIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [LineIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/LineIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.EnumArrayProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.LineProperty;
import com.velitask.sdk.properties.LineStyle;
import com.velitask.sdk.properties.PropertyGroup;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

public class LineIndicator extends Indicator {

    /* Направление линии; порядок констант определяет индекс в JSON. */
    public static enum LineDirection {
        HORIZONTAL,
        VERTICAL,
        DIAGONAL_DOWN,
        DIAGONAL_UP
    }

    /* Имя индикатора; полное имя слоя в JSON: com.velitask.plagin.official.line. */
    public static final String NAME = "line";

    /* Префикс ключей локализации индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Линия: цвет, толщина, тип линии и паттерн штриха. */
    private final LineProperty mLine = new LineProperty();

    /* Направление линии; по умолчанию горизонтальное (индекс 0). */
    private final EnumArrayProperty<LineDirection> mDirection
            = new EnumArrayProperty<>(LineDirection.class) {
        @Override
        public String getName() {
            return "direction";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".direction.title");
        }

        @Override
        protected String[] defineTitles() {
            LineDirection[] vs = LineDirection.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = localized(KEY + ".direction." + vs[i].name().toLowerCase());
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

    @Override
    /* Макет по умолчанию: слева сверху, слой 400 x 20. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(100d, 100d, null, null);
        maket.setLayerSize(400d, 20d);
    }

    @Override
    /* Порядок свойств определяет порядок в панели и в JSON. */
    public IProperty[] defineProperties() {
        return new IProperty[]{mLine, mDirection};
    }

    @Override
    /* Оба свойства выводятся в группе «Внешний вид». */
    public void configureDisplay(DisplayConfig config) {
        config.set(mLine, PropertyGroup.APPEARANCE);
        config.set(mDirection, PropertyGroup.APPEARANCE);
    }

    @Override
    /* Скины задают цвет, толщину и тип линии. */
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[]{
            IndicatorSkin.builder("dashed", localized(KEY + ".skin.dashed"))
            .set(mLine.getColor().skin(Color.WHITE))
            .set(mLine.getThickness().skin(2))
            .set(mLine.getStyle().skin(LineStyle.DASH))
            .build(),
            IndicatorSkin.builder("bold", localized(KEY + ".skin.bold"))
            .set(mLine.getColor().skin(Color.WHITE))
            .set(mLine.getThickness().skin(8))
            .set(mLine.getStyle().skin(LineStyle.SOLID))
            .build()
        };
    }

    @Override
    /* Отрисовка одного кадра. */
    public void render(IndicatorContext indicatorContext) {
        LineIndicatorContext ctx = (LineIndicatorContext) indicatorContext;
        Graphics2D g = ctx.graphics;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        /* Толщина с учётом масштаба, но не меньше одного пикселя. */
        float stroke = (float) (ctx.line.thickness * ctx.scale);
        if (stroke < 1) {
            stroke = 1;
        }

        g.setColor(ctx.line.color);
        /* Штрих строится из паттерна линии. */
        g.setStroke(buildStroke(stroke, ctx.line.dashPattern));

        int x1, y1, x2, y2;
        /* Концы отрезка зависят от направления; неизвестное направление считается горизонтальным. */
        LineDirection dir = ctx.direction == null ? LineDirection.HORIZONTAL : ctx.direction;
        switch (dir) {
            case VERTICAL -> {
                x1 = x2 = ctx.width / 2;
                y1 = 0;
                y2 = ctx.height;
            }
            case DIAGONAL_DOWN -> {
                x1 = 0;
                y1 = 0;
                x2 = ctx.width;
                y2 = ctx.height;
            }
            case DIAGONAL_UP -> {
                x1 = 0;
                y1 = ctx.height;
                x2 = ctx.width;
                y2 = 0;
            }
            default -> {
                x1 = 0;
                x2 = ctx.width;
                y1 = y2 = ctx.height / 2;
            }
        }
        g.drawLine(x1, y1, x2, y2);
    }

    /* Паттерн — числа через запятую; при пустом или неверном паттерне линия сплошная. */
    private static BasicStroke buildStroke(float width, String pattern) {
        if (pattern == null || pattern.isBlank()) {
            return new BasicStroke(width, BasicStroke.CAP_BUTT, BasicStroke.JOIN_MITER);
        }
        String[] parts = pattern.split(",");
        float[] dash = new float[parts.length];
        try {
            for (int i = 0; i < parts.length; i++) {
                dash[i] = Float.parseFloat(parts[i].trim());
                if (dash[i] <= 0) {
                    throw new NumberFormatException();
                }
            }
        } catch (NumberFormatException ex) {
            return new BasicStroke(width, BasicStroke.CAP_BUTT, BasicStroke.JOIN_MITER);
        }
        return new BasicStroke(width,
                BasicStroke.CAP_BUTT, BasicStroke.JOIN_MITER,
                10f, dash, 0f
        );
    }

    /* Снимок значений свойств для одного кадра. */
    public class LineIndicatorContext extends IndicatorContext {

        public final LineProperty.LineContext line;
        public final LineDirection direction;

        public LineIndicatorContext(FrameContext frame) {
            super(frame);
            line = mLine.createContext(frame);
            direction = mDirection.get(frame);
        }
    }

    @Override
    /* Создание контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new LineIndicatorContext(frame);
    }

}
```

## Назначение

`LineIndicator` — декоративная прямая линия: горизонтальная, вертикальная или одна из двух диагоналей слоя. Цвет, толщина и тип линии (сплошная, пунктир и другие) настраиваются. Данных из источников не использует.

## Как работает

**Данные.** Сенсоры и источники не используются; индикатор зависит только от своих свойств и размера слоя.

**Настройки.** Два свойства в порядке `defineProperties()`:

- `line` — `LineProperty` с вложенными `lineColor` (по умолчанию белый), `thickness` (0..50, по умолчанию 1), `style` (тип линии, индекс 0..7: `SOLID`, `DASH`, `DOT`, `DASH_DOT`, `DASH_DOT_DOT`, `LONG_DASH`, `SHORT_DASH`, `CUSTOM`; по умолчанию `SOLID`) и `dashPattern` (строка чисел через запятую);
- `direction` — `EnumArrayProperty<LineDirection>`: `HORIZONTAL` (0), `VERTICAL` (1), `DIAGONAL_DOWN` (2, ↘), `DIAGONAL_UP` (3, ↗); по умолчанию 0.

Оба свойства выведены в группу `PropertyGroup.APPEARANCE`. Скины: `dashed` (белая, толщина 2, пунктир) и `bold` (белая, толщина 8, сплошная).

**Рисование.** Толщина `stroke = thickness × ctx.scale`, но не меньше 1. Штрих строит `buildStroke`: если `dashPattern` пуст или неразбираем (нечисловое значение или число ≤ 0), линия сплошная; иначе паттерн передаётся в `BasicStroke` как массив штрихов. Концы отрезка: горизонталь — левый и правый край на середине высоты; вертикаль — верх и низ на середине ширины; `DIAGONAL_DOWN` — из левого верхнего в правый нижний угол; `DIAGONAL_UP` — из левого нижнего в правый верхний.

## Особенности и ограничения

- **Паттерн штриха выбирается типом линии.** При смене `style` свойство `dashPattern` получает паттерн выбранного типа (например, `12,6` для `DASH`); при редактировании паттерна вручную тип переключается на `CUSTOM`.
- **Длины штрихов не масштабируются**, в отличие от толщины: на большом холсте пунктир выглядит мельче относительно линии.
- **Толщина 0** всё равно даёт линию в 1 пиксель.
- **Края линии обрезные** (`CAP_BUTT`), соединения острые (`JOIN_MITER`).
- **Слой линии обычно узкий** (макет по умолчанию 400 × 20): горизонтальная линия лежит по центру высоты слоя.
