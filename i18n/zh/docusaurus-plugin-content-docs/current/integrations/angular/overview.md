---
title: Angular Scheduler 概览
sidebar_label: 概览
description: "Angular Scheduler 的架构级概览：功能、数据流、事件、生命周期以及自定义模式。"
---

# Angular Scheduler 概览

Angular Scheduler 是 DHTMLX Scheduler 的官方 Angular 包装器。它将 Scheduler 作为 Angular 组件（`<dhx-scheduler>`）提供，具有类型化的输入/输出，并保留对底层 Scheduler 实例的访问。

如果你需要先完成安装和项目设置，请从 [Angular Scheduler 快速入门](integrations/angular/quick-start.md) 开始。


## 核心功能 {#core-capabilities}

该包装器同时适用于简单和高级的 Angular 集成：

- 通过 `events`、`date`、`view`、`config`、`templates`、`plugins`、`theme` 和 `locale` 进行声明式设置。
- 通过 `events` 实现受控的事件同步。
- 通过 `data.save` 和 `data.batchSave` 处理变更。
- 通过 `on<EventName>` 输入属性绑定回调。
- 通过 `(ready)` 发出生命周期信号，并可访问已初始化的 Scheduler 实例。
- 基于 Angular 的自定义钩子：`customLightbox`、`eventBoxRenderer`、`modals` 和 `templateComponent(...)`。
- 通过 `views` 注册额外的视图，用于 Timeline、Units 和 Grid 配置。

## 包装器基本用法 {#basic-wrapper-usage}

使用输入属性设置日历数据、配置和事件处理。

~~~ts
import { Component } from "@angular/core";
import {
  DhxSchedulerComponent,
  type AngularSchedulerDataConfig,
  type Event,
  type SchedulerConfig,
} from "@dhx/angular-scheduler";

@Component({
  selector: "app-scheduler",
  standalone: true,
  imports: [DhxSchedulerComponent],
  template: `
    <dhx-scheduler
      [events]="events"
      [date]="date"
      [config]="config"
      [data]="data"
      view="week">
    </dhx-scheduler>
  `,
})
export class SchedulerComponent {
  date = new Date("2026-05-18T00:00:00");
  events: Event[] = [
    {
      id: 1,
      text: "Planning",
      start_date: new Date("2026-05-18T09:00:00"),
      end_date: new Date("2026-05-18T10:30:00"),
    },
  ];

  config: SchedulerConfig = {
    first_hour: 8,
    last_hour: 20,
    time_step: 30,
  };

  data: AngularSchedulerDataConfig = {
    save: (entity, action, item, id) => {
      console.log("[scheduler save]", entity, action, item, id);
    },
  };
}
~~~

完整的输入属性列表，请参阅 [配置参考](integrations/angular/configuration-props.md)。

## 选择数据归属模型 {#choose-a-data-ownership-model}

包装器支持两种主要的数据归属模型。

- **以 Angular 状态或 store 作为数据源**：传入 `events`，通过 `data.save` 或 `data.batchSave` 处理编辑，并更新 Angular 状态。
- **以 Scheduler 作为数据源**：省略 `events`，通过 `data.load` 加载数据，并由 Scheduler 和你的后端管理实时数据的生命周期。

当数据由 Angular 管理时，建议使用带类型的 `SerializedEvent[]` 状态，以便应用的其他部分能够响应 Scheduler 的变更。

有关完整的数据归属指南，请参阅 [Angular Scheduler 中的数据绑定与管理基础](integrations/angular/state/state-management-basics.md)。

## 处理事件 {#handle-events}

使用 `on<EventName>` 输入属性处理 Scheduler 回调，使用 `(ready)` 进行初始化后的一次性设置。

~~~html
<dhx-scheduler
  [events]="events"
  [onBeforeLightbox]="beforeLightbox"
  (ready)="onReady($event)">
</dhx-scheduler>
~~~

~~~ts
import type { SchedulerStatic } from "@dhtmlx/trial-angular-scheduler";

beforeLightbox = (eventId: string | number) => {
  console.log("before lightbox", eventId);
  return true;
};

onReady(event: { instance: SchedulerStatic }): void {
  console.log("ready", event.instance);
}
~~~

事件输入用于交互行为。对于需要已初始化实例的逻辑，请使用 `(ready)`。

## ViewChild 访问与命令式边界 {#viewchild-access-and-imperative-boundaries}

当输入属性不够用时，可以通过 `@ViewChild` 访问包装器实例，然后使用 `.instance`。

~~~ts
import { Component, ViewChild } from "@angular/core";
import { DhxSchedulerComponent } from "@dhx/angular-scheduler";

export class DirectApiDemoComponent {
  @ViewChild(DhxSchedulerComponent) schedulerComponent?: DhxSchedulerComponent;

  showAlert(): void {
    this.schedulerComponent?.instance?.alert({
      title:"Alert",
      type:"alert-error",
      text:"You can't do this"
    });
  }
}
~~~

如果你通过 `instance` 修改事件数据，请保持 Angular 状态同步。否则，下一次受控的 `events` 更新可能会覆盖这些更改。

## 高级扩展点 {#advanced-extension-points}

### 自定义 lightbox 组件 {#custom-lightbox-component}

使用 `customLightbox` 以 Angular 组件替换内置的事件 lightbox。

~~~html
<dhx-scheduler [events]="events" [customLightbox]="CustomLightboxComponent"></dhx-scheduler>
~~~

自定义组件应接受 `data`、`onSave`、`onCancel` 和 `onDelete` 输入。

### 自定义事件框渲染 {#custom-event-box-rendering}

使用 `eventBoxRenderer` 自行渲染 Scheduler 事件框：

~~~ts
eventBoxRenderer = ({ event }) => `#${event.id}: ${event.text}`;
~~~

### 自定义删除与重复事件确认流程 {#custom-delete-and-recurrence-confirmation-flow}

使用 `modals` 覆盖确认对话框：

~~~ts
modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete ${event.text}?`)) callback();
  },
};
~~~

### 筛选 {#filtering}

使用 `filter` 输入属性指定应显示的事件：

~~~ts
...
query = "";
get eventFilter() {
  const value = this.query.trim().toLowerCase();
  return (event: Event) => !value || String(event.text || "").toLowerCase().includes(value);
}
~~~

~~~html
  <dhx-scheduler
    [events]="events"
    [filter]="eventFilter"
    [views]="views"
  ></dhx-scheduler>
~~~


### 额外的 Scheduler 视图 {#extra-scheduler-views}

使用 `views` 配置 [Timeline](views/timeline.md)、[Units](views/units.md) 或 [Grid](views/grid.md) 视图，并在需要时通过 `plugins` 启用所需插件。

## 相关文章 {#related-articles}

- [配置参考](integrations/angular/configuration-props.md)
- [Angular Scheduler 中的数据绑定与管理基础](integrations/angular/state/state-management-basics.md)
- [在 Angular Scheduler 中使用 RxJS](integrations/angular/state/rxjs.md)
- [dhtmlxScheduler 与 Angular 集成指南](integrations/angular/js-scheduler-angular.md)
