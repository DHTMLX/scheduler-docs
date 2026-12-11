---
title: "dhtmlxScheduler с Vue.js"
sidebar_label: "Низкоуровневая интеграция"
description: "Пошаговое руководство по использованию JS DHTMLX Scheduler в приложении Vue без официальной обёртки Vue."
---

# dhtmlxScheduler с Vue.js

:::note
Это руководство показывает, как использовать пакет JS DHTMLX Scheduler напрямую в приложении Vue без официальной обёртки.

Если вам нужны пропсы и события Vue, синхронизация под управлением обёртки и композаблы обёртки, используйте вместо этого [Vue Scheduler](integrations/vue.md).
:::

Эта страница посвящена низкоуровневой интеграции. Вы сами инициализируете экземпляр Scheduler и управляете им.

## Предварительные требования

- Установленный Node.js
- Базовые знания Vue 3 (компоненты, refs, хуки жизненного цикла)
- Проект на Vue 3 (в этом руководстве показано, как его создать с помощью Vite)

## Создание проекта Vue

Создайте приложение Vue 3 с помощью Vite:

~~~bash
npm create vue@latest scheduler-vue-app
cd scheduler-vue-app
~~~

Установите зависимости и один раз запустите сервер разработки, чтобы убедиться, что проект работает:

- npm:

~~~bash
npm install
npm run dev
~~~

- yarn:

~~~bash
yarn install
yarn dev
~~~

Теперь ваш проект на Vue должен работать по адресу **http://localhost:5173**.

![Запущенное приложение Scheduler на Vue.js](/img/scheduler_vue_app_run.png)

## Создание Scheduler

Теперь нужно получить код DHTMLX Scheduler. Сначала остановите приложение, нажав **Ctrl+C** в командной строке. Затем можно переходить к установке пакета Scheduler.

## Шаг 1. Установка пакета

