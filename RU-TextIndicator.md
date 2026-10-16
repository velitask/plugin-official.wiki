# TextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-SubtitlesIndicator) | [Следующий](RU-FileExtensionIndicator) | [English](TextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [TextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/TextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.StringProperty;
import com.velitask.sdk.properties.TextAlignProperty;
import java.awt.Font;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Статичный текст: строка, шрифт, цвет и выравнивание. */
public class TextIndicator extends Indicator {

    /* Стабильное имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "text";

    /* Префикс ключей локализации: Plugin.Indicator.text. */
    private static final String KEY = _KEY + "." + NAME;

    /* Строка для вывода (JSON-ключ "value"). Начальное значение берётся из локализации: "Текст" / "Text". */
    private final StringProperty mValue = new StringProperty(
            localized(KEY + ".value.default"),
            "value",
            localized(KEY + ".value.title")
    );

    /* Шрифт и цвет (JSON-ключ "font"), размер 48, цвет белый. */
    private final FontColorProperty mFont = new FontColorProperty();

    /* Выравнивание текста; по умолчанию CENTER (индекс 4). */
    private final TextAlignProperty mTextAlign = new TextAlignProperty();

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

    /* Макет по умолчанию: слой 600 x 120, выравнивание сверху/слева, отступы (left, top, right, bottom) = null, 100, 100, null. */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(600d, 120d);
    }

    /* Порядок свойств = порядок в панели настроек и в JSON. Скинов и групп отображения нет. */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mValue,
            mFont,
            mTextAlign
        };
    }

    /* Рисование: строка, шрифт, цвет, выравнивание. */
    @Override
    public void render(IndicatorContext indicatorContext) {
        TextContext ctx = (TextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Строка берётся из свойства; данные сенсоров индикатор не использует. */
        String text = ctx.value.value;
        /* Защита от пустой строки. */
        if (text == null || text.isEmpty()) {
            return;
        }

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.font.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.font.color.value);

        /* Текст выводится по выбранному выравниванию в границах слоя. */
        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /* Контекст кадра: значения свойств на момент отрисовываемого кадра. */
    public class TextContext extends IndicatorContext {

        public final StringProperty.StringContext value;
        public final FontColorProperty.FontColorContext font;
        public final TextAlignProperty.TextAlignContext textAlign;

        /* Контексты свойств создаются по кадру (createContext(frame)). */
        public TextContext(FrameContext frame) {
            super(frame);
            value = mValue.createContext(frame);
            font = mFont.createContext(frame);
            textAlign = mTextAlign.createContext(frame);
        }
    }

    /* Фабрика контекста, вызывается на каждый кадр. */
    @Override
    public IndicatorContext createContext(FrameContext frame) {
        return new TextContext(frame);
    }
}
```

## Назначение

`TextIndicator` выводит произвольную статичную строку. Данные проекта и сенсоры не используются: текст не зависит от времени.

## Как работает

**Данные.** Единственный источник — свойство `value` (`StringProperty`). Начальное значение берётся из локализации (`Plugin.Indicator.text.value.default`): в русской локали «Текст», в английской `Text`.

**Настройки.** Три свойства в порядке `value`, `font`, `textAlign`.

- `value` — строка; `StringProperty.get()` при пустой сохранённой строке возвращает значение по умолчанию.
- `font` — `FontColorProperty`, размер 48, белый цвет.
- `textAlign` — `TextAlignProperty`, по умолчанию `CENTER`.

Скинов, шаблона текста и `configureDisplay()` у индикатора нет, поэтому все настройки показываются в основной группе.

**Рисование.** Включается сглаживание, берётся шрифт с учётом `ctx.scale`, ставится цвет и строка выводится через `ctx.textAlign.drawText(...)`.

## Особенности и ограничения

- Пустую строку задать нельзя: `StringProperty` подставляет значение по умолчанию вместо пустой строки, поэтому проверка `text.isEmpty()` в `render()` на практике не срабатывает.
- Многострочный текст не поддерживается: строка рисуется одним вызовом `drawString` без разбиения по переносам.
- Текст не переносится по ширине слоя и не уменьшается: длинная строка выходит за границы слоя.
- Имена свойств (`value`, `font`, `textAlign`) входят в сохранённый формат: переименование ломает загрузку проектов.
