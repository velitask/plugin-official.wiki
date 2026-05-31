# VelitaskPlagin

[Вверх](RU-Code) | [Следующий](RU-TimeTextIndicator) | [English](VelitaskPlagin)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [VelitaskPlagin.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/VelitaskPlagin.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.plugin.official.slope.SlopeDetector;
import com.velitask.plugin.official.slope.SlopeGroup;
import com.velitask.plugin.official.slope.SlopeGroupAtom;
import com.velitask.sdk.IFileSource;
import com.velitask.sdk.IIndicator;
import com.velitask.sdk.IPlagin;
import com.velitask.sdk.SensorType;
import com.velitask.sdk.data.ISensor;
import com.velitask.sdk.data.SlopeSensorAtom;
import com.velitask.sdk.db.PluginDatabase;
import java.util.ArrayList;
import java.util.List;

/*
 * Точка входа плагина plugin-official: регистрирует встроенные индикаторы
 * и вычисляет slope-группы при импорте source со slope-сенсором.
 */
public class VelitaskPlagin implements IPlagin {

    /*
     * Стабильный UID плагина — идентифицирует его в сохранённых проектах,
     * реестре runtime, DB-метаданных и ключах локализации. Не менять.
     */
    @Override
    public String getUID() {
        return "com.velitask.plagin.official";
    }

    /* Версия плагина для UI и логов; обновляется руками в build.gradle. */
    @Override
    public String getVersion() {
        return "1.0.0";
    }

    /*
     * Версия схемы БД плагина = 1. Runtime SDK выполняет sql/setup/create.sql
     * при первой установке и sql/setup/upgrade-N.sql при bump до N.
     */
    @Override
    public int getDbVersion() {
        return 1;
    }

    /*
     * Дополнительные locale, помимо UI-локали — гарантируют, что русский bundle
     * загружен даже если UI запущен с английской локалью.
     */
    @Override
    public String[] defineAdditionLocales() {
        return new String[]{"ru"};
    }

    /*
     * Все 12 встроенных индикаторов плагина в порядке появления в picker'е.
     * Каждому индикатору соответствует своя страница в Code/.
     */
    @Override
    public IIndicator[] defineIndicators() {
        return new IIndicator[]{
            new VideoIndicator(),
            new SpeedometerIndicator(),
            new DistanceTextIndicator(),
            new SlopeChartIndicator(),
            new SlopeTextIndicator(),
            new TemperatureTextIndicator(),
            new TimeTextIndicator(),
            new GeoMapIndicator(),
            new CompassIndicator(),
            new RectangleIndicator(),
            new EllipseIndicator(),
            new LineIndicator()
        };
    }

    /*
     * Вызывается SDK один раз при импорте каждого source — single-threaded.
     * Если у source есть slope-сенсор, вычисляются slope-группы
     * (подъёмы / спуски / равнины) и сохраняются в таблицы плагина
     * slope_groups + slope_atom_groups.
     */
    @Override
    public void onSourceImported(IFileSource source, PluginDatabase db) {
        if (source == null || db == null) {
            return;
        }
        ISensor slopeSensor = source.getSensorList().getBySensorType(SensorType.SLOPE);
        if (slopeSensor == null) {
            return;
        }

        /*
         * Идемпотентность: повторный импорт того же source чистит старые группы
         * и mapping для этого sensor_id, прежде чем строить новые.
         */
        db.execute(
                "DELETE FROM ${table:slope_atom_groups}"
                + " WHERE group_id IN ("
                + "   SELECT id FROM ${table:slope_groups} WHERE sensor_id = ?"
                + " )",
                slopeSensor.getId()
        );
        db.execute(
                "DELETE FROM ${table:slope_groups} WHERE sensor_id = ?",
                slopeSensor.getId()
        );

        /*
         * Все slope-атомы этого sensor, упорядоченные по timeRaw.
         * Ручной SQL — нужны custom-поля (slopeType, slopePercent), которых нет в стандартных
         * SDK-обёртках для slope-сенсора.
         */
        List<SlopeSensorAtom> atoms = db.queryList(
                "SELECT data_id AS id, measureIndex AS \"index\","
                + "       timeRaw, duration,"
                + "       distance, distanceDelta, distanceSlope,"
                + "       elevation, elevationDelta,"
                + "       eleUp, eleUpDelta, eleDown, eleDownDelta,"
                + "       slopeType, slopePercent"
                + " FROM sensors_slope_data"
                + " WHERE sensor_id = ?"
                + " ORDER BY timeRaw",
                SlopeSensorAtom.class,
                slopeSensor.getId()
        );
        if (atoms == null || atoms.isEmpty()) {
            return;
        }

        /*
         * SlopeDetector агрегирует серию атомов в группы по правилам
         * slope-классификации (подъём / спуск / равнина).
         */
        SlopeDetector detector = new SlopeDetector();
        for (SlopeSensorAtom a : atoms) {
            detector.add(a);
        }

        /*
         * Для каждой группы:
         *  1. строим сводный SlopeGroupAtom через group.buildAtom();
         *  2. INSERT в slope_groups, читаем сгенерированный group_id;
         *  3. собираем mapping atom_id → group_id для batch-insert.
         */
        List<SlopeGroup> groups = detector.getGroups();
        int measureIndex = 0;
        List<Object[]> atomGroupRows = new ArrayList<>();
        for (SlopeGroup group : groups) {
            SlopeGroupAtom row = group.buildAtom(slopeSensor.getId(), measureIndex++);
            db.execute(
                    "INSERT INTO ${table:slope_groups}"
                    + " (sensor_id, measureIndex, timeRaw, duration,"
                    + "  distance, distanceDelta, elevation, elevationDelta,"
                    + "  eleUp, eleDown, slopeType, slopePercent)"
                    + " VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)",
                    row.sensor_id, row.measureIndex, row.timeRaw, row.duration,
                    row.distance, row.distanceDelta, row.elevation, row.elevationDelta,
                    row.eleUp, row.eleDown, row.slopeType, row.slopePercent
            );
            Long groupId = db.queryValue(
                    "SELECT id FROM ${table:slope_groups}"
                    + " WHERE sensor_id = ? AND measureIndex = ?",
                    Long.class,
                    row.sensor_id, row.measureIndex
            );
            if (groupId == null) {
                continue;
            }
            group.setId(groupId);
            for (SlopeSensorAtom a : group.getList()) {
                atomGroupRows.add(new Object[]{a.id, groupId});
            }
        }

        /*
         * Один INSERT для всех atom→group связей сразу — на больших треках
         * с тысячами атомов это в разы быстрее построчного INSERT.
         */
        if (!atomGroupRows.isEmpty()) {
            db.batchInsert(
                    "INSERT INTO ${table:slope_atom_groups} (atom_id, group_id) VALUES (?, ?)",
                    atomGroupRows
            );
        }
    }

}
```

## Назначение

`VelitaskPlagin` — точка входа плагина plugin-official. Реализует контракт [`IPlagin`][javadoc-IPlagin]: фиксирует uid и версию, гарантирует загрузку русского bundle локализации, регистрирует 12 встроенных индикаторов плагина и при импорте каждого source со slope-сенсором вычисляет slope-группы (подъёмы/спуски/равнины) для собственной БД плагина.

## Как работает

**Регистрация и идентификация.** Возвращает стабильный uid `com.velitask.plagin.official` (используется во всех сохранённых проектах и DB-метаданных, менять нельзя), версию (вручную из `build.gradle`), массив из 12 [`IIndicator`][javadoc-IIndicator] в порядке появления в picker'е, и `defineAdditionLocales()` со списком `"ru"` — чтобы русский bundle грузился даже при английской UI-локали.

**Своя БД плагина.** `getDbVersion()` = 1 — runtime SDK выполняет [`sql/setup/create.sql`](https://github.com/velitask/plugin-official/blob/main/src/main/resources/com/velitask/plugin/official/sql/setup/create.sql) при первой установке плагина в проект; при bump версии запускается соответствующий `upgrade-N.sql`. Таблицы плагина: `slope_groups` (агрегаты подъёмов/спусков по `sensor_id`), `slope_atom_groups` (mapping `atom_id` ↔ `group_id`).

**Аналитика slope при импорте.** Хук `onSourceImported(source, db)` вызывается SDK single-threaded для каждого импортируемого source. Если у source есть slope-сенсор: чистит старые группы для этого `sensor_id` (идемпотентность), читает все slope-атомы из `sensors_slope_data` напрямую SQL'ом (нужны кастомные поля `slopeType`, `slopePercent`), пропускает через [`SlopeDetector`](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/slope/SlopeDetector.java), строит на каждую группу сводный `SlopeGroupAtom` и одним `batchInsert` пишет mapping atom→group.

## Особенности и ограничения

- **Идемпотентно по `sensor_id`** — повторный импорт того же source перезатрёт slope-группы. Это корректно: алгоритм классификации детерминированный.
- При отсутствии slope-сенсора в source `onSourceImported` — no-op (выходит сразу).
- `batchInsert` для atom→group критичен — на треках с тысячами атомов построчный INSERT слишком медленный.
- SQL использует placeholder `${table:slope_groups}` — runtime подставляет имя таблицы с префиксом плагина, чтобы избежать коллизий с другими плагинами.
- `SlopeDetector`, `SlopeGroup`, `SlopeGroupAtom` — internal helpers, отдельных страниц `Code/` для них нет; описание этого хука здесь и использования групп — в [SlopeChartIndicator](RU-SlopeChartIndicator).

[javadoc-IPlagin]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/IPlagin.html
[javadoc-IIndicator]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/IIndicator.html





