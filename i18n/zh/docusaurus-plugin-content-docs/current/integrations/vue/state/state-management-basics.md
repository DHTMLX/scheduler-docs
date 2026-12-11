---
title: Vue Scheduler 中的数据绑定与状态管理
sidebar_label: 基础
description: "为 Vue Scheduler 选择数据归属模型、连接保存回调，并避免状态同步陷阱。"
---

# Vue Scheduler 中的数据绑定与状态管理

本指南帮助您选择应用在哪里持有 Scheduler 数据，以及如何保持事件编辑的同步。每个页面请选择一种归属模型，并保持一致。

Vue Scheduler 支持两种常见模型：

1. **以 Vue 状态或 store 作为数据来源**（对大多数应用而言是最佳默认选择）
2. **以 Scheduler 作为数据来源**（适用于以图表为主、注重性能的页面）

## 思维模型 {#mental-model}

封装会将 props 同步到活动的 Scheduler 实例中。如果用户编辑了事件，您需要决定：

- 由封装回调更新 Vue 状态（Vue 归属模型），或
- 由 scheduler 或后端直接处理变更（Scheduler 归属模型）

主要陷阱是归属混用。如果 Vue 和 Scheduler 实例都充当数据来源，很可能出现过时数据覆盖的问题。

## 以 Vue 状态或 store 作为数据来源 {#vue-state-or-store-as-source-of-truth}

在此模型中：

- Vue 状态（例如 Pinia）持有 `events`
- 封装通过 props 接收数组
- scheduler 中的编辑通过 `data.save` 或 `data.batchSave` 捕获
- 回调处理器更新状态
- 更新后的状态回流到封装中

### 适用场景 {#best-for}

- 周围的 Vue UI 必须反映 scheduler 状态的页面
- 已经在使用 Pinia 或集中式状态层的应用
- 希望数据流可预测且单向的团队

### 权衡 {#tradeoffs}

- 对于大量操作，应用状态更新较多
- 在一次 scheduler 操作中发生大量编辑时，同步工作较多

### 避免的模式 {#avoid-these-patterns}

- 通过 `instance` 修改数据，同时继续从 Vue 状态传入过时的数组
- 忽略封装回调，并期望 scheduler 中的编辑自动保存到 Vue 状态中

### 示例：以 store/Vue 为归属的流程 {#example-storevue-owned-flow}

~~~vue
<script setup lang="ts">
import { ref } from "vue";
import VueScheduler, {
  type VueSchedulerDataConfig
} from "@dhtmlx/trial-vue-scheduler";

const events = ref<SerializedEvent[]>([]);

const data: VueSchedulerDataConfig = {
  save: (entity, action, item, id) => {
    if (entity === "event") {
      if (action === "create") events.value = [...events.value, item as Event];
      if (action === "update") events.value = events.value.map(t => String(t.id) === String(id) ? item as Event : t);
      if (action === "delete") events.value = events.value.filter(t => String(t.id) !== String(id));
    }
  }
};
</script>

<template>
  <VueScheduler :events="events" :data="data" />
</template>
~~~

对于包含多个变更的操作，请转而使用 `data.batchSave`，并按分组批次应用变更。

## 以 Scheduler 作为数据来源 {#scheduler-as-source-of-truth}

在此模型中，scheduler 和后端负责大部分数据生命周期操作，Vue 对数据的实时镜像较少。

### 适用场景 {#best-for-1}

- 非常大的数据集
- 批量更新流程
- 以 scheduler 为核心、且外部 UI 无需立即获知每一次实时变更的页面

### 权衡 {#tradeoffs-1}

- Vue 状态或 store 中对 scheduler 实时状态的可见性较低
- 如果偶尔将 props 快照推回封装，则需要更严格的约束

### 避免的模式 {#avoid-these-patterns-1}

- 没有协调策略的局部 Vue 镜像
- 用户编辑 scheduler 之后，重新提供过时的服务器快照

### 示例：由 Scheduler 负责的传输 {#example-scheduler-owned-transport}

~~~vue
<script setup lang="ts">
import VueScheduler from "@dhtmlx/trial-vue-scheduler";

const data = {
  load: "/api/scheduler/load",
  save: async (entity: string, action: string, payload: any, id: string | number) => {
    const response = await fetch(`/api/scheduler/${entity}`, {
      method: action === "delete" ? "DELETE" : "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ action, payload, id })
    });

    // Create handlers should return the persistent ID when backend remaps it.
    return await response.json();
  }
};
</script>

<template>
  <VueScheduler :data="data" />
</template>
~~~

## 回调约定 {#callback-contracts}

本节介绍两种归属模型中都会使用的封装回调结构。

### `data.save` {#datasave}

`save` 传递给 `scheduler.createDataProcessor(save)`，每次接收一条变更。

典型的函数结构：

~~~ts
(entity: string, action: string, data: any, id: string | number) => any
~~~

当变更大多是单条且易于逐条处理时，请使用此方式。

### `data.batchSave` {#databatchsave}

`batchSave` 接收按 `events` 分组的变更：

~~~ts
interface BatchChanges {
  events?: DataCallbackChange[];
}
~~~

摘要：

- 近期刷新的批处理
- `create` + `update` 可以合并为一个 `create`，并携带最新的负载
- `create` + `delete` 可以从批次中移除
- 内部 `!nativeeditor_status` 会从负载中剥离

当一次用户操作可能产生大量更新时，请使用此方式。

## ID 重映射与后端职责 {#id-remapping-and-backend-responsibility}

创建操作通常以客户端临时 ID 开始。

- 在 `save` 模式下，后端响应应返回持久化 ID，以便 Scheduler 重新映射记录。
- 在 `batchSave` 模式下，没有逐项返回的途径。如果服务器分配 ID，请在持久化流程中显式处理重映射。

两种模式下后端职责保持不变：

- 验证传入的负载
- 执行权限控制
- 持久化权威 ID
- 返回您所选传输模式所需的数据结构

## 接下来阅读 {#what-to-read-next}

- [在 Vue Scheduler 中使用 Pinia](integrations/vue/state/pinia.md)
- [配置参考](integrations/vue/configuration-props.md)
- [Vue Scheduler 自定义](integrations/vue/customization-patterns.md)