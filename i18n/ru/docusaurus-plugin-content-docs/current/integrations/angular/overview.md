---
title: Обзор Angular Scheduler
sidebar_label: Обзор
description: "Обзор архитектуры Angular Scheduler: возможности, поток данных, события, жизненный цикл и паттерны кастомизации."
---

# Обзор Angular Scheduler

Angular Scheduler — это официальная обертка DHTMLX Scheduler для Angular. Она предоставляет Scheduler как компонент Angular (`<dhx-scheduler>`) с типизированными входами и выходами и сохраняет доступ к нижележащему экземпляру Scheduler.

Если сначала нужна установка и настройка проекта, начните с [Быстрого старта с Angular Scheduler](integrations/angular/quick-start.md).


## Основные возможности {#core-capabilities}

Обертка подходит как для простых, так и для расширенных интеграций с Angular:

- Декларативная настройка с помощью `events`, `date`, `view`, `config`, `templates`, `plugins`, `theme` и `locale`.
- Управляемая синхронизация событий через `events`.
- Обработка изменений через `data.save` и `data.batchSave`.
- Подключение callback-функций через входные параметры `on<EventName>`.
- Сигнал жизненного цикла через `(ready)` с доступом к инициализированному экземпляру Scheduler.
- Хуки кастомизации на основе Angular: `customLightbox`, `eventBoxRenderer`, `modals` и `templateComponent(...)`.
- Дополнительная регистрация представлений через `views` для конфигураций Timeline, Units и Grid.

## Базовое использование обертки {#basic-wrapper-usage}

Используйте входные параметры для данных календаря, конфигурации и обработки событий.

~~~ts
import { Component } from "@angular/core";
import {
  DhxSchedulerComponent,
  type AngularSchedulerDataConfig,
  type Event,
  type SchedulerConfig,
} from "@dhx/angular-scheduler";

@Component({
  selector: "app-scheduler",
  standalone: true,
  imports: [DhxSchedulerComponent],
  template: `
    <dhx-scheduler
      [events]="events"
      [date]="date"
      [config]="config"
      [data]="data"
      view="week">
    </dhx-scheduler>
  `,
})
export class SchedulerComponent {
  date = new Date("2026-05-18T00:00:00");
  events: Event[] = [
    {
      id: 1,
      text: "Planning",
      start_date: new Date("2026-05-18T09:00:00"),
      end_date: new Date("2026-05-18T10:30:00"),
    },
  ];

  config: SchedulerConfig = {
    first_hour: 8,
    last_hour: 20,
    time_step: 30,
  };

  data: AngularSchedulerDataConfig = {
    save: (entity, action, item, id) => {
      console.log("[scheduler save]", entity, action, item, id);
    },
  };
}
~~~

Полный список входных параметров см. в [Справочнике по конфигурации](integrations/angular/configuration-props.md).

## Выбор модели владения данными {#choose-a-data-ownership-model}

Обертка поддерживает две основные модели владения данными.

- **Состояние или хранилище Angular как источник истины**: передавайте `events`, обрабатывайте правки через `data.save` или `data.batchSave` и обновляйте состояние Angular.
- **Scheduler как источник истины**: не передавайте `events`, загружайте данные через `data.load`, и пусть Scheduler и ваш бэкенд управляют жизненным циклом живых данных.

Когда данными управляет Angular, предпочтительнее использовать типизированное состояние `SerializedEvent[]`, чтобы остальная часть приложения могла реагировать на изменения Scheduler.

Полное руководство по владению данными см. в [Привязка данных и основы управления состоянием](integrations/angular/state/state-management-basics.md).

## Обработка событий {#handle-events}

Используйте входные параметры `on<EventName>` для callback-функций Scheduler и `(ready)` для однократной настройки после инициализации.

~~~html
<dhx-scheduler
  [events]="events"
  [onBeforeLightbox]="beforeLightbox"
  (ready)="onReady($event)">
</dhx-scheduler>
~~~

~~~ts
import type { SchedulerStatic } from "@dhtmlx/trial-angular-scheduler";

beforeLightbox = (eventId: string | number) => {
  console.log("before lightbox", eventId);
  return true;
};

onReady(event: { instance: SchedulerStatic }): void {
  console.log("ready", event.instance);
}
~~~

Используйте входные параметры событий для поведения при взаимодействии. Для логики, которой требуется инициализированный экземпляр, используйте `(ready)`.

## Доступ через ViewChild и границы императивного подхода {#viewchild-access-and-imperative-boundaries}

Если входных параметров недостаточно, получите доступ к экземпляру обертки через `@ViewChild`, а затем используйте `.instance`.

~~~ts
import { Component, ViewChild } from "@angular/core";
import { DhxSchedulerComponent } from "@dhx/angular-scheduler";

export class DirectApiDemoComponent {
  @ViewChild(DhxSchedulerComponent) schedulerComponent?: DhxSchedulerComponent;

  showAlert(): void {
    this.schedulerComponent?.instance?.alert({
      title:"Alert",
      type:"alert-error",
      text:"You can't do this"
    });
  }
}
~~~

Если вы изменяете данные событий через `instance`, поддерживайте состояние Angular в синхронизированном виде. Иначе следующее обновление управляемого `events` может перезаписать эти изменения.

## Расширенные точки расширения {#advanced-extension-points}

### Пользовательский компонент lightbox {#custom-lightbox-component}

Используйте `customLightbox`, чтобы заменить встроенный lightbox событий компонентом Angular.

~~~html
<dhx-scheduler [events]="events" [customLightbox]="CustomLightboxComponent"></dhx-scheduler>
~~~

Ваш пользовательский компонент должен принимать входные параметры `data`, `onSave`, `onCancel` и `onDelete`.

### Пользовательская отрисовка блоков событий {#custom-event-box-rendering}

Отрисовывайте блоки событий Scheduler самостоятельно с помощью `eventBoxRenderer`:

~~~ts
eventBoxRenderer = ({ event }) => `#${event.id}: ${event.text}`;
~~~

### Пользовательский поток подтверждения удаления и повторения {#custom-delete-and-recurrence-confirmation-flow}

Переопределите подтверждения с помощью `modals`:

~~~ts
modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete ${event.text}?`)) callback();
  },
};
~~~

### Фильтрация {#filtering}

Используйте входной параметр `filter`, чтобы указать, какие события следует отображать:

~~~ts
...
query = "";
get eventFilter() {
  const value = this.query.trim().toLowerCase();
  return (event: Event) => !value || String(event.text || "").toLowerCase().includes(value);
}
~~~

~~~html
  <dhx-scheduler
    [events]="events"
    [filter]="eventFilter"
    [views]="views"
  ></dhx-scheduler>
~~~


### Дополнительные представления Scheduler {#extra-scheduler-views}

Используйте `views` для настройки представлений [Timeline](views/timeline.md), [Units](views/units.md) или [Grid](views/grid.md) и при необходимости включите нужные плагины через `plugins`.

## Связанные статьи {#related-articles}

- [Справочник по конфигурации](integrations/angular/configuration-props.md)
- [Привязка данных и основы управления состоянием](integrations/angular/state/state-management-basics.md)
- [Использование Angular Scheduler с RxJS](integrations/angular/state/rxjs.md)
- [dhtmlxScheduler с Angular](integrations/angular/js-scheduler-angular.md)
