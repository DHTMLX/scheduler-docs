---
title: 在 VueScheduler 中使用 DHTMLX Scheduler 属性
sidebar_label: 配置
description: "VueScheduler props、数据与生命周期约定，以及导出的 Vue 辅助函数和组合式函数的参考。"
---

# 在 VueScheduler 中使用 DHTMLX Scheduler 属性

本页介绍 `@dhtmlx/trial-vue-scheduler` 和 `@dhx/vue-scheduler` 的公共 Vue 封装接口。

请将本页作为参考，在阅读 [概览](integrations/vue/overview.md) 或 [快速入门](integrations/vue/quick-start.md) 之后使用。

## 可用属性 {#available-props}

<table>
  <thead>
    <tr>
      <th>属性</th>
      <th>类型</th>
      <th>描述</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>`events`</td>
      <td>`Array<Event | SerializedEvent>`</td>
      <td>在 Scheduler 中渲染的事件集合。</td>
    </tr>
    <tr>
      <td>`view`</td>
      <td>`"day" \| "week" \| "month" \| "year" \| ...`</td>
      <td>当前激活的 Scheduler 视图。</td>
    </tr>
    <tr>
      <td>`date`</td>
      <td>`Date | string`</td>
      <td>用于渲染所选视图的激活日期。</td>
    </tr>
    <tr>
      <td>`markers`</td>
      <td>`Marker[]`</td>
      <td>时间标记（例如非工作时间块）。</td>
    </tr>
    <tr>
      <td>`plugins`</td>
      <td>`SchedulerPlugins`</td>
      <td>启用 Scheduler 插件，例如 `recurring`、`collision`、`timeline`、`units`、`tooltip`、`quick_info` 等。以 `{ recurring: true, collision: true }` 的形式传递。</td>
    </tr>
    <tr>
      <td>`data`</td>
      <td>`VueSchedulerDataConfig | null`</td>
      <td>数据加载和变更处理的回调函数或 URL。</td>
    </tr>
    <tr>
      <td>`locale`</td>
      <td>`string | Record&lt;string, any&gt;`</td>
      <td>语言环境名称或语言环境对象。默认为 `"en"`。</td>
    </tr>
    <tr>
      <td>`theme`</td>
      <td>`string`</td>
      <td>皮肤名称。当前激活的皮肤：`"terrace"`（默认）</td>
    </tr>
    <tr>
      <td>`templates`</td>
      <td>`Record<string, Function>`</td>
      <td>合并到 <code>scheduler.templates</code> 中。</td>
    </tr>
    <tr>
      <td>`config`</td>
      <td>`SchedulerConfig`</td>
      <td>合并到 <code>scheduler.config</code> 中。</td>
    </tr>
    <tr>
      <td>`xy`</td>
      <td>`SchedulerXY`</td>
      <td>UI 尺寸设置（例如，使用 `nav_height: 0` 隐藏内置导航）。</td>
    </tr>
    <tr>
      <td>`filter`</td>
      <td>`(event: Event) => boolean`</td>
      <td>过滤 Scheduler 中显示的事件。</td>
    </tr>
    <tr>
      <td>`modals`</td>
      <td>`SchedulerModals | null`</td>
      <td>覆盖内置的删除确认对话框。</td>
    </tr>
    <tr>
      <td>`eventBoxRenderer`</td>
      <td>`EventBoxRenderer | null`</td>
      <td>事件框元素的自定义渲染器。</td>
    </tr>
    <tr>
      <td>`views`</td>
      <td>`SchedulerViewsProp`</td>
      <td>为可用视图注册配置。可使用 `TimelineViewConfig`、`UnitsViewConfig` 或 `GridViewConfig` 的结构。</td>
    </tr>
    <tr>
      <td>`customLightbox`</td>
      <td>`Component | null`</td>
      <td>自定义 Vue 事件编辑器组件。</td>
    </tr>
    <tr>
      <td>`templateWrapper`</td>
      <td>`(node: VNode) => VNode`</td>
      <td>使用应用级提供者（例如 ThemeProvider）包装模板中的 Vue 元素，以避免服务端渲染时出现闪烁。</td>
    </tr>
    <tr>
      <td>`on<EventName>` 监听器</td>
      <td>`(...args) => any`</td>
      <td>映射到 Scheduler 事件的 Vue 监听器属性，例如 `:onBeforeLightbox` 或 `:onViewChange`。</td>
    </tr>
  </tbody>
</table>

## 数据集合与同步 {#data-collections-and-synchronization}

当 Vue 状态是数据的唯一来源时，请使用 `events` props:

~~~vue
<VueScheduler
  :events="events"
/>
~~~

同步行为概要：

- events 的更新通常是基于差异的
- 对于较大的变更，封装可以切换为重置并重新解析

