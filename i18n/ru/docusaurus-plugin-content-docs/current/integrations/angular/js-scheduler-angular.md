---
title: "dhtmlxScheduler с Angular"
sidebar_label: Низкоуровневая интеграция
description: "Пошаговое руководство по использованию JS-версии DHTMLX Scheduler в Angular без официальной обертки Angular."
---

# dhtmlxScheduler с Angular

:::note
В этом руководстве показано, как использовать JS-версию DHTMLX Scheduler напрямую в приложении Angular без официальной обертки.

Если вам нужны входы и выходы Angular, синхронизация, которой управляет обертка, и поддержка компонентов шаблонов Angular, используйте [Angular Scheduler](integrations/angular.md).
:::

Вам должны быть знакомы основные понятия Angular (компоненты, хуки жизненного цикла, сервисы). Если нет, начните с [документации по Angular](https://angular.dev/overview).

DHTMLX Scheduler совместим с Angular. Связанный демонстрационный репозиторий доступен на GitHub: [Демо DHTMLX Scheduler с Angular](https://github.com/DHTMLX/angular-scheduler-demo).

## Создание проекта {#creating-a-project}

Перед началом установите [Node.js](https://nodejs.org/en/) и [Angular CLI](https://angular.dev/tools/cli).

~~~bash
ng new my-angular-scheduler-app --standalone --routing=false --style=css
cd my-angular-scheduler-app
~~~

Запустите приложение один раз, чтобы убедиться, что проект работает:

- npm: `npm start`
- yarn: `yarn start`
- или CLI: `ng serve`

Приложение должно быть доступно по адресу `http://localhost:4200`.

![Scheduler с Angular](/img/scheduler_angular_front.png)

## Создание Scheduler {#creating-scheduler}

Теперь нужно получить код DHTMLX Scheduler. Сначала остановите приложение, нажав **Ctrl+C** в командной строке.
Затем можно переходить к установке пакета Scheduler.

## Шаг 1. Установка пакета {#step-1-package-installation}

Профессиональные версии библиотеки доступны для установки через **npm/yarn** из нашего закрытого репозитория. Чтобы получить доступ к нему, следуйте
[этой инструкции](guides/installation.md#npm---evaluation-and-pro-versions).

После получения ознакомительной версии Scheduler установите ее следующими командами:

- для npm:

~~~
npm install @dhx/trial-scheduler
~~~

- для yarn:

~~~
yarn add @dhx/trial-scheduler
~~~

Кроме того, поскольку zip-пакет библиотеки структурирован как модуль **npm**, его можно [установить из локальной папки](guides/installation.md#installing-the-package-from-a-local-folder).

## Шаг 2. Создание компонента {#step-2-component-creation}

Теперь создадим компонент для добавления Scheduler в приложение. Создайте папку ***scheduler*** в каталоге ***src/app/***,
добавьте в нее новые файлы и назовите их ***scheduler.component.ts***, ***scheduler.component.css*** и ***scheduler.component.html***.

Только что созданный файл ***scheduler.component.html*** в папке ***scheduler*** будет содержать шаблон для планировщика. Добавьте в него следующие
строки кода:


~~~html title="scheduler/scheduler.component.html"
<div #scheduler_here style="width: 100%; height:100vh"></div>
~~~

Стили Scheduler объявим в отдельном файле ***scheduler.component.css***. Стили по умолчанию могут выглядеть так:


~~~css title="scheduler/scheduler.component.css"
@import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
:host {
   display: block;
   position: relative;
   height: 100%;
   width: 100%;
}
~~~

Чтобы контейнер Scheduler занимал все пространство body, добавьте следующие стили в файл ***styles.css***, расположенный в папке ***src***:


~~~css title="src/styles.css"
html,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

### Импорт исходных файлов {#importing-source-files}

Откройте файлы ***scheduler.component.ts*** и ***scheduler.component.css*** и импортируйте исходные файлы Scheduler. Обратите внимание:

- если вы установили пакет Scheduler из локальной папки, пути импорта будут выглядеть так:


~~~js title="scheduler.component.ts"
import { Scheduler, SchedulerStatic } from 'dhtmlx-scheduler';
~~~


~~~js title="scheduler.component.css"
@import "@dhtmlx-scheduler/codebase/dhtmlxscheduler.css";
~~~

- если вы выбрали пробную версию, пути импорта должны быть такими:


~~~js title="scheduler.component.ts"
import { Scheduler, SchedulerStatic } from '@dhx/trial-scheduler';
~~~

~~~js title="scheduler.component.css"
@import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
~~~

В этом руководстве мы будем использовать **пробную** версию Scheduler.

### Настройка контейнера и добавление Scheduler {#setting-the-container-and-adding-scheduler}

Чтобы отобразить Scheduler на странице, нужно задать контейнер, внутри которого будет отрисован компонент. Используйте код ниже:


~~~js title="scheduler.component.ts"
import { Scheduler, SchedulerStatic } from "@dhx/trial-scheduler";
import { Component, ElementRef, OnInit, OnDestroy, 
    ViewChild, ViewEncapsulation } from "@angular/core";

@Component({
  encapsulation: ViewEncapsulation.None,
  selector: "scheduler",
  styleUrls: ["./scheduler.component.css"],
  templateUrl: 'scheduler.component.html'
})

export class SchedulerComponent implements OnInit, OnDestroy {
  @ViewChild("scheduler_here", { static: true }) schedulerContainer!: ElementRef;
  private _scheduler?: SchedulerStatic;

  ngOnInit() {
    let scheduler = Scheduler.getSchedulerInstance();
    scheduler.init(
      this.schedulerContainer.nativeElement,
      new Date(2027, 9, 7),
      "week", 
    );
    this._scheduler = scheduler;
  }

  ngOnDestroy() {
    if (this._scheduler) this._scheduler.destructor();
  }
}
~~~

В приведенном выше коде мы использовали метод Angular **ngOnInit()**, а также определили метод **ngOnDestroy()**, который
содержит вызов [**scheduler.destructor()**](api/method/destructor.md) для очистки компонента, когда он больше не нужен.

## Шаг 3. Добавление Scheduler в приложение {#step-3-adding-scheduler-into-the-app}

Теперь добавим компонент в наше приложение. Откройте ***src/app/app.ts*** и вместо содержимого по умолчанию используйте компонент Scheduler, вставив
код ниже:


~~~js  title="src/app/app.ts"
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<scheduler></scheduler>`,
})
export class App {}
~~~

После этого запустите приложение командой:

```bash
ng serve
```

На странице должен появиться пустой Scheduler. 

![Добавление Scheduler в приложение](/img/scheduler_angular_init.png)

## Шаг 4. Предоставление данных {#step-4-providing-data}

Создайте `src/app/demo-data.ts` с небольшим набором данных:

```
export function getData() {
  return [
    {
      id: 1,
      start_date: new Date('2027-10-06T02:00:00Z'),
      end_date: new Date('2027-10-06T10:20:00Z'),
      text: 'Product Strategy Hike',
    },
    {
      id: 2,
      start_date: new Date('2027-10-07T12:00:00Z'),
      end_date: new Date('2027-10-07T16:00:00Z'),
      text: 'Agile Meditation and Release',
    },
    {
      id: 3,
      start_date: new Date('2027-10-07T06:00:00Z'),
      end_date: new Date('2027-10-07T11:00:00Z'),
      text: 'Tranquil Tea Time',
    },
  ];
}
```
Теперь импортируйте данные и разберите их в компоненте `Scheduler`:

~~~ts title="src/app/scheduler/scheduler.component.ts"
import { getData } from '../demo-data';

...
let scheduler = Scheduler.getSchedulerInstance();
scheduler.init(
  this.schedulerContainer.nativeElement,
  new Date(2027, 9, 7),
  "week", 
);
scheduler.parse(getData());
this._scheduler = scheduler;

~~~

Теперь, если вы снова откроете страницу приложения, должен отобразиться Scheduler с событиями.

![Scheduler с событиями Angular](/img/scheduler_angular_events.png)

## Шаг 5. Сохранение данных {#step-5-saving-data}

Чтобы перехватывать изменения, сделанные в Scheduler, можно использовать обработчик [dataProcessor](https://docs.dhtmlx.com/dataprocessor__index.html),
который позволяет «обмениваться данными» с серверной частью. Обработчик можно объявить как функцию или как объект маршрутизатора.
dhtmlxScheduler принимает ответ-Promise от обработчика, поэтому Scheduler корректно обработает завершение действия. 

Вы можете создать **DataProcessor** через API-метод **createDataProcessor()** и перехватывать изменения, например, так:

~~~
scheduler.createDataProcessor(function(entity, action, data, id) {​
    scheduler.message(`${​entity} ${​action}`);
});
~~~

Если ваш сервис меняет id события после создания новой записи (что обычно и происходит), убедитесь, что ваш Promise возвращает объект с
**(id: databaseId)** или **(tid: databaseId)** в качестве результата, чтобы Scheduler мог применить новый id из базы данных к записи.
Подробнее о серверной части: [читайте здесь](guides/server-integration.md).

Angular Scheduler готов. Вы можете [ознакомиться с полным демо на GitHub](https://github.com/DHTMLX/angular-scheduler-demo).

## Атаки XSS, CSRF и SQL-инъекций {#xss-csrf-and-sql-injection-attacks}

Обратите внимание, что Scheduler не предоставляет средств защиты приложения от различных угроз, таких как SQL-инъекции,
атаки XSS и CSRF. Ответственность за безопасность приложения лежит на разработчиках, реализующих серверную часть.

Ознакомьтесь со статьей [Безопасность приложения](guides/app-security.md), чтобы узнать о наиболее уязвимых местах компонента и мерах, которые можно принять для повышения безопасности вашего приложения.
