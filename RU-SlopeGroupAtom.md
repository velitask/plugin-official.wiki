# SlopeGroupAtom

[Вверх](RU-Code) | [Предыдущий](RU-SlopeGroup) | [Следующий](RU-MillimetersChart) | [English](SlopeGroupAtom)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SlopeGroupAtom.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeGroupAtom.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.slope;

/*
 * Строка таблицы slope_groups. Поля публичные: плагин читает их из БД
 * по именам колонок (SELECT *).
 */
public class SlopeGroupAtom {

    /* Первичный ключ строки. */
    public long id;
    /* Сенсор уклона, которому принадлежит группа. */
    public long sensor_id;

    /* Порядковый номер группы в сенсоре. */
    public int measureIndex;
    public long timeRaw;
    public long duration;

    /* Дистанция начала группы и её длина (мм). */
    public long distance;
    public long distanceDelta;

    /* Высота в начале группы и её приращение за группу (мм). */
    public int elevation;
    public int elevationDelta;

    /* Набор высоты и сброс высоты (отрицательный) внутри группы. */
    public int eleUp;
    public int eleDown;

    /* Тип уклона (-1 спуск, 0 равнина, 1 подъём) и процент, умноженный на 100. */
    public int slopeType;
    public int slopePercent;
}
```

## Назначение

`SlopeGroupAtom` — объект-строка таблицы `slope_groups` базы плагина. Результат `SlopeGroup.buildAtom` записывается в таблицу, а индикаторы читают строки обратно запросом `SELECT *` с отображением по именам колонок на публичные поля.

## Как работает

Схема таблицы из `src/main/resources/sql/setup/create.sql`:

```sql
CREATE TABLE IF NOT EXISTS ${table:slope_groups} (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    sensor_id INTEGER NOT NULL,

    measureIndex INTEGER NOT NULL,
    timeRaw INTEGER NOT NULL,
    duration INTEGER NOT NULL,

    distance INTEGER NOT NULL,
    distanceDelta INTEGER NOT NULL,

    elevation INTEGER NOT NULL,
    elevationDelta INTEGER NOT NULL,

    eleUp INTEGER NOT NULL,
    eleDown INTEGER NOT NULL,

    slopeType INTEGER NOT NULL,
    slopePercent INTEGER NOT NULL
);

CREATE INDEX idx_slope_groups_sensor ON ${table:slope_groups} (sensor_id);
CREATE INDEX idx_slope_groups_distance ON ${table:slope_groups} (distance);
```

| Поле | Колонка | Смысл |
|---|---|---|
| `id` | `id` | Первичный ключ, автоинкремент. |
| `sensor_id` | `sensor_id` | Сенсор уклона, которому принадлежит группа. |
| `measureIndex` | `measureIndex` | Порядковый номер группы внутри сенсора (с нуля). |
| `timeRaw`, `duration` | то же | Начало группы во времени источника и её длительность. |
| `distance`, `distanceDelta` | то же | Дистанция начала группы и её длина, мм. |
| `elevation`, `elevationDelta` | то же | Высота в начале группы и приращение за группу, мм. |
| `eleUp`, `eleDown` | то же | Суммы положительных и отрицательных приращений высоты; `eleDown` отрицательное. |
| `slopeType` | `slopeType` | `-1` спуск, `0` равнина, `1` подъём. |
| `slopePercent` | `slopePercent` | Процент уклона, умноженный на 100. |

Рядом в той же схеме есть таблица связи `slope_atom_groups (atom_id PRIMARY KEY, group_id NOT NULL)` с индексом `idx_slope_atom_groups_group`: она связывает строки `sensors_slope_data.data_id` с группой, но в этом классе не отражена.

Таблицы заполняются в `VelitaskPlagin.onSourceImported`: сначала удаляются старые группы сенсора, затем вставляются новые. Читают таблицу [SlopeTextIndicator](RU-SlopeTextIndicator) и [SlopeChartIndicator](RU-SlopeChartIndicator).

## Особенности и ограничения

- Класс — простой контейнер без логики; поля должны оставаться публичными и совпадать по именам с колонками, иначе отображение при `SELECT *` не заполнит их.
- Имя поля `sensor_id` намеренно с подчёркиванием, как в колонке.
- Типы Java (`long`, `int`) уже, чем 64-битный `INTEGER` SQLite: высоты и проценты должны помещаться в `int`.
- Индексы по `sensor_id` и `distance` нужны запросам индикаторов (поиск по сенсору и диапазону дистанций).
