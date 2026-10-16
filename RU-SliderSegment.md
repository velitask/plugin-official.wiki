# SliderSegment

[Вверх](RU-Code) | [Предыдущий](RU-SliderSegmentKind) | [Следующий](RU-SliderTimelineMap) | [English](SliderSegment)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SliderSegment.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SliderSegment.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.SourceType;

/* Один отрезок карты слайдера на интервале времени трека [start, end). Неизменяемый. */
final class SliderSegment {

    /* Вид: показ источника или пусто. */
    final SliderSegmentKind kind;
    final long start;
    final long end;

    /* Поля ниже заполнены только у SOURCE; у EMPTY - нули и null. */
    final SourceType sourceType;
    final long sourceId;
    /* Время трека, на которое вложенный индикатор находит источник: старт источника в проекте. */
    final long contentBase;
    /* Момент трека, соответствующий началу показа содержимого: старт источника или начало сдвинутого слота. */
    final long anchor;
    /* Длина источника: нужна, чтобы не выйти за последний кадр. */
    final long sourceDuration;
    /* Множитель времени по режиму: PARENT = 1, FROZEN = 0, REAL = 1 / скорость плеера. */
    final double coef;

    /* Конструктор закрыт: сегменты создаются только фабриками. */
    private SliderSegment(SliderSegmentKind kind, long start, long end, SourceType sourceType,
            long sourceId, long contentBase, long anchor, long sourceDuration, double coef) {
        this.kind = kind;
        this.start = start;
        this.end = end;
        this.sourceType = sourceType;
        this.sourceId = sourceId;
        this.contentBase = contentBase;
        this.anchor = anchor;
        this.sourceDuration = sourceDuration;
        this.coef = coef;
    }

    /* Фабрика сегмента с источником. */
    static SliderSegment source(long start, long end, SourceType sourceType, long sourceId,
            long contentBase, long anchor, long sourceDuration, double coef) {
        return new SliderSegment(SliderSegmentKind.SOURCE, start, end, sourceType, sourceId,
                contentBase, anchor, sourceDuration, coef);
    }

    /* Фабрика пустого сегмента: только границы. */
    static SliderSegment empty(long start, long end) {
        return new SliderSegment(SliderSegmentKind.EMPTY, start, end, null, 0, 0, 0, 0, 0);
    }
}
```

## Назначение

`SliderSegment` — неизменяемая запись одного отрезка карты [SliderTimelineMap](RU-SliderTimelineMap). Хранит границы по времени трека и всё, что нужно `SliderIndicator`, чтобы пересчитать время для вложенных индикаторов.

## Как работает

**Данные.**

| Поле | Смысл |
|---|---|
| `kind` | [SOURCE или EMPTY](RU-SliderSegmentKind). |
| `start`, `end` | Границы отрезка по времени трека, мс: `[start, end)`. |
| `sourceType` | Тип источника (`VIDEO` или `IMAGE`); у `EMPTY` — `null`. |
| `sourceId` | Идентификатор источника; у `EMPTY` — `0`. Нужен для склейки соседних отрезков. |
| `contentBase` | Время, на которое вложенный индикатор находит источник (старт источника в проекте). |
| `anchor` | Момент трека, от которого отсчитывается время внутри слайда. |
| `sourceDuration` | Длина источника, мс. |
| `coef` | Множитель времени по [режиму времени](RU-SliderTimeMode). |

**Настройки.** Прямых настроек нет: значения подставляет `SliderTimelineMap.build(...)` из настроек слайдера.

**Рисование.** Класс ничего не рисует. `SliderIndicator` считает время вложенных индикаторов так:

```text
raw    = contentBase + coef * (t - anchor)
tPrime = clamp(raw, contentBase, contentBase + max(0, sourceDuration - 1))
```

Зажим по краям означает, что после конца короткого видео показывается его последний кадр, а до начала — первый.

## Особенности и ограничения

- Конструктор закрыт, экземпляры создаются фабриками `source(...)` и `empty(...)`.
- `anchor` равен старту источника, если слайд начался вовремя; если слот был сдвинут из-за предыдущего слайда или паузы, `anchor` равен началу сдвинутого слота, и содержимое показывается с самого начала.
- Класс package-private.
