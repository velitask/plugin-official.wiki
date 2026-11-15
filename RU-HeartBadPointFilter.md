# HeartBadPointFilter

[Вверх](RU-Code) | [Предыдущий](RU-GeoBadPointFilter) | [Следующий](RU-SpeedBadPointFilter) | [English](HeartBadPointFilter)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [HeartBadPointFilter.java](https://github.com/velitask/plugin-official/blob/main/src/main/java/com/velitask/plugin/official/processing/filters/HeartBadPointFilter.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.official.processing.filters;

import com.velitask.sdk.data.HeartSensorAtom;

/* Плохие точки пульса. */
public final class HeartBadPointFilter extends BadPointFilter<HeartSensorAtom> {

    /* Стабильное имя шага в планах и настройках. */
    public static final String NAME = "heartBadPoint";

    public HeartBadPointFilter() {
        /* Версия шага 1; атом сенсора — HeartSensorAtom. */
        super(NAME, 1, HeartSensorAtom.class);
    }

    @Override
    /* Значение пульса, уд/мин. */
    protected double value(HeartSensorAtom atom) {
        return atom.hr;
    }
}
```

## Назначение

`HeartBadPointFilter` — фильтр «Плохие точки пульса» для сенсора `HeartSensorAtom`. Отбрасывает значения, которым нельзя верить: сразу после паузы, вне границ, со слишком быстрым скачком или одиночным всплеском. Весь алгоритм и десять параметров — в базовом классе [BadPointFilter](RU-BadPointFilter); класс лишь привязывает его к атому.

## Как работает

- **Имя и версия:** `heartBadPoint`, версия 1.
- **`value`** — поле `hr` атома без пересчёта (уд/мин). Параметры в единицах сенсора (`min`, `max`, `deviation`, `floor`) задаются в ударах в минуту; `maxRate` — в этих единицах в час.

**Где применяется.** Шаг зарегистрирован в `BuiltinScenarios`. В `FitImportPlan` это первый шаг сенсора пульса: `useRange = true`, `min = 1`, `max = 220` — значения вне 1–220 уд/мин отбрасываются. В других встроенных планах не используется.

## Особенности и ограничения

- По умолчанию все параметры выключены (0 или `false`), и фильтр ничего не удаляет; значения задают планы импорта, пользователь может изменить их в настройках шага.
- Флажок «Проверять границы» без заданных границ отбросит все значения, кроме нуля (`min = max = 0` по умолчанию).
- Остальные особенности (порядок проверок, сравнение с последней принятой точкой, медианное окно всплесков) — в [BadPointFilter](RU-BadPointFilter).
