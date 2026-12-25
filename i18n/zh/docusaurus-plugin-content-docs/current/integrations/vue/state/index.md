---
title: "数据与状态管理"
description: "如何在 Vue Scheduler 中选择并实现由 Vue 管理或由 Scheduler 管理的数据流。"
---

本章节介绍如何使 Vue Scheduler 的数据与您的 Vue UI、store 及后端行为保持一致。

## 从这里开始 {#start-here}

请先阅读 [Vue Scheduler 中的数据绑定与状态管理](integrations/vue/state/state-management-basics.md)。

该指南涵盖：

- 以 Vue 状态或 store 作为数据来源
- 以 Scheduler 作为数据来源
- `data.save` 与 `data.batchSave` 回调约定

## 选择数据归属模型 {#pick-your-data-ownership-model}

在以下情况下，请使用**以 Vue 状态或 store 作为数据来源**：

- 周围的 Vue UI 必须反映 scheduler 的最新状态
- 您已将 Pinia 或其他 store 用作权威状态
- 可预测的单向更新比原始编辑吞吐量更重要

在以下情况下，请使用**以 Scheduler 作为数据来源**：

- 页面以 scheduler 为中心
- 更新量很大
- 您希望减少由 scheduler 端频繁变更引起的 store 更新

## Pinia 教程 {#pinia-tutorial}

如需以 store 驱动的实现方式（包含 `batchSave` 以及可选的 store 级撤销/重做），请使用 [在 Vue Scheduler 中使用 Pinia](integrations/vue/state/pinia.md)。

可运行的配套项目位于 [GitHub 上的 vue-scheduler-pinia-starter](https://github.com/DHTMLX/vue-scheduler-pinia-starter)。

## 最小入门模式 {#minimal-starter-pattern}

~~~ts
const data = {
  batchSave: schedulerStore.applyBatch(changes)
};
~~~

当一次 scheduler 操作可能产生大量事件更新时，请使用此模式。