# VelitaskPlagin

[Вверх](RU-Code) | [Следующий](RU-VideoIndicator) | [English](VelitaskPlagin)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [VelitaskPlagin.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/VelitaskPlagin.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import java.util.ArrayList;
import java.util.List;
import java.util.function.Supplier;

import com.velitask.plugin.official.previews.AudioPreviewGenerator;
import com.velitask.plugin.official.previews.GeoPreviewGenerator;
import com.velitask.plugin.official.previews.ImagePreviewGenerator;
import com.velitask.plugin.official.previews.VideoPreviewGenerator;
import com.velitask.plugin.official.processing.BuiltinScenarios;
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
import com.velitask.sdk.preview.IPreviewGeneratorProvider;
import com.velitask.sdk.preview.PreviewGenerator;
import com.velitask.sdk.scenario.IImportStep;
import com.velitask.sdk.scenario.IScenarioProvider;
import com.velitask.sdk.scenario.ImportPlan;

/*
 * Точка входа плагина plugin-official: регистрирует 38 встроенных индикаторов,
 * этапы и планы импорта, генераторы превью и при импорте source считает
 * slope-группы для БД плагина.
 */
public class VelitaskPlagin implements IPlagin, IScenarioProvider, IPreviewGeneratorProvider {

    /* UID вынесен в константу, чтобы им пользовались и другие классы плагина. */
    public static final String UID = "com.velitask.plagin.official";

    /*
     * Стабильный UID плагина: по нему плагин опознаётся в проектах, реестре,
     * DB-метаданных и ключах локализации. Менять нельзя.
     */
    @Override
    public String getUID() {
        return UID;
    }

    /* Версия плагина для журнала и панели плагинов; к версии схемы БД отношения не имеет. */
    @Override
    public String getVersion() {
        return "1.1.0";
    }

    /*
     * Версия схемы БД плагина. Новая база выполняет только create.sql (слепок этой
     * версии), существующая догоняется цепочкой upgrade-(old+1)..getDbVersion().
     */
    @Override
    public int getDbVersion() {
        return 1;
    }

    /* Дополнительная локаль: русский bundle грузится и при английском интерфейсе. */
    @Override
    public String[] defineAdditionLocales() {
        return new String[]{"ru"};
    }

    /*
     * Все 38 индикаторов в порядке показа в списке выбора: медиа, слайдер, данные
     * датчиков, графики, текстовые, карта и компас, затем фигуры.
     */
    @Override
    public IIndicator[] defineIndicators() {
        return new IIndicator[]{
            new VideoIndicator(),
            new AudioIndicator(),
            new ImageIndicator(),
            new SliderIndicator(),
            new SpeedometerIndicator(),
            new DistanceTextIndicator(),
            new SlopeChartIndicator(),
            new SpeedChartIndicator(),
            new SlopeTextIndicator(),
            new SlopeSpeedIndicator(),
            new TemperatureTextIndicator(),
            new HeartTextIndicator(),
            new PowerTextIndicator(),
            new BalanceTextIndicator(),
            new GearsTextIndicator(),
            new GradeTextIndicator(),
            new GForceIndicator(),
            new GForceTextIndicator(),
            new AccelerometerTextIndicator(),
            new GyroscopeTextIndicator(),
            new OrientationTextIndicator(),
            new AttitudeTextIndicator(),
            new PedalEfficiencyTextIndicator(),
            new PedalSmoothnessTextIndicator(),
            new PedalDynamicsTextIndicator(),
            new LapTextIndicator(),
            new SpeedTextIndicator(),
            new CadenceTextIndicator(),
            new TimeTextIndicator(),
            new SubtitlesIndicator(),
            new TextIndicator(),
            new FileExtensionIndicator(),
            new LatLonTextIndicator(),
            new GeoMapIndicator(),
            new CompassIndicator(),
            new RectangleIndicator(),
            new EllipseIndicator(),
            new LineIndicator()
        };
    }

    /* Этапы импорта плагина (паузы, фильтры, сжатие): список собирает BuiltinScenarios. */
    @Override
    public List<Supplier<? extends IImportStep<?>>> defineImportSteps() {
        return BuiltinScenarios.steps();
    }

    /* Планы импорта: свой набор этапов для каждого вида источника. */
    @Override
    public List<ImportPlan> defineImportPlans() {
        return BuiltinScenarios.plans();
    }

    /* Генераторы превью: видео, картинки, звук и геотрек. */
    @Override
    public List<PreviewGenerator> definePreviewGenerators() {
        return List.of(
                new VideoPreviewGenerator(),
                new ImagePreviewGenerator(),
                new AudioPreviewGenerator(),
                new GeoPreviewGenerator());
    }

    /*
     * Хук после импорта source. Если у него есть slope-сенсор, строит
     * slope-группы (подъём / спуск / равнина) и сохраняет их в таблицы плагина.
     */
    @Override
    public void onSourceImported(IFileSource source, PluginDatabase db) {
        if (source == null || db == null) {
            return;
        }
        /* Без slope-сенсора аналитика не нужна. */
        ISensor slopeSensor = source.getSensorList().getBySensorType(SensorType.SLOPE);
        if (slopeSensor == null) {
            return;
        }

        /*
         * Идемпотентность: перед пересчётом удаляем старые группы и связи
         * этого sensor_id.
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
         * Все slope-атомы сенсора по возрастанию timeRaw. Нужен прямой SQL:
         * поля slopeType, slopePercent и segmentStart недоступны через стандартные обёртки SDK.
         */
        List<SlopeSensorAtom> atoms = db.queryList(
                "SELECT data_id AS id, measureIndex AS \"index\","
                + "       timeRaw, duration,"
                + "       distance, distanceDelta, distanceSlope,"
                + "       elevation, elevationDelta,"
                + "       eleUp, eleUpDelta, eleDown, eleDownDelta,"
                + "       slopeType, slopePercent, segmentStart"
                + " FROM sensors_slope_data"
                + " WHERE sensor_id = ?"
                + " ORDER BY timeRaw",
                SlopeSensorAtom.class,
                slopeSensor.getId()
        );
        if (atoms == null || atoms.isEmpty()) {
            return;
        }

        /* SlopeDetector склеивает последовательность атомов в группы по типу уклона. */
        SlopeDetector detector = new SlopeDetector();
        for (SlopeSensorAtom a : atoms) {
            detector.add(a);
        }

        /*
         * Для каждой группы: сводная запись SlopeGroupAtom -> INSERT в slope_groups
         * -> чтение id группы -> накопление пар atom_id / group_id.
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

        /* Все связи атом -> группа одним batchInsert: на длинных треках это быстрее построчной вставки. */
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

`VelitaskPlagin` — точка входа плагина plugin-official. Он реализует контракт `IPlagin`: задаёт UID и версию, объявляет русскую локаль, регистрирует 38 встроенных индикаторов, этапы и планы импорта данных, генераторы превью и при импорте source со slope-сенсором вычисляет slope-группы (подъёмы, спуски, равнины) для собственной БД плагина.

Каждый зарегистрированный индикатор имеет свои страницы: разбор кода — в оглавлении [RU-Code](RU-Code), описание и настройки — в обзоре [RU-Indicators](RU-Indicators).

## Как работает

**Регистрация и идентификация.** `getUID()` возвращает стабильный идентификатор `com.velitask.plagin.official`: он записан в сохранённых проектах, реестре плагинов, метаданных БД и ключах локализации, поэтому менять его нельзя. `getVersion()` возвращает `1.1.0` — это строка для журнала и панели плагинов, с версией схемы БД она не связана. `defineIndicators()` вызывается один раз при загрузке плагина и возвращает 38 индикаторов; порядок массива сохраняется в списке выбора. Константа `UID` публична, чтобы другие классы плагина могли сослаться на идентификатор.

**Сценарии импорта.** Класс дополнительно реализует `IScenarioProvider`. `defineImportSteps()` возвращает фабрики 26 этапов (паузы, фильтры, сжатие данных), `defineImportPlans()` — 7 планов импорта: GPX, FIT, TCX, TMG, GoPro, DJI и DJI SRT; оба списка собирает `BuiltinScenarios`. План задаёт для каждого вида источника, какие этапы и с какими значениями применяются к каждому сенсору. Этапы и планы появились в версии 1.1.0.

**Превью.** Класс реализует `IPreviewGeneratorProvider`: `definePreviewGenerators()` возвращает четыре генератора миниатюр — `VideoPreviewGenerator`, `ImagePreviewGenerator`, `AudioPreviewGenerator` и `GeoPreviewGenerator`. Прежние шаблоны миниатюр `thumbnail-*.vttp` из ресурсов удалены.

**Локализация.** `defineAdditionLocales()` возвращает `"ru"`: русские строки загружаются независимо от языка интерфейса. Файлы строк лежат в папке `localization/` ресурсов плагина, приложение находит их по этому пути, отдельный атрибут манифеста не нужен (подробнее — [RU-Resources](RU-Resources)).

**БД плагина.** `getDbVersion()` возвращает `1`. Метод `getMinSupportedDbVersion()` не переопределён, действует значение по умолчанию `1` (поддерживаются все сохранённые версии). Файл [`sql/setup/create.sql`](https://github.com/velitask/plugin-official/blob/main/src/main/resources/sql/setup/create.sql) — полный слепок схемы текущей версии. Если в проекте для плагина нет сохранённой версии, выполняется только `create.sql`, и версия записывается равной `getDbVersion()`. Если сохранена более старая версия, по порядку выполняются `upgrade-(old+1)` … `upgrade-getDbVersion()`, каждый шаг в своей транзакции; сейчас таких файлов нет. С версии 1.0.2 схема БД не менялась: `getDbVersion()` по-прежнему `1`. Выпущенный `upgrade-N.sql` не правится: любое изменение схемы получает новый номер. Если базу не удалось привести к нужной версии, плагин отключается от проекта, проект открывается без него, запись попадает в журнал приложения, а попытка повторяется при следующем открытии. Таблицы плагина: `slope_groups` (агрегаты участков по `sensor_id`) и `slope_atom_groups` (связь `atom_id` — `group_id`).

**Аналитика уклона при импорте.** Хук `onSourceImported(source, db)` вызывается после импорта каждого source. Если slope-сенсора нет, метод сразу выходит. Иначе он:

1. удаляет прежние группы и связи этого `sensor_id` (повторный импорт даёт тот же результат);
2. читает slope-атомы из `sensors_slope_data` прямым SQL, потому что нужны поля `slopeType`, `slopePercent` и `segmentStart` (признак начала отрезка записи: по нему `SlopeDetector` не склеивает группу через паузу);
3. пропускает атомы через [`SlopeDetector`](RU-SlopeDetector), который собирает их в группы;
4. для каждой группы строит сводную запись [`SlopeGroupAtom`](RU-SlopeGroupAtom) (метод `buildAtom` класса [`SlopeGroup`](RU-SlopeGroup)), вставляет её в `slope_groups` и читает присвоенный `id`;
5. одним `batchInsert` записывает связи атом — группа в `slope_atom_groups`.

## Особенности и ограничения

- Обработка идемпотентна по `sensor_id`: алгоритм классификации детерминирован, повторный импорт того же source перезаписывает группы тем же результатом.
- Если у source нет slope-сенсора или нет атомов, `onSourceImported` ничего не делает.
- Хук выполняется синхронно, без отчёта о прогрессе; на длинных треках время вставки заметно.
- `batchInsert` для связей атом — группа важен: построчные `INSERT` на тысячах атомов существенно медленнее.
- В SQL используется подстановка `${table:slope_groups}`: среда выполнения заменяет её на имя таблицы с префиксом плагина, что исключает коллизии с другими плагинами.
- Вспомогательные классы `SlopeDetector`, `SlopeGroup` и `SlopeGroupAtom` имеют собственные страницы: [RU-SlopeDetector](RU-SlopeDetector), [RU-SlopeGroup](RU-SlopeGroup), [RU-SlopeGroupAtom](RU-SlopeGroupAtom). Использование групп индикаторами описано в [RU-SlopeChartIndicator](RU-SlopeChartIndicator), [RU-SlopeTextIndicator](RU-SlopeTextIndicator) и [RU-SlopeSpeedIndicator](RU-SlopeSpeedIndicator).
