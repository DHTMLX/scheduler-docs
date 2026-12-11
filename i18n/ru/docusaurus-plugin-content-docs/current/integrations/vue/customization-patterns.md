---
title: Кастомизация Vue Scheduler
sidebar_label: Кастомизация
description: "Шаблоны кастомизации Vue Scheduler: шаблоны, пользовательский лайтбокс, модальные окна, события, хук ready и оборачивание шаблонов."
---

# Кастомизация Vue Scheduler

В этом руководстве описаны основные уровни кастомизации в обёртке Vue и случаи, когда применять каждый из них. Используйте его, когда обёртка уже отрисовывается и вам нужно поведение или UI, специфичные для приложения.

Используйте эту страницу вместе с:

- [Обзор Vue Scheduler](integrations/vue/overview.md)
- [Справочник по конфигурации](integrations/vue/configuration-props.md)

## Выбор подходящего уровня кастомизации {#choose-the-right-customization-layer}

Начните с варианта, который решает задачу с наименьшими затратами:

- Используйте `config` и `templates` для изменения визуального вывода и встроенного поведения
- Используйте `theme` и `locale` для переключения скина и языка на уровне всего планировщика
- Возвращайте Vue `VNode` из `h()` внутри любой функции шаблона — `templates.event_text`, `templates.tooltip_text`, шаблонов ячеек шкалы и таймлайна, а также колонки `template`/`label` — всякий раз, когда нужен интерактивный или композабельный Vue-элемент вместо строки
- Используйте `on<EventName>` и `@ready` для правил взаимодействия и оркестрации запуска
- Используйте `modals` для управления подтверждением удаления
- Используйте `customLightbox`, когда UI редактирования должен быть специфичным для приложения и помещается в модальное окно

Сохраняйте одну модель владения данными при кастомизации UI. Если данные редактирует Scheduler, убедитесь, что ваша стратегия состояния Vue совпадает с ней.

## Визуальная кастомизация через шаблоны {#template-driven-visual-customization}

Используйте `templates` для текста событий, CSS-классов, подписей шкалы и вывода сетки.

~~~vue
<script setup lang="ts">
const templates = {
  event_text: (_start: Date, _end: Date, event: Event) => `#${event.id}: ${event.text}`,
  event_class: (_start: Date, _end: Date, event: Event) => (event.priority === "high" ? "event--high" : "")
};
</script>

<template>
  <VueScheduler :events="events" :templates="templates" />
</template>
~~~

Используйте это, когда ваши изменения напрямую соответствуют нативным API шаблонов Scheduler.

## Темы, локали и компоненты Vue внутри шаблонов {#themes-locales-and-vue-components-inside-templates}

Используйте пропсы `theme` и `locale` для переключения скина и языка планировщика. Используйте `h()`, чтобы возвращать Vue-`VNode` из любой функции шаблона, в том числе через пропс `templates` со стороны таймлайна (`event_text`, `tooltip_text`, `timeline_cell_content`, ...). Обёртка монтирует результат в нужное место — в событие, ячейку шкалы или подсказку.

- `theme` принимает встроенные названия скинов (например, `"terrace"`, `"dark"`)
- `locale` принимает код локали (`"en"`, `"es"`, `"de"`, `"cn"`, ...) или полный объект локали
- Любая функция шаблона может возвращать либо простую строку/HTML (нативную форму шаблона Scheduler), либо `h(Component, props)` для Vue-компонента
- Подключайте взаимодействие (`onToggle`, `onClick`, ...) через Vue-пропсы событий на отрисованном компоненте так же, как в шаблоне

~~~vue
<script setup lang="ts">
import { h, ref } from "vue";
import { VueScheduler, defineSchedulerTemplates } from "@dhtmlx/trial-vue-scheduler";
import type { Marker, SchedulerConfig, VueSchedulerProps } from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

import EventTextBox from "../../components/EventTextBox.vue";
import { templateDate, templateEvents } from "../shared/demoData";

const theme = ref<"terrace" | "dark">("terrace");
const locale = ref<"en" | "es">("en");

const templates = defineSchedulerTemplates({
  event_class: (_start: Date, _end: Date, event: any) => `templates-${event.classname || ""}`,
  event_text: (_start: Date, _end: Date, event: any) => h(EventTextBox, { event })
});

const config: SchedulerConfig = {
  first_hour: 6,
  last_hour: 22,
  hour_size_px: 60,
  mark_now: false
};

function switchTheme() {
  theme.value = theme.value === "terrace" ? "dark" : "terrace";
}

function switchLocale() {
  locale.value = locale.value === "en" ? "es" : "en";
}
</script>

