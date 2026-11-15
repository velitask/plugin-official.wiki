# TmgImportPlan

[Вверх](RU-Code) | [Предыдущий](RU-TcxImportPlan) | [Следующий](RU-GoproImportPlan) | [English](TmgImportPlan)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [TmgImportPlan.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/plans/TmgImportPlan.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.plans;

import com.velitask.plugin.official.processing.compress.SameValueCompress;
import com.velitask.plugin.official.processing.gaps.FollowGaps;
import com.velitask.plugin.official.processing.gaps.StepGaps;
import com.velitask.sdk.SensorType;
import com.velitask.sdk.scenario.ImportPlan;
import java.util.Map;

/* План импорта записей TMG. */
public final class TmgImportPlan extends ImportPlan {

    /* Идентификатор формата импорта. */
    public static final String FORMAT_ID = "tmg";

    public TmgImportPlan() {
        super(FORMAT_ID);
    }

    @Override
    protected void define() {
        /* Паузы по разрыву: минимальный разрыв 10 с, множитель шага 5. */
        Map<String, Object> stepValues = Map.of(StepGaps.MIN_STEP_SEC, 10, StepGaps.STEP_FACTOR, 5);
        /* Колесо — опорный сенсор для остальных: паузы по разрыву, геотрек берётся с координат. */
        sensor(SensorType.WHEEL)
                .step(StepGaps.NAME, stepValues, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Расстояние, скорость и наклон: те же паузы по разрыву. */
        sensor(SensorType.DISTANCE)
                .step(StepGaps.NAME, stepValues, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        sensor(SensorType.SPEED)
                .step(StepGaps.NAME, stepValues, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        sensor(SensorType.TILT)
                .step(StepGaps.NAME, stepValues, track(SensorType.GEO))
                .step(SameValueCompress.NAME);
        /* Координаты: паузы по разрыву без привязок к другим сенсорам. */
        sensor(SensorType.GEO)
                .step(StepGaps.NAME, stepValues)
                .step(SameValueCompress.NAME);
        /* Высота, температура, давление, электрика и каденс повторяют паузы колеса. */
        sensor(SensorType.ELEVATION)
                .step(FollowGaps.NAME, track(SensorType.GEO), reference(SensorType.WHEEL))
                .step(SameValueCompress.NAME);
        sensor(SensorType.TEMPERATURE)
                .step(FollowGaps.NAME, track(SensorType.GEO), reference(SensorType.WHEEL))
                .step(SameValueCompress.NAME);
        sensor(SensorType.PRESSURE)
                .step(FollowGaps.NAME, track(SensorType.GEO), reference(SensorType.WHEEL))
                .step(SameValueCompress.NAME);
        sensor(SensorType.ELECTRIC)
                .step(FollowGaps.NAME, track(SensorType.GEO), reference(SensorType.WHEEL))
                .step(SameValueCompress.NAME);
        sensor(SensorType.CADENC)
                .step(FollowGaps.NAME, track(SensorType.GEO), reference(SensorType.WHEEL))
                .step(SameValueCompress.NAME);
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

План импорта записей телеметрии в формате TMG (источники типа `TELEMIGER`): колесо, расстояние, скорость, наклон, координаты, высота, температура, давление, электрические показатели и каденс, плюс вычисляемые расстояние, перегрузка и уклон.

План не обрабатывает данные сам. Он говорит приложению, какие шаги (формулы) применить к каждому сенсору источника, в каком порядке и с какими значениями параметров. Сами шаги лежат в пакетах `processing/gaps`, `processing/filters` и `processing/compress`, а список планов собирает [BuiltinScenarios](RU-BuiltinScenarios). Название и описание формата в настройках импорта — строки `Plugin.ImportPlan.tmg.title` («TMG») и `Plugin.ImportPlan.tmg.description`.

## Как работает

**Данные.** Идентификатор формата — `"tmg"` (константа `FORMAT_ID`), он передаётся в конструктор базового `ImportPlan`. Метод `define()` объявляет сценарии сенсоров двумя способами: `sensor(тип)` — сенсор, который источник читает из файла, и `computed(тип)` — сенсор, который приложение вычисляет из других (канал `SensorType.GEO`). `.disabled()` — сценарий выключен по умолчанию, пользователь может включить его в настройках импорта. `.step(имя, значения, привязки)` добавляет шаг: имя — `NAME` шага, `Map.of(...)` — значения параметров, `track(...)` — сенсор, дающий геотрек шагу пауз, `reference(...)` — опорный сенсор. Шаг без `Map` берёт значения по умолчанию.

Опорным сенсором служит колесо (`SensorType.WHEEL`). Паузы колеса, расстояния, скорости, наклона и координат ищет `StepGaps` («Паузы по разрыву записи»); высота, температура, давление, электрические показатели и каденс повторяют паузы колеса через `FollowGaps` («Паузы как у опорного сенсора», привязка `reference(SensorType.WHEEL)`). Если опорного сенсора в записи нет, `FollowGaps` пауз не добавляет.

**Настройки.** Значения шагов ниже взяты из кода плана; единицы — как в описании параметра шага (скорость в км/ч, расстояния в метрах, время в секундах, баланс и уклон в процентах, ускорение в мм/с², вращение в °/с).

| Сенсор | Шаги и значения |
|---|---|
| Колесо (`WHEEL`) | «Паузы по разрыву записи»: минимальный разрыв 10 с, множитель шага 5, трек — `GEO`; «Сжатие данных» |
| Расстояние (`DISTANCE`) | те же «Паузы по разрыву записи» (10 с, 5, трек — `GEO`); «Сжатие данных» |
| Скорость (`SPEED`) | те же «Паузы по разрыву записи» (10 с, 5, трек — `GEO`); «Сжатие данных» |
| Наклон (`TILT`) | те же «Паузы по разрыву записи» (10 с, 5, трек — `GEO`); «Сжатие данных» |
| Координаты (`GEO`) | «Паузы по разрыву записи» (10 с, 5, без привязок); «Сжатие данных» |
| Высота (`ELEVATION`) | «Паузы как у опорного сенсора»: трек — `GEO`, опорный — `WHEEL`; «Сжатие данных» |
| Температура (`TEMPERATURE`) | «Паузы как у опорного сенсора» (трек `GEO`, опорный `WHEEL`); «Сжатие данных» |
| Давление (`PRESSURE`) | «Паузы как у опорного сенсора» (трек `GEO`, опорный `WHEEL`); «Сжатие данных» |
| Электрические показатели (`ELECTRIC`) | «Паузы как у опорного сенсора» (трек `GEO`, опорный `WHEEL`); «Сжатие данных» |
| Каденс (`CADENC`) | «Паузы как у опорного сенсора» (трек `GEO`, опорный `WHEEL`); «Сжатие данных» |
| Расстояние, вычисляемое (`computed DISTANCE`) | «Сжатие данных» |
| Перегрузка, вычисляемая (`computed GFORCE`) | «Сжатие данных» |
| Уклон, вычисляемый (`computed SLOPE`) | «Сжатие данных» |

Скорость в разрыве (`maxSpeed`) в плане TMG не задана: действует умолчание шага. Отбраковки плохих точек, сглаживания и выключенных сценариев в плане нет.

**Рисование.** Не применимо: план только задаёт порядок и значения обработки.

## Особенности и ограничения

- Только план TMG использует `FollowGaps` и привязку `reference(...)`.
- `stepValues` общие для колеса, расстояния, скорости, наклона и координат; у остальных сенсоров собственных порогов нет — они следуют за колесом.
- Вычисляемый уклон включён по умолчанию, в отличие от FIT, TCX и GoPro.
- Пользователь может поменять значения и включить или выключить сценарии; план задаёт только значения по умолчанию.
- Публичный конструктор без аргументов обязателен: без него пользователь не смог бы менять значения плана в настройках. Класс `final`.
