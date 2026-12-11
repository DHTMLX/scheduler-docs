---
title: Angular Scheduler 中的数据绑定与管理基础
sidebar_label: 基础
description: "选择正确的数据归属模型，实现回调约定，并避免 Angular Scheduler 中的同步陷阱。"
---

# Angular Scheduler 中的数据绑定与状态管理

Angular Scheduler 支持两种数据归属模型：

1. **以 Angular 状态作为数据源**（推荐用于大多数应用）。
2. **以 Scheduler 作为数据源**（面向特定页面，侧重性能）。

每个页面或功能区域选择一种模型，并保持一致。

## 以 Angular 状态或 Store 作为数据源 {#angular-state-or-store-as-source-of-truth}

在此模型中：

- 你的组件状态或 RxJS store 拥有 `events`。
- 包装器通过输入接收数组。
- 图表变更通过 `data.save` 或 `data.batchSave` 捕获。
- 回调更新你的状态/store，新的数组会重新流回 `<dhx-scheduler>`。

### 适用场景 {#best-for}

- 需要与图表保持同步的、带有工具栏/表单的 Angular 页面。
- 已围绕服务和 RxJS 构建的团队代码库。
- 可预测的状态转换以及更易于调试。

### 权衡 {#tradeoffs}

- 对于大量 scheduler 操作，应用状态更新较为频繁。
- 批量编辑期间的同步工作更为频繁。

### 应避免的反模式 {#anti-patterns-to-avoid}

- 通过 `instance` 修改数据，同时仍从 Angular 状态推送过期的 `events` 数组。
- 忽略 `data.save` / `data.batchSave`，并期望 scheduler 的编辑会自动保存到应用状态中。

### 完整流程示例（组件状态） {#full-flow-example-component-state}

~~~ts
import { Component } from "@angular/core";
import {
  DhxSchedulerComponent,
  type AngularSchedulerDataConfig,
  type Event,
} from "@dhtmlx/trial-angular-scheduler";

@Component({
  selector: "app-scheduler",
  standalone: true,
  imports: [DhxSchedulerComponent],
  template: `<dhx-scheduler [events]="events" [data]="dataConfig"></dhx-scheduler>`,
})
export class SchedulerComponent {
  events: Event[] = [
    {
      id: 1,
      text: "Planning",
      start_date: new Date("2026-05-18T09:00:00"),
      end_date: new Date("2026-05-18T10:30:00"),
    },
  ];

  dataConfig: AngularSchedulerDataConfig = {
    save: (entity, action, item, id) => {
      if (entity !== "event") return;

      if (action === "create") {
        this.events = [...this.events, item as Event];
        return;
      }

      if (action === "update") {
        this.events = this.events.map(event =>
          String(event.id) === String(id) ? { ...(item as Event) } : event
        );
        return;
      }

      if (action === "delete") {
        this.events = this.events.filter(event => String(event.id) !== String(id));
      }
    },
  };
}
~~~

## 以 Scheduler 作为数据源 {#scheduler-as-source-of-truth}

在此模型中，图表和后端拥有大部分运行时数据的生命周期。

### 适用场景 {#best-for-1}

- 超大型数据集。
- 以 scheduler 为中心的界面。
- 复杂或链式编辑，且频繁更新应用 store 的开销较大。

### 权衡 {#tradeoffs-1}

- 在 Angular 服务/组件中，对图表实时状态的可见性较低。
- 在混合使用偶发的输入更新与命令式操作时，需要额外的严谨性。

### 应避免的反模式 {#anti-patterns-to-avoid-1}

- 部分镜像且没有明确的协调方案。
- 在用户已在图表中修改数据后，又重新提交过期的服务器快照。

### 服务端传输示例 {#server-transport-example}

~~~ts
dataConfig = {
  save: async (entity: string, action: string, item: any, id: string | number) => {
    if (entity !== "event") return;

    if (action === "create") {
      const response = await fetch("/api/events", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(item),
      });

      const created = await response.json();
      return { id: created.id };
    }

    if (action === "update") {
      await fetch(`/api/events/${id}`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(item),
      });
      return;
    }

    if (action === "delete") {
      await fetch(`/api/events/${id}`, { method: "DELETE" });
    }
  },
};
~~~

