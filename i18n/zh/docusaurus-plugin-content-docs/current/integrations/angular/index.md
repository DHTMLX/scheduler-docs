---
title: "Angular Scheduler"
sidebar_label: Angular Scheduler
description: "使用官方包装器在 Angular 中安装、配置和使用 DHTMLX Scheduler。"
image: /img/frameworks/angular.png
---

Angular Scheduler 是 DHTMLX Scheduler 的官方 Angular 包装器。它提供独立的 Angular 组件 API，同时保留对完整 Scheduler 引擎的访问。

## 包装器提供的功能 {#what-you-get-with-the-wrapper}

- 通过声明式输入设置 `events`、`date`、`view`、`config`、`templates`、`plugins`、`theme`、`locale`、`markers`、`views`、`xy` 和 `filter`。
- 通过 `events` 输入实现受控的事件同步。
- 通过 `data.load` 实现可选的、由 Scheduler 负责的数据加载。
- 通过 `data.save` 和 `data.batchSave` 处理变更。
- 通过 `on<EventName>` 输入绑定 Scheduler 事件。
- 通过 `(ready)` 访问 Angular 生命周期，通过 `@ViewChild` 访问组件实例。
- 通过 `templateComponent(...)` 在模板和事件框中渲染 Angular 组件。
- 用于事件编辑和确认的 Angular 自定义 lightbox 与模态框钩子。

~~~ts
import { Component } from "@angular/core";
import { DhxSchedulerComponent, type Event } from "@dhx/angular-scheduler";

@Component({
  selector: "app-root",
  standalone: true,
  imports: [DhxSchedulerComponent],
  template: `
    <div style="height: 600px;">
      <dhx-scheduler [events]="events" view="week"></dhx-scheduler>
    </div>
  `,
})
export class AppComponent {
  events: Event[] = [
    {
      id: 1,
      text: "Planning",
      start_date: new Date("2026-05-18T09:00:00"),
      end_date: new Date("2026-05-18T10:30:00"),
    },
  ];
}
~~~

如果你想先了解架构和功能概览，请阅读 [Angular Scheduler 概览](integrations/angular/overview.md)。

## 推荐学习路径 {#recommended-learning-path}

如果你是包装器的新用户，请按以下顺序学习：

1. [安装](integrations/angular/installation.md)：选择包渠道并了解导入方式。
2. [快速入门](integrations/angular/quick-start.md)：渲染你的第一个 Scheduler。
3. [配置参考](integrations/angular/configuration-props.md)：了解输入、事件、模板和数据回调的详细信息。
4. [Angular Scheduler 中的数据绑定与管理基础](integrations/angular/state/state-management-basics.md)：选择数据归属模型。
5. [在 Angular Scheduler 中使用 RxJS](integrations/angular/state/rxjs.md)：使用 `BehaviorSubject` 和 `AsyncPipe` 实现由 store 驱动的模式。

## 包装器与底层 JS 集成 {#wrapper-vs-low-level-js-integration}

请根据你希望自行管理多少 Angular 生命周期和同步逻辑来选择集成方式。

- 如果你需要 Angular 输入、生命周期集成以及由包装器管理的同步，请使用**官方包装器**（`@dhtmlx/trial-angular-scheduler` 或 `@dhx/angular-scheduler`）。
- 只有当你希望直接控制实例生命周期、标记以及手动 API 编排时，才使用**底层 JS 集成**。

如需底层方式，请参阅 [dhtmlxScheduler 与 Angular 集成指南](integrations/angular/js-scheduler-angular.md)。

## 数据与状态管理入口 {#data-and-state-management-entry-point}

如果你已经确定需要 store 或后端同步，请从状态管理部分开始：

- [数据与状态管理](integrations/angular/state.md)
- [Angular Scheduler 中的数据绑定与管理基础](integrations/angular/state/state-management-basics.md)
- [在 Angular Scheduler 中使用 RxJS](integrations/angular/state/rxjs.md)

## 示例与评估资源 {#examples-and-evaluation-resources}

浏览公开的 Angular Scheduler 示例，查看包装器的可运行演示：

- [在线演示](https://dhtmlx.github.io/angular-scheduler-examples/)
- [GitHub 仓库](https://github.com/DHTMLX/angular-scheduler-examples)

如果你正在评估 Angular Scheduler，评估页面提供评估期内的技术支持。请参阅 [安装](integrations/angular/installation.md)。
