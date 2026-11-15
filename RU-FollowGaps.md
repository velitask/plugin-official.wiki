# FollowGaps

[Вверх](RU-Code) | [Предыдущий](RU-UnchangedGaps) | [Следующий](RU-ThresholdGaps) | [English](FollowGaps)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [FollowGaps.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/gaps/FollowGaps.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.gaps;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.scenario.GapInput;
import com.velitask.sdk.scenario.GapsStep;
import com.velitask.sdk.scenario.IStepControl;
import com.velitask.sdk.scenario.NeighborInput;
import java.util.Arrays;
import java.util.List;

/* Формула «Паузы как у опорного сенсора»: повторяет паузы другого сенсора того же источника. */
public final class FollowGaps extends GapsStep<SensorAtom> {

    /* Стабильное имя шага; ключи локализации Plugin.ImportStep.followGaps.* */
    public static final String NAME = "followGaps";

    public FollowGaps() {
        super(NAME, 1, SensorAtom.class);
    }

    @Override
    /* Входные роли: геотрек для описания паузы и опорный сенсор, чьи паузы повторяются. */
    public String[] inputRoles() {
        return new String[]{TRACK, REFERENCE};
    }

    @Override
    /* Без опорного сенсора пауз нет. */
    protected boolean[] detect(GapInput<SensorAtom> input, IStepControl control) {
        long[] times = input.times();
        boolean[] pauseAfter = new boolean[times.length];
        /* Результат сенсора, который сценарий привязал к роли reference. */
        NeighborInput reference = input.neighbor(REFERENCE);
        if (reference == null) {
            return pauseAfter;
        }
        /* Отрезки записи опорного сенсора: между соседними отрезками пауза. */
        List<List<SensorAtom>> segments = SensorAtom.splitSegments(Arrays.asList(reference.atoms()));
        int next = 0;
        for (int s = 0; s + 1 < segments.size(); s++) {
            List<SensorAtom> segment = segments.get(s);
            /* Пауза опорного: от конца его последнего атома до начала первого атома следующего отрезка. */
            long pauseFrom = segment.get(segment.size() - 1).getNextTimeRaw();
            long pauseTo = segments.get(s + 1).get(0).timeRaw;
            /* Встаём на последний собственный атом, начавшийся не позже начала паузы. */
            while (next < times.length - 1 && times[next + 1] <= pauseFrom) {
                next++;
            }
            /* Пауза после каждого атома, начавшегося до конца паузы опорного. */
            for (int i = next; i < times.length - 1 && times[i] < pauseTo; i++) {
                pauseAfter[i] = true;
            }
        }
        return pauseAfter;
    }
}
```

## Назначение

`FollowGaps` — формула «Паузы как у опорного сенсора» (`followGaps`): повторяет паузы другого сенсора этого же источника, чтобы записи прерывались одновременно. Типичный случай — сенсор, который сам пауз не помечает, а опорным служит сенсор с известными остановками. Формула зарегистрирована в `BuiltinScenarios`, но ни один встроенный сценарий её не подключает: её выбирают в собственных сценариях, привязав роль `reference`.

## Как работает

**Данные.** Формула берёт результат опорного сенсора — `input.neighbor(REFERENCE)` — и делит его атомы на отрезки записи методом `SensorAtom.splitSegments(...)`: новый отрезок начинается там, где атом не продолжает предыдущий (начинается не позже него или имеет другой `segmentStart`). Паузой опорного сенсора считается промежуток между соседними отрезками: от конца последнего атома первого отрезка (`getNextTimeRaw()`) до `timeRaw` первого атома следующего.

**Параметры.** Своих параметров у формулы нет; остаётся общий параметр «Стоял, если сместился меньше, м» (`stoodMeters`, по умолчанию 30). Роли входа: `track` (унаследована от `GapsStep`) и `reference`; `inputRoles()` возвращает обе.

**Алгоритм.** Для каждой паузы опорного сенсора указатель собственных атомов встаёт на последний атом, начавшийся не позже начала паузы. Затем пауза ставится после каждого собственного атома, начиная с него и далее, пока атом начался раньше конца паузы опорного (последний атом массива пропускается). Собственные атомы внутри паузы опорного, таким образом, отделяются друг от друга, а атом, шедший в момент её начала, завершается.

## Особенности и ограничения

- Если опорный сенсор не привязан или в источнике его нет, `neighbor(REFERENCE)` возвращает `null`, и формула не добавляет пауз.
- Если атомы опорного сенсора образуют один сплошной отрезок, пауз тоже нет.
- Время сопоставляется по сырому времени атомов (`timeRaw`) без интерполяции: граница паузы привязана к границам собственных атомов.
- Паузы из файла и ручные базовый класс сохраняет отдельно, как и для остальных формул.
