---
title: Быстрый старт с Vue Scheduler
sidebar_label: Быстрый старт
description: "Пошаговое руководство по отрисовке официальной обёртки Vue Scheduler в приложении Vue 3 + Vite."
---

# Быстрый старт с Vue Scheduler

:::note
Это руководство описывает обёртку Vue, входящую в издания **Commercial, Enterprise и Ultimate** DHTMLX Scheduler.
Если вы используете издание **Individual** или **GPL**, следуйте альтернативному руководству:
[Как начать работу с Vue](integrations/vue/js-scheduler-vue.md).
:::

**Vue Scheduler** — официальная обёртка для **DHTMLX Scheduler**.
В этом руководстве показано, как создать небольшое приложение на Vue 3 + Vite и отрисовать базовый Scheduler с помощью пробного пакета.

Если вы новичок в Vue, начните с официальной [документации Vue](https://vuejs.org/guide/introduction.html). 

Посмотрите [готовый рабочий проект, который следует этому руководству, на GitHub](https://github.com/DHTMLX/vue-scheduler-quick-start).

## Предварительные требования {#prerequisites}

- Установленный Node.js
- npm или Yarn
- Проект на Vue 3 (на этой странице показано, как его создать с помощью Vite)
- Доступ к пакету Vue Scheduler (оценочный или профессиональный)

## 1. Создание проекта Vue 3 {#1-create-a-vue-3-project}

Создайте проект с помощью официального инструмента для скаффолдинга Vue:

~~~bash
npm create vite@latest vue-scheduler-quick-start -- --template vue-ts
cd vue-scheduler-quick-start
npm install
~~~

Если вы предпочитаете Yarn, замените шаг установки на `yarn`.

## 2. Установка Vue Scheduler {#2-install-vue-scheduler}

Установите Vue Scheduler, как описано в [руководстве по установке Vue Scheduler](integrations/vue/installation.md).

В этом руководстве используется оценочный пакет:

Для оценки:

~~~bash
npm install @dhtmlx/trial-vue-scheduler
~~~

или

~~~bash
yarn add @dhtmlx/trial-vue-scheduler
~~~

Примеры ниже используют оценочный пакет. Если вы установили профессиональный пакет, замените импорты на `@dhx/vue-scheduler`.

## 3. Добавление демонстрационных данных {#3-add-demo-data}

Создайте `src/demoData.ts`:

~~~ts title="src/demoData.ts"
import type { Event } from "@dhtmlx/trial-vue-scheduler";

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

## 4. Создание компонента Scheduler {#4-create-a-scheduler-component}

Создайте `src/components/Scheduler.vue`:

~~~vue title="src/components/Scheduler.vue"
<script setup lang="ts">
import { ref } from "vue";
import {
  VueScheduler,
  type Event,
  type SchedulerConfig,
  type VueSchedulerDataConfig,
} from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";
import { mainDate, schedulerEvents } from "../demoData";

const events = ref<Event[]>(schedulerEvents);

const config: SchedulerConfig = {
  first_hour: 6,
  last_hour: 22,
};

const data: VueSchedulerDataConfig = {
  save: (entity, action, item, id) => {
    console.log("[data.save]", entity, action, item, id);
  },
};
</script>

<template>
  <div :style="{ height: '100vh', width: '100vw' }">
    <VueScheduler :events="events" :date="mainDate" view="week" :config="config" :data="data" />
  </div>
</template>
~~~

Если вы используете профессиональный пакет, замените оба импорта:

- `@dhtmlx/trial-vue-scheduler` -> `@dhx/vue-scheduler`
- `@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css` -> `@dhx/vue-scheduler/dist/vue-scheduler.css`

## 5. Отрисовка Scheduler в оболочке приложения {#5-render-scheduler-in-the-app-shell}

Замените содержимое по умолчанию в `src/App.vue`:

~~~vue title="src/App.vue"
<script setup lang="ts">
import Scheduler from "./components/Scheduler.vue";
</script>

<template>
  <Scheduler />
</template>
~~~

## 6. Запуск приложения {#6-start-the-app}

Запустите сервер разработки:

~~~bash
npm run dev
~~~

Откройте локальный URL, который выводит Vite. Вы должны увидеть Scheduler, отрисованный в недельном представлении с демонстрационными событиями.

## 7. (Необязательно) Замена логирования обработкой локального сохранения {#7-optional-replace-logging-with-local-save-handling}

Используйте это, если хотите, чтобы состояние Vue оставалось синхронизированным с правками планировщика до добавления бэкенда или хранилища. Обновите `src/components/Scheduler.vue`.

~~~ts
const data: VueSchedulerDataConfig = {
  save: (entity, action, item, id) => {
    if (entity !== "event") return;

    if (action === "create") {
      events.value = [...events.value, item as Event];
      return;
    }

    if (action === "update") {
      events.value = events.value.map(event => (event.id === id ? { ...(item as Event) } : event));
      return;
    }

    if (action === "delete") {
      events.value = events.value.filter(event => event.id !== id);
    }
  }
};
~~~

## Результат {#result}

Теперь у вас есть приложение Vue 3, в котором отрисовывается официальная обёртка Vue Scheduler со следующими возможностями:

- реактивные пропсы `events`
- подключение обратных вызовов `data.save` для правок пользователя

## Демо-репозиторий на GitHub {#github-demo-repository}

Готовый рабочий проект, который следует этому руководству, [доступен на GitHub](https://github.com/DHTMLX/vue-scheduler-quick-start).

## Что читать дальше {#what-to-read-next}

- [Справочник по конфигурации](integrations/vue/configuration-props.md)
- [Привязка данных и основы управления состоянием](integrations/vue/state/state-management-basics.md)
- [Шаблоны кастомизации](integrations/vue/customization-patterns.md)
