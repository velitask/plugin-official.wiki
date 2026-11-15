# ImagePreviewGenerator

[Вверх](RU-Code) | [Предыдущий](RU-VideoPreviewGenerator) | [Следующий](RU-AudioPreviewGenerator) | [English](ImagePreviewGenerator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [ImagePreviewGenerator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/previews/ImagePreviewGenerator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.previews;

import com.velitask.plugin.official.ImageIndicator;
import com.velitask.plugin.official.VelitaskPlagin;
import com.velitask.sdk.ISource;
import com.velitask.sdk.SourceType;
import com.velitask.sdk.preview.PreviewGenerator;
import com.velitask.sdk.preview.PreviewRequest;
import com.velitask.sdk.preview.PreviewTemplate;

/* Генератор превью картинки: ставит на миниатюру один слой индикатора. */
public final class ImagePreviewGenerator extends PreviewGenerator {

    @Override
    /* Имя генератора, уникальное в пределах плагина. */
    public String getName() {
        return "image";
    }

    @Override
    /* Дешёвая проверка по типу источника, данные источника не читаются. */
    public boolean supports(ISource source) {
        return source.getType() == SourceType.IMAGE;
    }

    @Override
    /* Шаблон превью: один слой индикатора на весь кадр. */
    public PreviewTemplate generate(PreviewRequest request) {
        PreviewTemplate template = PreviewTemplate.create();
        template.layer(VelitaskPlagin.UID + "." + ImageIndicator.NAME).fill();
        return template;
    }

    @Override
    /* Базовое решение: другой плагин может заменить его своим превью. */
    public boolean isBaseline() {
        return true;
    }
}
```

## Назначение

Генератор превью изображений. Для источника типа «картинка» шаблон миниатюры состоит из одного слоя индикатора «Картинка».

## Как работает

**Данные.** Генератор не читает данные источника. Условие `supports(...)` смотрит только на тип источника (`SourceType.IMAGE`), поэтому проверка дешёвая, как требует контракт `PreviewGenerator`.

**Настройки.** Собственных настроек у генератора нет, есть только имя `"image"`. Запрос `PreviewRequest` с размером превью метод `generate(...)` не использует: шаблон не зависит ни от размера, ни от содержимого источника.

**Рисование.** `generate(...)` создаёт `PreviewTemplate`, добавляет слой индикатора `ImageIndicator` и вызывает `fill()`, чтобы слой занял весь кадр превью. Полное имя слоя собирается из идентификатора плагина `VelitaskPlagin.UID`, точки и `ImageIndicator.NAME`. Дополнительных значений слою не передаётся: остальные свойства индикатора остаются как заданы по умолчанию. Сам рисунок строит приложение по этому шаблону.

Генератор регистрируется в `VelitaskPlagin.definePreviewGenerators()`; порядок там: видео, картинка, аудио, гео. Приложение опрашивает генераторы всех плагинов по приоритету `getPriority()` (здесь значение по умолчанию) и рисует первый непустой шаблон.

## Особенности и ограничения

- `isBaseline()` возвращает `true`: это базовое решение, которое другие плагины могут заменить. При равном приоритете генератор небазового плагина спрашивается раньше.
- `generate(...)` никогда не возвращает `null`, поэтому, если генератор поддержал источник, дальше по цепочке генераторов дело не идёт.
- Класс `final` и публичный; конструктор не объявлен, используется конструктор по умолчанию.
