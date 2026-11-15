# GeoPreviewGenerator

[Вверх](RU-Code) | [Предыдущий](RU-AudioPreviewGenerator) | [Следующий](RU-FormulaParameters) | [English](GeoPreviewGenerator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GeoPreviewGenerator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/previews/GeoPreviewGenerator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.previews;

import com.velitask.plugin.official.GeoMapIndicator;
import com.velitask.plugin.official.VelitaskPlagin;
import com.velitask.sdk.ISource;
import com.velitask.sdk.SourceType;
import com.velitask.sdk.preview.PreviewGenerator;
import com.velitask.sdk.preview.PreviewRequest;
import com.velitask.sdk.preview.PreviewTemplate;

/* Генератор превью треков: слой индикатора «Карта» с уложенным в кадр треком. */
public final class GeoPreviewGenerator extends PreviewGenerator {

    @Override
    /* Имя генератора, уникальное в пределах плагина. */
    public String getName() {
        return "geo";
    }

    @Override
    /* Дешёвая проверка по типу источника: трек GPX/FIT/TCX или запись TMG. */
    public boolean supports(ISource source) {
        return source.getType() == SourceType.GPX || source.getType() == SourceType.TELEMIGER;
    }

    @Override
    /* Слой карты на весь кадр; fitTrack = true укладывает трек в кадр целиком. */
    public PreviewTemplate generate(PreviewRequest request) {
        PreviewTemplate template = PreviewTemplate.create();
        template.layer(VelitaskPlagin.UID + "." + GeoMapIndicator.NAME).fill().value("fitTrack", true);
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

Генератор превью геоданных. Для источников-треков он собирает миниатюру из одного слоя индикатора «Карта» с включённым свойством «Уместить трек»: в кадре виден весь маршрут, а не окрестность текущей позиции.

## Как работает

**Данные.** Генератор не читает данные источника. Условие `supports(...)` смотрит только на тип: `SourceType.GPX` (этот тип сообщают файлы GPX, FIT и TCX) или `SourceType.TELEMIGER` (записи TMG). Проверка дешёвая, как требует контракт `PreviewGenerator`.

**Настройки.** Собственных настроек у генератора нет, есть только имя `"geo"`. Запрос `PreviewRequest` метод `generate(...)` не использует. В слой передаётся одно значение: свойство индикатора `fitTrack` («Уместить трек») равно `true`; остальные свойства карты не заданы.

**Рисование.** `generate(...)` создаёт `PreviewTemplate`, добавляет слой `VelitaskPlagin.UID + "." + GeoMapIndicator.NAME`, вызывает `fill()` (слой занимает весь кадр) и `value("fitTrack", true)`. Саму карту (тайлы OSM, трек) рисует индикатор «Карта» при отрисовке превью.

Генератор регистрируется в `VelitaskPlagin.definePreviewGenerators()` последним: видео, картинка, аудио, гео. Приложение опрашивает генераторы всех плагинов по приоритету `getPriority()` (здесь значение по умолчанию) и рисует первый непустой шаблон.

## Особенности и ограничения

- `isBaseline()` возвращает `true`: другие плагины могут заменить это превью своим.
- `generate(...)` никогда не возвращает `null`, поэтому при поддержанном источнике дальше по цепочке генераторов дело не идёт.
- Источники GoPro и DJI с геотелеметрией внутри видео имеют тип `VIDEO` и получают превью `VideoPreviewGenerator`, а не карту.
- Имя свойства `fitTrack` передано строкой: если оно изменится в SDK, превью перестанет укладывать трек, а компилятор этого не заметит.
- Класс `final` и публичный; конструктор не объявлен.
