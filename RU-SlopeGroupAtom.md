# SlopeGroupAtom

[Вверх](RU-Code) | [Предыдущий](RU-SlopeGroup) | [Следующий](RU-GeoFigureContext) | [English](SlopeGroupAtom)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeGroupAtom.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeGroupAtom.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.slope;

/*
 * Plain row-DTO для таблицы slope_groups в БД плагина. Маппится по reflection
 * из PluginDatabase queries — имя поля = имя колонки. Все поля public — для
 * прямой инициализации в SlopeGroup.buildAtom() и из SQL.
 */
public class SlopeGroupAtom {

    /* DB-id (slope_groups.id). При вставке = 0, после получения generated id заполняется. */
    public long id;

    /* Sensor, к которому относится группа (slope_groups.sensor_id). */
    public long sensor_id;

    /* Порядковый номер группы в треке (0,1,2,... в порядке timeRaw). */
    public int measureIndex;

    /* Raw start-of-group timestamp в БД-домене (без profile shift). */
    public long timeRaw;

    /* Длительность группы в миллисекундах. */
    public long duration;

    /* Дистанция начала группы (мм от старта трека). */
    public long distance;

    /* Δ-дистанция группы: distance + distanceDelta = конец группы. */
    public long distanceDelta;

    /* Высота начала группы (мм). */
    public int elevation;

    /* Δ-высота группы: elevation + elevationDelta = конец группы. */
    public int elevationDelta;

    /* Накопленный подъём внутри группы (всегда >= 0, в мм). */
    public int eleUp;

    /* Накопленный спуск внутри группы (всегда <= 0, в мм). */
    public int eleDown;

    /* Тип группы: -1 = down, 0 = plain, 1 = up. */
    public int slopeType;

    /*
     * Средний процент уклона по группе, scaled ×100.
     * 10000 = 100 %, 1500 = 15 %.
     */
    public int slopePercent;
}
```

## Назначение

`SlopeGroupAtom` — DTO (data transfer object) одной строки таблицы `slope_groups` в БД плагина. Используется в двух направлениях: построение через [`SlopeGroup.buildAtom()`](RU-SlopeGroup) и сохранение в БД через [`VelitaskPlagin.onSourceImported`](RU-VelitaskPlagin); чтение через прямой SQL в [`SlopeChartIndicator`](RU-SlopeChartIndicator) и [`SlopeTextIndicator`](RU-SlopeTextIndicator) (reflection-маппинг по имени поля).

## Как работает

**Структура.** Plain Java object без логики — все поля `public`, без getter/setter. Имена полей **точно совпадают** с именами колонок в таблице:

```sql
CREATE TABLE slope_groups (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    sensor_id INTEGER NOT NULL,
    measureIndex INTEGER,
    timeRaw INTEGER,
    duration INTEGER,
    distance INTEGER,
    distanceDelta INTEGER,
    elevation INTEGER,
    elevationDelta INTEGER,
    eleUp INTEGER,
    eleDown INTEGER,
    slopeType INTEGER,
    slopePercent INTEGER
)
```

**Маппинг.** [`PluginDatabase.queryList(sql, SlopeGroupAtom.class, params)`](https://github.com/velitask/velitask-sdk) использует reflection: для каждой колонки в результате ищет одноимённое public поле и присваивает значение.

## Особенности и ограничения

- **Имена полей чувствительны** — они должны совпадать с SELECT alias'ами / column names. Изменение имени поля = breaking change для SQL.
- **`sensor_id` со snake_case** — не `sensorId`, чтобы соответствовать column name. Единственное место с snake_case в плагине; намеренно.
- **`int` vs `long`** — `distance/duration/timeRaw` это `long` (большие значения, до 2.1×10⁹ мм ≈ 2100 км безопасно), `elevation/eleUp/eleDown` это `int` (высоты в мм, до 2.1×10⁶ м хватит навсегда).
- **`slopePercent` scaled ×100** — для int-хранения с нужной точностью. См. также [`SlopeGroup.buildAtom()`](RU-SlopeGroup) Особенности.
- **`eleDown` хранится отрицательным** — в индикаторах берётся `Math.abs()` для отображения.





