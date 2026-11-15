# GeoBadPointFilter

[Вверх](RU-Code) | [Предыдущий](RU-BadPointFilter) | [Следующий](RU-HeartBadPointFilter) | [English](GeoBadPointFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GeoBadPointFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/GeoBadPointFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.GeoSensorAtom;
import org.abricos.geo.GeoUtils;

/* Плохие точки GPS: проверки координат, маркера (0, 0) и скачка положения. */
public final class GeoBadPointFilter extends BadPointFilter<GeoSensorAtom> {

    /* Стабильное имя шага в планах импорта и сохранённых настройках. */
    public static final String NAME = "geoBadPoint";

    private static final double MAX_LAT = 90;
    private static final double MAX_LON = 180;
    private static final double METERS_PER_KM = 1000d;

    public GeoBadPointFilter() {
        /* Версия шага 1; атом сенсора — GeoSensorAtom. */
        super(NAME, 1, GeoSensorAtom.class);
    }

    @Override
    /* Для окна всплесков берётся широта (градусы). */
    protected double value(GeoSensorAtom atom) {
        return atom.lat;
    }

    @Override
    /* Расстояние между точками в километрах: скорость скачка получается в км/ч. */
    protected double delta(GeoSensorAtom from, GeoSensorAtom to) {
        return GeoUtils.distance(from.lat, to.lat, from.lon, to.lon) / METERS_PER_KM;
    }

    @Override
    /* Допустимые широта и долгота заданы в коде; параметры min и max не используются. */
    protected boolean outOfRange(GeoSensorAtom atom, GeoSensorAtom previous) {
        return Math.abs(atom.lat) > MAX_LAT || Math.abs(atom.lon) > MAX_LON;
    }

    @Override
    /* Маркер «нет данных» GPS: координаты ровно (0, 0). */
    protected boolean isMarker(GeoSensorAtom atom) {
        return atom.lat == 0 && atom.lon == 0;
    }
}
```

## Назначение

`GeoBadPointFilter` — фильтр «Плохие точки GPS» для сенсора координат (`GeoSensorAtom`). Отбрасывает точки сразу после захвата спутников, с недопустимыми или нулевыми координатами и со слишком быстрым скачком положения. Общий алгоритм и десять параметров описаны в [BadPointFilter](RU-BadPointFilter); здесь — только то, что класс переопределяет.

## Как работает

- **Имя и версия:** `geoBadPoint`, версия 1.
- **`delta`** — расстояние между двумя точками `GeoUtils.distance(lat1, lat2, lon1, lon2)` (метры), делённое на 1000: километры. Поэтому «Предел скорости изменения» у GPS — это скорость перемещения в км/ч.
- **`outOfRange`** — `|lat| > 90` или `|lon| > 180`. Границы зашиты в код, параметры `min` и `max` на GPS не действуют (так сказано и в описании параметра «Проверять границы»).
- **`isMarker`** — `lat == 0 && lon == 0`: так прибор помечает отсутствие позиции. Проверка работает при включённом флажке «Отбрасывать маркер «нет данных»».
- **`value`** — широта в градусах. Базовый алгоритм использует её только для проверки всплесков.

**Где применяется.** Планы импорта ставят шаг первым в сценарии сенсора GPS:

- `FitImportPlan`: `maxRate = 120`, `rateResetSec = 30` (скачок быстрее 120 км/ч не принимается, если с последней принятой точки прошло не больше 30 с);
- `GoproImportPlan`: `settleSec = 8`, `maxRate = 200`, `rateResetSec = 30`, `useMarker = true`;
- `DjiImportPlan` и `DjiSrtImportPlan`: `useRange = true`.

## Особенности и ограничения

- Для проверки всплесков (`windowSec`, `deviation`, `floor`) используется только широта в градусах; долгота не учитывается, а отклонение измеряется в градусах, а не в метрах. Ни один встроенный план всплески для GPS не включает.
- Широта южного полушария отрицательна, поэтому при `floor = 0` такие точки на всплески не проверяются.
- Маркер «нет данных» — только ровно (0, 0): точка с одной нулевой координатой маркером не считается.
- Скачок считается от последней принятой точки; после сбоя GPS точки отбрасываются, пока скорость перемещения от последней принятой выше предела либо пока не истечёт `rateResetSec`.