<template>
  <div class="demo-panel">
    <div class="demo-toolbar sample-actions">
      <button @click="switchTheme">Switch Theme</button>
      <button @click="switchLocale">Switch Locale</button>
    </div>
    <VueScheduler
      :date="templateDate"
      :events="templateEvents"
      :templates="templates"
      :config="config"
      :theme="theme"
      :locale="locale"
    />
  </div>
</template>
~~~

## Замена формы события (`customLightbox`) {#replace-the-event-form-customlightbox}

Используйте `customLightbox`, когда встроенного лайтбокса недостаточно и нужен Vue-компонент для редактирования события.

~~~vue
<script setup lang="ts">
...
import CustomLightbox from "./CustomLightbox.vue";
</script>

<template>
  <VueScheduler 
    :customLightbox="CustomLightbox" 
  />
</template>
~~~

Ваш пользовательский компонент получает:

- `data`
- `onSave(event)`
- `onCancel()`
- `onDelete()`
- `schedulerInstance`

~~~vue title='CustomLightbox.vue'
<script setup lang="ts">
import { ref, watch } from "vue";

const props = defineProps<{
  data: any;
  onSave: (event: any) => void;
  onCancel: () => void;
  onDelete: () => void;
}>();

const description = ref(props.data?.text || "");

watch(
  () => props.data,
  next => {
    description.value = next?.text || "";
  },
  { immediate: true }
);

function save() {
  props.onSave({ ...props.data, text: description.value });
}
</script>

<template>
  <div class="modal-backdrop lightbox" data-cy="custom-lightbox" @click.self="props.onCancel">
    <div class="custom-lightbox-dialog">
      <div class="custom-lightbox-title">Edit Event</div>
      <label class="custom-lightbox-label" for="event_text">Description</label>
      <textarea id="event_text" v-model="description" class="custom-lightbox-textarea" autofocus />
      <div class="custom-lightbox-actions">
        <button data-cy="custom-lightbox-save" @click="save">Save</button>
        <button @click="props.onCancel">Cancel</button>
        <button @click="props.onDelete">Delete</button>
      </div>
    </div>
  </div>
</template>
~~~


## Замена лайтбокса маршрутом {#replace-the-lightbox-with-a-route}

Используйте этот шаблон, когда редактору события нужна собственная страница, URL для глубокой ссылки или макет, который не помещается в модальное окно. Вместо передачи `customLightbox` перехватывайте события лайтбокса и направляйте пользователя на отдельное представление Vue Router.

Для редактора на основе маршрута отключите встроенный лайтбокс с помощью `onBeforeLightbox(eventId)`, затем перейдите на маршрут редактора.

~~~ts
function beforeLightbox(eventId: string | number) {
  router.push(`/scheduler/editor/${eventId}`);
  return false;
}
~~~

~~~vue
<VueScheduler :events="events" :onBeforeLightbox="beforeLightbox" />
~~~

Используйте общее хранилище или родительское состояние, чтобы редактор обновлял тот же массив `events`, который передаётся в Scheduler.

Для замены в стиле модального окна предпочтительнее [`customLightbox`](#replace-the-event-form-customlightbox).

## Пользовательские модальные окна подтверждения удаления {#custom-delete-confirmation-modals}

Используйте `modals`, чтобы заменить встроенные подтверждения удаления событий.

~~~ts
const modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete ${event.text}?`)) {
      callback();
    }
  },
  onRecurrenceConfirm: context => {
    return context.options.includes("series") ? "series" : "occurrence";
  }
};
~~~

~~~vue
<VueScheduler :events="events" :modals="modals" />
~~~

note:::
Включите плагин `recurring` при кастомизации поведения повторяющихся событий.
:::

## Представления таймлайна, юнитов и сетки {#timeline-units-and-grid-views}

Настраивайте расширенные представления через пропс `views`. Полный список свойств таймлайна см. [здесь](api/method/createtimelineview.md)

~~~ts
const views = {
  timeline: {
    name: "rooms",
    render: "bar",
    y_property: "room_id",
    y_unit: [
      { key: 1, label: "Room 1" },
      { key: 2, label: "Room 2" }
    ],
    x_unit: "hour",
    x_step: 1,
    x_size: 12
  }
};
~~~

~~~vue
<VueScheduler
  :events="events"
  :plugins="{ timeline: true }"
  :views="views"
  view="rooms"
/>
~~~


## Продолжите с {#continue-with}

- [Обзор Vue Scheduler](integrations/vue/overview.md)
- [Справочник по конфигурации](integrations/vue/configuration-props.md)
- [Привязка данных и основы управления состоянием](integrations/vue/state/state-management-basics.md)
- [Использование Vue Scheduler с Pinia](integrations/vue/state/pinia.md)