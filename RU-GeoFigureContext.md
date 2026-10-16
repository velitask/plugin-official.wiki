# GeoFigureContext

[Вверх](RU-Code) | [Предыдущий](RU-LineIndicator) | [Следующий](RU-GeoTrackFigure) | [English](GeoFigureContext)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [GeoFigureContext.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/geo/GeoFigureContext.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.geo;

import com.velitask.plugin.official.GeoMapIndicator;
import com.velitask.sdk.figures.FigureContext;
import java.awt.geom.AffineTransform;
import java.awt.geom.Point2D;
import org.abricos.geo.MapZoom;

/* Базовый контекст всех геофигур: копия геометрии карты из контекста индикатора. */
public class GeoFigureContext extends FigureContext<GeoMapIndicator.GeoMapContext> {

    /* Зум кадра; null, если гео-сенсор не выбран. */
    public MapZoom zoom;

    /* Центр карты в глобальных пикселях тайлов на этом зуме. */
    public double centerPx;
    public double centerPy;

    /* Матрица карты индикатора: сдвиг, масштаб, наклон, поворот. */
    public AffineTransform mapTransform;

    /* Значения копируются из контекста индикатора один раз на кадр. */
    public GeoFigureContext(GeoMapIndicator.GeoMapContext indCtx) {
        super(indCtx);
        zoom = indCtx.zoom;
        centerPx = indCtx.centerPx;
        centerPy = indCtx.centerPy;
        mapTransform = indCtx.mapTransform;
    }

    /* Широта/долгота -> пиксели карты -> экранная точка через mapTransform (с учётом поворота и наклона). */
    public Point2D.Double toScreen(double lat, double lon) {
        Point2D.Double p = new Point2D.Double(zoom.pixelX(lon), zoom.pixelY(lat));
        mapTransform.transform(p, p);
        return p;
    }
}
```

## Назначение

`GeoFigureContext` — общий базовый контекст для всех фигур карты [GeoMapIndicator](RU-GeoMapIndicator). Он берёт из контекста индикатора готовую геометрию (зум, центр карты, матрицу) и даёт единственный метод `toScreen(lat, lon)`, который переводит географическую точку в координаты слоя. Фигуры [GeoTrackFigure](RU-GeoTrackFigure), [GeoPositionFigure](RU-GeoPositionFigure), [GeoPlaceBoundaryFigure](RU-GeoPlaceBoundaryFigure) и [GeoPlaceLabelsFigure](RU-GeoPlaceLabelsFigure) расширяют его собственными вложенными контекстами со своими свойствами.

## Как работает

**Данные.** Контекст наследует `FigureContext<GeoMapIndicator.GeoMapContext>`, поэтому через `indicator` доступен весь контекст индикатора, а `graphics`, `width`, `height` и `scale` приходят от базового `FigureContext`. Четыре собственных поля — `zoom`, `centerPx`, `centerPy` и `mapTransform` — копируются из `GeoMapContext` в конструкторе.

**Настройки.** Свойств у класса нет. Свойства фигур читают вложенные контексты через `mX.get(indCtx)` или `mX.createContext(indCtx)`, где `indCtx` — контекст индикатора.

**Рисование.** `toScreen(lat, lon)` вычисляет пиксель карты на текущем зуме (`zoom.pixelX(lon)`, `zoom.pixelY(lat)`) и пропускает его через `mapTransform`. Один и тот же метод учитывает смещение к центру кадра, дробный масштаб режима «Уместить трек», сжатие 3D-наклона и поворот. Результат — экранная точка `Point2D.Double` в системе координат слоя, без округления.

## Особенности и ограничения

- Каждый вызов `toScreen(...)` создаёт новый `Point2D.Double`; в циклах по тысячам точек трека это единственная аллокация на точку.
- Если зум равен `null` (нет гео-сенсора), вызывать `toScreen(...)` нельзя: фигуры сначала проверяют `zoom`.
- Поля публичные и изменяемые, но фигуры должны только читать их; единый источник значений — `GeoMapContext`.
- Метод не проверяет, попала ли точка в видимую область: отсечение выполняет сама фигура.
