# ExplicitGaps

[Вверх](RU-Code) | [Предыдущий](RU-StepGaps) | [Следующий](RU-UnchangedGaps) | [English](ExplicitGaps)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [ExplicitGaps.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/gaps/ExplicitGaps.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.gaps;

import com.velitask.sdk.data.SensorAtom;
import com.velitask.sdk.scenario.GapInput;
import com.velitask.sdk.scenario.GapsStep;
import com.velitask.sdk.scenario.IStepControl;

/* Формула «Паузы из файла»: собственных пауз не ищет, оставляет только записанные прибором. */
public final class ExplicitGaps extends GapsStep<SensorAtom> {

    /* Стабильное имя шага; ключи локализации Plugin.ImportStep.explicitGaps.* */
    public static final String NAME = "explicitGaps";

    public ExplicitGaps() {
        super(NAME, 1, SensorAtom.class);
    }

    @Override
    /* Ни после одного атома пауза не ставится; паузы из файла добавляет базовый класс GapsStep. */
    protected boolean[] detect(GapInput<SensorAtom> input, IStepControl control) {
        return new boolean[input.atoms().length];
    }
}
```

## Назначение

`ExplicitGaps` — формула «Паузы из файла» (`explicitGaps`): оставляет только те паузы, которые записал сам прибор (кнопка паузы, автопауза, начало нового отрезка записи), и новых пауз не ищет. Это самая частая формула во встроенных сценариях: ею закрывается большинство сенсоров FIT, GoPro, DJI и GPX, у которых границы записи уже известны из файла.

## Как работает

**Данные.** Формула ничего не читает: `detect(...)` возвращает массив `false` длиной в число атомов.

**Параметры.** Своих параметров у формулы нет (`defineFormulaParameters()` не переопределён и возвращает пустой набор). Остаётся только общий параметр базового класса «Стоял, если сместился меньше, м» (`stoodMeters`, по умолчанию 30): по нему записанная прибором пауза помечается как стоянка, если трек за её время сместился меньше этого расстояния.

**Откуда берутся паузы.** Всю работу делает `GapsStep`. Перед вызовом `detect(...)` он делит строки пауз входа на строки формата файла (причины `TIMER`, `SEGMENT`, `SIGNAL`), ручные строки и строки, записанные предыдущими шагами. После `detect(...)` объединяет их с найденными формулой паузами, раскладывает атомы по отрезкам и пишет строки пауз. Поэтому у `ExplicitGaps` результат — ровно паузы из файла плюс ручные и унаследованные.

## Особенности и ограничения

- Шаг ничего не находит сам: если прибор не записал пауз, результат без пауз. Для поиска по данным служат другие формулы (`StepGaps`, `UnchangedGaps` и т. д.).
- Паузы из файла и ручные паузы сохраняются любой формулой пауз: после шага базовый класс проверяет, что ни одна из них не потеряна.
- Сенсору с координатами трек не нужен; сенсорам без координат во встроенных сценариях привязывается GPS-сенсор (роль `track`), чтобы описывать паузы смещением.
