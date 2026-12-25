---
title: Обзор Vue Scheduler
sidebar_label: Обзор
description: "Обзор архитектуры Vue Scheduler: возможности, поток данных, слушатели, жизненный цикл и точки расширения кастомизации."
---

# Обзор Vue Scheduler

Vue Scheduler — официальная обёртка Vue для DHTMLX Scheduler. Она сочетает удобные для Vue шаблоны композиции с полным доступом к базовому движку Scheduler.

Если сначала нужны инструкции по настройке, начните с [Быстрого старта с Vue Scheduler](integrations/vue/quick-start.md).

## Как работает обёртка {#how-the-wrapper-works}

Vue Scheduler — это обёртка над движком DHTMLX Scheduler. Обёртка предоставляет API компонента Vue, но поведение планировщика и низкоуровневые методы по-прежнему определяет базовый движок.

Слой обёртки отвечает за три задачи:

- инициализирует и уничтожает экземпляр Scheduler в соответствии с жизненным циклом Vue
- синхронизирует выбранные пропсы Vue с текущим экземпляром Scheduler
- предоставляет точки расширения, специфичные для обёртки (слушатели `on<EventName>`, `@ready`, `customLightbox`, `eventBoxRenderer`, композаблы)

Это означает, что для большинства задач интеграции вы можете работать декларативно, а при необходимости спуститься к `instance`.

## Основные возможности {#core-capabilities}

Обёртка охватывает как базовые, так и продвинутые сценарии интеграции:

- Декларативная настройка через пропсы (`events`, `date`, `view`, `config`, `templates`, `plugins`, `theme`, `locale`)
- Управляемая синхронизация событий через `events`
- Загрузка данных под управлением Scheduler через `data.load`, когда `events` опущен
- Обработка изменений через `data.save` и `data.batchSave`
- Подключение обратных вызовов через Vue-слушатели `on<EventName>` и `useSchedulerEvent`
- Одноразовый хук жизненного цикла через `@ready`
- Точки кастомизации на основе Vue (`customLightbox`, `eventBoxRenderer`, `modals`)
- Типизированные помощники и композаблы для повторно используемых шаблонов

## Сценарий: базовая настройка обёртки {#scenario-basic-wrapper-setup}

Используйте пропсы для данных календаря, конфигурации и кастомизации шаблонов.

~~~vue
<script setup lang="ts">
import {
  VueScheduler,
  defineSchedulerConfig,
  defineSchedulerTemplates,
  type Event
} from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

const events: Event[] = [
  {
    id: 1,
    text: "Planning",
    start_date: new Date("2026-05-18T09:00:00"),
    end_date: new Date("2026-05-18T10:30:00"),
    classname: "event-planning"
  }
];

const config = defineSchedulerConfig({
  first_hour: 8,
  last_hour: 20,
  time_step: 30
});

const templates = defineSchedulerTemplates({
  event_class: (_start, _end, event) => event.classname || ""
});
</script>

<template>
  <div :style="{ height: '600px' }">
    <VueScheduler
      :events="events"
      :date="new Date('2026-05-18T00:00:00')"
      view="week"
      :config="config"
      :templates="templates"
    />
  </div>
</template>
~~~

Полный список пропсов см. в [Справочнике по конфигурации](integrations/vue/configuration-props.md).

## Выбор модели владения данными {#choose-a-data-ownership-model}

Обёртка поддерживает две основные модели владения данными.

- **Состояние или хранилище Vue как источник истины**: передавайте `events`, обрабатывайте правки через `data.save` или `data.batchSave` и обновляйте состояние Vue.
- **Scheduler как источник истины**: не передавайте `events`, загружайте данные через `data.load`, а жизненный цикл данных оставьте за Scheduler и вашим бэкендом.

Когда данными владеет Vue, предпочтительно использовать типизированное состояние `SerializedEvent[]`, чтобы другие компоненты Vue могли реагировать на изменения Scheduler.

Компромиссы и контракты обратных вызовов см. в разделе [Привязка данных и основы управления состоянием](integrations/vue/state/state-management-basics.md).

## Обработка событий и логика запуска {#handle-events-and-startup-logic}

Используйте Vue-слушатели `on<Eventname>` для обратных вызовов Scheduler и `@ready` для однократной настройки после инициализации.

~~~vue
<script setup lang="ts">
import type { SchedulerStatic } from "@dhtmlx/trial-vue-scheduler";

function beforeLightbox(eventId: string | number) {
  console.log("before lightbox", eventId);
  return true;
}

function onReady(instance: SchedulerStatic) {
  console.log("ready", instance);
}
</script>

<template>
  <VueScheduler :onBeforeLightbox="beforeLightbox" @ready="onReady" />
</template>
~~~

Используйте слушатели для поведения при взаимодействии. Используйте `@ready` для логики инициализации, которой нужен живой экземпляр.

## Выход за пределы декларативного подхода {#cross-the-imperative-boundary}

Используйте ref компонента, когда нужны методы, которые неудобно описывать через пропсы.

~~~vue
<script setup lang="ts">
import { onMounted, ref } from "vue";
import { VueScheduler, type VueSchedulerRef } from "@dhtmlx/trial-vue-scheduler";

const schedulerRef = ref<VueSchedulerRef | null>(null);

onMounted(() => {
  const scheduler = schedulerRef.value?.instance;
  schedulerRef.message({ 
    text:"Scheduler is mounted"
  });
});
</script>

<template>
  <VueScheduler ref="schedulerRef" />
</template>
~~~

Если вы изменяете данные события через `instance`, поддерживайте внешнее состояние в синхронизации. Иначе следующий управляемый слушатель может перезаписать эти изменения.

## Продвинутые точки расширения {#advanced-extension-points}

### Пользовательский лайтбокс {#custom-lightbox-component}

Замените встроенную форму события компонентом Vue:

~~~vue
<VueScheduler :events="events" :customLightbox="CustomLightbox" :data="data" />
~~~

### Пользовательская отрисовка блока события {#custom-event-box-rendering}

Отрисовывайте блоки событий Scheduler самостоятельно с помощью `eventBoxRenderer`:

~~~ts
const eventBoxRenderer = ({ event }) => `#${event.id}: ${event.text}`;
~~~

### Пользовательский поток подтверждения удаления и повторения {#custom-delete-and-recurrence-confirmation-flow}

Переопределите подтверждения с помощью `modals`:

~~~ts
const modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete ${event.text}?`)) callback();
  }
};
~~~

### Дополнительные представления Scheduler {#extra-scheduler-views}

Используйте `views`, чтобы настроить представления [Timeline](views/timeline.md), [Units](views/units.md) или [Grid](views/grid.md), и при необходимости включите нужные плагины через `plugins`.

## Связанные статьи {#related-articles}

- [Справочник по конфигурации](integrations/vue/configuration-props.md)
- [Шаблоны кастомизации](integrations/vue/customization-patterns.md)
- [Привязка данных и основы управления состоянием](integrations/vue/state/state-management-basics.md)
- [Использование Vue Scheduler с Pinia](integrations/vue/state/pinia.md)
- [Руководства по DHTMLX Scheduler](guides.md)