关于模型选择和回调策略，请参阅 [Vue Scheduler 中的数据绑定与状态管理](integrations/vue/state/state-management-basics.md)。

## 配置、模板、插件、主题、语言环境 {#config-templates-plugins-theme-locale}

使用这些 props 进行 Scheduler 设置，无需调用命令式 API。

~~~vue
<script setup lang="ts">
const config: SchedulerConfig = {
  first_hour: 6,
  last_hour: 22
};

const templates = {
  event_text: (_start: Date, _end: Date, event: Event) => `#${event.id}: ${event.text}`
};
</script>

<template>
  <VueScheduler
    :config="config"
    :templates="templates"
    theme="terrace"
    locale="en"
  />
</template>
~~~

## 事件、生命周期与实例访问 {#events-lifecycle-and-instance-access}

### `on<EventName>` {#on}

使用 Vue `on<EventName>` 监听器 props 处理 Scheduler 事件：

~~~vue
<script>
...
function beforeLightbox(eventId: string | number) {
  // your custom code here
  const event = schedulerRef.value?.instance?.getEvent(eventId);
  if (event?.$new) {
    return handleEventCreated(event);
  }
  return handleEditEvent(eventId);
}
...
</script>


<VueScheduler
  :events="events"
  :onBeforeLightbox="beforeLightbox"
  @ready="handleReady"
/>
~~~

### `@ready` {#ready}

`ready(instance)` 在初始化和首次同步之后触发一次：

~~~vue
<VueScheduler :events="events" @ready="onReady" />
~~~

### 通过组件 Ref 访问 `instance` {#instance-via-component-ref}

~~~ts
import { ref } from "vue";
import type { VueSchedulerRef } from "@dhtmlx/trial-vue-scheduler";

const schedulerRef = ref<VueSchedulerRef | null>(null);

function showAlert() {
  schedulerRef.value?.instance?.alert({
    title:"Alert",
    type:"alert-error",
    text:"You can't do this"
  });
}
~~~

适用于不便通过 props 完成的高级操作。

## 数据传输：`load`、`save`、`batchSave` {#data-transport-load-save-batchsave}

`data` prop 的结构：

~~~ts
interface VueSchedulerDataConfig {
  load?: string | ((scheduler: SchedulerStatic) => DataSet | Promise<DataSet>);
  save?: string | RouterFunction;
  batchSave?: (changes: BatchChanges) => void;
}
~~~

### `load` {#load}

- URL 字符串 -> `scheduler.load(url)`
- 函数 -> 返回同步或异步的数据集

### `save` {#save}

通过 dataProcessor 实现的逐条变更回调，或路由传输。

### `batchSave` {#batchsave}

用于高频更新的分组回调：

~~~ts
const data = {
  batchSave: changes => {
    if (changes.events?.length) {
      console.log("events changes", changes.events);
    }
  }
};
~~~

当一次 Scheduler 操作可能触发多次更新时，请使用 `batchSave`。

## 自定义钩子 {#customization-hooks}

### `customLightbox` {#customlightbox}

使用 Vue 组件替换内置的事件表单界面。

### `modals` {#modals}

覆盖删除确认对话框，并调用 `callback()` 来确认删除。

