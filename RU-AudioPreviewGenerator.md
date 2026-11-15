# AudioPreviewGenerator

[Вверх](RU-Code) | [Предыдущий](RU-ImagePreviewGenerator) | [Следующий](RU-GeoPreviewGenerator) | [English](AudioPreviewGenerator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [AudioPreviewGenerator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/previews/AudioPreviewGenerator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.previews;

import com.velitask.plugin.official.AudioIndicator;
import com.velitask.plugin.official.VelitaskPlagin;
import com.velitask.sdk.ISource;
import com.velitask.sdk.SourceType;
import com.velitask.sdk.preview.PreviewGenerator;
import com.velitask.sdk.preview.PreviewRequest;
import com.velitask.sdk.preview.PreviewTemplate;

/* Генератор превью аудио: ставит на миниатюру один слой индикатора. */
public final class AudioPreviewGenerator extends PreviewGenerator {

    @Override
    /* Имя генератора, уникальное в пределах плагина. */
    public String getName() {
        return "audio";
    }

    @Override
    /* Дешёвая проверка по типу источника, данные источника не читаются. */
    public boolean supports(ISource source) {
        return source.getType() == SourceType.AUDIO;
    }

    @Override
    /* Шаблон превью: один слой индикатора на весь кадр. */
    public PreviewTemplate generate(PreviewRequest request) {
        PreviewTemplate template = PreviewTemplate.create();
        template.layer(VelitaskPlagin.UID + "." + AudioIndicator.NAME).fill();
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

Генератор превью звуковых файлов. Для источника типа «аудио» миниатюра — слой индикатора «Аудио».

## Как работает

**Данные.** Генератор не читает данные источника. Условие `supports(...)` смотрит только на тип источника (`SourceType.AUDIO`), поэтому проверка дешёвая, как требует контракт `PreviewGenerator`.

**Настройки.** Собственных настроек у генератора нет, есть только имя `"audio"`. Запрос `PreviewRequest` с размером превью метод `generate(...)` не использует: шаблон не зависит ни от размера, ни от содержимого источника.

**Рисование.** `generate(...)` создаёт `PreviewTemplate`, добавляет слой индикатора `AudioIndicator` и вызывает `fill()`, чтобы слой занял весь кадр превью. Полное имя слоя собирается из идентификатора плагина `VelitaskPlagin.UID`, точки и `AudioIndicator.NAME`. Дополнительных значений слою не передаётся: остальные свойства индикатора остаются как заданы по умолчанию. Сам рисунок строит приложение по этому шаблону.

Генератор регистрируется в `VelitaskPlagin.definePreviewGenerators()`; порядок там: видео, картинка, аудио, гео. Приложение опрашивает генераторы всех плагинов по приоритету `getPriority()` (здесь значение по умолчанию) и рисует первый непустой шаблон.

## Особенности и ограничения

- `isBaseline()` возвращает `true`: это базовое решение, которое другие плагины могут заменить. При равном приоритете генератор небазового плагина спрашивается раньше.
- `generate(...)` никогда не возвращает `null`, поэтому, если генератор поддержал источник, дальше по цепочке генераторов дело не идёт.
- Класс `final` и публичный; конструктор не объявлен, используется конструктор по умолчанию.
