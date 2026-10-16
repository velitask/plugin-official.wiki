# Ресурсы плагина

[Вверх](RU-Developer) | [English](Resources)

Описание всех файлов в [`src/main/resources/`](https://github.com/velitask/plugin-official/tree/main/src/main/resources): что лежит, зачем нужно, как добавить новое. Ресурсы упаковываются в jar плагина и доступны во время работы через [`ClassLoader.getResourceAsStream(...)`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ClassLoader.html#getResourceAsStream%28java.lang.String%29) по плоским путям от корня jar.

## Структура

```
src/main/resources/
├── sql/setup/          → схема БД плагина
│   └── create.sql
├── localization/       → локализация
│   ├── strings.properties        (EN)
│   └── strings_ru.properties     (RU)
├── svg/                → SVG-графика индикаторов
│   ├── compass.svg
│   └── speedometer/
│       ├── background.svg
│       ├── delimiter.svg
│       ├── arrow.svg, arrow_tail.svg
│       └── numeric_40.svg, numeric_80.svg, numeric_160.svg, numeric_320.svg
├── templates/          → системные шаблоны Mixel по типам источников
│   ├── README.md
│   ├── video.vttp, image.vttp, audio.vttp, gpx.vttp
│   └── thumbnail-video.vttp, thumbnail-image.vttp, thumbnail-audio.vttp,
│       thumbnail-gpx.vttp, thumbnail-undefined.vttp
└── templates.ai/       → материалы для ИИ-помощника (en/ и ru/)
    ├── en/  gpx.vttp, video.vttp, instruction.md, prompt.md
    └── ru/  gpx.vttp, video.vttp, instruction.md, prompt.md
```

## sql/setup/ — БД плагина

Плагин владеет собственной БД внутри проекта (см. `getDbVersion()` в [VelitaskPlagin](RU-VelitaskPlagin); сейчас версия `1`). Файл [`create.sql`](https://github.com/velitask/plugin-official/blob/main/src/main/resources/sql/setup/create.sql) — полный слепок схемы текущей версии. Правила применения:

- Новая база плагина (в проекте нет сохранённой версии) выполняет только `create.sql`; версия записывается равной `getDbVersion()`, файлы `upgrade-N.sql` не выполняются.
- Существующая база догоняется цепочкой `upgrade-(old+1)` … `upgrade-getDbVersion()`: файл `upgrade-N.sql` переводит базу с версии `N-1` на `N`, каждый шаг выполняется в своей транзакции, сохранённая версия обновляется только после успешного шага. Сейчас `upgrade-N.sql` в плагине нет.
- Если базу не удалось привести к нужной версии (шаг не выполнился или файла нет), плагин отключается от проекта, проект открывается без него, а запись попадает в журнал приложения; попытка повторяется при следующем открытии проекта.
- Метод `getMinSupportedDbVersion()` в плагине не переопределён (по умолчанию `1`): файлы `upgrade-N.sql` ниже этого значения можно удалять, когда старые версии перестанут поддерживаться.

**Текущая схема (v1):**

- **`slope_groups`** — агрегаты slope-участков (подъём, спуск, равнина); считаются в [`onSourceImported`](RU-VelitaskPlagin) через [SlopeDetector](RU-SlopeDetector). От них зависят [SlopeTextIndicator](RU-SlopeTextIndicator), [SlopeChartIndicator](RU-SlopeChartIndicator) и [SlopeSpeedIndicator](RU-SlopeSpeedIndicator).
- **`slope_atom_groups`** — связь `atom_id` → `group_id` (атомы из `sensors_slope_data` ядра и группы из `slope_groups`).

В SQL используются подстановки вида `${table:slope_groups}`: среда выполнения заменяет их на имя таблицы с префиксом плагина, чтобы исключить коллизии с другими плагинами.

**Как изменить схему.** Всё в одном коммите: привести `create.sql` к новому слепку, добавить `sql/setup/upgrade-N.sql` (`ALTER TABLE` / `CREATE TABLE` и т. п., перевод с `N-1` на `N`) и поднять `getDbVersion()` до `N` (например, `1` → `2`). Выпущенный `upgrade-N.sql` не правится — любое новое изменение получает новый номер. В комментариях SQL-файлов используйте только строки `--` и не ставьте `;` внутри комментариев: разбор файла делится по `;`.

## localization/ — локализация

Два файла стандартного формата Java `.properties`:

- **`strings.properties`** — английские строки (по умолчанию).
- **`strings_ru.properties`** — русские строки.

Приложение находит их по пути `localization/`; отдельный атрибут манифеста не нужен. Ключи строятся по схеме `Plugin.Indicator.<name>.<property>`, например `Plugin.Indicator.compass.title`, `Plugin.Indicator.distanceText.tags`; они совпадают с константой `KEY` внутри каждого индикатора.

Метод [`defineAdditionLocales()`](RU-VelitaskPlagin) возвращает `["ru"]` помимо локали интерфейса, поэтому русские строки доступны даже при английском интерфейсе.

**Кодировка — UTF-8.** Кириллица пишется обычным текстом, без `\uXXXX` (см. [DOCS_GUIDE.md](https://github.com/velitask/plugin-official/blob/main/DOCS_GUIDE.md)).

**Проверка согласованности.** Gradle-задача `checkLocalization` (см. [build.gradle](https://github.com/velitask/plugin-official/blob/main/build.gradle)) сверяет ключи, использованные в коде, с обоими файлами. Пропущенный ключ блокирует релиз (см. [RELEASING.md](https://github.com/velitask/plugin-official/blob/main/RELEASING.md), шаг 2).

## svg/ — графика индикаторов

Графика индикаторов делается через SVG для масштабирования. Файл загружается через `SvgProperty`, а `.bind(selector, attr, ColorProperty)` подставляет текущие цвета пользователя в атрибуты SVG-элементов.

**Файлы:**

- **`svg/compass.svg`** — компас для [CompassIndicator](RU-CompassIndicator); привязки `.body`, `.ring`, `.tick`, `.needle-n`, `.needle-s` к цветам пользователя.
- **`svg/speedometer/`** — SVG спидометра для [SpeedometerIndicator](RU-SpeedometerIndicator):
    - `background.svg` — круглый фон (`.ring`);
    - `delimiter.svg` — деления шкалы (`.tick`);
    - `numeric_40.svg`, `numeric_80.svg`, `numeric_160.svg`, `numeric_320.svg` — четыре варианта цифр шкалы (`.number`), индикатор выбирает один по масштабу скорости;
    - `arrow.svg` — стрелка (`.arrow-body`, fill и stroke);
    - `arrow_tail.svg` — линия хвоста-сектора (`.tail`, stroke).

**Имена CSS-классов** `.body`, `.ring`, `.tick`, `.needle-*`, `.arrow-*`, `.number` стабильны: на них завязаны привязки в индикаторах. При правке SVG не переименовывайте классы, иначе `.bind(...)` перестанет находить элементы.

**Как добавить SVG:**

1. Положить файл в `svg/` (или в подпапку, если файлов несколько).
2. Объявить в индикаторе `SvgProperty` с этим путём: `new SvgProperty("name", "svg/file.svg")`.
3. Прописать `.bind(...)` для каждого настраиваемого цвета; элемент должен задавать цвет через `<style>` или атрибуты `fill` / `stroke`.

## templates/ — системные шаблоны Mixel

`.vttp` — JSON-снимок композиции Mixel. Это последний запасной вариант: шаблон применяется, если для source не нашлось ни шаблона в папке проекта, ни шаблона в пользовательской папке. Без них новый source открывается с пустым Mixel и уведомлением о том, что раскладку нужно настроить или положить шаблон. Сборка дистрибутива подхватывает эти файлы из ресурсов плагина и кладёт их в папку `templates` рядом с установленным приложением.

**Файлы:**

| Файл | Когда используется |
|---|---|
| `video.vttp` | Раскладка по умолчанию для VIDEO-source |
| `image.vttp` | Раскладка по умолчанию для IMAGE-source |
| `audio.vttp` | Раскладка по умолчанию для AUDIO-source |
| `gpx.vttp` | Раскладка по умолчанию для GPX-source |
| `thumbnail-video.vttp` | Миниатюра VIDEO в обозревателе проекта |
| `thumbnail-image.vttp` | Миниатюра IMAGE в обозревателе проекта |
| `thumbnail-audio.vttp` | Миниатюра AUDIO в обозревателе проекта |
| `thumbnail-gpx.vttp` | Миниатюра GPX в обозревателе проекта |
| `thumbnail-undefined.vttp` | Универсальная миниатюра: используется, когда для типа нет своего `thumbnail-<type>.vttp` или тип не опознан |
| `README.md` | Описание папки (на английском) |

Приложение ищет шаблон source по трём именам, по порядку: имя файла без расширения, расширение, тип source (`SourceType` в нижнем регистре, например `video`, `gpx`, `image`, `audio`). Для каждого имени просматриваются папки проекта, пользователя и системная. Миниатюры ищутся по имени `thumbnail-<type>.vttp` в пользовательской и системной папках. Чтобы добавить раскладку для нового типа, положите `<type>.vttp` (и при необходимости `thumbnail-<type>.vttp`).

**Как обновить шаблон:**

1. Запустить Velitask, открыть представительный source.
2. Настроить Mixel: индикаторы, размеры, позиции.
3. Выполнить `File → Export Template` и сохранить `.vttp`.
4. Скопировать файл в эту папку под нужным именем.
5. Пересобрать дистрибутив: сборка подхватит обновлённые шаблоны из ресурсов плагина.

**Формат `.vttp`** — полный JSON-снимок Mixel (результат `toJSON(true)`). Слои ссылаются на индикаторы по UID `<plugin-uid>.<indicator-name>`, например `com.velitask.plagin.official.geoMap`. При загрузке (`fromJSON(json, true)`):

- индикаторы, не зарегистрированные в менеджере плагинов (`PlaginsManager`), тихо пропускаются, поэтому шаблон работает, даже если часть плагинов не загружена;
- свойства `SensorProperty` / `SourceProperty` получают источник по умолчанию автоматически, идентификаторы sensor и source в шаблон не вшиваются.

Если шаблон не читается, приложение пишет предупреждение в журнал, очищает Mixel и пробует следующий вариант.

Текущие шаблоны — заготовки с минимальной раскладкой; их предполагается заменить полноценными.

## templates.ai/ — материалы для ИИ-помощника

Папка содержит наборы для пользователей, которые собирают `.vttp` с помощью ИИ-помощника. На каждом языке (`en/`, `ru/`) лежат примеры `video.vttp` и `gpx.vttp`, инструкция `instruction.md` (как подготовить рабочие `.vttp` и передать их помощнику) и готовый промпт `prompt.md`. Эти файлы не являются системными шаблонами: приложение их не применяет, в коде приложения и плагина обращений к ним не найдено; они предназначены для чтения человеком и копирования в диалог с ИИ. Пользовательское описание формата — в [RU-User-JSON](RU-User-JSON).

## Полезные ссылки

- [ClassLoader.getResourceAsStream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ClassLoader.html#getResourceAsStream%28java.lang.String%29) — основной способ доступа к ресурсам во время работы.
- Эталонная работа с ресурсами — [SpeedometerIndicator](RU-SpeedometerIndicator) (SVG и привязки цветов).