~~~ts
const modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete event ${event.text}?`)) callback();
  }
};
~~~

实际示例请参阅 [Vue Scheduler 自定义](integrations/vue/customization-patterns.md)。

## 事件过滤 {#filtering-events}

这些 props 在高级时间线视图中经常一起使用：

~~~vue
<script setup lang="ts">
  ...
  const query = ref("");
  const eventFilter = computed(() => {
    const value = query.value.trim().toLowerCase();
    return (event: any) => {
      if (!value) {
        return true;
      }
      return String(event.text || "").toLowerCase().includes(value);
    };
  });
</script>

<template>
  <VueScheduler
    ...
    :filter="eventFilter"
    ...
  />
</template>
~~~

## 导出的辅助函数与组合式函数 {#exported-helpers-and-composables}

该包同时提供默认的 `VueScheduler` 组件导出以及具名导出。

来自 `@dhtmlx/trial-vue-scheduler` 或 `@dhx/vue-scheduler`:

### 类型导出 {#type-exports}

请从封装包本身导入所有类型（`@dhx/vue-scheduler` 或 `@dhtmlx/trial-vue-scheduler`）。封装包内置了底层 Scheduler 引擎，并将其类型与 Vue 专用类型一同重新导出，因此无需安装或从 `@dhx/scheduler` 包中导入。

**封装包自有类型**

| 导出 | 描述 |
|--------|------------|
| `SerializedEvent` | 面向用户的事件结构，包含 `Date \| string` 日期。用于 store 状态、初始数据以及 `save`/`batchSave` 的负载。 |
| `VueSchedulerRef` | 通过组件 ref 暴露的值的类型 - `{ instance: SchedulerStatic \| null }`。 |
| `VueSchedulerDataConfig` | `data` prop 的结构（`load`、`save`、`batchSave`）。 |
| `BatchChanges` | 传递给 `data.batchSave` 的参数 - 分组的 `events` 变更。 |
| `DataCallbackChange` | `BatchChanges` 批次中的单个变更条目 - `{ entity, action, data, id }`。 |
| `Marker` | `markers` prop 中项目的结构。 |
| `SchedulerModals` | `modals` prop 的结构 - `onBeforeEventDelete` 与 `onRecurrenceConfirm` 回调的签名。 |
| `CustomLightboxProps` | 传递给你的 `customLightbox` 组件的 props（`data`、`onSave`、`onCancel`、`onDelete`、`schedulerInstance`）。 |
| `VueSchedulerEventHandlers` | `events` prop 的类型 - 已知事件加上以字符串为键的自定义事件。 |

**Scheduler 引擎中常用的类型**

封装包重新导出了底层 Scheduler 引擎的全部类型。以下类型在封装代码中最常用，每一行都将一个核心类型映射到它在 Vue API 中的出现位置。

| 导出 | 在封装代码中的出现位置 |
|--------|------------|
| `Event` | 运行时事件结构（包含以 `$` 为前缀的属性）。用于事件处理器、模板回调和过滤函数中。 |
| `SchedulerStatic` | `schedulerRef.value?.instance` 的类型以及 `@ready` 参数。 |
| `SchedulerConfigOptions` | 传递给 `config` prop 的对象的结构。 |
| `SchedulerPlugins` | 传递给 `plugins` prop 的对象的结构。 |

底层 Scheduler 引擎中的其他类型也都由封装包导出：如果你能在独立库中从 `@dhx/scheduler` 导入某个名称，那么在这里也能从 `@dhx/vue-scheduler` 导入它。

对于你自己管理的数据（Pinia 状态、`ref<>`、API 响应、初始字面量），请使用 `SerializedEvent`。对于 Scheduler 管理的数据（事件处理器、模板回调、过滤函数内部），请使用 `Event`，因为其中的运行时事件对象包含内部的 `$` 前缀属性。

### 组合式函数 {#composables}

封装包提供五个组合式函数，它们以 ref 感知且生命周期安全的形式封装了常见的实例端调用。每个函数都接受一个 `Ref<VueSchedulerRef | null>`，以便等待实例可用。


#### `useSchedulerEvent(schedulerRef, eventName, handler)` {#useschedulereventschedulerref-eventname-handler}

以生命周期安全的方式附加单个 Scheduler 事件。组件卸载时会自动解除处理器，如果 `schedulerRef`、`eventName` 或 `handler` 发生变化，则会重新附加。返回 `{ detach }` 以便手动控制。

~~~ts
import { useSchedulerEvent } from "@dhtmlx/trial-vue-scheduler";

const { detach } = useSchedulerEvent(schedulerRef, "onDblClick", id => {
  console.log("dbl-click", id);
});

// Optional: detach early
// detach();
~~~

当一次性监听器无法整齐地放入 `events` 映射中时使用（例如，需要根据本地状态更新或取消订阅的监听器）。

#### `useSchedulerActions(schedulerRef)` {#usescheduleractionsschedulerref}

返回封装安全的命令式操作：

| 方法 | 签名 | 说明 |
|--------|-----------|-------|
| `render()` | `() => void` | 为批量变更强制重绘。 |
| `exportToPDF(config?: ExportConfig)` | `() => void` | 需要 `plugins: { export_api: true }`。通过 `config` 传递导出器选项。 |
| `exportToPNG(config?: ExportConfig)` | `() => void` | 需要 `plugins: { export_api: true }`。通过 `config` 传递导出器选项。 |
| `exportToExcel(config?)` | `(config?: object) => void` | 需要 `plugins: { export_api: true }`。通过 `config` 传递导出器选项。 |
| `exportToICal(config?: ExportConfig)` | `() => void` | 需要 `plugins: { export_api: true }`。通过 `config` 传递导出器选项。 |

~~~ts
import { ref } from "vue";
import { useSchedulerActions, type VueSchedulerRef } from "@dhtmlx/trial-vue-scheduler";

const schedulerRef = ref<VueSchedulerRef | null>(null);
const actions = useSchedulerActions(schedulerRef);

const exportPdf = () => actions.exportToPDF();
const exportExcel = () => actions.exportToExcel();
~~~

## 接下来阅读 {#what-to-read-next}

- [Vue Scheduler 概览](integrations/vue/overview.md)
- [Vue Scheduler 自定义](integrations/vue/customization-patterns.md)
- [Vue Scheduler 中的数据绑定与状态管理](integrations/vue/state/state-management-basics.md)
- [在 Vue Scheduler 中使用 Pinia](integrations/vue/state/pinia.md)