如果后端在创建时替换临时 ID，请返回 `{ id: realId }`，以便 Scheduler 能够协调客户端与服务端的 ID。

## 回调约定 {#callback-contracts}

### `data.save` {#datasave}

`save` 会传递给 `scheduler.createDataProcessor(save)`，并接收每次变更的负载。

典型的函数结构：

~~~ts
(entity: string, action: string, data: any, id: string | number) => any
~~~

对于 Scheduler 事件的 CRUD：

- `entity` 为 `"event"`，
- `action` 为 `"create" | "update" | "delete"`，
- `data` 为已创建、已更新或已删除的事件，
- `id` 为受影响的事件 id。

### 使用 `data.batchSave` 进行批量更新 {#bulk-updates-with-databatchsave}

当短时间内发出大量变更时，`data.batchSave` 很有用。

在以下情况下使用它：

- 通过发送分组变更来减少请求数量。
- 在一个 reducer 或 store 事务中处理更新。

~~~ts
dataConfig = {
  batchSave: async changes => {
    await fetch("/api/events/batch", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(changes),
    });
  },
};
~~~

对于简单的逐次变更逻辑，请使用 `save`；对于分组同步，请使用 `batchSave`。

## 将数据加载到 Angular 状态 {#loading-data-into-angular-state}

在 Angular 驱动的模型中，Scheduler 从 Angular 状态获取数据。常见来源包括：

- 本地组件字段，
- 服务状态，
- RxJS store，
- API 调用。

### 本地状态来源 {#local-state-source}

~~~ts
events: Event[] = seedEvents;
date = new Date("2026-05-18T00:00:00");
view = "week";
~~~

~~~html
<dhx-scheduler [events]="events" [date]="date" [view]="view"></dhx-scheduler>
~~~

### RxJS store 来源 {#rxjs-store-source}

每个 store 都遵循相同的流程：

- observable 读取状态，
- `AsyncPipe` 解包视图模型，
- 输入属性将数据传递给 Scheduler，
- `data.save` 或 `data.batchSave` 调用 store 方法。

~~~html
@if (vm$ | async; as vm) {
  <dhx-scheduler
    [events]="vm.events"
    [date]="vm.date"
    [view]="vm.view"
    [data]="dataConfig">
  </dhx-scheduler>
}
~~~

完整示例请参阅 [在 Angular Scheduler 中使用 RxJS](integrations/angular/state/rxjs.md)。

### API 加载来源 {#api-loading-source}

~~~ts
async ngOnInit(): Promise<void> {
  const response = await fetch("/api/events");
  const payload = await response.json();
  this.events = payload.events || [];
}
~~~

当数据由 Angular 管理时，建议加载到 Angular 状态中，并将 `events` 传递给包装器。

## 以 Scheduler 作为数据源 {#scheduler-as-source-of-truth-1}

在此模式下，Angular 负责渲染组件，但不保存规范的事件状态。

### URL 传输示例 {#url-transport-example}

~~~html
<dhx-scheduler
  [data]="{
    load: '/api/scheduler/load',
    save: '/api/scheduler/save'
  }">
</dhx-scheduler>
~~~

### 回调传输示例 {#callback-transport-example}

~~~ts
dataConfig = {
  load: async () => {
    const response = await fetch("/api/scheduler/load");
    return response.json();
  },
  save: async (entity, action, item, id) => {
    await fetch("/api/scheduler/save", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ entity, action, item, id }),
    });
  },
};
~~~

当 Scheduler 可以作为主要运行时 store，且 Angular 不需要渲染每一次单独更新时，请使用此方法。

## 下一步 {#whats-next}

- [在 Angular Scheduler 中使用 RxJS](integrations/angular/state/rxjs.md)
- [Angular Scheduler 配置](integrations/angular/configuration-props.md)
- [服务端集成](guides/server-integration.md)
