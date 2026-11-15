# TcxImportPlan

[Вверх](RU-Code) | [Предыдущий](RU-FitImportPlan) | [Следующий](RU-TmgImportPlan) | [English](TcxImportPlan)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [TcxImportPlan.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/plans/TcxImportPlan.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.plans;

import com.velitask.plugin.official.processing.compress.SameValueCompress;
import com.velitask.plugin.official.processing.filters.BadPointFilter;
import com.velitask.plugin.official.processing.filters.CyclingPowerBadPointFilter;
import com.velitask.plugin.official.processing.filters.HeartBadPointFilter;
import com.velitask.plugin.official.processing.filters.SlopeBadPointFilter;
import com.velitask.plugin.official.processing.gaps.ExplicitGaps;
import com.velitask.plugin.official.processing.gaps.UnchangedGaps;
import com.velitask.sdk.SensorType;
import com.velitask.sdk.scenario.ImportPlan;
import java.util.Map;

/* План импорта файлов TCX. */
public final class TcxImportPlan extends ImportPlan {

    /* Идентификатор формата импорта. */
    public static final String FORMAT_ID = "tcx";

    public TcxImportPlan() {
        super(FORMAT_ID);
    }

    @Override
    protected void define() {
        /* Координаты: паузы из файла, затем сжатие. */
        sensor(SensorType.GEO)
                .step(ExplicitGaps.NAME)
                .step(SameValueCompress.NAME);
        /* Расстояние из файла: пауза, если значение не менялось дольше 1 с. */
        sensor(SensorType.DISTANCE)
                .step(UnchangedGaps.NAME, Map.of(UnchangedGaps.HOLD_SEC, 1), track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Высота и скорость: паузы из файла по геотреку. */
        sensor(SensorType.ELEVATION)
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        sensor(SensorType.SPEED)
                .step(ExplicitGaps.NAME, track(SensorType.GEO))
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

План импорта файлов тренировок TCX: трек, расстояние, высота, скорость, пульс, каденс и мощность из файла, плюс вычисляемые расстояние, перегрузка и уклон.

План не обрабатывает данные сам. Он говорит приложению, какие шаги (формулы) применить к каждому сенсору источника, в каком порядке и с какими значениями параметров. Сами шаги лежат в пакетах `processing/gaps`, `processing/filters` и `processing/compress`, а список планов собирает [BuiltinScenarios](RU-BuiltinScenarios). Название и описание формата в настройках импорта — строки `Plugin.ImportPlan.tcx.title` («TCX») и `Plugin.ImportPlan.tcx.description`.

## Как работает

**Данные.** Идентификатор формата — `"tcx"` (константа `FORMAT_ID`), он передаётся в конструктор базового `ImportPlan`. Метод `define()` объявляет сценарии сенсоров двумя способами: `sensor(тип)` — сенсор, который источник читает из файла, и `computed(тип)` — сенсор, который приложение вычисляет из других (канал `SensorType.GEO`). `.disabled()` — сценарий выключен по умолчанию, пользователь может включить его в настройках импорта. `.step(имя, значения, привязки)` добавляет шаг: имя — `NAME` шага, `Map.of(...)` — значения параметров, `track(...)` — сенсор, дающий геотрек шагу пауз, `reference(...)` — опорный сенсор. Шаг без `Map` берёт значения по умолчанию.

У большинства сенсоров стоит `ExplicitGaps` («Паузы из файла»). Исключение — расстояние из файла: для него `UnchangedGaps` («Паузы по застывшему значению») с временем без изменений 1 с.

**Настройки.** Значения шагов ниже взяты из кода плана; единицы — как в описании параметра шага (скорость в км/ч, расстояния в метрах, время в секундах, баланс и уклон в процентах, ускорение в мм/с², вращение в °/с).

| Сенсор | Шаги и значения |
|---|---|
| Координаты (`GEO`) | «Паузы из файла»; «Сжатие данных» |
| Расстояние из файла (`DISTANCE`) | «Паузы по застывшему значению»: время без изменений 1 с, трек — `GEO`; «Сжатие данных» |
| Высота (`ELEVATION`) | «Паузы из файла» (трек — `GEO`); «Сжатие данных» |
| Скорость (`SPEED`) | «Паузы из файла» (трек — `GEO`); «Сжатие данных» |
| Пульс (`HEART`) | «Плохие точки пульса»: проверка границ включена, 1..220; «Паузы из файла»; «Сжатие данных» |
| Каденс (`CADENC`) | «Паузы из файла»; «Сжатие данных» |
| Мощность (`CYCLING_POWER`) | «Плохие точки мощности»: окно 5 с, отклонение 1000, нижний порог 1500; «Паузы из файла»; «Сжатие данных» |
| Расстояние, вычисляемое (`computed DISTANCE`) | «Сжатие данных» |
| Перегрузка, вычисляемая (`computed GFORCE`) | «Сжатие данных» |
| Уклон, вычисляемый (`computed SLOPE`), выключен | «Плохие точки уклона»: проверка границ включена, -45..45; «Сжатие данных» |

В отличие от FIT, в плане TCX нет сценариев температуры, баланса мощности и показателей педалирования.

**Рисование.** Не применимо: план только задаёт порядок и значения обработки.

## Особенности и ограничения

- У координат TCX нет шага отбраковки (`GeoBadPointFilter`), в отличие от FIT, GoPro, DJI и DJI SRT.
- У скорости TCX нет отбраковки плохих точек, в отличие от FIT: только паузы и сжатие.
- Пользователь может поменять значения и включить или выключить сценарии; план задаёт только значения по умолчанию.
- Публичный конструктор без аргументов обязателен: без него пользователь не смог бы менять значения плана в настройках. Класс `final`.
