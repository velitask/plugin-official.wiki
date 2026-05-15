# GeoFigureContext

[Вверх](RU-Code) | [Предыдущий](RU-SlopeGroupAtom) | [Следующий](RU-GeoPositionFigure) | [English](GeoFigureContext)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GeoFigureContext.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/geo/GeoFigureContext.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.geo;

import com.velitask.plugin.official.GeoMapIndicator;
import com.velitask.sdk.figures.FigureContext;
import org.abricos.geo.MapZoom;

/*
 * Базовый figure-контекст для всех geo-фигур поверх GeoMapIndicator.
 * Предоставляет helper-методы toScreenX/toScreenY — конверсию
 * (lat, lon) в пиксельные координаты слоя с учётом текущего zoom и центра.
 */
public class GeoFigureContext extends FigureContext<GeoMapIndicator.GeoMapContext> {

    /* Уровень zoom карты (mirrored из GeoMapContext). */
    public MapZoom zoom;

    /* Центр карты в global pixel coordinates на текущем zoom. */
    public double centerPx;
    public double centerPy;

    /*
     * Конструктор копирует zoom + центр из контекста индикатора. Это всё,
     * что нужно фигурам для проекции (lat, lon) → screen pixel.
     */
    public GeoFigureContext(GeoMapIndicator.GeoMapContext indCtx) {
        super(indCtx);
        zoom = indCtx.zoom;
        centerPx = indCtx.centerPx;
        centerPy = indCtx.centerPy;
    }

    /*
     * Lon → screen X: глобальная pixel X на текущем zoom минус центр карты,
     * плюс центр слоя. То есть «насколько правее центра карты эта точка».
     */
    public int toScreenX(double lon) {
        double globalX = zoom.pixelX(lon);
        return (int) (globalX - centerPx + width / 2.0);
    }

    /*
     * Lat → screen Y: аналогично X. Lat → globalY уже инвертирован
     * (lat растёт на север = global Y уменьшается), MapZoom.pixelY об этом
     * заботится внутри.
     */
    public int toScreenY(double lat) {
        double globalY = zoom.pixelY(lat);
        return (int) (globalY - centerPy + height / 2.0);
    }
}
```

## Назначение

`GeoFigureContext` — общий базовый context для всех figures внутри `GeoMapIndicator`. Передаётся в [`Figure.render(...)`][javadoc-Figure] методы: даёт `toScreenX(lon)` / `toScreenY(lat)` — единственное, что нужно фигуре для рисования геокоординат на канвасе. Состояние карты (zoom, центр) копируется из родительского `GeoMapContext` в момент создания.

## Как работает

**Состояние.** Три поля: `zoom` ([`MapZoom`][geo-mapzoom]), `centerPx` / `centerPy` (мировые pixel-координаты центра карты при этом zoom). Плюс `width`/`height` слоя — наследуются от `FigureContext`.

**Конверсия.** Lat/lon → пиксельные координаты слоя. `MapZoom.pixelX(lon)` даёт глобальную X в OSM-tile-системе, вычитаем центр карты (получаем смещение от центра), прибавляем `width/2` (центр слоя). То же для Y.

## Особенности и ограничения

- **Базовый класс для других figure-context'ов.** [`GeoPositionFigure.PositionContext`](RU-GeoPositionFigure) и [`GeoTrackFigure.TrackContext`](RU-GeoTrackFigure) расширяют его, добавляя свои свойства (color, size, line).
- **Поля mutable** (`public`, не final) — наследники могут переопределить (хотя на практике не делают). Можно было бы запечатать, но это упрощение для figure-pattern.
- **Y инвертирована корректно** — за счёт `MapZoom.pixelY(lat)` (Mercator y растёт на юг, что совпадает с pixel y сверху-вниз).
- **Зависит от `GeoMapIndicator.GeoMapContext`** — figure-контекст знает родительский тип. Это обычная практика для типизированных figures в SDK.

[javadoc-Figure]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/figures/Figure.html
[geo-mapzoom]: https://github.com/abricos-platform/org.abricos.geo





