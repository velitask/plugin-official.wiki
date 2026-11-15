# SliderTimelineMap

[Вверх](RU-Code) | [Предыдущий](RU-SliderSegment) | [Следующий](RU-GForcePause) | [English](SliderTimelineMap)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SliderTimelineMap.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SliderTimelineMap.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.IProject;
import com.velitask.sdk.ISource;
import com.velitask.sdk.ISourceList;
import com.velitask.sdk.SourceType;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

/* Карта слайдера: упорядоченный массив непересекающихся отрезков, покрывающих период проекта. */
/* Строится по реальным стартам источников проекта, жадная раскладка. */
final class SliderTimelineMap {

    /* Отрезки по возрастанию времени. */
    private final SliderSegment[] segments;

    private SliderTimelineMap(SliderSegment[] segments) {
        this.segments = segments;
    }

    /* Бинарный поиск отрезка, покрывающего время t; null, если t вне карты. */
    SliderSegment find(long t) {
        int lo = 0;
        int hi = segments.length - 1;
        int res = -1;
        while (lo <= hi) {
            int mid = (lo + hi) >>> 1;
            if (segments[mid].start <= t) {
                res = mid;
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        if (res < 0) {
            return null;
        }
        SliderSegment seg = segments[res];
        return t < seg.end ? seg : null;
    }

    int size() {
        return segments.length;
    }

    SliderSegment get(int index) {
        return segments[index];
    }

    /* Строит карту. windowMs и minPauseMs уже умножены на скорость плеера */
    /* (слайд держит заданную длительность в реальном времени). coef - множитель времени режима. */
    static SliderTimelineMap build(IProject project, long periodStart, long periodEnd,
            long windowMs, long minPauseMs, double coef) {
        List<SliderSegment> out = new ArrayList<>();
        if (project != null && project.getRoot() != null && periodEnd > periodStart) {
            ISourceList all = project.getRoot().getChildsRecurse();
            /* Только видео и картинки проекта, в порядке реального старта. */
            List<ISource> vis = new ArrayList<>();
            for (int i = 0; i < all.size(); i++) {
                ISource s = all.get(i);
                SourceType type = s.getType();
                if (type == SourceType.VIDEO || type == SourceType.IMAGE) {
                    vis.add(s);
                }
            }
            vis.sort(Comparator.comparingLong(ISource::getStartTime));

            long cursor = periodStart;
            /* Раньше этого момента новый слайд начаться не может (конец предыдущего слота и паузы). */
            long nextAllowed = periodStart;
            for (ISource s : vis) {
                long st = s.getStartTime();
                if (st >= periodEnd) {
                    break;
                }
                /* Окно видео - не короче его длины (длинный клип виден целиком, короткий замирает до длины слайда); */
                /* окно картинки - всегда длительность слайда. */
                boolean video = s.getType() == SourceType.VIDEO;
                long win = video ? Math.max(s.getDuration(), windowMs) : windowMs;
                long ownEnd = st + (video ? s.getDuration() : win);
                /* Источник закончился до начала периода - пропускаем. */
                if (ownEnd <= periodStart) {
                    continue;
                }
                long natural = Math.max(st, periodStart);
                /* Слайд начинается в момент старта источника, но не раньше nextAllowed: так источники идут цепочкой и не теряются. */
                long segStart = Math.max(natural, nextAllowed);
                if (segStart >= periodEnd) {
                    break;
                }
                /* Сдвинутый слайд показывается с начала, несдвинутый - с места, где он идёт в момент segStart. */
                long anchor = segStart > natural ? segStart : st;
                /* Конец слота: не короче длительности слайда. */
                long slotEnd = Math.max(anchor + win, segStart + windowMs);
                long clipEnd = Math.min(slotEnd, periodEnd);
                if (clipEnd <= segStart) {
                    continue;
                }
                /* Промежуток между слайдами заполняется пустым отрезком. */
                if (segStart > cursor) {
                    out.add(SliderSegment.empty(cursor, segStart));
                }
                out.add(SliderSegment.source(segStart, clipEnd, s.getType(), s.getId(),
                        s.getStartTime(), anchor, s.getDuration(), coef));
                cursor = clipEnd;
                /* Следующий слайд - не раньше конца слота плюс минимальная пауза. */
                nextAllowed = slotEnd + minPauseMs;
            }
            if (cursor < periodEnd) {
                out.add(SliderSegment.empty(cursor, periodEnd));
            }
            /* Склеиваем соседние отрезки одного источника и соседние пустые. */
            out = merge(out);
        }
        if (out.isEmpty() && periodEnd > periodStart) {
            out.add(SliderSegment.empty(periodStart, periodEnd));
        }
        return new SliderTimelineMap(out.toArray(new SliderSegment[0]));
    }

    /* Склейка: два подряд идущих пустых отрезка или два отрезка одного источника превращаются в один. */
    private static List<SliderSegment> merge(List<SliderSegment> in) {
        List<SliderSegment> r = new ArrayList<>();
        for (SliderSegment s : in) {
            if (!r.isEmpty()) {
                SliderSegment last = r.get(r.size() - 1);
                boolean same = last.kind == s.kind && last.end == s.start
                        && (s.kind == SliderSegmentKind.EMPTY || last.sourceId == s.sourceId);
                if (same) {
                    SliderSegment merged = s.kind == SliderSegmentKind.EMPTY
                            ? SliderSegment.empty(last.start, s.end)
                            : SliderSegment.source(last.start, s.end, last.sourceType,
                                    last.sourceId, last.contentBase, last.anchor, last.sourceDuration, last.coef);
                    r.set(r.size() - 1, merged);
                    continue;
                }
            }
            r.add(s);
        }
        return r;
    }
}
```

## Назначение

`SliderTimelineMap` — расписание слайдера. Из списка источников проекта и настроек «Длительность слайда, с», «Минимальная пауза, с» и «Режим времени» он строит массив [отрезков](RU-SliderSegment), покрывающих весь период проекта: на каждом моменте времени известно, какой источник сейчас показывается или что слайдер пуст.

## Как работает

**Данные.** Из проекта берутся все источники типов `VIDEO` и `IMAGE` из всего дерева (`getChildsRecurse()`), отсортированные по времени старта. Другие типы источников игнорируются.

**Настройки.** Параметры `build(...)`: `windowMs` — длительность слайда, `minPauseMs` — минимальная пауза (оба умножены на скорость плеера), `coef` — множитель [режима времени](RU-SliderTimeMode).

**Рисование.** Класс не рисует, он только раскладывает время. Алгоритм жадный:

1. Для каждого источника в порядке старта вычисляется окно показа `win`: для видео `max(длина клипа, windowMs)`, для картинки `windowMs`.
2. Источник, закончившийся до начала периода, пропускается; источник, начинающийся после конца периода, останавливает построение.
3. Начало слайда — старт источника (или начало периода, если источник уже идёт), но не раньше `nextAllowed`. Если старт попал в слот или паузу предыдущего слайда, слайд сдвигается на её конец — источники идут цепочкой и не пропадают.
4. Конец слота — `max(anchor + win, segStart + windowMs)`; конец отрезка обрезается периодом проекта.
5. Пробелы между слайдами, начало и конец периода заполняются отрезками `EMPTY`.
6. `merge(...)` склеивает соседние `EMPTY` и соседние отрезки одного источника.

Если источников нет, карта состоит из одного `EMPTY` на весь период. `find(t)` — бинарный поиск по `start`.

## Особенности и ограничения

- Карта кэшируется в `SliderIndicator` и перестраивается при смене периода, настроек, скорости плеера или набора видео и картинок (ключ `mapKey(...)`).
- Окно и пауза умножены на скорость плеера, поэтому раскладка зависит от неё.
- Время старта берётся из проекта (`getStartTime()`), поэтому порядок слайдов определяется положением источников на шкале, а не их порядком в списке.
- Класс package-private.
