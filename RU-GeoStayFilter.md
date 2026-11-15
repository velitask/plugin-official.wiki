# GeoStayFilter

[Вверх](RU-Code) | [Предыдущий](RU-StayFilter) | [Следующий](RU-WindowAverage) | [English](GeoStayFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GeoStayFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/GeoStayFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.GeoSensorAtom;
import org.abricos.geo.GeoUtils;

/* Выпрямление стоянки для координат GPS. */
public final class GeoStayFilter extends StayFilter<GeoSensorAtom> {

    /* Стабильное имя шага в планах и настройках. */
    public static final String NAME = "geoStay";

    public GeoStayFilter() {
        /* Версия шага 1; атом сенсора — GeoSensorAtom. */
        super(NAME, 1, GeoSensorAtom.class);
    }

    @Override
    /* Расстояние между точками на поверхности Земли в метрах. */
    protected double distanceMeters(GeoSensorAtom from, GeoSensorAtom to) {
        return GeoUtils.distance(from.lat, to.lat, from.lon, to.lon);
    }

    @Override
    /* Переносит в точку стоянки координаты опорной: широту и долготу. */
    protected void copyValue(GeoSensorAtom from, GeoSensorAtom to) {
        to.lat = from.lat;
        to.lon = from.lon;
    }
}
```

## Назначение

`GeoStayFilter` — шаг «Стоянка в одной точке: GPS». Пока координаты держатся в пределах радиуса дольше заданного времени, переносит все точки стоянки в её первую точку, чтобы трек не рисовал «клубок» на месте. Алгоритм и параметры `radiusMeters` и `minStaySec` — в [StayFilter](RU-StayFilter); класс лишь определяет расстояние и копируемые поля.

## Как работает

- **Имя и версия:** `geoStay`, версия 1; атом — `GeoSensorAtom`.
- **`distanceMeters`** — `GeoUtils.distance(from.lat, to.lat, from.lon, to.lon)`: расстояние между точками в метрах.
- **`copyValue`** — `to.lat = from.lat; to.lon = from.lon`. Копируются только координаты; остальные поля атома (время, длительность, отрезок) не меняются, а приращения пересчитывает `relink` в базовом классе.

## Особенности и ограничения

- Шаг зарегистрирован в `BuiltinScenarios`, но не включён в планы импорта: на стоянке паузу ставит отдельный шаг `GeoStayGaps`, а этот фильтр остаётся образцом для авторов плагинов и для ручной настройки сценария.
- При `radiusMeters = 0` переносятся только точки с теми же координатами, то есть трек не меняется.
