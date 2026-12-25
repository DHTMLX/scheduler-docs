---
title: "Angular Scheduler"
sidebar_label: Angular Scheduler
description: "Установка, настройка и использование DHTMLX Scheduler в Angular с помощью официальной обертки."
image: /img/frameworks/angular.png
---

Angular Scheduler — это официальная обертка DHTMLX Scheduler для Angular. Она предоставляет API в виде автономного компонента Angular и сохраняет доступ ко всему ядру Scheduler.

## Что дает обертка {#what-you-get-with-the-wrapper}

- Декларативные входные параметры для `events`, `date`, `view`, `config`, `templates`, `plugins`, `theme`, `locale`, `markers`, `views`, `xy` и `filter`.
- Управляемая синхронизация событий через входной параметр `events`.
- Необязательная загрузка данных, которой управляет Scheduler, через `data.load`.
- Обработка изменений через `data.save` и `data.batchSave`.
- Подключение обработчиков событий Scheduler через входные параметры `on<EventName>`.
- Доступ к жизненному циклу Angular через `(ready)` и доступ к экземпляру компонента через `@ViewChild`.
- Отрисовка компонентов Angular в шаблонах и блоках событий через `templateComponent(...)`.
- Хуки пользовательского lightbox и модальных окон Angular для редактирования событий и подтверждений.

~~~ts
import { Component } from "@angular/core";
import { DhxSchedulerComponent, type Event } from "@dhx/angular-scheduler";

@Component({
  selector: "app-root",
  standalone: true,
  imports: [DhxSchedulerComponent],
  template: `
    <div style="height: 600px;">
      <dhx-scheduler [events]="events" view="week"></dhx-scheduler>
    </div>
  `,
})
export class AppComponent {
  events: Event[] = [
    {
      id: 1,
      text: "Planning",
      start_date: new Date("2026-05-18T09:00:00"),
      end_date: new Date("2026-05-18T10:30:00"),
    },
  ];
}
~~~

Если сначала нужно ознакомиться с архитектурой и возможностями, прочитайте [Обзор Angular Scheduler](integrations/angular/overview.md).

## Рекомендуемый путь изучения {#recommended-learning-path}

Если вы впервые работаете с оберткой, следуйте этому порядку:

1. [Установка](integrations/angular/installation.md) — выбор канала пакета и импорты.
2. [Быстрый старт](integrations/angular/quick-start.md) — отрисовка первого Scheduler.
3. [Справочник по конфигурации](integrations/angular/configuration-props.md) — входные параметры, события, шаблоны и подробности callback-функций для данных.
4. [Привязка данных и основы управления состоянием](integrations/angular/state/state-management-basics.md) — выбор модели владения данными.
5. [Руководство по интеграции с RxJS](integrations/angular/state/rxjs.md) — реализация паттерна на основе хранилища с `BehaviorSubject` и `AsyncPipe`.

## Обертка и низкоуровневая интеграция JS {#wrapper-vs-low-level-js-integration}

Выбор способа интеграции зависит от того, сколько логики жизненного цикла Angular и синхронизации вы хотите вести самостоятельно.

- Используйте **официальную обертку** (`@dhtmlx/trial-angular-scheduler` или `@dhx/angular-scheduler`) для входных параметров Angular, интеграции с жизненным циклом и синхронизации, которой управляет обертка.
- Используйте **низкоуровневую интеграцию JS** только тогда, когда нужен прямой контроль над жизненным циклом экземпляра, разметкой и ручной оркестрацией API.

Для низкоуровневого пути используйте [dhtmlxScheduler с Angular](integrations/angular/js-scheduler-angular.md).

## Точка входа для данных и управления состоянием {#data-and-state-management-entry-point}

Начните с раздела о состоянии, если вы уже знаете, что вам нужна синхронизация с хранилищем или бэкендом:

- [Данные и управление состоянием](integrations/angular/state.md)
- [Привязка данных и основы управления состоянием](integrations/angular/state/state-management-basics.md)
- [Использование Angular Scheduler с RxJS](integrations/angular/state/rxjs.md)

## Примеры и ресурсы для оценки {#examples-and-evaluation-resources}

Просмотрите публичные примеры Angular Scheduler, в которых представлены готовые демо обертки:

- [Живое демо](https://dhtmlx.github.io/angular-scheduler-examples/)
- [Репозиторий на GitHub](https://github.com/DHTMLX/angular-scheduler-examples)

Если вы оцениваете Angular Scheduler, на странице оценки доступна техническая поддержка на период оценки. См. [Установка](integrations/angular/installation.md).
