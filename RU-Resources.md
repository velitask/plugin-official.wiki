# Ресурсы плагина

[English](Resources)

Описание всех файлов в [`src/main/resources/`](https://github.com/velitask/plugin-official/tree/main/src/main/resources): что лежит, зачем нужно, как добавить новое. Эти ресурсы упаковываются в плагин-jar и доступны runtime через `ClassLoader.getResourceAsStream(...)` (плоские пути от корня jar).

## Структура

```
src/main/resources/
├── sql/setup/          → миграции БД плагина
│   └── create.sql
├── strings/            → локализация
│   ├── strings.properties        (EN)
│   └── strings_ru.properties     (RU)
├── svg/                → SVG-графика индикаторов
│   ├── compass.svg
│   └── speedometer/
│       ├── background.svg
│       ├── delimiter.svg
│       ├── arrow.svg, arrow_tail.svg
│       └── numeric_40.svg, numeric_80.svg, numeric_160.svg, numeric_320.svg
└── templates/          → дефолтные Mixel-шаблоны для source-типов
    ├── video.vttp, gpx.vttp
    ├── thumbnail-video.vttp, thumbnail-gpx.vttp
    └── README.md
```

## sql/setup/ — БД плагина

Плагин владеет собственной SQLite-БД (см. `getDbVersion() = 1` в [VelitaskPlagin](RU-VelitaskPlagin)). При первой установке плагина в проект SDK выполняет [`create.sql`](https://github.com/velitask/plugin-official/blob/main/src/main/resources/sql/setup/create.sql); при последующих bump версии — `upgrade-N.sql` (от текущей до новой).

**Текущая схема (v1):**
- **`slope_groups`** — агрегаты slope-сегментов (подъём/спуск/равнина), считаются в [`onSourceImported`](RU-VelitaskPlagin) через [SlopeDetector](RU-SlopeDetector). От них зависят [SlopeText](RU-SlopeTextIndicator), [SlopeChart](RU-SlopeChartIndicator), [SlopeSpeed](RU-SlopeSpeedIndicator).
- **`slope_atom_groups`** — mapping `atom_id → group_id` (атомы из ядровой `sensors_slope_data` ↔ группы из `slope_groups`).

В SQL используются плейсхолдеры `${table:slope_groups}` — runtime подставляет имя таблицы с префиксом плагина, чтобы избежать коллизий с другими плагинами.

**Как добавить миграцию:** при изменении схемы — bump `getDbVersion()` (например 1 → 2), создать `sql/setup/upgrade-2.sql` со SQL `ALTER TABLE` / `CREATE TABLE`. SDK прогонит upgrade автоматически на проектах со старой версией.

## strings/ — локализация

Два файла, формат стандартный Java `.properties`:
- **`strings.properties`** — английская локализация (default).
- **`strings_ru.properties`** — русская локализация.

Ключи строятся по schema `Plugin.Indicator.<name>.<property>` — например `Plugin.Indicator.compass.title`, `Plugin.Indicator.distanceText.tags`. Совпадает с константой `KEY` внутри каждого индикатора.

Плагин загружает обе локали (см. [`defineAdditionLocales()`](RU-VelitaskPlagin) — возвращает `["ru"]` помимо UI-локали). Это гарантирует, что русские строки доступны даже когда UI запущен с английской локалью.

**Кодировка — UTF-8 напрямую.** Кириллица пишется обычным текстом, без `\uXXXX`-escape (см. [DOCS_GUIDE.md](https://github.com/velitask/plugin-official/blob/main/DOCS_GUIDE.md) и общее правило проекта).

**Проверка консистентности:** при сборке gradle-задача `checkLocalization` (см. [build.gradle](https://github.com/velitask/plugin-official/blob/main/build.gradle)) сверяет ключи, использованные в коде через `localized(...)`, с обоими файлами. Любой пропущенный ключ — блокер релиза (см. [RELEASING.md](https://github.com/velitask/plugin-official/blob/main/RELEASING), Шаг 1).

## svg/ — графика индикаторов

Растровая графика индикаторов делается через SVG для масштабируемости. SVG загружается через [`SvgProperty`][javadoc-SvgProperty] с `.bind(selector, attr, ColorProperty)` — runtime подставляет текущие цвета пользователя в атрибуты SVG-элементов.

**Файлы:**

- **`svg/compass.svg`** — компас. Используется [CompassIndicator](RU-CompassIndicator) с биндами `.body / .ring / .tick / .needle-n / .needle-s` на пользовательские цвета.
- **`svg/speedometer/`** — пять SVG для спидометра, используются [SpeedometerIndicator](RU-SpeedometerIndicator):
    - `background.svg` — круглый фон (bind `.ring`).
    - `delimiter.svg` — деления шкалы (bind `.tick`).
    - `numeric_40.svg`, `numeric_80.svg`, `numeric_160.svg`, `numeric_320.svg` — четыре варианта цифр шкалы (bind `.number`); индикатор выбирает один из четырёх по `mSpeedScale`.
    - `arrow.svg` — стрелка (bind `.arrow-body` для fill и stroke).
    - `arrow_tail.svg` — линия хвоста-сектора (bind `.tail` для stroke).

**Соглашение об именах CSS-классов:** селекторы `.body`, `.ring`, `.tick`, `.needle-*`, `.arrow-*`, `.number` — стабильные, на них завязаны бинды в индикаторах. При правке SVG не переименовывайте классы — иначе `.bind(...)` перестанет находить элементы.

**Как добавить новый SVG:**
1. Положить файл в `svg/` (или подпапку, если ресурсов несколько).
2. Объявить `SvgProperty` в индикаторе с этим путём: `new SvgProperty("name", "svg/file.svg")`.
3. Прописать `.bind(...)` для каждого настраиваемого цвета — selector в SVG должен быть стилизован через `<style>` или быть атрибутом `fill`/`stroke` элемента.

## templates/ — дефолтные Mixel-шаблоны

`.vttp` файлы — JSON-снимки Mixel-композиции для типичных source-типов. Используются как **последний fallback** когда у проекта нет своего шаблона и в пользовательской папке шаблонов тоже ничего нет. Без них при открытии нового source получится пустой Mixel и нотификация «настройте раскладку».

**Файлы:**

| Файл | Когда используется |
|---|---|
| `video.vttp` | Дефолтный Mixel для VIDEO source (mp4, mov) |
| `gpx.vttp` | Дефолтный Mixel для GPX source |
| `thumbnail-video.vttp` | Рендер thumbnail для VIDEO в обозревателе проектов |
| `thumbnail-gpx.vttp` | Рендер thumbnail для GPX в обозревателе проектов |

Имена файлов = `SourceType.name().toLowerCase()` из SDK (`video`, `gpx`, `image`, `telemiger`). Чтобы добавить дефолт для нового типа — положите `<type>.vttp`.

**Workflow обновления:**

1. Запустить Velitask, открыть представительный source.
2. Настроить Mixel: индикаторы, размеры, позиции.
3. `File → Export Template` → сохранить `.vttp`.
4. Скопировать экспортированный файл в эту папку под нужным именем.
5. Пересобрать дистрибутив: `cd ../../../../distrib && ./gradlew rebuildStage -Pname=plugin-official && ./gradlew assembleRelease`.

**Формат `.vttp`** — полный JSON-снимок Mixel, продукт `mixel.toJSON(true)`. Слои ссылаются на индикаторы по UID `<plugin-uid>.<indicator-name>` (например `com.velitask.plagin.official.geoMap`). При загрузке через `mixel.fromJSON(json, true)`:

- Индикаторы, не зарегистрированные в текущем `PlaginsManager`, **тихо пропускаются** — это позволяет шаблону работать даже если часть плагинов не подгружена.
- Свойства типа `SensorProperty` / `SourceProperty` получают `applyDefaultSource(...)` автоматически — sensor/source ID не зашиваются в шаблон.

**Текущие шаблоны — MVP-плейсхолдеры** с минимальной раскладкой. Скорее всего будут переписаны на полноценные при выходе из беты.

## Полезные ссылки

- [Java ClassLoader.getResourceAsStream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ClassLoader.html#getResourceAsStream(java.lang.String)) — основной способ доступа к этим ресурсам в runtime.
- Эталонная реализация работы с ресурсами — [SpeedometerIndicator](RU-SpeedometerIndicator) (SVG + binds).

[javadoc-SvgProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.91-beta/javadoc/com/velitask/sdk/properties/SvgProperty.html






