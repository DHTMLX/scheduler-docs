---
title: "Данные и управление состоянием"
description: "Как выбрать и реализовать поток данных, которым управляет Angular или Scheduler, в Angular Scheduler."
---

В этом разделе объясняется, как поддерживать согласованность данных Angular Scheduler с интерфейсом Angular, хранилищами RxJS и поведением бэкенда.

## Начните здесь {#start-here}

Сначала прочитайте [Привязка данных и основы управления состоянием](integrations/angular/state/state-management-basics.md).

В этой статье объясняется:

- состояние или хранилище Angular как источник истины,
- Scheduler как источник истины,
- контракты callback-функций `data.save` и `data.batchSave`.

## Выбор модели владения данными {#pick-your-data-ownership-model}

Используйте **состояние или хранилище Angular как источник истины**, когда:

- окружающий интерфейс Angular всегда должен отражать состояние Scheduler,
- вы используете сервис или хранилище RxJS либо централизованный уровень состояния,
- предсказуемые однонаправленные обновления важнее чистой пропускной способности редактирования.

Используйте **Scheduler как источник истины**, когда:

- страница ориентирована на Scheduler,
- объем обновлений большой,
- вы хотите уменьшить количество обновлений хранилища приложения при частых изменениях на стороне Scheduler.

## Руководство по RxJS {#rxjs-tutorial}

Используйте [Использование Angular Scheduler с RxJS](integrations/angular/state/rxjs.md) для практической реализации на основе хранилища, построенной вокруг `BehaviorSubject`, `AsyncPipe`, отмены/повтора и `data.batchSave`.

## Минимальный стартовый шаблон {#minimal-starter-pattern}

~~~ts
readonly dataConfig: AngularSchedulerDataConfig = {
  batchSave: (changes) => this.schedulerState.applyBatch(changes),
};
~~~

Где `schedulerState` — это внедренный `schedulerStateService` (структуру сервиса см. в руководстве [RxJS](integrations/angular/state/rxjs.md)). Используйте этот шаблон, когда одно действие пользователя может создавать множество обновлений задач и связей.

## Замечание о производительности {#performance-note}

Для операций с несколькими обновлениями предпочтительнее `data.batchSave` вместо `data.save` для каждого изменения, чтобы обновления состояния Angular выполнялись сгруппированными пакетами.

Форма callback-функций и компромиссы описаны в разделе [Основы](integrations/angular/state/state-management-basics.md#callback-contracts).
