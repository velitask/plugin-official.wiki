# SlopeDetector

[Вверх](RU-Code) | [Предыдущий](RU-MillimetersChart) | [Следующий](RU-SlopeGroup) | [English](SlopeDetector)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeDetector.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeDetector.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.slope;

import com.velitask.sdk.data.SlopeSensorAtom;
import java.util.ArrayList;
import java.util.List;

/*
 * Streaming-детектор slope-групп. Принимает атомы по одному в порядке timeRaw,
 * собирает их в группы — последовательные атомы с одинаковым slopeType.
 * Используется в VelitaskPlagin.onSourceImported при импорте source.
 */
public class SlopeDetector {

    /* Группа, в которую сейчас аккумулируются атомы. */
    private SlopeGroup mCurrentGroup;

    /* Все собранные группы, в порядке формирования (по timeRaw). */
    private final List<SlopeGroup> mGroups = new ArrayList<>();

    public List<SlopeGroup> getGroups() {
        return mGroups;
    }

    public SlopeGroup getCurrentGroup() {
        return mCurrentGroup;
    }

    /*
     * Кормит детектор одним атомом. Возвращает true если стартовала новая
     * группа (тип атома != тип текущей), false если атом продолжил текущую.
     * Каждый атом попадает ровно в одну группу — текущую на момент вызова.
     */
    public boolean add(SlopeSensorAtom a) {
        if (mCurrentGroup == null) {
            /* Первый атом — стартует первая группа. */
            mGroups.add(mCurrentGroup = new SlopeGroup(a));
            return true;
        }
        if (mCurrentGroup.getType() == a.slopeType) {
            /* Тип совпал — продолжаем текущую группу. */
            mCurrentGroup.add(a);
            return false;
        }
        /* Тип сменился — закрываем старую, открываем новую. */
        mGroups.add(mCurrentGroup = new SlopeGroup(a));
        return true;
    }
}
```

## Назначение

`SlopeDetector` — streaming-агрегатор slope-атомов в группы. Вызывается из [`VelitaskPlagin.onSourceImported`](RU-VelitaskPlagin) при импорте source со slope-сенсором: detector прокачивается через все атомы трека и выдаёт список slope-групп — максимальных непрерывных серий атомов с одинаковым `slopeType` (подъём, спуск, равнина).

## Как работает

**Данные.** На вход — атомы [`SlopeSensorAtom`][javadoc-SlopeSensorAtom] по одному в порядке `timeRaw`. На выход — `List<SlopeGroup>` через `getGroups()`.

**Алгоритм.** Простое state-machine: первый атом стартует первую группу. Каждый следующий: если `slopeType == текущая.type` → добавляется в текущую группу; иначе → закрывает старую, открывает новую с этим атомом как первым.

## Особенности и ограничения

- **Streaming, а не batch** — атомы должны идти в порядке `timeRaw`. Вне порядка — группы будут разорваны.
- **Каждый атом → ровно одна группа** — нет атомов вне групп.
- **Немутируемых проверок нет** — повторный вызов `add()` после построения корректен (просто продолжает поток), но семантически не имеет смысла после `getGroups()`.

[javadoc-SlopeSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/data/SlopeSensorAtom.html





