---
title: Vue Scheduler 自定义
sidebar_label: 自定义
description: "Vue Scheduler 的自定义模式：模板、自定义 lightbox、模态框、事件、ready 钩子以及模板包装。"
---

# Vue Scheduler 自定义

本指南介绍 Vue 封装中的主要自定义层，以及各层的适用场景。当您已能渲染封装并需要特定于应用的 UI 或行为时，请阅读本指南。

请结合以下页面使用本页：

- [Vue Scheduler 概览](integrations/vue/overview.md)
- [配置参考](integrations/vue/configuration-props.md)

## 选择合适的自定义层 {#choose-the-right-customization-layer}

从能解决问题的成本最低的选项开始：

- 使用 `config` 和 `templates` 更改视觉输出和内置行为
- 使用 `theme` 和 `locale` 进行 Scheduler 范围内的皮肤与语言切换
- 当您需要可交互或可组合的 Vue 元素而非字符串时，可在任意模板函数中从 `h()` 返回 Vue `VNode` - `templates.event_text`、`templates.tooltip_text`、刻度或时间线单元格模板，以及列的 `template`/`label`
- 使用 `on<EventName>` 和 `@ready` 设置交互规则与启动编排
- 使用 `modals` 控制删除确认
- 当编辑界面必须是特定于应用的并且适合放在模态框中时，使用 `customLightbox`

在自定义界面时，请保持统一的数据归属模型。如果由 Scheduler 编辑数据，请确保您的 Vue 状态策略与之匹配。

## 模板驱动的视觉自定义 {#template-driven-visual-customization}

使用 `templates` 定制事件文本、CSS 类、刻度标签和网格输出。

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

当您的更改能够清晰地映射到原生 Scheduler 模板 API 时，请使用此方式。

## 主题、语言环境以及模板中的 Vue 组件 {#themes-locales-and-vue-components-inside-templates}

使用 `theme` 和 `locale` props 进行 Scheduler 的皮肤与语言切换。使用 `h()` 可从任意模板函数返回 Vue `VNode` - 包括时间线一侧的 `templates` prop（`event_text`、`tooltip_text`、`timeline_cell_content`、...）。封装会将结果挂载到正确的位置 - 事件、刻度单元格或工具提示。

- `theme` 接受内置皮肤名称（例如 `"terrace"`、`"dark"`）
- `locale` 接受语言代码（`"en"`、`"es"`、`"de"`、`"cn"`、...）或完整的语言环境对象
- 任意模板函数既可以返回普通字符串或 HTML（原生 Scheduler 模板结构），也可以返回用于 Vue 组件的 `h(Component, props)`
- 与在模板中一样，通过渲染组件上的 Vue 事件 props 绑定交互（`onToggle`、`onClick`、...）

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

## 替换事件表单（`customLightbox`） {#replace-the-event-form-customlightbox}

当内置 lightbox 不够用、需要使用 Vue 组件编辑事件时，请使用 `customLightbox`。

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

您的自定义组件将接收：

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


## 用路由替换 lightbox {#replace-the-lightbox-with-a-route}

当事件编辑器需要独立页面、可通过深链接访问的 URL，或不适合放在模态框中的布局时，请使用此模式。无需提供 `customLightbox`，而是拦截 lightbox 事件，并路由到独立的 Vue Router 视图。

对于基于路由的编辑器，请使用 `onBeforeLightbox(eventId)` 阻止内置 lightbox，然后导航到编辑器路由。

~~~ts
function beforeLightbox(eventId: string | number) {
  router.push(`/scheduler/editor/${eventId}`);
  return false;
}
~~~

~~~vue
<VueScheduler :events="events" :onBeforeLightbox="beforeLightbox" />
~~~

使用共享 store 或父组件状态，让编辑器更新传递给 Scheduler 的同一个 `events` 数组。

如需以模态框方式替换，请优先使用 [`customLightbox`](#replace-the-event-form-customlightbox)。

## 自定义删除确认模态框 {#custom-delete-confirmation-modals}

使用 `modals` 替换内置的事件删除确认。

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
在自定义重复行为时，请启用 `recurring` 插件。
:::

## Timeline、Units 和 Grid 视图 {#timeline-units-and-grid-views}

通过 `views` prop 配置高级视图。完整的时间线属性列表请查看 [此处](api/method/createtimelineview.md)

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


## 接下来阅读 {#continue-with}

- [Vue Scheduler 概览](integrations/vue/overview.md)
- [配置参考](integrations/vue/configuration-props.md)
- [Vue Scheduler 中的数据绑定与状态管理](integrations/vue/state/state-management-basics.md)
- [在 Vue Scheduler 中使用 Pinia](integrations/vue/state/pinia.md)