Версии PRO библиотеки доступны для установки через **npm/yarn** из нашего приватного репозитория. Чтобы получить доступ, следуйте [этой инструкции](guides/installation.md#npm---evaluation-and-pro-versions).

После получения Evaluation-версии Scheduler установите её с помощью команд:

- для npm:

~~~
npm install @dhx/trial-scheduler
~~~

- для yarn:

~~~
yarn add @dhx/trial-scheduler
~~~

Также, поскольку zip-пакет библиотеки оформлен как модуль **npm**, его можно [установить из локальной папки](guides/installation.md#installing-the-package-from-a-local-folder).

## Шаг 2. Создание компонента

Теперь создайте компонент Vue, чтобы добавить Scheduler в приложение. Создайте новый файл в директории ***src/components/*** и назовите его ***Scheduler.vue***.

### Импорт исходных файлов

Откройте созданный файл ***Scheduler.vue*** и импортируйте исходные файлы Scheduler. Обратите внимание:

- если вы установили пакет Scheduler из локальной папки, пути импорта будут выглядеть так:

~~~js title="Scheduler.vue"
import { Scheduler } from "dhtmlx-scheduler";
…
<style>
  @import "@dhtmlx-scheduler/codebase/dhtmlxscheduler.css";
</style>
~~~

- если вы решили установить trial-версию, пути импорта должны быть такими:

~~~js title="Scheduler.vue"
import { Scheduler } from "@dhx/trial-scheduler";
…
<style>
  @import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
</style>
~~~

В этом руководстве используется **trial**-версия Scheduler.

### Задание контейнера и добавление Scheduler

Чтобы отобразить Scheduler на странице, нужно задать контейнер, в котором будет отрисован компонент. Пример кода:

~~~html  title="Scheduler.vue"
<script>
import { Scheduler } from "@dhx/trial-scheduler";
import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";

export default {
  mounted() {
    let scheduler = Scheduler.getSchedulerInstance();
    let date = scheduler.init(this.$refs.cont, new Date(2026, 9, 6), "week");
    this.scheduler = scheduler;
  },
  unmounted() {
    this.scheduler.destructor();
    this.$refs.cont.innerHTML = "";
  },
};
</script>

<template>
  <div ref="cont" style="width: 100%; height: 100vh"></div>
</template>
~~~

Чтобы контейнер Scheduler занимал всё пространство body, удалите стандартные стили из файла ***main.css*** в папке ***src/assets*** и добавьте следующие:

~~~css  title="src/assets/main.css"
#app {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

## Шаг 3. Добавление Scheduler в приложение

Теперь добавьте компонент в приложение. Откройте ***src/App.vue*** и вместо содержимого по умолчанию вставьте код ниже:

~~~html  title="src/App.vue"
<script>
import Scheduler from "./components/Scheduler.vue";

export default {
  components: { Scheduler },
};
</script>

<template>
  <Scheduler/>
</template>
~~~

После запуска приложения вы увидите пустой Scheduler на странице:

![Инициализация Scheduler во Vue](/img/scheduler_init.png)

## Шаг 4. Передача данных

Чтобы добавить данные в Scheduler, нужно предоставить набор данных. Создайте файл ***data.js*** в директории ***src/*** и добавьте в него данные:

~~~js title="src/data.js"
export function getData() {
    const data = [
        {
            start_date: "2026-06-10 6:00",
            end_date: "2026-06-10 8:00",
            text: "Event 1",
            id: 1,
        },
        {
            start_date: "2026-06-13 10:00",
            end_date: "2026-06-13 18:00",
            text: "Event 2",
            id: 2,
        },
    ];
    return data;
}
~~~

[Передайте props (наши данные)](https://vuejs.org/guide/components/props.html) в компонент Scheduler в ***App.vue***:

~~~html title="App.vue"
<script>
import Scheduler from "./components/Scheduler.vue";
import { getData } from "./data";

export default {
  components: { Scheduler },
  data() {
    return {
      events: getData(),
    };
  },
};
</script>

<template>
  <Scheduler :events="events" />
</template>
~~~

Затем используйте props в методе **scheduler.parse()** в компоненте Scheduler:

~~~html title="Scheduler.vue"
<script>
import { Scheduler } from "@dhx/trial-scheduler";
import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";

export default {
  props: ["events"],
  mounted() {
    let scheduler = Scheduler.getSchedulerInstance();
    let date = scheduler.init(this.$refs.cont, new Date(2026, 5, 10), "week");
    scheduler.parse(this.events);

    this.scheduler = scheduler;
  },
  unmounted() {
    this.scheduler.destructor();
    this.$refs.cont.innerHTML = "";
  },
};
</script>

<template>
  <div ref="cont" style="width: 100%; height: 100vh"></div>
</template>
~~~

Теперь, если вы перезагрузите страницу приложения, вы увидите Scheduler с событиями:

![События Scheduler во Vue](/img/scheduler_events.png)

## Шаг 5. Сохранение данных

Чтобы отслеживать изменения, внесённые в Scheduler, используйте обработчик [dataProcessor](https://docs.dhtmlx.com/dataprocessor__index.html), который позволяет взаимодействовать с серверной частью. Обработчик может быть объявлен как функция или как объект-роутер. dhtmlxScheduler принимает ответ обработчика в виде Promise, поэтому Scheduler корректно обрабатывает завершение действия.

Создайте **DataProcessor** с помощью API-метода **createDataProcessor()** и отслеживайте изменения так:

~~~
scheduler.createDataProcessor(function(entity, action, data, id) {​
    scheduler.message(`${​entity} ${​action}`);
});
~~~

Если ваш сервис меняет id события после создания новой записи (что обычно и происходит), убедитесь, что ваш Promise возвращает объект с **(id: databaseId)** или **(tid: databaseId)**. Тогда Scheduler сможет применить новый id из базы данных к записи. Подробнее о серверной стороне см. в [интеграции с сервером](guides/server-integration.md).

Vue Scheduler готов. Вы можете [ознакомиться с полной демонстрацией на GitHub](https://github.com/DHTMLX/vue-scheduler-demo).

## XSS, CSRF и SQL Injection атаки

Обратите внимание, что Scheduler не предоставляет средств защиты приложения от таких угроз, как SQL-инъекции, XSS и CSRF-атаки. Ответственность за безопасность приложения лежит на разработчиках, которые реализуют backend.

Ознакомьтесь со статьёй [Безопасность приложения](guides/app-security.md), чтобы узнать наиболее уязвимые места компонента и меры, которые помогут повысить безопасность вашего приложения.
