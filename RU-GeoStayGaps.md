# GeoStayGaps

[Вверх](RU-Code) | [Предыдущий](RU-StayGaps) | [Следующий](RU-ValueFilter) | [English](GeoStayGaps)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GeoStayGaps.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/gaps/GeoStayGaps.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.gaps;

import com.velitask.sdk.data.GeoSensorAtom;
import org.abricos.geo.GeoUtils;

/* Формула «Паузы на стоянке: GPS»: расстояние между точками считается по координатам. */
public final class GeoStayGaps extends StayGaps<GeoSensorAtom> {

    /* Стабильное имя шага; ключи локализации Plugin.ImportStep.geoStayGaps.* */
    public static final String NAME = "geoStayGaps";

    public GeoStayGaps() {
        /* Формула работает с атомами геосенсора (GeoSensorAtom). */
        super(NAME, 1, GeoSensorAtom.class);
    }

    @Override
    /* Расстояние по поверхности Земли между двумя точками, в метрах. */
    protected double distanceMeters(GeoSensorAtom from, GeoSensorAtom to) {
        return GeoUtils.distance(from.lat, to.lat, from.lon, to.lon);
    }
}
```

## Назначение

`GeoStayGaps` — формула «Паузы на стоянке: GPS» (`geoStayGaps`): ставит паузу, пока координаты держатся в пределах заданного радиуса дольше заданного времени. Годится для записей, где GPS продолжает писать на стоянке, а явной паузы в файле нет. Формула зарегистрирована в `BuiltinScenarios`, но ни один встроенный сценарий её не подключает: её выбирают в собственных сценариях для геосенсора.

## Как работает

**Данные.** Класс — наследник [StayGaps](RU-StayGaps) для атомов `GeoSensorAtom`. Расстояние между двумя точками — `GeoUtils.distance(from.lat, to.lat, from.lon, to.lon)` из `org.abricos.geo`; результат в метрах.

**Параметры.** Все параметры унаследованы: «Радиус стоянки, м», «Минимальное время стоянки, с» (оба по умолчанию 0) и общий «Стоял, если сместился меньше, м» (`stoodMeters`, 30). Алгоритм поиска стоянок описан на странице [StayGaps](RU-StayGaps).

## Особенности и ограничения

- С умолчаниями (радиус 0) стоянкой считаются только точки с в точности одинаковыми координатами; GPS-шум их почти не даёт, поэтому радиус обычно задают от нескольких метров.
- Высота в расстоянии не участвует, только широта и долгота.
- Радиус стоянки и параметр «Стоял, если сместился меньше, м» — разные вещи: первый определяет, где ставятся паузы, второй лишь помечает уже найденную паузу как стоянку.
