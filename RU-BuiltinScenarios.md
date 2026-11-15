# BuiltinScenarios

[Вверх](RU-Code) | [Предыдущий](RU-FormulaParameters) | [Следующий](RU-GpxImportPlan) | [English](BuiltinScenarios)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [BuiltinScenarios.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/BuiltinScenarios.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing;

import java.util.List;
import java.util.function.Supplier;

import com.velitask.plugin.official.processing.compress.AccelToleranceCompress;
import com.velitask.plugin.official.processing.compress.AttitudeToleranceCompress;
import com.velitask.plugin.official.processing.compress.GyroToleranceCompress;
import com.velitask.plugin.official.processing.compress.OrientToleranceCompress;
import com.velitask.plugin.official.processing.compress.SameValueCompress;
import com.velitask.plugin.official.processing.filters.AccelAverageFilter;
import com.velitask.plugin.official.processing.filters.AttitudeAverageFilter;
import com.velitask.plugin.official.processing.filters.CyclingPowerBadPointFilter;
import com.velitask.plugin.official.processing.filters.ElevationBadPointFilter;
import com.velitask.plugin.official.processing.filters.GeoBadPointFilter;
import com.velitask.plugin.official.processing.filters.GeoStayFilter;
import com.velitask.plugin.official.processing.filters.GyroAverageFilter;
import com.velitask.plugin.official.processing.filters.HeartBadPointFilter;
import com.velitask.plugin.official.processing.filters.OrientAverageFilter;
import com.velitask.plugin.official.processing.filters.PowerBalanceBadPointFilter;
import com.velitask.plugin.official.processing.filters.SlopeBadPointFilter;
import com.velitask.plugin.official.processing.filters.SpeedAverageFilter;
import com.velitask.plugin.official.processing.filters.SpeedBadPointFilter;
import com.velitask.plugin.official.processing.filters.SpeedDriftFilter;
import com.velitask.plugin.official.processing.filters.SpeedExponentialFilter;
import com.velitask.plugin.official.processing.gaps.ExplicitGaps;
import com.velitask.plugin.official.processing.gaps.FollowGaps;
import com.velitask.plugin.official.processing.gaps.GeoStayGaps;
import com.velitask.plugin.official.processing.gaps.SpeedThresholdGaps;
import com.velitask.plugin.official.processing.gaps.StepGaps;
import com.velitask.plugin.official.processing.gaps.UnchangedGaps;
import com.velitask.plugin.official.processing.plans.DjiImportPlan;
import com.velitask.plugin.official.processing.plans.DjiSrtImportPlan;
import com.velitask.plugin.official.processing.plans.FitImportPlan;
import com.velitask.plugin.official.processing.plans.GoproImportPlan;
import com.velitask.plugin.official.processing.plans.GpxImportPlan;
import com.velitask.plugin.official.processing.plans.TcxImportPlan;
import com.velitask.plugin.official.processing.plans.TmgImportPlan;
import com.velitask.sdk.scenario.IImportStep;
import com.velitask.sdk.scenario.ImportPlan;

/* Реестр встроенных шагов и планов импорта плагина; его читает VelitaskPlagin. */
public final class BuiltinScenarios {

    /* Служебный класс: экземпляров не создаётся. */
    private BuiltinScenarios() {
    }

    /* Поставщики шагов: на каждый шаг ссылка на его конструктор. */
    public static List<Supplier<? extends IImportStep<?>>> steps() {
        return List.of(
                /* Паузы: по разрыву записи, из файла, по застывшему значению, как у опорного сенсора, по стоянке GPS, по скорости. */
                StepGaps::new,
                ExplicitGaps::new,
                UnchangedGaps::new,
                FollowGaps::new,
                GeoStayGaps::new,
                SpeedThresholdGaps::new,
                /* Сглаживание (скорость, ускорение, вращение, ориентация, углы), дрейф скорости, стоянка GPS. */
                SpeedAverageFilter::new,
                SpeedExponentialFilter::new,
                AccelAverageFilter::new,
                GyroAverageFilter::new,
                OrientAverageFilter::new,
                AttitudeAverageFilter::new,
                SpeedDriftFilter::new,
                GeoStayFilter::new,
                /* Отбраковка плохих точек: координаты, пульс, скорость, мощность, баланс, высота, уклон. */
                GeoBadPointFilter::new,
                HeartBadPointFilter::new,
                SpeedBadPointFilter::new,
                CyclingPowerBadPointFilter::new,
                PowerBalanceBadPointFilter::new,
                ElevationBadPointFilter::new,
                SlopeBadPointFilter::new,
                /* Сжатие: с допуском для векторных сенсоров и сжатие одинаковых значений для остальных. */
                AccelToleranceCompress::new,
                GyroToleranceCompress::new,
                OrientToleranceCompress::new,
                AttitudeToleranceCompress::new,
                SameValueCompress::new
        );
    }

    /* Планы импорта: по одному на формат источника. */
    public static List<ImportPlan> plans() {
        return List.of(
                new GpxImportPlan(),
                new FitImportPlan(),
                new TcxImportPlan(),
                new TmgImportPlan(),
                new GoproImportPlan(),
                new DjiImportPlan(),
                new DjiSrtImportPlan()
        );
    }
}
```

## Назначение

`BuiltinScenarios` — единая точка, где плагин перечисляет всё, что он отдаёт приложению для обработки данных сенсоров при импорте: **шаги** (формулы обработки) и **планы импорта** (какие шаги к каким сенсорам и с какими значениями применить для каждого формата источника). Сам класс ничего не обрабатывает, он только собирает списки.

## Как работает

**Данные.** Два статических метода.

- `steps()` возвращает список поставщиков шагов `Supplier<? extends IImportStep<?>>`: каждый элемент — ссылка на конструктор шага (`StepGaps::new` и т. д.). В списке 26 шагов: 6 шагов пауз (`StepGaps`, `ExplicitGaps`, `UnchangedGaps`, `FollowGaps`, `GeoStayGaps`, `SpeedThresholdGaps`); 8 фильтров сглаживания, дрейфа и стоянки (`SpeedAverageFilter`, `SpeedExponentialFilter`, `AccelAverageFilter`, `GyroAverageFilter`, `OrientAverageFilter`, `AttitudeAverageFilter`, `SpeedDriftFilter`, `GeoStayFilter`); 7 фильтров отбраковки плохих точек (`GeoBadPointFilter`, `HeartBadPointFilter`, `SpeedBadPointFilter`, `CyclingPowerBadPointFilter`, `PowerBalanceBadPointFilter`, `ElevationBadPointFilter`, `SlopeBadPointFilter`); 5 шагов сжатия (`AccelToleranceCompress`, `GyroToleranceCompress`, `OrientToleranceCompress`, `AttitudeToleranceCompress`, `SameValueCompress`).
- `plans()` возвращает список планов импорта в порядке `GpxImportPlan`, `FitImportPlan`, `TcxImportPlan`, `TmgImportPlan`, `GoproImportPlan`, `DjiImportPlan`, `DjiSrtImportPlan`. Каждый вызов создаёт новые объекты планов.

**Настройки.** Собственных настроек у класса нет. Имена шагов, на которые ссылаются планы, — константы `NAME` самих шагов.

**Рисование.** Не применимо: класс не рисует. Списки отдаёт `VelitaskPlagin`: `defineImportSteps()` возвращает `BuiltinScenarios.steps()`, а `defineImportPlans()` — `BuiltinScenarios.plans()`; приложение получает их через интерфейс `IScenarioProvider`.

## Особенности и ограничения

- Абстрактные базовые классы формул (`ValueFilter`, `BadPointFilter`, `ExponentialFilter`, `DriftFilter`, `StayFilter`, `AverageFilter`, `VectorAverageFilter`, `StayGaps`, `ThresholdGaps`, `ToleranceCompress`) в списке не нужны: регистрируются только готовые шаги, у которых есть собственное имя.
- Порядок в `steps()` не задаёт порядок применения: порядок шагов для сенсора определяет план импорта.
- План может сослаться на шаг по имени без точки только если шаг есть в `steps()`: такое имя приложение ищет среди шагов этого плагина.
- Чтобы добавить шаг, нужно создать класс формулы и добавить его конструктор в `steps()`; чтобы добавить формат, создать план и добавить его в `plans()`.
- Класс `final`, конструктор приватный.
