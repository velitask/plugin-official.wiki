# DjiSrtImportPlan

[Вверх](RU-Code) | [Предыдущий](RU-DjiImportPlan) | [Следующий](RU-StepGaps) | [English](DjiSrtImportPlan)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [DjiSrtImportPlan.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/plans/DjiSrtImportPlan.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.plans;

import com.velitask.plugin.official.processing.FormulaParameters;
import com.velitask.plugin.official.processing.compress.AttitudeToleranceCompress;
import com.velitask.plugin.official.processing.compress.SameValueCompress;
import com.velitask.plugin.official.processing.compress.ToleranceCompress;
import com.velitask.plugin.official.processing.filters.AttitudeAverageFilter;
import com.velitask.plugin.official.processing.filters.BadPointFilter;
import com.velitask.plugin.official.processing.filters.GeoBadPointFilter;
import com.velitask.plugin.official.processing.filters.SpeedBadPointFilter;
import com.velitask.plugin.official.processing.filters.VectorAverageFilter;
import com.velitask.plugin.official.processing.gaps.ExplicitGaps;
import com.velitask.plugin.official.processing.gaps.StepGaps;
import com.velitask.sdk.SensorType;
import com.velitask.sdk.scenario.ImportPlan;
import java.util.Map;

/* План импорта телеметрии DJI из файла SRT. */
public final class DjiSrtImportPlan extends ImportPlan {

    /* Идентификатор формата импорта. */
    public static final String FORMAT_ID = "dji-srt";

    public DjiSrtImportPlan() {
        super(FORMAT_ID);
    }

    @Override
    protected void define() {
        /* Паузы по разрыву: минимальный разрыв 10 с, множитель шага 5. */
        Map<String, Object> stepValues = Map.of(StepGaps.MIN_STEP_SEC, 10, StepGaps.STEP_FACTOR, 5);
        /* Координаты: отбраковка плохих точек (проверка границ), паузы по разрыву, сжатие. */
        sensor(SensorType.GEO)
                .step(GeoBadPointFilter.NAME, Map.of(BadPointFilter.USE_RANGE, true))
                .step(StepGaps.NAME, stepValues)
                .step(SameValueCompress.NAME);
        /* Высота: те же паузы по разрыву, геотрек берётся с координат. */
        sensor(SensorType.ELEVATION)
                .step(StepGaps.NAME, stepValues, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Скорость: отбраковка отрицательных значений, паузы из файла. */
        sensor(SensorType.SPEED)
                .step(SpeedBadPointFilter.NAME, Map.of(
                        BadPointFilter.USE_RANGE, true, BadPointFilter.MIN, 0, BadPointFilter.MAX, FormulaParameters.NO_LIMIT))
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Углы ориентации выключены по умолчанию; без сглаживания, допуск сжатия 1 градус. */
        sensor(SensorType.ATTITUDE).disabled()
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(AttitudeAverageFilter.NAME, Map.of(VectorAverageFilter.WINDOW_SEC, 0))
                .step(AttitudeToleranceCompress.NAME, Map.of(ToleranceCompress.TOLERANCE, 1));
        /* Вычисляемые расстояние, перегрузка и уклон: только сжатие. */
        computed(SensorType.DISTANCE)
                .step(SameValueCompress.NAME);
        computed(SensorType.GFORCE)
                .step(SameValueCompress.NAME);
        computed(SensorType.SLOPE)
                .step(SameValueCompress.NAME);
    }
}
```

## Назначение

План импорта телеметрии DJI из файла субтитров SRT рядом с роликом: координаты, высота, скорость и углы ориентации (выключены по умолчанию), плюс вычисляемые расстояние, перегрузка и уклон.

План не обрабатывает данные сам. Он говорит приложению, какие шаги (формулы) применить к каждому сенсору источника, в каком порядке и с какими значениями параметров. Сами шаги лежат в пакетах `processing/gaps`, `processing/filters` и `processing/compress`, а список планов собирает [BuiltinScenarios](RU-BuiltinScenarios). Название и описание формата в настройках импорта — строки `Plugin.ImportPlan.dji-srt.title` («DJI SRT») и `Plugin.ImportPlan.dji-srt.description`.

## Как работает

**Данные.** Идентификатор формата — `"dji-srt"` (константа `FORMAT_ID`), он передаётся в конструктор базового `ImportPlan`. Метод `define()` объявляет сценарии сенсоров двумя способами: `sensor(тип)` — сенсор, который источник читает из файла, и `computed(тип)` — сенсор, который приложение вычисляет из других (канал `SensorType.GEO`). `.disabled()` — сценарий выключен по умолчанию, пользователь может включить его в настройках импорта. `.step(имя, значения, привязки)` добавляет шаг: имя — `NAME` шага, `Map.of(...)` — значения параметров, `track(...)` — сенсор, дающий геотрек шагу пауз, `reference(...)` — опорный сенсор. Шаг без `Map` берёт значения по умолчанию.

У координат и высоты стоит `StepGaps` («Паузы по разрыву записи»): минимальный разрыв 10 с и множитель 5, скорость движения в разрыве не задана (действует умолчание шага). У скорости и углов — `ExplicitGaps` с привязкой `track(SensorType.GEO)`. Верхняя граница скорости задана `FormulaParameters.NO_LIMIT`.

**Настройки.** Значения шагов ниже взяты из кода плана; единицы — как в описании параметра шага (скорость в км/ч, расстояния в метрах, время в секундах, баланс и уклон в процентах, ускорение в мм/с², вращение в °/с).

| Сенсор | Шаги и значения |
|---|---|
| Координаты (`GEO`) | «Плохие точки GPS»: проверка границ включена; «Паузы по разрыву записи»: минимальный разрыв 10 с, множитель шага 5; «Сжатие данных» |
| Высота (`ELEVATION`) | «Паузы по разрыву записи»: 10 с, множитель 5, трек — `GEO`; «Сжатие данных» |
| Скорость (`SPEED`) | «Плохие точки скорости»: проверка границ включена, от 0 до `NO_LIMIT` (1,0e9); «Паузы из файла» (трек — `GEO`); «Сжатие данных» |
| Углы ориентации (`ATTITUDE`), выключены | «Паузы из файла» (трек — `GEO`); «Сглаживание средним: углы»: окно 0; «Сжатие с допуском: углы»: допуск 1° |
| Расстояние, вычисляемое (`computed DISTANCE`) | «Сжатие данных» |
| Перегрузка, вычисляемая (`computed GFORCE`) | «Сжатие данных» |
| Уклон, вычисляемый (`computed SLOPE`) | «Сжатие данных» |

**Рисование.** Не применимо: план только задаёт порядок и значения обработки.

## Особенности и ограничения

- Отличия от плана видео DJI: паузы координат и высоты ищутся по разрыву записи, а углы ориентации выключены.
- У координат и высоты шаги пауз разные (`StepGaps`), у скорости и углов — `ExplicitGaps`; план не объясняет, почему.
- Пользователь может поменять значения и включить или выключить сценарии; план задаёт только значения по умолчанию.
- Публичный конструктор без аргументов обязателен: без него пользователь не смог бы менять значения плана в настройках. Класс `final`.
