# TextIndicator

[Вверх](RU-Code) | [Предыдущий](RU-TimeTextIndicator) | [Следующий](RU-TemperatureTextIndicator) | [English](TextIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [TextIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/TextIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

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

/*
 * Текстовый индикатор произвольной надписи: рисует статичную строку,
 * которую пользователь вводит вручную, с настройкой шрифта, цвета и выравнивания.
 * Никаких сенсоров и данных времени — текст не зависит от позиции плеера.
 */
public class TextIndicator extends Indicator {

    /* Стабильное имя индикатора для сохранённых проектов, шаблонов и локализации. */
    public static final String NAME = "text";

    /* Базовый ключ локализации для заголовка, описания, тегов и текста по умолчанию. */
    private static final String KEY = _KEY + "." + NAME;

    /*
     * Произвольная строка, которую вводит пользователь.
     * Конструктор задаёт текст по умолчанию, стабильное имя "value" и заголовок поля.
     */
    private final StringProperty mValue = new StringProperty(
            localized(KEY + ".value.default"),
            "value",
            localized(KEY + ".value.title")
    );

    /* Шрифт и цвет надписи. */
    private final FontColorProperty mFont = new FontColorProperty();

    /* Выравнивание текста внутри слоя. */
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

    /*
     * Стартовый макет: верх-слева, отступ 100 px, размер 600 x 120.
     * Слой шире, чем у числовых текстов, под произвольную надпись.
     */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.LEFT);
        maket.setLayerMargin(null, 100d, 100d, null);
        maket.setLayerSize(600d, 120d);
    }

    /*
     * Регистрирует свойства в порядке показа в UI:
     * текст, шрифт, выравнивание.
     */
    @Override
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mValue,
            mFont,
            mTextAlign
        };
    }

    /*
     * Render берёт снимок строки и рисует её.
     * Пустая или отсутствующая строка ничего не выводит.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        TextContext ctx = (TextContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        String text = ctx.value.value;
        if (text == null || text.isEmpty()) {
            return;
        }

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

        Font font = ctx.font.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.font.color.value);

        ctx.textAlign.drawText(g, text, ctx.width, ctx.height);
    }

    /* Контекст фиксирует снимки свойств для конкретного кадра. */
    public class TextContext extends IndicatorContext {

        public final StringProperty.StringContext value;
        public final FontColorProperty.FontColorContext font;
        public final TextAlignProperty.TextAlignContext textAlign;

        public TextContext(Player player, Canvas canvas) {
            super(player, canvas);
            value = mValue.createContext();
            font = mFont.createContext();
            textAlign = mTextAlign.createContext();
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new TextContext(player, canvas);
    }
}
```

## Назначение

`TextIndicator` — текстовый индикатор произвольной надписи. Он рисует статичную строку, которую пользователь вводит вручную, с настройкой шрифта, цвета и выравнивания. Основной сценарий — добавить на видео заголовок, подпись или комментарий, не привязанный к данным трека.

## Как работает

**Данные.** У индикатора нет источника данных и сенсоров. Текст хранится в [`StringProperty`][javadoc-StringProperty] и не зависит от времени плеера: одна и та же строка рисуется на всех кадрах. Время и raw-time не используются.

**Настройки.** Три свойства: произвольный текст ([`StringProperty`][javadoc-StringProperty]), шрифт и цвет ([`FontColorProperty`][javadoc-FontColorProperty]) и выравнивание ([`TextAlignProperty`][javadoc-TextAlignProperty]). У `StringProperty` задано стабильное имя `value`, текст по умолчанию и заголовок поля берутся из локализации.

**Рисование.** Render читает снимок строки из контекста. Если строка пустая или отсутствует, кадр не рисуется. Иначе включается antialiasing, из `FontColorProperty` берётся шрифт (масштабированный под текущий `scale`) и цвет, а `TextAlignProperty.drawText` размещает текст внутри слоя.

## Особенности и ограничения

- Если поле текста пустое, индикатор ничего не рисует.
- Текст статичен: он не меняется по ходу видео и не зависит от данных трека или позиции плеера.
- У индикатора нет шаблона текста и переменных — это обычная строка, а не формат с подстановками.
- У индикатора нет скинов: `defineSkins` не переопределён.
- Стартовый слой шире (600 px), чем у числовых текстовых индикаторов, чтобы вместить длинную надпись.

[javadoc-StringProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/StringProperty.html
[javadoc-FontColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/FontColorProperty.html
[javadoc-TextAlignProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/TextAlignProperty.html
