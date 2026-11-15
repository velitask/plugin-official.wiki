# SlopeDetector

[Вверх](RU-Code) | [Предыдущий](RU-GeoPlaceLabelsFigure) | [Следующий](RU-SlopeGroup) | [English](SlopeDetector)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeDetector.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeDetector.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.slope;

import com.velitask.sdk.data.SlopeSensorAtom;
import java.util.ArrayList;
import java.util.List;

/*
 * Потоковый детектор групп уклона. Принимает атомы по одному в порядке времени
 * и собирает подряд идущие атомы с одинаковым slopeType в группы; паузы записи группы разделяют.
 */
public class SlopeDetector {

    /* Группа, в которую сейчас накапливаются атомы. */
    private SlopeGroup mCurrentGroup;
    /* Все собранные группы в порядке формирования. */
    private final List<SlopeGroup> mGroups = new ArrayList<>();

    public List<SlopeGroup> getGroups() {
        return mGroups;
    }

    public SlopeGroup getCurrentGroup() {
        return mCurrentGroup;
    }

    /*
     * Добавляет атом. Возвращает true, если началась новая группа (первый атом,
     * смена slopeType или пауза записи между атомами), и false, если атом дописан в текущую.
     */
    public boolean add(SlopeSensorAtom a) {
        if (mCurrentGroup == null) {
            mGroups.add(mCurrentGroup = new SlopeGroup(a));
            return true;
        }
        /* Группа не переходит через паузу записи: атом должен продолжать последний атом группы. */
        List<SlopeSensorAtom> list = mCurrentGroup.getList();
        SlopeSensorAtom last = list.get(list.size() - 1);
        if (mCurrentGroup.getType() == a.slopeType && last.continuesWith(a)) {
            mCurrentGroup.add(a);
            return false;
        }
        mGroups.add(mCurrentGroup = new SlopeGroup(a));
        return true;
    }
}
```

## Назначение

`SlopeDetector` объединяет последовательность атомов уклона (`SlopeSensorAtom`) в группы — непрерывные участки одного типа: подъём, спуск или равнина. Из групп затем строятся строки таблицы `slope_groups`, которые используют [SlopeTextIndicator](RU-SlopeTextIndicator) и [SlopeChartIndicator](RU-SlopeChartIndicator).

## Как работает

- Детектор потоковый: вызывающий код передаёт атомы по одному в порядке `timeRaw`.
- Первый атом открывает первую группу.
- Каждый следующий атом сравнивается с текущей группой: если `slopeType` совпал и атом продолжает последний атом группы (`last.continuesWith(a)` — он позже по времени и относится к тому же отрезку записи, то есть между ними нет паузы), он дописывается в группу (`add` возвращает `false`); иначе открывается новая группа (`add` возвращает `true`).
- `getGroups()` возвращает все группы в порядке создания, `getCurrentGroup()` — последнюю открытую.
- Использование: `VelitaskPlagin.onSourceImported` читает все атомы сенсора уклона в порядке `timeRaw`, прогоняет их через детектор, затем для каждой группы вызывает `SlopeGroup.buildAtom` и записывает результат в БД плагина (см. [VelitaskPlagin](RU-VelitaskPlagin)). Возвращаемое значение `add` там не используется.

## Особенности и ограничения

- Детектор не сглаживает данные: каждое кратковременное изменение `slopeType` создаёт отдельную группу, в том числе из одного атома.
- Пауза записи между атомами (в том числе при одинаковом `slopeType`) всегда начинает новую группу: участок подъёма, прерванный остановкой, делится на две группы. Принадлежность к отрезку записи определяется полем `segmentStart` атома, которое `VelitaskPlagin` читает из `sensors_slope_data`.
- Порядок атомов не проверяется — при неотсортированном входе группы получатся неверными.
- Детектор не знает ни о БД, ни о сенсоре; идентификатор сенсора и номер группы (`measureIndex`) подставляются позже в `SlopeGroup.buildAtom`.
- Потокобезопасности нет: один экземпляр на один проход импорта.
