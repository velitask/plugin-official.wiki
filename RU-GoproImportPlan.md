# GoproImportPlan

[Вверх](RU-Code) | [Предыдущий](RU-TmgImportPlan) | [Следующий](RU-DjiImportPlan) | [English](GoproImportPlan)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GoproImportPlan.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/plans/GoproImportPlan.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.plans;

import com.velitask.plugin.official.processing.compress.AccelToleranceCompress;
import com.velitask.plugin.official.processing.compress.GyroToleranceCompress;
import com.velitask.plugin.official.processing.compress.OrientToleranceCompress;
import com.velitask.plugin.official.processing.compress.SameValueCompress;
import com.velitask.plugin.official.processing.compress.ToleranceCompress;
import com.velitask.plugin.official.processing.filters.AccelAverageFilter;
import com.velitask.plugin.official.processing.filters.BadPointFilter;
import com.velitask.plugin.official.processing.filters.DriftFilter;
import com.velitask.plugin.official.processing.filters.ElevationBadPointFilter;
import com.velitask.plugin.official.processing.filters.ExponentialFilter;
import com.velitask.plugin.official.processing.filters.GeoBadPointFilter;
import com.velitask.plugin.official.processing.filters.GyroAverageFilter;
import com.velitask.plugin.official.processing.filters.OrientAverageFilter;
import com.velitask.plugin.official.processing.filters.SlopeBadPointFilter;
import com.velitask.plugin.official.processing.filters.SpeedBadPointFilter;
import com.velitask.plugin.official.processing.filters.SpeedDriftFilter;
import com.velitask.plugin.official.processing.filters.SpeedExponentialFilter;
import com.velitask.plugin.official.processing.filters.VectorAverageFilter;
import com.velitask.plugin.official.processing.gaps.ExplicitGaps;
import com.velitask.sdk.SensorType;
import com.velitask.sdk.scenario.ImportPlan;
import java.util.Map;

/* План импорта телеметрии GoPro. */
public final class GoproImportPlan extends ImportPlan {

    /* Идентификатор формата импорта. */
    public static final String FORMAT_ID = "gopro";

    public GoproImportPlan() {
        super(FORMAT_ID);
    }

