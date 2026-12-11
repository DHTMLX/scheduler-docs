---
title: "数据与状态管理"
description: "如何在 Angular Scheduler 中选择并实现由 Angular 管理或由 Scheduler 管理的数据流。"
---

本节说明如何使 Angular Scheduler 的数据与你的 Angular UI、RxJS store 以及后端行为保持一致。

## 从这里开始 {#start-here}

请先阅读 [Angular Scheduler 中的数据绑定与管理基础](integrations/angular/state/state-management-basics.md)。

该文章说明：

- 以 Angular 状态/store 作为数据源，
- 以 Scheduler 作为数据源，
- `data.save` 与 `data.batchSave` 回调约定。

## 选择数据归属模型 {#pick-your-data-ownership-model}

在以下情况下，请使用**以 Angular 状态或 store 作为数据源**：

- 周围的 Angular UI 必须始终反映 scheduler 的状态，
- 你使用的是 RxJS 服务/store 或集中式状态层，
- 可预测的单向更新比原始编辑吞吐量更重要。

在以下情况下，请使用**以 Scheduler 作为数据源**：

- 页面以 scheduler 为中心，
- 更新量很大，
- 你希望减少 scheduler 端频繁变更对应用 store 造成的变动。

## RxJS 教程 {#rxjs-tutorial}

请使用 [在 Angular Scheduler 中使用 RxJS](integrations/angular/state/rxjs.md)，获取一个实用的、由 store 驱动的实现，它围绕 `BehaviorSubject`、`AsyncPipe`、撤销/重做以及 `data.batchSave` 构建。

## 最小入门模式 {#minimal-starter-pattern}

~~~ts
readonly dataConfig: AngularSchedulerDataConfig = {
  batchSave: (changes) => this.schedulerState.applyBatch(changes),
};
~~~

其中 `schedulerState` 是注入的 `schedulerStateService`（服务结构请参阅 [RxJS 教程](integrations/angular/state/rxjs.md)）。当一次用户操作可能产生大量任务/链接更新时，请使用此模式。

## 性能说明 {#performance-note}

对于包含多个更新的操作，建议使用 `data.batchSave` 而非逐次变更的 `data.save`，以便 Angular 状态更新以分组批次的方式进行。

回调结构与权衡取舍见 [基础](integrations/angular/state/state-management-basics.md#callback-contracts)。
