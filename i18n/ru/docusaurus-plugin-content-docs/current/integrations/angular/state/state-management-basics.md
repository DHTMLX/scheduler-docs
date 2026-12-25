---
title: Привязка данных и основы управления данными в Angular Scheduler
sidebar_label: Основы
description: "Выбор подходящей модели владения данными, реализация контрактов callback-функций и избежание проблем синхронизации в Angular Scheduler."
---

# Привязка данных и управление состоянием в Angular Scheduler

Angular Scheduler поддерживает две модели владения данными:

1. **Состояние Angular как источник истины** (рекомендуется для большинства приложений).
2. **Scheduler как источник истины** (ориентировано на производительность для специализированных страниц).

Выберите одну модель для каждой страницы или области функциональности и придерживайтесь ее.

## Состояние или хранилище Angular как источник истины {#angular-state-or-store-as-source-of-truth}

В этой модели:

- ваше состояние компонента или хранилище RxJS владеет `events`.
- обертка получает массивы через входные параметры.
- изменения диаграммы фиксируются через `data.save` или `data.batchSave`.
- callback-функции обновляют ваше состояние или хранилище, а новые массивы передаются обратно в `<dhx-scheduler>`.

### Лучше всего подходит для {#best-for}

- страниц Angular с панелями инструментов и формами, которые должны оставаться синхронизированными с диаграммой.
- команд, в кодовой базе которых уже используются сервисы и RxJS.
- предсказуемых переходов состояния и более простой отладки.

### Компромиссы {#tradeoffs}

- больше обновлений состояния приложения при тяжелых операциях Scheduler.
- более частая работа по синхронизации при массовом редактировании.

### Антипаттерны, которых следует избегать {#anti-patterns-to-avoid}

- изменение данных через `instance` при одновременной передаче устаревшего массива `events` из состояния Angular.
- игнорирование `data.save` / `data.batchSave` и ожидание, что правки Scheduler автоматически сохранятся в состоянии приложения.

### Полный пример потока (состояние компонента) {#full-flow-example-component-state}

~~~ts
import { Component } from "@angular/core";
import {
  DhxSchedulerComponent,
  type AngularSchedulerDataConfig,
  type Event,
} from "@dhtmlx/trial-angular-scheduler";

@Component({
  selector: "app-scheduler",
  standalone: true,
  imports: [DhxSchedulerComponent],
  template: `<dhx-scheduler [events]="events" [data]="dataConfig"></dhx-scheduler>`,
})
export class SchedulerComponent {
  events: Event[] = [
    {
      id: 1,
      text: "Planning",
      start_date: new Date("2026-05-18T09:00:00"),
      end_date: new Date("2026-05-18T10:30:00"),
    },
  ];

  dataConfig: AngularSchedulerDataConfig = {
    save: (entity, action, item, id) => {
      if (entity !== "event") return;

      if (action === "create") {
        this.events = [...this.events, item as Event];
        return;
      }

      if (action === "update") {
        this.events = this.events.map(event =>
          String(event.id) === String(id) ? { ...(item as Event) } : event
        );
        return;
      }

      if (action === "delete") {
        this.events = this.events.filter(event => String(event.id) !== String(id));
      }
    },
  };
}
~~~

## Scheduler как источник истины {#scheduler-as-source-of-truth}

В этой модели диаграмма и бэкенд владеют большей частью жизненного цикла данных во время выполнения.

### Лучше всего подходит для {#best-for-1}

- очень больших наборов данных.
- экранов, ориентированных на Scheduler.
- сложных или цепочечных правок, когда частые обновления хранилища приложения дороги.

### Компромиссы {#tradeoffs-1}

- менее непосредственная видимость живого состояния диаграммы в сервисах и компонентах Angular.
- дополнительная дисциплина при сочетании редких обновлений входных параметров с императивными операциями.

### Антипаттерны, которых следует избегать {#anti-patterns-to-avoid-1}

- частичное зеркалирование без четкого плана согласования.
- повторная подача устаревших снимков с сервера после того, как пользователи уже изменили данные в диаграмме.

### Пример транспорта на сервер {#server-transport-example}