    @Override
    protected void define() {
        /* Координаты: 8 с после паузы не верим, скачок быстрее 200 км/ч отбрасывается, */
        /* сброс после перерыва 30 с, маркер «нет данных» отбрасывается. */
        sensor(SensorType.GEO)
                .step(GeoBadPointFilter.NAME, Map.of(
                        BadPointFilter.SETTLE_SEC, 8, BadPointFilter.MAX_RATE, 200, BadPointFilter.RATE_RESET_SEC, 30,
                        BadPointFilter.USE_MARKER, true))
                .step(ExplicitGaps.NAME)
                .step(SameValueCompress.NAME);
        /* Скорость (выключена): отбраковка в первые 8 с после паузы, */
        /* дрейф обнуляется ниже 4 км/ч, плавное сглаживание с коэффициентом 0,4. */
        sensor(SensorType.SPEED).disabled()
                .step(SpeedBadPointFilter.NAME, Map.of(BadPointFilter.SETTLE_SEC, 8))
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SpeedDriftFilter.NAME, Map.of(DriftFilter.SPEED_BELOW, 4))
                .step(SpeedExponentialFilter.NAME, Map.of(ExponentialFilter.ALPHA, 0.4))
                .step(SameValueCompress.NAME);
        /* Высота (выключена): отбраковка в первые 8 с после паузы. */
        sensor(SensorType.ELEVATION).disabled()
                .step(ElevationBadPointFilter.NAME, Map.of(BadPointFilter.SETTLE_SEC, 8))
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Температура (выключена): только паузы и сжатие. */
        sensor(SensorType.TEMPERATURE).disabled()
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Ускорение (выключено): среднее в окне 0,04 с, допуск сжатия 981 мм/с² (около 0,1 g). */
        sensor(SensorType.ACCEL).disabled()
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(AccelAverageFilter.NAME, Map.of(VectorAverageFilter.WINDOW_SEC, 0.04))
                .step(AccelToleranceCompress.NAME, Map.of(ToleranceCompress.TOLERANCE, 981));
        /* Вращение (выключено): среднее в окне 0,04 с, допуск сжатия 4 °/с. */
        sensor(SensorType.GYRO).disabled()
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(GyroAverageFilter.NAME, Map.of(VectorAverageFilter.WINDOW_SEC, 0.04))
                .step(GyroToleranceCompress.NAME, Map.of(ToleranceCompress.TOLERANCE, 4));
        /* Ориентация камеры (выключена): без сглаживания, допуск сжатия 0,01 (около 1°). */
        sensor(SensorType.ORIENT).disabled()
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(OrientAverageFilter.NAME, Map.of(VectorAverageFilter.WINDOW_SEC, 0))
                .step(OrientToleranceCompress.NAME, Map.of(ToleranceCompress.TOLERANCE, 0.01));
        /* Вычисляемые расстояние и перегрузка (выключены): только сжатие. */
        computed(SensorType.DISTANCE).disabled()
                .step(SameValueCompress.NAME);
        computed(SensorType.GFORCE).disabled()
                .step(SameValueCompress.NAME);
        /* Вычисляемый уклон (выключен): отбраковка вне -45..45 %, затем сжатие. */
        computed(SensorType.SLOPE).disabled()
                .step(SlopeBadPointFilter.NAME,
                        Map.of(BadPointFilter.USE_RANGE, true, BadPointFilter.MIN, -45, BadPointFilter.MAX, 45))
                .step(SameValueCompress.NAME);
    }
}
```

## Назначение

План импорта телеметрии из роликов GoPro: GPS, скорость, высота, температура, акселерометр, гироскоп и ориентация камеры. Включены только координаты; остальные сценарии выключены по умолчанию, пользователь включает их в настройках импорта.

План не обрабатывает данные сам. Он говорит приложению, какие шаги (формулы) применить к каждому сенсору источника, в каком порядке и с какими значениями параметров. Сами шаги лежат в пакетах `processing/gaps`, `processing/filters` и `processing/compress`, а список планов собирает [BuiltinScenarios](RU-BuiltinScenarios). Название и описание формата в настройках импорта — строки `Plugin.ImportPlan.gopro.title` («GoPro») и `Plugin.ImportPlan.gopro.description`.

## Как работает

**Данные.** Идентификатор формата — `"gopro"` (константа `FORMAT_ID`), он передаётся в конструктор базового `ImportPlan`. Метод `define()` объявляет сценарии сенсоров двумя способами: `sensor(тип)` — сенсор, который источник читает из файла, и `computed(тип)` — сенсор, который приложение вычисляет из других (канал `SensorType.GEO`). `.disabled()` — сценарий выключен по умолчанию, пользователь может включить его в настройках импорта. `.step(имя, значения, привязки)` добавляет шаг: имя — `NAME` шага, `Map.of(...)` — значения параметров, `track(...)` — сенсор, дающий геотрек шагу пауз, `reference(...)` — опорный сенсор. Шаг без `Map` берёт значения по умолчанию.

У GoPro почти везде стоит `ExplicitGaps` («Паузы из файла»), а геотрек остальных сенсоров берётся из `track(SensorType.GEO)`. Параметр `BadPointFilter.SETTLE_SEC` (8 с) отбрасывает значения в первые секунды после паузы, пока приёмник GPS ещё не установился.

**Настройки.** Значения шагов ниже взяты из кода плана; единицы — как в описании параметра шага (скорость в км/ч, расстояния в метрах, время в секундах, баланс и уклон в процентах, ускорение в мм/с², вращение в °/с).

| Сенсор | Шаги и значения |
|---|---|
| Координаты (`GEO`), включены | «Плохие точки GPS»: время установления 8 с, предел скорости изменения 200 км/ч, сброс после перерыва 30 с, маркер «нет данных» отбрасывается; «Паузы из файла»; «Сжатие данных» |
| Скорость (`SPEED`), выключена | «Плохие точки скорости»: время установления 8 с; «Паузы из файла» (трек — `GEO`); «Дрейф скорости на стоянке»: обнулять ниже 4 км/ч; «Плавное сглаживание: скорость»: коэффициент 0,4; «Сжатие данных» |
| Высота (`ELEVATION`), выключена | «Плохие точки высоты»: время установления 8 с; «Паузы из файла»; «Сжатие данных» |
| Температура (`TEMPERATURE`), выключена | «Паузы из файла»; «Сжатие данных» |
| Ускорение (`ACCEL`), выключено | «Паузы из файла»; «Сглаживание средним: ускорение»: окно 0,04 с; «Сжатие с допуском: ускорение»: допуск 981 мм/с² |
| Вращение (`GYRO`), выключено | «Паузы из файла»; «Сглаживание средним: вращение»: окно 0,04 с; «Сжатие с допуском: вращение»: допуск 4 °/с |
| Ориентация камеры (`ORIENT`), выключена | «Паузы из файла»; «Сглаживание средним: ориентация камеры»: окно 0 (без сглаживания); «Сжатие с допуском: ориентация камеры»: допуск 0,01 |
| Расстояние, вычисляемое (`computed DISTANCE`), выключено | «Сжатие данных» |
| Перегрузка, вычисляемая (`computed GFORCE`), выключена | «Сжатие данных» |
| Уклон, вычисляемый (`computed SLOPE`), выключен | «Плохие точки уклона»: проверка границ включена, -45..45; «Сжатие данных» |

Окно 0 у шага среднего означает «не сглаживать»; сам шаг при этом остаётся в сценарии.

**Рисование.** Не применимо: план только задаёт порядок и значения обработки.

## Особенности и ограничения

- Включены только координаты: скорость, высота, температура, датчики и все вычисляемые сенсоры выключены по умолчанию.
- Единственный план со сглаживанием скорости, дрейфом скорости и сглаживанием датчиков ускорения, вращения и ориентации камеры.
- Допуски сжатия заданы в единицах своих сенсоров, поэтому числа несравнимы между собой (981 мм/с², 4 °/с, 0,01).
- Пользователь может поменять значения и включить или выключить сценарии; план задаёт только значения по умолчанию.
- Публичный конструктор без аргументов обязателен: без него пользователь не смог бы менять значения плана в настройках. Класс `final`.
