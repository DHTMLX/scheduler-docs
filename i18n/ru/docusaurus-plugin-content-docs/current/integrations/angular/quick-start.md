---
title: Быстрый старт с Angular Scheduler
sidebar_label: Быстрый старт
description: "Пошаговое руководство по отрисовке официальной обертки Angular Scheduler в автономном приложении Angular."
---

# Быстрый старт с Angular Scheduler

:::note
Это руководство описывает обертку Angular, входящую в издания **Commercial, Enterprise и Ultimate** DHTMLX Scheduler.
Если вы используете издание **Individual** или **GPL**, следуйте альтернативному руководству:
[Как начать работу с Angular](integrations/angular/js-scheduler-angular.md).
:::

Это руководство отрисовывает работающий Angular Scheduler в автономном приложении Angular. В нем создается Scheduler внутри отдельного компонента Angular и монтирует этот компонент в оболочку приложения.

Полный рабочий проект, который следует этому руководству, доступен [на GitHub](https://github.com/DHTMLX/angular-scheduler-quick-start).

## 1. Создание проекта Angular {#1-create-an-angular-project}

Создайте автономное приложение Angular (Angular CLI):

~~~bash
ng new angular-scheduler-quick-start --standalone --routing=false --style=css
cd angular-scheduler-quick-start
~~~

Если Angular CLI еще не установлен, сначала установите его (`npm install -g @angular/cli`).

## 2. Установка Angular Scheduler {#2-install-angular-scheduler}

Установите Angular Scheduler, как описано в [руководстве по установке](integrations/angular/installation.md).

В этом руководстве мы используем ознакомительный пакет:

~~~bash
npm install @dhtmlx/trial-angular-scheduler
~~~

или

~~~bash
yarn add @dhtmlx/trial-angular-scheduler
~~~

Если вы уже используете профессиональный пакет, замените `@dhtmlx/trial-angular-scheduler` на `@dhx/angular-scheduler` в командах и импортах.

## 3. Добавление глобальных стилей {#3-add-global-styles}

Откройте `src/styles.css` и добавьте стили Scheduler:

~~~css title="src/styles.css"
@import "@dhtmlx/trial-angular-scheduler/dist/angular-scheduler.css";

html,
body {
  height: 100%;
  margin: 0;
}

app-root {
  display: block;
  height: 100vh;
}
~~~

В этом быстром старте используется глобальный импорт CSS, поэтому в компоненте Scheduler `ViewEncapsulation.None` не нужен.

Если позже вы перенесете импорт CSS Scheduler или переопределения для внутренних классов Scheduler в таблицу стилей компонента, инкапсуляция стилей Angular по умолчанию может ограничить область действия этих селекторов. В этом случае задайте `encapsulation: ViewEncapsulation.None` для этого компонента или оставьте стили глобальными.

## 4. Добавление демонстрационных данных {#4-add-demo-data}

Создайте `src/app/demo-data.ts`:

~~~ts title="src/app/demo-data.ts"
import type { Event } from "@dhtmlx/trial-angular-scheduler";

export const mainDate = new Date("2026-08-15T00:00:00Z");

export const schedulerEvents: Event[] = [
  { id: 1, start_date: new Date("2026-08-10T02:00:00Z"), end_date: new Date("2026-08-10T10:20:00Z"), text: "Product Strategy Hike" },
  { id: 2, start_date: new Date("2026-08-10T12:00:00Z"), end_date: new Date("2026-08-10T16:00:00Z"), text: "Agile Meditation and Release" },
  { id: 3, start_date: new Date("2026-08-11T06:00:00Z"), end_date: new Date("2026-08-11T11:00:00Z"), text: "Tranquil Tea Time" },
  { id: 4, start_date: new Date("2026-08-11T11:30:00Z"), end_date: new Date("2026-08-11T19:00:00Z"), text: "Sprint Review and Retreat" },
  { id: 5, start_date: new Date("2026-08-12T01:00:00Z"), end_date: new Date("2026-08-12T03:00:00Z"), text: "Kayaking Workshop" },
  { id: 6, start_date: new Date("2026-08-12T06:00:00Z"), end_date: new Date("2026-08-12T08:00:00Z"), text: "Stakeholder Sunset Yoga Session" },
  { id: 7, start_date: new Date("2026-08-12T07:00:00Z"), end_date: new Date("2026-08-12T12:00:00Z"), text: "Roadmap Alignment Walk" },
  { id: 8, start_date: new Date("2026-08-12T13:00:00Z"), end_date: new Date("2026-08-12T18:00:00Z"), text: "Mindful Team Building" },
  { id: 9, start_date: new Date("2026-08-13T01:00:00Z"), end_date: new Date("2026-08-13T18:00:00Z"), text: "Cross-Functional Expedition" },
  { id: 10, start_date: new Date("2026-08-13T14:00:00Z"), end_date: new Date("2026-08-13T20:00:00Z"), text: "User Feedback Picnic" },
  { id: 11, start_date: new Date("2026-08-14T03:00:00Z"), end_date: new Date("2026-08-14T08:00:00Z"), text: "Demo and Showcase" },
  { id: 12, start_date: new Date("2026-08-14T11:00:00Z"), end_date: new Date("2026-08-14T17:00:00Z"), text: "Quality Assurance Spa Day" },
  { id: 13, start_date: new Date("2026-08-15T01:00:00Z"), end_date: new Date("2026-08-15T03:00:00Z"), text: "Motion Cycling Adventure" },
  { id: 14, start_date: new Date("2026-08-15T10:00:00Z"), end_date: new Date("2026-08-15T16:00:00Z"), text: "Competitor Analysis Beach Day" },
  { id: 15, start_date: new Date("2026-08-16T02:00:00Z"), end_date: new Date("2026-08-16T06:00:00Z"), text: "Creativity Painting Retreat" },
];
~~~

## 5. Создание компонента Scheduler {#5-create-a-scheduler-component}

Создайте `src/app/scheduler.component.ts`:

~~~ts title="src/app/scheduler.component.ts"
import { Component } from "@angular/core";
import {
  DhxSchedulerComponent,
  type AngularSchedulerDataConfig,
  type Event,
  type SchedulerConfig,
} from "@dhtmlx/trial-angular-scheduler";
import { mainDate, schedulerEvents } from "./demo-data";

@Component({
  selector: "app-scheduler",
  standalone: true,
  imports: [DhxSchedulerComponent],
  host: { style: "display:block;height:100%;" },
  template: `
    <dhx-scheduler
      [events]="events"
      [date]="date"
      [config]="config"
      [data]="dataConfig"
      view="week">
    </dhx-scheduler>
  `,
})
export class SchedulerComponent {
  events: Event[] = schedulerEvents;
  date = mainDate;

  config: SchedulerConfig = {
    first_hour: 6,
    last_hour: 22,
  };

  dataConfig: AngularSchedulerDataConfig = {
    save: (entity, action, data, id) => {
      console.log("[data.save]", entity, action, data, id);
    },
  };
}
~~~

## 6. Отрисовка Scheduler в оболочке приложения {#6-render-scheduler-in-the-app-shell}

Замените `src/app/app.ts`:

~~~ts title="src/app/app.ts"
import { Component } from "@angular/core";
import { SchedulerComponent } from "./scheduler.component";

@Component({
  selector: "app-root",
  standalone: true,
  imports: [SchedulerComponent],
  template: `<app-scheduler></app-scheduler>`,
})
export class App {}
~~~

Если ваш проект Angular использует `app.component.ts` вместо `app.ts`, примените тот же код компонента и сохраните имя класса, которое ожидает ваш `main.ts`.

## 7. Запуск приложения {#7-start-the-app}

~~~bash
ng serve
~~~

Откройте `http://localhost:4200`. Вы должны увидеть Scheduler, отрисованный в недельном представлении с демонстрационными событиями. Изменения будут записываться через `data.save`.

Если вы добавляете Scheduler в существующее приложение, сохраните текущую оболочку приложения и поместите `<app-scheduler>` на целевую страницу или в компонент маршрута. Убедитесь, что родительский макет задает высоту области Scheduler.

## Необязательно: минимальная локальная обработка сохранения {#optional-minimal-local-save-handling}

Следующим шагом замените журналирование синхронизацией с локальным массивом:

~~~ts title="src/app/scheduler.component.ts"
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
~~~

Для сгруппированных обновлений предпочтительнее использовать `data.batchSave` и обрабатывать все изменения в одной транзакции состояния.

## Демонстрационный репозиторий на GitHub {#github-demo-repository}

Полный рабочий проект, который следует этому руководству, [доступен на GitHub](https://github.com/DHTMLX/angular-scheduler-quick-start).

## Продолжить с {#continue-with}

- [Обзор Angular Scheduler](integrations/angular/overview.md)
- [Справочник по конфигурации](integrations/angular/configuration-props.md)
- [Привязка данных и основы управления состоянием](integrations/angular/state/state-management-basics.md)
