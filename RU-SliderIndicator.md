# SliderIndicator

[Вверх](RU-Code) | [Предыдущий](RU-ImageIndicator) | [Следующий](RU-SpeedometerIndicator) | [English](SliderIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SliderIndicator.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/SliderIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.IProject;
import com.velitask.sdk.ISource;
import com.velitask.sdk.ISourceList;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.SourceType;
import com.velitask.sdk.TickContext;
import com.velitask.sdk.properties.DoubleSpinnerProperty;
import com.velitask.sdk.properties.EnumArrayProperty;
import com.velitask.sdk.properties.IFrameValues;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.IntegerSpinnerProperty;
import com.velitask.sdk.properties.VideoSourceProperty;
import com.velitask.sdk.timemap.TimeMap;
import com.velitask.sdk.timemap.TimeMapBlock;
import java.util.ArrayList;
import java.util.List;
import org.json.JSONObject;

/* Слайдер - КОНТРОЛЛЕР показа слайдов: сам ничего не рисует. */
/* Строит расписание по видео и картинкам проекта и подменяет время вложенных индикаторов. */
public class SliderIndicator extends Indicator {

    /* Стабильное имя индикатора в сохранённых проектах; менять нельзя. */
    public static final String NAME = "slider";
    private static final String KEY = _KEY + "." + NAME;

    /* Скрытое свойство: нужно только для доступа к проекту (сканирование источников). */
    /* В интерфейсе не показывается, в JSON сохраняется пустым объектом. */
    private final VideoSourceProperty mProjectAccess = new VideoSourceProperty() {
        {
            setVisible(false);
        }

        @Override
        public String getName() {
            return "sliderProject";
        }

        @Override
        public void applyDefaultSource(ISourceList sourceList, long playerTime) {
        }

        @Override
        public JSONObject toJSON(boolean hasTemplate) {
            return new JSONObject();
        }

        @Override
        public void fromJSON(JSONObject json) {
        }
    };

    /* Длительность слайда в секундах (по умолчанию 15). В расписании переводится в мс и умножается на скорость плеера. */
    private final IntegerSpinnerProperty mSlideDuration
            = new IntegerSpinnerProperty(15, "slideDuration", localized(KEY + ".slideDuration.title"));

    /* Минимальная пауза между слайдами в секундах (по умолчанию 0). */
    /* Источник, стартовавший внутри слота или паузы предыдущего слайда, сдвигается на её конец и не теряется. */
    private final IntegerSpinnerProperty mPauseDuration
            = new IntegerSpinnerProperty(0, "pauseDuration", localized(KEY + ".pauseDuration.title"));

    /* Режим времени: скорость родителя (по умолчанию), стоп-кадр или реальная скорость. */
    private final EnumArrayProperty<SliderTimeMode> mTimeMode
            = new EnumArrayProperty<>(SliderTimeMode.class) {
        @Override
        public String getName() {
            return "timeMode";
        }

        @Override
        public String getTitle() {
            return SliderIndicator.this.localized(KEY + ".timeMode.title");
        }

        @Override
        protected String[] defineTitles() {
            SliderTimeMode[] vs = SliderTimeMode.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = switch (vs[i]) {
                    case FROZEN ->
                        SliderIndicator.this.localized(KEY + ".timeMode.frozen");
                    case REAL ->
                        SliderIndicator.this.localized(KEY + ".timeMode.real");
                    case PARENT ->
                        SliderIndicator.this.localized(KEY + ".timeMode.parent");
                };
            }
            return t;
        }
    };

    /* Длительность появления в секундах, шаг 0.1 (по умолчанию 1.0; 0 - без эффекта). */
    private final DoubleSpinnerProperty mAppearanceDuration = new DoubleSpinnerProperty(
            1.0, "appearanceDuration", localized(KEY + ".appearanceDuration.title"));

    /* Длительность ухода (затухания) в секундах, шаг 0.1 (по умолчанию 1.0; 0 - без эффекта). */
    private final DoubleSpinnerProperty mDisappearanceDuration = new DoubleSpinnerProperty(
            1.0, "disappearanceDuration", localized(KEY + ".disappearanceDuration.title"));

    /* Точка в базовых пикселях родителя для режимов "Из точки" и "В точку" (по умолчанию 960 x 540). */
    private final IntegerSpinnerProperty mPointX
            = new IntegerSpinnerProperty(960, "pointX", localized(KEY + ".pointX.title"));
    private final IntegerSpinnerProperty mPointY
            = new IntegerSpinnerProperty(540, "pointY", localized(KEY + ".pointY.title"));

    /* Способ появления слайда (по умолчанию - Нет). */
    private final EnumArrayProperty<SliderAppearanceIn> mAppearanceIn
            = new EnumArrayProperty<>(SliderAppearanceIn.class) {
        @Override
        public String getName() {
            return "appearanceIn";
        }

        @Override
        public String getTitle() {
            return SliderIndicator.this.localized(KEY + ".appearanceIn.title");
        }

        @Override
        protected String[] defineTitles() {
            SliderAppearanceIn[] vs = SliderAppearanceIn.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = SliderIndicator.this.localized(KEY + ".appearanceIn." + vs[i].name().toLowerCase());
            }
            return t;
        }
    };

    /* Способ ухода слайда (по умолчанию - Нет). */
    private final EnumArrayProperty<SliderAppearanceOut> mAppearanceOut
            = new EnumArrayProperty<>(SliderAppearanceOut.class) {
        @Override
        public String getName() {
            return "appearanceOut";
        }

        @Override
        public String getTitle() {
            return SliderIndicator.this.localized(KEY + ".appearanceOut.title");
        }

        @Override
        protected String[] defineTitles() {
            SliderAppearanceOut[] vs = SliderAppearanceOut.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = SliderIndicator.this.localized(KEY + ".appearanceOut." + vs[i].name().toLowerCase());
            }
            return t;
        }
    };

    /* Время для пустых отрезков: ни один источник под ним не найдётся, вложенные ничего не рисуют. */
    private static final long DEAD_TIME = Long.MIN_VALUE;
    /* Кэш расписания: перестраивается, когда меняется ключ (период, настройки, скорость, набор источников). */
    private String mMapKey;
    private SliderTimelineMap mMap;

    /* Кэш карты времени проекта и версия: версия растёт при каждой пересборке. */
    private SliderTimelineMap mTimeMapSource;
    private long mTimeMapPauseMs = -1L;
    private volatile TimeMap mTimeMap;
    private volatile long mTimeMapVersion;

    @Override
    public String getName() {
        return NAME;
    }

    @Override
    public String getTitle() {
        return localized(KEY + ".title");
    }

    @Override
    /* Порядок свойств определяет порядок в панели настроек. */
    public IProperty[] defineProperties() {
        return new IProperty[]{
            mProjectAccess, mSlideDuration, mPauseDuration, mTimeMode,
            mAppearanceIn, mAppearanceOut,
            mAppearanceDuration, mDisappearanceDuration,
            mPointX, mPointY
        };
    }

    @Override
    /* Слайдер может быть поставщиком карты времени проекта (растягивает паузы между слайдами). */
    public boolean providesTimeMap() {
        return true;
    }

    @Override
    public TimeMap getTimeMap() {
        return mTimeMap;
    }

    @Override
    public long getTimeMapVersion() {
        return mTimeMapVersion;
    }

    @Override
    /* Контекст кадра: находит отрезок под текущим временем и применяет эффект появления или ухода к самому слайдеру. */
    public IndicatorContext createContext(FrameContext frame) {
        IndicatorContext.Player p = frame.player;
        long t = p.time;
        double speed = p.speed > 0 ? p.speed : 1.0;

        SliderTimelineMap map = ensureMap(frame, speed);
        ensureTimeMap(frame, map);
        SliderSegment seg = findSegment(map, t, frame.previous);

        SliderContext ctx = new SliderContext(frame, map, seg);
        applyAppearance(ctx, seg, t, speed, frame);
        return ctx;
    }

    /* Отрезок прошлого кадра переиспользуется, пока время внутри него и расписание то же; иначе - бинарный поиск. */
    private SliderSegment findSegment(SliderTimelineMap map, long t, IndicatorContext prev) {
        if (prev instanceof SliderContext sc && sc.map == map && sc.segment != null
                && t >= sc.segment.start && t < sc.segment.end) {
            return sc.segment;
        }
        return map.find(t);
    }

    /* Время и скорость, которые получают вложенные индикаторы. Общая математика для рендера и для такта. */
    private IndicatorContext.Player childrenPlayerFor(IFrameValues frame, SliderSegment seg, double speed) {
        IndicatorContext.Player p = frame.player();
        long tPrime;
        if (seg == null || seg.kind == SliderSegmentKind.EMPTY) {
            /* Пусто или пауза: время недостижимо, вложенные ничего не рисуют. */
            tPrime = DEAD_TIME;
        } else {
            /* Время внутри источника, затем зажим по краям: до начала - первый кадр, после конца - последний. */
            long raw = seg.contentBase + (long) (seg.coef * (p.time - seg.anchor));
            long maxC = seg.contentBase + Math.max(0L, seg.sourceDuration - 1);
            tPrime = Math.min(Math.max(seg.contentBase, raw), maxC);
        }

        double childSpeed;
        if (seg == null || seg.kind == SliderSegmentKind.EMPTY) {
            childSpeed = speed;
        } else {
            /* Скорость вложенных зависит от режима времени. */
            childSpeed = switch (mTimeMode.get(frame)) {
                case FROZEN ->
                    0.0;
                case REAL ->
                    1.0;
                case PARENT ->
                    speed;
            };
        }
        return new IndicatorContext.Player(p.period, tPrime, p.outTime, p.isPreview, childSpeed, p.sourceId);
    }

    @Override
    /* Хуки такта: движок вызывает их вне рисования, чтобы разрешить время, видимость и громкость вложенных. */
    public IndicatorContext.Player resolveChildrenTick(TickContext tick) {
        double speed = tick.player.speed > 0 ? tick.player.speed : 1.0;
        SliderTimelineMap map = ensureMap(tick, speed);
        ensureTimeMap(tick, map);
        return childrenPlayerFor(tick, findSegment(map, tick.player.time, null), speed);
    }

    @Override
    /* Вложенные скрыты на пустых отрезках и вне расписания. */
    public boolean resolveChildrenHidden(TickContext tick) {
        double speed = tick.player.speed > 0 ? tick.player.speed : 1.0;
        SliderSegment seg = findSegment(ensureMap(tick, speed), tick.player.time, null);
        return seg == null || seg.kind == SliderSegmentKind.EMPTY;
    }

    @Override
    /* Громкость вложенных: 0 вне слайда и в режиме стоп-кадра; на краях слайда плавно меняется, */
    /* если выбран эффект появления или ухода. */
    public double resolveChildrenVolume(TickContext tick) {
        double speed = tick.player.speed > 0 ? tick.player.speed : 1.0;
        SliderSegment seg = findSegment(ensureMap(tick, speed), tick.player.time, null);
        if (seg == null || seg.kind != SliderSegmentKind.SOURCE
                || mTimeMode.get(tick) == SliderTimeMode.FROZEN) {
            return 0.0;
        }
        AppearanceWindow w = appearanceWindow(tick, seg, speed);
        long t = tick.player.time;
        if (w.tdIn() > 0 && t < seg.start + w.tdIn()
                && mAppearanceIn.get(tick) != SliderAppearanceIn.NONE) {
            return (t - seg.start) / w.tdIn();
        }
        if (w.tdOut() > 0 && t >= seg.end - w.tdOut()
                && mAppearanceOut.get(tick) != SliderAppearanceOut.NONE) {
            return (seg.end - t) / w.tdOut();
        }
        return 1.0;
    }

    /* Контекст слайдера несёт расписание и текущий отрезок для следующего кадра. */
    private static final class SliderContext extends IndicatorContext {

        private final SliderTimelineMap map;
        private final SliderSegment segment;

        SliderContext(FrameContext frame, SliderTimelineMap map, SliderSegment segment) {
            super(frame);
            this.map = map;
            this.segment = segment;
        }
    }

    /* Возвращает расписание, пересобирая его только при смене ключа. */
    /* synchronized: вызывается и из такта, и из цикла рисования. */
    private synchronized SliderTimelineMap ensureMap(IFrameValues frame, double speed) {
        IndicatorContext.Player p = frame.player();
        double coef = switch (mTimeMode.get(frame)) {
            case FROZEN ->
                0.0;
            case REAL ->
                1.0 / speed;
            case PARENT ->
                1.0;
        };
        /* Длительность слайда и пауза держатся в реальном времени, поэтому в времени трека умножаются на скорость плеера. */
        long windowMs = (long) (mSlideDuration.get(frame) * 1000.0 * speed);
        long minPauseMs = (long) (mPauseDuration.get(frame) * 1000.0 * speed);
        IProject project = mProjectAccess.getProject();
        String key = mapKey(project, p.period, windowMs, minPauseMs, mTimeMode.get(frame), speed);
        if (!key.equals(mMapKey)) {
            mMap = SliderTimelineMap.build(project, p.period.start, p.period.end,
                    windowMs, minPauseMs, coef);
            mMapKey = key;
        }
        return mMap;
    }

    /* Ключ расписания: период, длительности, режим, скорость и все видео и картинки проекта. */
    private static String mapKey(IProject project, IndicatorContext.Player.Period period,
            long windowMs, long minPauseMs, SliderTimeMode mode, double speed) {
        StringBuilder sb = new StringBuilder();
        sb.append(period.start).append(':').append(period.end).append('|')
                .append(windowMs).append('|').append(minPauseMs).append('|')
                .append(mode).append('|').append(speed).append('|');
        if (project != null && project.getRoot() != null) {
            ISourceList all = project.getRoot().getChildsRecurse();
            for (int i = 0; i < all.size(); i++) {
                ISource s = all.get(i);
                SourceType type = s.getType();
                if (type == SourceType.VIDEO || type == SourceType.IMAGE) {
                    sb.append(s.getId()).append(',').append(s.getStartTime()).append(',')
                            .append(s.getDuration()).append(',').append(type).append(';');
                }
            }
        }
        return sb.toString();
    }

    /* Карта времени проекта пересобирается при смене расписания или паузы. */
    private synchronized void ensureTimeMap(IFrameValues frame, SliderTimelineMap map) {
        IndicatorContext.Player p = frame.player();
        long pauseMs = (long) (mPauseDuration.get(frame) * 1000.0);
        if (map == mTimeMapSource && pauseMs == mTimeMapPauseMs) {
            return;
        }
        mTimeMap = buildTimeMap(map, p.period.start, p.period.end, pauseMs);
        mTimeMapSource = map;
        mTimeMapPauseMs = pauseMs;
        mTimeMapVersion++;
    }

    /* Блоки карты идут по отрезкам расписания с множителем 1; пауза между двумя слайдами растягивается до заданной. */
    private static TimeMap buildTimeMap(SliderTimelineMap map, long periodStart, long periodEnd, long pauseMs) {
        List<TimeMapBlock> blocks = new ArrayList<>();
        long out = 0L;
        for (int i = 0; i < map.size(); i++) {
            SliderSegment seg = map.get(i);
            long len = seg.end - seg.start;
            long outLen = isGapBetweenSlides(map, i) ? Math.max(len, pauseMs) : len;
            blocks.add(TimeMapBlock.linear(seg.start, seg.end, out, out + outLen));
            out += outLen;
        }
        if (blocks.isEmpty()) {
            blocks.add(TimeMapBlock.linear(periodStart, periodEnd, 0L, periodEnd - periodStart));
        }
        return TimeMap.build(blocks);
    }

    /* Пустой отрезок строго между двумя слайдами - это пауза. */
    private static boolean isGapBetweenSlides(SliderTimelineMap map, int index) {
        return map.get(index).kind == SliderSegmentKind.EMPTY
                && index > 0 && map.get(index - 1).kind == SliderSegmentKind.SOURCE
                && index + 1 < map.size() && map.get(index + 1).kind == SliderSegmentKind.SOURCE;
    }

    /* Длительности окон появления и ухода в мс времени трека. */
    private record AppearanceWindow(double tdIn, double tdOut) {
    }

    /* Если оба окна не помещаются в отрезок, они пропорционально сокращаются. */
    private AppearanceWindow appearanceWindow(IFrameValues frame, SliderSegment seg, double speed) {
        double tdIn = Math.max(0.0, mAppearanceDuration.get(frame)) * 1000.0 * speed;
        double tdOut = Math.max(0.0, mDisappearanceDuration.get(frame)) * 1000.0 * speed;
        double segLen = seg.end - seg.start;
        if (tdIn + tdOut > segLen) {
            double k = segLen / (tdIn + tdOut);
            tdIn *= k;
            tdOut *= k;
        }
        return new AppearanceWindow(tdIn, tdOut);
    }

    /* Эффект появления или ухода как преобразование самого слайдера (прозрачность, сдвиг, масштаб). */
    /* Работает только на отрезках с источником и если есть родитель. */
    private void applyAppearance(IndicatorContext ctx, SliderSegment seg, long t,
            double speed, FrameContext frame) {
        FrameContext.Parent parent = frame.parent;
        if (seg == null || seg.kind != SliderSegmentKind.SOURCE || parent == null) {
            return;
        }
        AppearanceWindow window = appearanceWindow(frame, seg, speed);
        double tdIn = window.tdIn();
        double tdOut = window.tdOut();
        if (tdIn <= 0 && tdOut <= 0) {
            return;
        }
        double w = parent.width;
        double h = parent.height;
        IndicatorContext.Transform tr = ctx.getTransform();

        if (tdIn > 0 && t < seg.start + tdIn) {
            /* Прогресс появления 0..1. */
            double inP = (t - seg.start) / tdIn;
            switch (mAppearanceIn.get(frame)) {
                case FADE ->
                    tr.setOpacity(inP);
                case FROM_LEFT ->
                    tr.setOffset(-w * (1 - inP), 0);
                case FROM_RIGHT ->
                    tr.setOffset(w * (1 - inP), 0);
                case FROM_TOP ->
                    tr.setOffset(0, -h * (1 - inP));
                case FROM_BOTTOM ->
                    tr.setOffset(0, h * (1 - inP));
                case FROM_POINT ->
                    applyPoint(tr, inP, ctx, frame);
                case NONE -> {
                }
            }
        } else if (tdOut > 0 && t >= seg.end - tdOut) {
            /* Прогресс ухода: 1 в начале окна, 0 в конце. */
            double outP = (seg.end - t) / tdOut;
            switch (mAppearanceOut.get(frame)) {
                case FADE ->
                    tr.setOpacity(outP);
                case TO_LEFT ->
                    tr.setOffset(-w * (1 - outP), 0);
                case TO_RIGHT ->
                    tr.setOffset(w * (1 - outP), 0);
                case TO_TOP ->
                    tr.setOffset(0, -h * (1 - outP));
                case TO_BOTTOM ->
                    tr.setOffset(0, h * (1 - outP));
                case TO_POINT ->
                    applyPoint(tr, outP, ctx, frame);
                case NONE -> {
                }
            }
        }
    }

    /* Появление и уход через точку: бокс стягивается в точку (pointX, pointY) при s -> 0 */
    /* и занимает своё место при s = 1. */
    private void applyPoint(IndicatorContext.Transform tr, double s,
            IndicatorContext ctx, FrameContext frame) {
        double sc = ctx.scale;
        double px = mPointX.get(frame) * sc;
        double py = mPointY.get(frame) * sc;
        double effW = ctx.width * s;
        double effH = ctx.height * s;
        double offX = (1 - s) * (px - effW / 2 - frame.selfX);
        double offY = (1 - s) * (py - effH / 2 - frame.selfY);
        tr.setScale(s);
        tr.setOffset(offX, offY);
    }

    @Override
    /* Контроллер ничего не рисует: изображение дают вложенные Видео и Картинка. */
    public void render(IndicatorContext indicatorContext) {
    }
}
```

## Назначение

`SliderIndicator` (`slider`, в интерфейсе «Слайдер») превращает набор видео и картинок проекта в слайд-шоу. Он **ничего не рисует сам**: на карточку слайда выводят вложенные индикаторы — Видео и Картинка, у которых включена настройка «Адаптивный источник» (см. [VideoIndicator](RU-VideoIndicator), [ImageIndicator](RU-ImageIndicator)). Слайдер:

- раскладывает источники проекта по времени и решает, какой слайд виден в данный момент;
- подменяет время и скорость вложенных индикаторов, чтобы адаптивный ребёнок находил нужный источник;
- скрывает вложенные индикаторы между слайдами и управляет их громкостью;
- применяет к слайду эффекты появления и ухода;
- по желанию поставляет проекту карту времени (растягивает паузы между слайдами).

Слайдер типонезависим: он оперирует только временем, поэтому ребёнок, которому на этом времени нечего показать, просто молчит.

## Как работает

### Данные

Слайдер читает не свои свойства-источники, а проект целиком: через скрытое свойство `sliderProject` (`VideoSourceProperty`) он получает `IProject` и берёт из дерева источников все `VIDEO` и `IMAGE`. Они превращаются в [SliderTimelineMap](RU-SliderTimelineMap) — массив отрезков [SliderSegment](RU-SliderSegment) типа `SOURCE` или `EMPTY` ([SliderSegmentKind](RU-SliderSegmentKind)).

Расписание кэшируется в `mMap`; ключ `mapKey(...)` включает границы периода, длительность слайда и паузу (уже умноженные на скорость), режим времени, скорость плеера и список (id, старт, длительность, тип) всех видео и картинок. Пока ключ тот же, `ensureMap(...)` возвращает кэш. Отрезок предыдущего кадра берётся из `frame.previous` (`SliderContext`), пока время остаётся внутри него.

Для вложенных индикаторов `childrenPlayerFor(...)` строит `IndicatorContext.Player`:

| Отрезок | Время вложенных | Скорость вложенных |
|---|---|---|
| `SOURCE` | `contentBase + coef * (t - anchor)`, зажато в `[contentBase, contentBase + sourceDuration - 1]` | `0` (стоп-кадр), `1` (реальная) или скорость плеера (родитель) |
| `EMPTY` или вне расписания | `Long.MIN_VALUE` | скорость плеера |

Скорость плеера, не большая нуля, заменяется на `1.0`.

### Настройки

| JSON-имя | Тип SDK | По умолчанию | Что делает |
|---|---|---|---|
| `sliderProject` | `VideoSourceProperty` (скрыто) | пустой объект | Доступ к проекту; не настраивается. |
| `slideDuration` | `IntegerSpinnerProperty` | `15` | Длительность слайда, с. Для видео окно показа не короче самого клипа; для картинки это ровно заданное значение. |
| `pauseDuration` | `IntegerSpinnerProperty` | `0` | Минимальная пауза между слайдами, с. |
| `timeMode` | `EnumArrayProperty<SliderTimeMode>` | `0` (`PARENT`) | [Режим времени](RU-SliderTimeMode). |
| `appearanceIn` | `EnumArrayProperty<SliderAppearanceIn>` | `0` (`NONE`) | [Способ появления](RU-SliderAppearanceIn). |
| `appearanceOut` | `EnumArrayProperty<SliderAppearanceOut>` | `0` (`NONE`) | [Способ ухода](RU-SliderAppearanceOut). |
| `appearanceDuration` | `DoubleSpinnerProperty` | `1.0` | Длительность появления, с (шаг `0.1`, минимум `0.0`). |
| `disappearanceDuration` | `DoubleSpinnerProperty` | `1.0` | Длительность ухода, с (шаг `0.1`, минимум `0.0`). |
| `pointX`, `pointY` | `IntegerSpinnerProperty` | `960`, `540` | Точка для «Из точки» и «В точку», в базовых пикселях родителя. |

Значения читаются через `get(frame)` из среза кадра. Подробный формат — на странице [SliderIndicator JSON](RU-SliderIndicator-JSON), пользовательское описание — [Слайдер](RU-User-SliderIndicator).

### Рисование

`render(...)` пуст. Вся работа происходит в `createContext(...)` и в хуках такта:

1. `createContext(frame)` находит отрезок под временем плеера и создаёт `SliderContext`.
2. `applyAppearance(...)` на отрезке `SOURCE` задаёт `Transform` самого слайдера. В начале отрезка (окно появления) работает `appearanceIn`, в конце (окно ухода) — `appearanceOut`; если окна не помещаются в отрезок, они сокращаются пропорционально. Сдвиги считаются от размера родителя, «из точки» и «в точку» — масштабом `s` вокруг точки (`pointX`, `pointY`, умноженных на масштаб макета).
3. `resolveChildrenTick(...)` отдаёт вложенным искажённое время и скорость, `resolveChildrenHidden(...)` скрывает их на `EMPTY`, `resolveChildrenVolume(...)` задаёт громкость: `0` вне слайда и в режиме «Стоп-кадр», линейный рост и спад на краях слайда при выбранных эффектах, иначе `1`.
4. Как поставщик карты времени (`providesTimeMap()`), слайдер строит `TimeMap` из тех же отрезков: множитель `1`, а пустой отрезок между двумя слайдами растягивается до значения «Минимальная пауза, с», если он короче. Версия карты (`getTimeMapVersion()`) растёт при каждой пересборке.

## Особенности и ограничения

- **Как работать с вложенными индикаторами.** Добавьте слайдер, затем поместите в него дочерние индикаторы «Видео» и/или «Картинка» и включите в них «Адаптивный источник». Видео и картинки лежат на шкале проекта в нужных местах: слайдер сам показывает ту, чьё время сейчас идёт. Вложенные индикаторы, которым не под чем рисовать, ничего не выводят.
- Расписание строится по **всем** видео и картинкам проекта, а не только по вложенным в слайдер.
- Окно и пауза умножаются на скорость плеера: на ускоренном воспроизведении слайд держится столько же секунд реального времени.
- Режимы «Из точки» и «В точку» сжимают слайдер до размера `0`; сдвиговые режимы используют ширину и высоту родителя (`frame.parent`), без родителя эффекты не применяются.
- Любой выбранный эффект, кроме «Нет», также меняет громкость вложенных на краях слайда.
- Для `slideDuration` и `pauseDuration` диапазон в коде не задан: отрицательные значения не отсекаются. У длительностей эффектов нижняя граница `0.0`, и при расчёте окон дополнительно применяется `Math.max(0.0, ...)`.
- Окна появления и ухода сокращаются даже если один из эффектов выбран как «Нет» (длительность по-прежнему учитывается при расчёте окон).
- Свойство `sliderProject` при сохранении пишет пустой объект и не восстанавливается из JSON.
