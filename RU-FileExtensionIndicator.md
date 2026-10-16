# FileExtensionIndicator

[Вверх](RU-Code) | [Предыдущий](RU-TextIndicator) | [Следующий](RU-LatLonTextIndicator) | [English](FileExtensionIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [FileExtensionIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/FileExtensionIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.properties.FileSourceProperty;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerSliderProperty;
import com.velitask.sdk.properties.PlayerSourceStrategy;
import java.awt.Color;
import java.awt.Font;
import java.awt.FontMetrics;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.awt.geom.Rectangle2D;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

public class FileExtensionIndicator extends Indicator {

    /* Имя индикатора; полное имя слоя в JSON: com.velitask.plagin.official.fileExtension. */
    public static final String NAME = "fileExtension";

    /* Префикс ключей локализации индикатора. */
    private static final String KEY = _KEY + "." + NAME;

    /* Файловый источник; приоритет у источника, на котором открыт плеер. */
    private final FileSourceProperty mSource = new FileSourceProperty() {
        {
            setStrategy(new PlayerSourceStrategy());
        }
    };

    /* Шрифт и цвет текста; размер подбирается автоматически. */
    private final FontColorProperty mFont = new FontColorProperty();

    /* Отступ от краёв в процентах от меньшей стороны слоя: 0..40, по умолчанию 12. */
    private final IntegerSliderProperty mPadding
            = new IntegerSliderProperty(12, "padding", localized(KEY + ".padding.title")) {
        {
            setRange(0, 40);
        }
    };

    /* Цвет по умолчанию — чуть тусклее белого (E0E0E0); для сохранённых слоёв его заменит загруженное значение. */
    public FileExtensionIndicator() {
        mFont.getColor().set(new Color(0xE0E0E0));
    }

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
    /* Макет по умолчанию: во весь холст, без полей. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.FILL);
        maket.setHorizontal(HorizontalAlign.FILL);
        maket.setLayerMargin(0d, 0d, 0d, 0d);
    }

    @Override
    /* Порядок свойств определяет порядок в панели и в JSON. */
    public IProperty[] defineProperties() {
        return new IProperty[]{mSource, mFont, mPadding};
    }

    @Override
    /* Отрисовка одного кадра. */
    public void render(IndicatorContext indicatorContext) {
        FileExtensionContext ctx = (FileExtensionContext) indicatorContext;

        /* Расширения нет — ничего не рисуем. */
        String text = ctx.extension;
        if (text == null || text.isEmpty()) {
            return;
        }

        /* Отступ в пикселях от меньшей стороны слоя. */
        int pad = Math.round(Math.min(ctx.width, ctx.height) * ctx.padding / 100f);
        int maxW = ctx.width - 2 * pad;
        int maxH = ctx.height - 2 * pad;
        /* Область под текст исчезла — выходим. */
        if (maxW <= 0 || maxH <= 0) {
            return;
        }

        Graphics2D g = ctx.graphics;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING,
                RenderingHints.VALUE_TEXT_ANTIALIAS_ON);

        /* Базовый шрифт задаёт имя, стиль и цвет; размер подбирается ниже. */
        Font base = ctx.font.toFont(ctx.scale);
        Font fitted = fitFont(g, base, text, maxW, maxH);
        g.setFont(fitted);
        g.setColor(ctx.font.color.value);

        /* Центрирование по границам текста. */
        FontMetrics fm = g.getFontMetrics();
        Rectangle2D b = fm.getStringBounds(text, g);
        int tx = (int) Math.round((ctx.width - b.getWidth()) / 2 - b.getX());
        int ty = (int) Math.round((ctx.height - b.getHeight()) / 2 - b.getY());
        g.drawString(text, tx, ty);
    }

    /* Двоичный поиск наибольшего размера, при котором текст помещается в область. */
    private static Font fitFont(Graphics2D g, Font base, String text, int maxW, int maxH) {
        int lo = 1;
        int hi = maxH;
        int best = 1;
        while (lo <= hi) {
            int mid = (lo + hi) >>> 1;
            Font f = base.deriveFont((float) mid);
            FontMetrics fm = g.getFontMetrics(f);
            Rectangle2D b = fm.getStringBounds(text, g);
            if (b.getWidth() <= maxW && b.getHeight() <= maxH) {
                best = mid;
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return base.deriveFont((float) best);
    }

    /* Снимок значений свойств для одного кадра. */
    public class FileExtensionContext extends IndicatorContext {

        public final FontColorProperty.FontColorContext font;
        public final String extension;
        public final int padding;

        public FileExtensionContext(FrameContext frame) {
            super(frame);
            font = mFont.createContext(frame);
            padding = mPadding.get(frame);
            /* Расширение в нижнем регистре читается прямо из свойства источника, а не из снимка кадра. */
            String ext = mSource.getExtension();
            extension = ext == null ? null : ext.toLowerCase();
        }
    }

    @Override
    /* Создание контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new FileExtensionContext(frame);
    }
}
```

## Назначение

`FileExtensionIndicator` рисует расширение файла источника (например, `dat`) крупным текстом во весь слой. Используется как запасное превью для файлов, у которых нет собственного шаблона превью (шаблон `thumbnail-undefined`).

## Как работает

**Данные.** `FileSourceProperty` фильтрует источники проекта по `IFileSource`. Стратегия `PlayerSourceStrategy` выбирает источник, на котором открыт плеер (якорь), а если его нет среди кандидатов — первый подходящий по времени (`FirstInRangeStrategy`). В контексте `FileExtensionContext` расширение берётся как `mSource.getExtension()` и приводится к нижнему регистру (`toLowerCase()`); если источник не привязан, расширение `null`.

**Настройки.** Три свойства в порядке `defineProperties()`:

- `fileSource` — `FileSourceProperty`;
- `font` — `FontColorProperty`; цвет по умолчанию задаётся в конструкторе (`E0E0E0`), размер шрифта на рисование не влияет;
- `padding` — `IntegerSliderProperty`, диапазон 0..40, по умолчанию 12 (процентов).

Групп отображения и скинов нет.

**Рисование.** Отступ `pad = round(min(width, height) × padding / 100)`; область под текст — слой минус отступ с каждой стороны. Размер шрифта подбирается двоичным поиском (`fitFont`): наибольший размер от 1 до высоты области, при котором границы строки (`FontMetrics.getStringBounds`) помещаются в область. Текст центрируется по этим границам.

## Особенности и ограничения

- **Нет расширения — нет рисунка.** Если источник не привязан или расширение пустое, `render` сразу возвращается.
- **Размер шрифта в настройках не используется.** Он подбирается автоматически; из `font` берутся имя, стиль и цвет.
- **Масштаб (`ctx.scale`) влияет только на стартовый шрифт**, который затем полностью переопределяется `fitFont`.
- **Расширение читается из живого свойства источника**, а не из снимка кадра (`mSource.getExtension()` вызывается в конструкторе контекста).
- **Область под текст может исчезнуть** только на вырожденно маленьком слое (после вычитания отступа ширина или высота не положительна) — тогда рисунка нет. Максимальный отступ ползунка — 40%.
- Привязка к «источнику плеера» работает при компиляции слоя; в слое, добавленном вручную, при нескольких файлах рядом может быть выбран соседний.
