# GpxImportPlan

[Вверх](RU-Code) | [Предыдущий](RU-BuiltinScenarios) | [Следующий](RU-FitImportPlan) | [English](GpxImportPlan)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GpxImportPlan.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/plans/GpxImportPlan.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.plans;

import java.util.Map;

import com.velitask.plugin.official.processing.compress.SameValueCompress;
import com.velitask.plugin.official.processing.filters.BadPointFilter;
import com.velitask.plugin.official.processing.filters.CyclingPowerBadPointFilter;
import com.velitask.plugin.official.processing.filters.HeartBadPointFilter;
import com.velitask.plugin.official.processing.filters.SlopeBadPointFilter;
import com.velitask.plugin.official.processing.gaps.ExplicitGaps;
import com.velitask.plugin.official.processing.gaps.StepGaps;
import com.velitask.sdk.SensorType;
import com.velitask.sdk.scenario.ImportPlan;

/* План импорта файлов GPX. */
public final class GpxImportPlan extends ImportPlan {

    /* Идентификатор формата импорта. */
    public static final String FORMAT_ID = "gpx";

    public GpxImportPlan() {
        super(FORMAT_ID);
    }

    @Override
    protected void define() {
        /* Паузы по разрыву для трека и высоты: разрыв от 10 с, множитель шага 5, */
        /* если за разрыв трек прошёл со скоростью от 2 м/с, это не пауза. */
        Map<String, Object> movingTrack = Map.of(
                StepGaps.MIN_STEP_SEC, 10,
                StepGaps.STEP_FACTOR, 5,
                StepGaps.MAX_SPEED, 2
        );
        /* Координаты: паузы по разрыву записи, затем сжатие одинаковых значений. */
        sensor(SensorType.GEO)
                .step(StepGaps.NAME, movingTrack)
                .step(SameValueCompress.NAME);
        /* Высота: те же паузы, геотрек берётся с координат. */
        sensor(SensorType.ELEVATION)
                .step(StepGaps.NAME, movingTrack, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Температура пишется реже: минимальный разрыв 60 с. */
        sensor(SensorType.TEMPERATURE)
                .step(StepGaps.NAME, Map.of(StepGaps.MIN_STEP_SEC, 60, StepGaps.STEP_FACTOR, 5), track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Пульс: отбраковка вне 1..220, паузы из файла по геотреку. */
        sensor(SensorType.HEART)
                .step(HeartBadPointFilter.NAME,
                        Map.of(BadPointFilter.USE_RANGE, true, BadPointFilter.MIN, 1, BadPointFilter.MAX, 220))
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        sensor(SensorType.CADENC)
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Мощность: отбраковка всплесков, паузы из файла по геотреку. */
        sensor(SensorType.CYCLING_POWER)
                .step(CyclingPowerBadPointFilter.NAME,
                        Map.of(BadPointFilter.WINDOW_SEC, 5, BadPointFilter.DEVIATION, 1000, BadPointFilter.FLOOR, 1500))
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Вычисляемые расстояние и перегрузка: только сжатие. */
        computed(SensorType.DISTANCE)
                .step(SameValueCompress.NAME);
        computed(SensorType.GFORCE)
                .step(SameValueCompress.NAME);
        /* Уклон: отбраковка вне -45..45 %, затем сжатие. */
        computed(SensorType.SLOPE)
                .step(SlopeBadPointFilter.NAME,
                        Map.of(BadPointFilter.USE_RANGE, true, BadPointFilter.MIN, -45, BadPointFilter.MAX, 45))
                .step(SameValueCompress.NAME);
    }
}
```

## Назначение

План импорта треков GPX: координаты, высота, температура, пульс, каденс и мощность из файла, плюс вычисляемые расстояние, перегрузка и уклон. Включены все сценарии.

План не обрабатывает данные сам. Он говорит приложению, какие шаги (формулы) применить к каждому сенсору источника, в каком порядке и с какими значениями параметров. Сами шаги лежат в пакетах `processing/gaps`, `processing/filters` и `processing/compress`, а список планов собирает [BuiltinScenarios](RU-BuiltinScenarios). Название и описание формата в настройках импорта — строки `Plugin.ImportPlan.gpx.title` («GPX») и `Plugin.ImportPlan.gpx.description`.

## Как работает

**Данные.** Идентификатор формата — `"gpx"` (константа `FORMAT_ID`), он передаётся в конструктор базового `ImportPlan`. Метод `define()` объявляет сценарии сенсоров двумя способами: `sensor(тип)` — сенсор, который источник читает из файла, и `computed(тип)` — сенсор, который приложение вычисляет из других (канал `SensorType.GEO`). `.disabled()` — сценарий выключен по умолчанию, пользователь может включить его в настройках импорта. `.step(имя, значения, привязки)` добавляет шаг: имя — `NAME` шага, `Map.of(...)` — значения параметров, `track(...)` — сенсор, дающий геотрек шагу пауз, `reference(...)` — опорный сенсор. Шаг без `Map` берёт значения по умолчанию.

Паузы координат, высоты и температуры ищет `StepGaps` («Паузы по разрыву записи»): паузой считается разрыв между точками, который длиннее обычного шага записи, умноженного на множитель, и не короче минимального разрыва. У пульса, каденса и мощности стоит `ExplicitGaps` («Паузы из файла») с привязкой трека к координатам.

**Настройки.** Значения шагов ниже взяты из кода плана; единицы — как в описании параметра шага (скорость в км/ч, расстояния в метрах, время в секундах, баланс и уклон в процентах, ускорение в мм/с², вращение в °/с).

| Сенсор | Шаги и значения |
|---|---|
| Координаты (`GEO`) | «Паузы по разрыву записи»: минимальный разрыв 10 с, множитель шага 5, скорость движения в разрыве 2 м/с; «Сжатие данных» |
| Высота (`ELEVATION`) | «Паузы по разрыву записи»: те же значения (10 с, 5, 2 м/с), трек — `GEO`; «Сжатие данных» |
| Температура (`TEMPERATURE`) | «Паузы по разрыву записи»: минимальный разрыв 60 с, множитель 5, трек — `GEO` (скорость в разрыве не задана, действует умолчание шага); «Сжатие данных» |
| Пульс (`HEART`) | «Плохие точки пульса»: проверка границ включена, от 1 до 220; «Паузы из файла» (трек — `GEO`); «Сжатие данных» |
| Каденс (`CADENC`) | «Паузы из файла» (трек — `GEO`); «Сжатие данных» |
| Мощность (`CYCLING_POWER`) | «Плохие точки мощности»: окно поиска всплеска 5 с, отклонение 1000, нижний порог 1500; «Паузы из файла» (трек — `GEO`); «Сжатие данных» |
| Расстояние, вычисляемое (`computed DISTANCE`) | «Сжатие данных» |
| Перегрузка, вычисляемая (`computed GFORCE`) | «Сжатие данных» |
| Уклон, вычисляемый (`computed SLOPE`) | «Плохие точки уклона»: проверка границ включена, от -45 до 45; «Сжатие данных» |

Сценария для скорости (`SPEED`) в плане GPX нет. Выключенных сценариев нет.

**Рисование.** Не применимо: план только задаёт порядок и значения обработки.

## Особенности и ограничения

- Значения `movingTrack` общие для координат и высоты в коде плана; в настройках импорта пользователь меняет значения каждого сенсора отдельно.
- Скорость в плане GPX не обрабатывается: сценария `SPEED` нет.
- Пользователь может поменять значения и включить или выключить сценарии; план задаёт только значения по умолчанию.
- Публичный конструктор без аргументов обязателен: без него пользователь не смог бы менять значения плана в настройках. Класс `final`.