~~~ts
dataConfig = {
  save: async (entity: string, action: string, item: any, id: string | number) => {
    if (entity !== "event") return;

    if (action === "create") {
      const response = await fetch("/api/events", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(item),
      });

      const created = await response.json();
      return { id: created.id };
    }

    if (action === "update") {
      await fetch(`/api/events/${id}`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(item),
      });
      return;
    }

    if (action === "delete") {
      await fetch(`/api/events/${id}`, { method: "DELETE" });
    }
  },
};
~~~

Если ваш бэкенд заменяет временные ID при создании, возвращайте `{ id: realId }`, чтобы Scheduler мог согласовать клиентские и серверные ID.

## Контракты callback-функций {#callback-contracts}

### `data.save` {#datasave}

`save` передается в `scheduler.createDataProcessor(save)` и получает полезные данные для каждого изменения.

Типичная форма функции:

~~~ts
(entity: string, action: string, data: any, id: string | number) => any
~~~

Для CRUD-операций с событиями Scheduler:

- `entity` — это `"event"`,
- `action` — это `"create" | "update" | "delete"`,
- `data` — созданное, обновленное или удаленное событие,
- `id` — id затронутого события.

### Пакетные обновления с `data.batchSave` {#bulk-updates-with-databatchsave}

`data.batchSave` полезен, когда за короткое время генерируется много изменений.

Используйте его, когда нужно:

- уменьшить количество запросов за счет отправки сгруппированных изменений.
- обрабатывать обновления в одном редьюсере или транзакции хранилища.

~~~ts
dataConfig = {
  batchSave: async changes => {
    await fetch("/api/events/batch", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(changes),
    });
  },
};
~~~

Используйте `save` для простой логики по каждому изменению, а `batchSave` — для сгруппированной синхронизации.

## Загрузка данных в состояние Angular {#loading-data-into-angular-state}

В модели, управляемой Angular, Scheduler получает данные из состояния Angular. Распространенные источники:

- локальные поля компонента,
- состояние сервиса,
- хранилище RxJS,
- вызовы API.

### Локальный источник состояния {#local-state-source}

~~~ts
events: Event[] = seedEvents;
date = new Date("2026-05-18T00:00:00");
view = "week";
~~~

~~~html
<dhx-scheduler [events]="events" [date]="date" [view]="view"></dhx-scheduler>
~~~

### Источник — хранилище RxJS {#rxjs-store-source}

Каждое хранилище следует одному и тому же потоку:

- observable читает состояние,
- `AsyncPipe` извлекает модель представления,
- входные параметры передают данные в Scheduler,
- `data.save` или `data.batchSave` вызывает методы хранилища.

~~~html
@if (vm$ | async; as vm) {
  <dhx-scheduler
    [events]="vm.events"
    [date]="vm.date"
    [view]="vm.view"
    [data]="dataConfig">
  </dhx-scheduler>
}
~~~

Полный пример см. в разделе [Использование Angular Scheduler с RxJS](integrations/angular/state/rxjs.md).

### Источник — загрузка из API {#api-loading-source}

~~~ts
async ngOnInit(): Promise<void> {
  const response = await fetch("/api/events");
  const payload = await response.json();
  this.events = payload.events || [];
}
~~~

Когда данными владеет Angular, предпочтительнее загружать данные в состояние Angular и передавать `events` в обертку.

## Scheduler как источник истины {#scheduler-as-source-of-truth-1}

В этом режиме Angular отрисовывает компонент, но не хранит каноническое состояние событий.

### Пример транспорта через URL {#url-transport-example}

~~~html
<dhx-scheduler
  [data]="{
    load: '/api/scheduler/load',
    save: '/api/scheduler/save'
  }">
</dhx-scheduler>
~~~

### Пример транспорта через callback {#callback-transport-example}

~~~ts
dataConfig = {
  load: async () => {
    const response = await fetch("/api/scheduler/load");
    return response.json();
  },
  save: async (entity, action, item, id) => {
    await fetch("/api/scheduler/save", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ entity, action, item, id }),
    });
  },
};
~~~

Используйте этот подход, когда Scheduler может оставаться основным хранилищем во время выполнения, а Angular не нужно отрисовывать каждое отдельное обновление.

## Что дальше {#whats-next}

- [Использование Angular Scheduler с RxJS](integrations/angular/state/rxjs.md)
- [Конфигурация Angular Scheduler](integrations/angular/configuration-props.md)
- [Интеграция с сервером](guides/server-integration.md)
