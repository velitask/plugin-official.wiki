# FitImportPlan

[Вверх](RU-Code) | [Предыдущий](RU-GpxImportPlan) | [Следующий](RU-TcxImportPlan) | [English](FitImportPlan)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [FitImportPlan.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/plans/FitImportPlan.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.plans;

import com.velitask.plugin.official.processing.compress.SameValueCompress;
import com.velitask.plugin.official.processing.filters.BadPointFilter;
import com.velitask.plugin.official.processing.filters.CyclingPowerBadPointFilter;
import com.velitask.plugin.official.processing.filters.GeoBadPointFilter;
import com.velitask.plugin.official.processing.filters.HeartBadPointFilter;
import com.velitask.plugin.official.processing.filters.PowerBalanceBadPointFilter;
import com.velitask.plugin.official.processing.filters.SlopeBadPointFilter;
import com.velitask.plugin.official.processing.filters.SpeedBadPointFilter;
import com.velitask.plugin.official.processing.gaps.ExplicitGaps;
import com.velitask.plugin.official.processing.gaps.StepGaps;
import com.velitask.sdk.SensorType;
import com.velitask.sdk.scenario.ImportPlan;
import java.util.Map;

/* План импорта файлов FIT. */
public final class FitImportPlan extends ImportPlan {

    /* Идентификатор формата импорта. */
    public static final String FORMAT_ID = "fit";

    public FitImportPlan() {
        super(FORMAT_ID);
    }

    @Override
    protected void define() {
        /* Координаты: отбраковка по скачку (не быстрее 120 км/ч, сброс после перерыва 30 с), паузы из файла. */
        sensor(SensorType.GEO)
                .step(GeoBadPointFilter.NAME, Map.of(BadPointFilter.MAX_RATE, 120, BadPointFilter.RATE_RESET_SEC, 30))
                .step(ExplicitGaps.NAME)
                .step(SameValueCompress.NAME);
        /* Расстояние из файла: паузы из файла по геотреку. */
        sensor(SensorType.DISTANCE)
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        sensor(SensorType.ELEVATION)
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Скорость: отбраковка вне 0..120 км/ч. */
        sensor(SensorType.SPEED)
                .step(SpeedBadPointFilter.NAME,
                        Map.of(BadPointFilter.USE_RANGE, true, BadPointFilter.MIN, 0, BadPointFilter.MAX, 120))
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Температура пишется реже: пауза по разрыву от 60 с. */
        sensor(SensorType.TEMPERATURE)
                .step(StepGaps.NAME, Map.of(StepGaps.MIN_STEP_SEC, 60, StepGaps.STEP_FACTOR, 5), track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Пульс: отбраковка вне 1..220 уд/мин. */
        sensor(SensorType.HEART)
                .step(HeartBadPointFilter.NAME,
                        Map.of(BadPointFilter.USE_RANGE, true, BadPointFilter.MIN, 1, BadPointFilter.MAX, 220))
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        sensor(SensorType.CADENC)
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Мощность: отбраковка всплесков. */
        sensor(SensorType.CYCLING_POWER)
                .step(CyclingPowerBadPointFilter.NAME,
                        Map.of(BadPointFilter.WINDOW_SEC, 5, BadPointFilter.DEVIATION, 1000, BadPointFilter.FLOOR, 1500))
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Баланс мощности: отбраковка вне 0..100 %. */
        sensor(SensorType.POWER_BALANCE)
                .step(PowerBalanceBadPointFilter.NAME,
                        Map.of(BadPointFilter.USE_RANGE, true, BadPointFilter.MIN, 0, BadPointFilter.MAX, 100))
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Показатели педалирования: только паузы из файла и сжатие. */
        sensor(SensorType.PEDAL_EFFICIENCY)
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        sensor(SensorType.PEDAL_SMOOTHNESS)
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        sensor(SensorType.PEDAL_DYNAMICS)
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Уклон прибора выключен по умолчанию: пользователь включает его сам. */
        sensor(SensorType.GRADE).disabled()
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Вычисляемые расстояние и перегрузка: только сжатие. */
        computed(SensorType.DISTANCE)
                .step(SameValueCompress.NAME);
        computed(SensorType.GFORCE)
                .step(SameValueCompress.NAME);
        /* Вычисляемый уклон выключен по умолчанию; при включении отбраковка вне -45..45 %. */
        computed(SensorType.SLOPE).disabled()
                .step(SlopeBadPointFilter.NAME,
                        Map.of(BadPointFilter.USE_RANGE, true, BadPointFilter.MIN, -45, BadPointFilter.MAX, 45))
                .step(SameValueCompress.NAME);
    }
}
```

## Назначение

План импорта файлов активности FIT с часов и велокомпьютеров: трек и показания датчиков (скорость, пульс, каденс, мощность, баланс и динамика педалирования, температура, уклон прибора), плюс вычисляемые расстояние, перегрузка и уклон.

План не обрабатывает данные сам. Он говорит приложению, какие шаги (формулы) применить к каждому сенсору источника, в каком порядке и с какими значениями параметров. Сами шаги лежат в пакетах `processing/gaps`, `processing/filters` и `processing/compress`, а список планов собирает [BuiltinScenarios](RU-BuiltinScenarios). Название и описание формата в настройках импорта — строки `Plugin.ImportPlan.fit.title` («FIT») и `Plugin.ImportPlan.fit.description`.

## Как работает

**Данные.** Идентификатор формата — `"fit"` (константа `FORMAT_ID`), он передаётся в конструктор базового `ImportPlan`. Метод `define()` объявляет сценарии сенсоров двумя способами: `sensor(тип)` — сенсор, который источник читает из файла, и `computed(тип)` — сенсор, который приложение вычисляет из других (канал `SensorType.GEO`). `.disabled()` — сценарий выключен по умолчанию, пользователь может включить его в настройках импорта. `.step(имя, значения, привязки)` добавляет шаг: имя — `NAME` шага, `Map.of(...)` — значения параметров, `track(...)` — сенсор, дающий геотрек шагу пауз, `reference(...)` — опорный сенсор. Шаг без `Map` берёт значения по умолчанию.

Почти везде стоит `ExplicitGaps` («Паузы из файла»), он новых пауз не ищет и оставляет паузы формата; сенсоры, кроме самих координат, берут геотрек из `track(SensorType.GEO)`. Исключение — температура: для неё `StepGaps` («Паузы по разрыву записи»).

**Настройки.** Значения шагов ниже взяты из кода плана; единицы — как в описании параметра шага (скорость в км/ч, расстояния в метрах, время в секундах, баланс и уклон в процентах, ускорение в мм/с², вращение в °/с).

| Сенсор | Шаги и значения |
|---|---|
| Координаты (`GEO`) | «Плохие точки GPS»: предел скорости изменения 120 км/ч, сброс после перерыва 30 с; «Паузы из файла»; «Сжатие данных» |
| Расстояние из файла (`DISTANCE`) | «Паузы из файла» (трек — `GEO`); «Сжатие данных» |
| Высота (`ELEVATION`) | «Паузы из файла» (трек — `GEO`); «Сжатие данных» |
| Скорость (`SPEED`) | «Плохие точки скорости»: проверка границ включена, 0..120 км/ч; «Паузы из файла»; «Сжатие данных» |
| Температура (`TEMPERATURE`) | «Паузы по разрыву записи»: минимальный разрыв 60 с, множитель 5, трек — `GEO`; «Сжатие данных» |
| Пульс (`HEART`) | «Плохие точки пульса»: проверка границ включена, 1..220; «Паузы из файла»; «Сжатие данных» |
| Каденс (`CADENC`) | «Паузы из файла»; «Сжатие данных» |
| Мощность (`CYCLING_POWER`) | «Плохие точки мощности»: окно 5 с, отклонение 1000, нижний порог 1500; «Паузы из файла»; «Сжатие данных» |
| Баланс мощности (`POWER_BALANCE`) | «Плохие точки баланса мощности»: проверка границ включена, 0..100; «Паузы из файла»; «Сжатие данных» |
| Эффективность, плавность и динамика педалирования (`PEDAL_EFFICIENCY`, `PEDAL_SMOOTHNESS`, `PEDAL_DYNAMICS`) | у каждого: «Паузы из файла» (трек — `GEO`); «Сжатие данных» |
| Уклон прибора (`GRADE`), выключен | «Паузы из файла»; «Сжатие данных» |
| Расстояние, вычисляемое (`computed DISTANCE`) | «Сжатие данных» |
| Перегрузка, вычисляемая (`computed GFORCE`) | «Сжатие данных» |
| Уклон, вычисляемый (`computed SLOPE`), выключен | «Плохие точки уклона»: проверка границ включена, -45..45; «Сжатие данных» |

Сглаживания и обнуления дрейфа в плане FIT нет.

**Рисование.** Не применимо: план только задаёт порядок и значения обработки.

## Особенности и ограничения

- Расстояние объявлено дважды: `sensor(DISTANCE)` (значение из файла) и `computed(DISTANCE)` (вычисленное приложением); сценарии независимы.
- Выключены по умолчанию только уклон прибора (`GRADE`) и вычисляемый уклон; остальные сценарии включены.
- Два значения 120 — разные параметры разных шагов: предел скорости изменения координат и верхняя граница скорости.
- Пользователь может поменять значения и включить или выключить сценарии; план задаёт только значения по умолчанию.
- Публичный конструктор без аргументов обязателен: без него пользователь не смог бы менять значения плана в настройках. Класс `final`.
