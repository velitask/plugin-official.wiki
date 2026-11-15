# DjiImportPlan

[Вверх](RU-Code) | [Предыдущий](RU-GoproImportPlan) | [Следующий](RU-DjiSrtImportPlan) | [English](DjiImportPlan)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [DjiImportPlan.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/plans/DjiImportPlan.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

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
import com.velitask.sdk.SensorType;
import com.velitask.sdk.scenario.ImportPlan;
import java.util.Map;

/* План импорта телеметрии из видео DJI. */
public final class DjiImportPlan extends ImportPlan {

    /* Идентификатор формата импорта. */
    public static final String FORMAT_ID = "dji";

    public DjiImportPlan() {
        super(FORMAT_ID);
    }

    @Override
    protected void define() {
        /* Координаты: отбраковка плохих точек (проверка границ), паузы из файла, сжатие. */
        sensor(SensorType.GEO)
                .step(GeoBadPointFilter.NAME, Map.of(BadPointFilter.USE_RANGE, true))
                .step(ExplicitGaps.NAME)
                .step(SameValueCompress.NAME);
        /* Высота: паузы из файла по геотреку. */
        sensor(SensorType.ELEVATION)
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Скорость: отбраковка отрицательных значений (верхней границы нет), паузы из файла. */
        sensor(SensorType.SPEED)
                .step(SpeedBadPointFilter.NAME, Map.of(
                        BadPointFilter.USE_RANGE, true, BadPointFilter.MIN, 0, BadPointFilter.MAX, FormulaParameters.NO_LIMIT))
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Углы ориентации: без сглаживания, допуск сжатия 1 градус. */
        sensor(SensorType.ATTITUDE)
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

План импорта телеметрии, записанной внутри видеофайлов DJI: координаты, высота, скорость и углы ориентации корпуса или подвеса, плюс вычисляемые расстояние, перегрузка и уклон. Все сценарии включены.

План не обрабатывает данные сам. Он говорит приложению, какие шаги (формулы) применить к каждому сенсору источника, в каком порядке и с какими значениями параметров. Сами шаги лежат в пакетах `processing/gaps`, `processing/filters` и `processing/compress`, а список планов собирает [BuiltinScenarios](RU-BuiltinScenarios). Название и описание формата в настройках импорта — строки `Plugin.ImportPlan.dji.title` («DJI») и `Plugin.ImportPlan.dji.description`.

## Как работает

**Данные.** Идентификатор формата — `"dji"` (константа `FORMAT_ID`), он передаётся в конструктор базового `ImportPlan`. Метод `define()` объявляет сценарии сенсоров двумя способами: `sensor(тип)` — сенсор, который источник читает из файла, и `computed(тип)` — сенсор, который приложение вычисляет из других (канал `SensorType.GEO`). `.disabled()` — сценарий выключен по умолчанию, пользователь может включить его в настройках импорта. `.step(имя, значения, привязки)` добавляет шаг: имя — `NAME` шага, `Map.of(...)` — значения параметров, `track(...)` — сенсор, дающий геотрек шагу пауз, `reference(...)` — опорный сенсор. Шаг без `Map` берёт значения по умолчанию.

Паузы везде берёт `ExplicitGaps` («Паузы из файла»). Верхняя граница скорости задана константой `FormulaParameters.NO_LIMIT` (1,0e9): отбрасываются только отрицательные значения.

**Настройки.** Значения шагов ниже взяты из кода плана; единицы — как в описании параметра шага (скорость в км/ч, расстояния в метрах, время в секундах, баланс и уклон в процентах, ускорение в мм/с², вращение в °/с).

| Сенсор | Шаги и значения |
|---|---|
| Координаты (`GEO`) | «Плохие точки GPS»: проверка границ включена (допустимые широту и долготу задаёт сам шаг); «Паузы из файла»; «Сжатие данных» |
| Высота (`ELEVATION`) | «Паузы из файла» (трек — `GEO`); «Сжатие данных» |
| Скорость (`SPEED`) | «Плохие точки скорости»: проверка границ включена, от 0 до `NO_LIMIT` (1,0e9); «Паузы из файла» (трек — `GEO`); «Сжатие данных» |
| Углы ориентации (`ATTITUDE`) | «Паузы из файла» (трек — `GEO`); «Сглаживание средним: углы»: окно 0 (без сглаживания); «Сжатие с допуском: углы»: допуск 1° |
| Расстояние, вычисляемое (`computed DISTANCE`) | «Сжатие данных» |
| Перегрузка, вычисляемая (`computed GFORCE`) | «Сжатие данных» |
| Уклон, вычисляемый (`computed SLOPE`) | «Сжатие данных» |

Выключенных сценариев в плане нет.

**Рисование.** Не применимо: план только задаёт порядок и значения обработки.

## Особенности и ограничения

- В отличие от DJI SRT, углы ориентации здесь включены.
- Паузы координат не ищутся по разрыву записи: используются только паузы из файла.
- Для вычисляемого уклона отбраковки нет.
- Пользователь может поменять значения и включить или выключить сценарии; план задаёт только значения по умолчанию.
- Публичный конструктор без аргументов обязателен: без него пользователь не смог бы менять значения плана в настройках. Класс `final`.
