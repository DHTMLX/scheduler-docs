---
title: Vue Scheduler 概览
sidebar_label: 概览
description: "Vue Scheduler 的架构级概览：功能、数据流、监听器、生命周期以及自定义扩展点。"
---

# Vue Scheduler 概览

Vue Scheduler 是 DHTMLX Scheduler 的官方 Vue 封装。它将适合 Vue 的组合式模式与对底层 Scheduler 引擎的完整访问能力结合在一起。

如果您需要先了解设置说明，请从 [Vue Scheduler 快速入门](integrations/vue/quick-start.md) 开始。

## 封装的工作原理 {#how-the-wrapper-works}

Vue Scheduler 是对 DHTMLX Scheduler 引擎的封装。封装为您提供 Vue 组件 API，但 Scheduler 的行为和底层方法仍由底层引擎提供。

封装层负责三件事：

- 通过 Vue 生命周期初始化和销毁 Scheduler 实例
- 将选定的 Vue props 同步到当前的 Scheduler 实例
- 暴露封装特有的扩展点（`on<EventName>` 监听器、`@ready`、`customLightbox`、`eventBoxRenderer`、组合式函数）

这意味着在大多数集成工作中，您可以保持声明式的写法，并在需要时直接使用 `instance`。

## 核心功能 {#core-capabilities}

封装涵盖基础和高级两类集成场景：

- 通过 props 进行声明式设置（`events`、`date`、`view`、`config`、`templates`、`plugins`、`theme`、`locale`）
- 通过 `events` 进行受控的事件同步
- 当省略 `events` 时，通过 `data.load` 由 Scheduler 负责加载数据
- 通过 `data.save` 和 `data.batchSave` 处理变更
- 通过 Vue `on<EventName>` 监听器和 `useSchedulerEvent` 绑定回调
- 通过 `@ready` 实现的一次性生命周期钩子
- 基于 Vue 的自定义钩子（`customLightbox`、`eventBoxRenderer`、`modals`）
- 用于可复用模式的类型化辅助函数和组合式函数

## 场景：基础封装设置 {#scenario-basic-wrapper-setup}

使用 props 配置日历数据、设置项以及模板自定义。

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

完整的 prop 列表请参阅 [配置参考](integrations/vue/configuration-props.md)。

## 选择数据归属模型 {#choose-a-data-ownership-model}

封装支持两种主要的数据归属模型。

- **以 Vue 状态或 store 作为数据来源**：传入 `events`，通过 `data.save` 或 `data.batchSave` 处理编辑，并更新 Vue 状态。
- **以 Scheduler 作为数据来源**：省略 `events`，通过 `data.load` 加载数据，由 Scheduler 和您的后端管理数据生命周期。

当数据由 Vue 管理时，请优先使用类型化的 `SerializedEvent[]` 状态，以便其他 Vue 组件能够响应 Scheduler 的变更。

关于权衡取舍和回调约定，请参阅 [Vue Scheduler 中的数据绑定与状态管理](integrations/vue/state/state-management-basics.md)。

## 处理事件与启动逻辑 {#handle-events-and-startup-logic}

使用 Vue `on<Eventname>` 监听器处理 Scheduler 回调，并使用 `@ready` 在初始化后执行一次性设置。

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

交互行为请使用监听器。需要活动实例的初始化逻辑请使用 `@ready`。

## 跨越命令式边界 {#cross-the-imperative-boundary}

当您需要无法方便地通过 props 表达的方法时，请使用组件 ref。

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

如果您通过 `instance` 修改事件数据，请保持外部状态同步。否则，下一次受控监听器可能会覆盖这些更改。

## 高级扩展点 {#advanced-extension-points}

### 自定义 lightbox 组件 {#custom-lightbox-component}

使用 Vue 组件替换内置的事件表单：

~~~vue
<VueScheduler :events="events" :customLightbox="CustomLightbox" :data="data" />
~~~

### 自定义事件框渲染 {#custom-event-box-rendering}

使用 `eventBoxRenderer` 自行渲染 Scheduler 事件框：

~~~ts
const eventBoxRenderer = ({ event }) => `#${event.id}: ${event.text}`;
~~~

### 自定义删除与重复确认流程 {#custom-delete-and-recurrence-confirmation-flow}

使用 `modals` 覆盖确认对话框：

~~~ts
const modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete ${event.text}?`)) callback();
  }
};
~~~

### 额外的 Scheduler 视图 {#extra-scheduler-views}

使用 `views` 配置 [Timeline](views/timeline.md)、[Units](views/units.md) 或 [Grid](views/grid.md) 视图，并在需要时通过 `plugins` 启用所需插件。

## 相关文章 {#related-articles}

- [配置参考](integrations/vue/configuration-props.md)
- [Vue Scheduler 自定义](integrations/vue/customization-patterns.md)
- [Vue Scheduler 中的数据绑定与状态管理](integrations/vue/state/state-management-basics.md)
- [在 Vue Scheduler 中使用 Pinia](integrations/vue/state/pinia.md)
- [DHTMLX Scheduler 指南](guides.md)
