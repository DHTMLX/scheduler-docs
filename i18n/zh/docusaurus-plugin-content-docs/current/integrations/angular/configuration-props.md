---
title: 在 Angular Scheduler 中使用 DHTMLX Scheduler 属性
sidebar_label: 配置
description: "Angular Scheduler 输入属性、输出、回调约定以及 Angular 专用模板/自定义辅助功能的完整参考。"
---

# 在 Angular Scheduler 中使用 DHTMLX Scheduler 属性

本页介绍 `@dhtmlx/trial-angular-scheduler` 和 `@dhx/angular-scheduler` 的公开包装器接口。

## 可用输入属性 {#available-inputs}

<table>
  <thead>
    <tr>
      <th>输入</th>
      <th>类型</th>
      <th>描述</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>`events`</td>
      <td>`Array<Event \| SerializedEvent>`</td>
      <td>在 Scheduler 中渲染的事件集合。</td>
    </tr>
    <tr>
      <td>`date`</td>
      <td>`Date \| string`</td>
      <td>用于渲染所选视图的活动日期。</td>
    </tr>
    <tr>
      <td>`view`</td>
      <td>`string`</td>
      <td>当前活动的 Scheduler 视图，默认值为 `"week"`。</td>
    </tr>
    <tr>
      <td>`markers`</td>
      <td>`Marker[]`</td>
      <td>时间标记和被阻止的时间段。</td>
    </tr>
    <tr>
      <td>`plugins`</td>
      <td>`SchedulerPlugins`</td>
      <td>插件激活映射，例如 `{ recurring: true, timeline: true }`。</td>
    </tr>
    <tr>
      <td>`data`</td>
      <td>`AngularSchedulerDataConfig \| null`</td>
      <td>传输回调：`load`、`save`、`batchSave`。</td>
    </tr>
    <tr>
      <td>`locale`</td>
      <td>`string \| Record<string, any>`</td>
      <td>语言环境名称或语言环境对象，默认值为 `"en"`。</td>
    </tr>
    <tr>
      <td>`theme`</td>
      <td>`string`</td>
      <td>Scheduler 皮肤名称，默认值为 `"terrace"`。</td>
    </tr>
    <tr>
      <td>`templates`</td>
      <td>`AngularSchedulerTemplates`</td>
      <td>合并到 `scheduler.templates` 中；模板函数可以返回 Angular 模板描述符。</td>
    </tr>
    <tr>
      <td>`config`</td>
      <td>`SchedulerConfig`</td>
      <td>合并到 `scheduler.config` 中。</td>
    </tr>
    <tr>
      <td>`xy`</td>
      <td>`SchedulerXY`</td>
      <td>合并到 `scheduler.xy` 的尺寸选项中。</td>
    </tr>
    <tr>
      <td>`filter`</td>
      <td>`EventFilter`</td>
      <td>用于筛选显示事件的谓词函数。</td>
    </tr>
    <tr>
      <td>`modals`</td>
      <td>`SchedulerModals \| null`</td>
      <td>覆盖内置的确认对话框。</td>
    </tr>
    <tr>
      <td>`eventBoxRenderer`</td>
      <td>`EventBoxRenderer \| null`</td>
      <td>事件框元素的自定义渲染器。</td>
    </tr>
    <tr>
      <td>`views`</td>
      <td>`SchedulerViewsProp`</td>
      <td>注册 Timeline、Units 或 Grid 视图配置。</td>
    </tr>
    <tr>
      <td>`customLightbox`</td>
      <td>`CustomLightboxConfig \| Type<any> \| null`</td>
      <td>用 Angular 组件替换内置的 lightbox。</td>
    </tr>
    <tr>
      <td>`on<EventName>`</td>
      <td>`SchedulerCallback`</td>
      <td>Scheduler 事件处理程序输入，例如 `[onViewChange]` 或 `[onBeforeLightbox]`。</td>
    </tr>
  </tbody>
</table>


## 输出与实例访问 {#output-and-instance-access}

### `(ready)` {#ready}

包装器在初始化和首次同步后会发出一次 `ready` 事件。

事件负载结构：

~~~ts
{ instance: SchedulerStatic }
~~~

~~~html
<dhx-scheduler [events]="events" (ready)="onReady($event)"></dhx-scheduler>
~~~

~~~ts
onReady(event: { instance: SchedulerStatic }): void {
  event.instance.setCurrentView(new Date(), "week");
}
~~~

### `instance` 通过 `@ViewChild` {#instance-via-viewchild}

当你需要直接的命令式访问时，请使用 `@ViewChild(DhxSchedulerComponent)`。

~~~ts
@ViewChild(DhxSchedulerComponent) schedulerComponent?: DhxSchedulerComponent;

showToday(): void {
  this.schedulerComponent?.instance?.setCurrentView(new Date(), "week");
}
~~~

## 数据集合与同步 {#data-collections-and-synchronization}

当 Angular 状态或 RxJS store 是你的数据源时，请使用 `events`。

~~~html
<dhx-scheduler [events]="events" [date]="date" [view]="view"></dhx-scheduler>
~~~

同步行为摘要：

- 常规变更的事件更新基于差异（diff），
- 当差异不安全或效率不高时，包装器可以重置并重新解析，
- Scheduler 本地创建的删除操作会在下一次受控的 `events` 输入时进行协调。

有关模型取舍，请参阅 [Angular Scheduler 中的数据绑定与管理基础](integrations/angular/state/state-management-basics.md)。

## 配置、模板、插件、主题、语言环境 {#config-templates-plugins-theme-locale}

使用这些输入属性进行声明式的 Scheduler 设置，而不是调用命令式的 `instance` 方法。

~~~ts
config = {
  first_hour: 7,
  last_hour: 21,
  time_step: 30,
};

templates = {
  event_class: (_start: Date, _end: Date, event: any) =>
    event.classname ? `event-${event.classname}` : "",
};

plugins = {
  recurring: true,
  timeline: true,
};
~~~

~~~html
<dhx-scheduler
  [config]="config"
  [templates]="templates"
  [plugins]="plugins"
  [locale]="locale"
  [theme]="theme">
</dhx-scheduler>
~~~


## 事件处理程序输入 {#event-handler-inputs}

将 Scheduler 事件处理程序作为 `on<EventName>` 输入传递。

~~~ts
onViewChange = (mode: string, date: Date) => {
  console.log("view changed", mode, date);
};

onBeforeLightbox = (eventId: string | number) => {
  console.log("opening editor", eventId);
  return true;
};
~~~

~~~html
<dhx-scheduler
  [events]="events"
  [onViewChange]="onViewChange"
  [onBeforeLightbox]="onBeforeLightbox">
</dhx-scheduler>
~~~

包装器为常见的 Scheduler 事件提供类型化输入，并通过底层 `attachEvent` API 应用它们。

## 数据传输：`load`、`save`、`batchSave` {#data-transport-load-save-batchsave}

`data` 输入的结构：

~~~ts
interface AngularSchedulerDataConfig {
  load?: string | ((scheduler: SchedulerStatic) => Event[] | SerializedEvent[] | { data?: Event[] | SerializedEvent[] } | Promise<Event[] | SerializedEvent[] | { data?: Event[] | SerializedEvent[] }>);
  save?: string | RouterFunction;
  batchSave?: (changes: BatchChanges) => void;
}
~~~

### `load` {#load}

- URL 字符串：包装器调用 Scheduler `scheduler.load(url)`
- 函数：包装器以 scheduler 实例调用它，并解析返回的同步/异步数据集。

~~~ts
dataConfig = {
  load: async () => {
    const response = await fetch("/api/scheduler");
    return response.json();
  },
};
~~~

`load` 用于初始加载。当 Scheduler 拥有实时运行时数据，或你希望包装器解析初始远程数据集时，请使用它。

### `save` {#save}

通过 Scheduler 数据处理（经由 `scheduler.createDataProcessor(save)`）接入的逐次变更回调或传输。

~~~ts
dataConfig = {
  save: (entity, action, data, id) => {
    console.log(entity, action, data, id);
  },
};
~~~

对于 Scheduler 事件的 CRUD 操作，`entity` 是 `"event"`，`action` 通常是 `"create"`、`"update"` 或 `"delete"`。

### `batchSave` {#batchsave}

用于短时间内多次变更的分组回调。

~~~ts
import type { BatchChanges } from "@dhx/angular-scheduler";

dataConfig = {
  batchSave: (changes: BatchChanges) => {
    if (changes.events?.length) {
      console.log("event changes", changes.events);
    }
  },
};
~~~

队列行为摘要：

- 在较短防抖窗口内的近实时批处理，
- 将 `create` 与 `update` 合并为一个 `create`，并使用最新的负载，
- 丢弃 `create` 与 `delete` 的配对操作，
- 从负载中去除内部 `!nativeeditor_status`。

## 自定义 Lightbox {#custom-lightbox}

使用 `customLightbox` 以 Angular 组件替换内置的事件 lightbox。

~~~ts
import { CustomLightboxComponent } from "./custom-lightbox.component";

customLightbox = CustomLightboxComponent;
~~~

~~~html
<dhx-scheduler [events]="events" [customLightbox]="customLightbox"></dhx-scheduler>
~~~

自定义组件会从包装器接收以下输入：

- `data`
- `onSave(updatedEvent)`
- `onCancel()`
- `onDelete()`
- `schedulerInstance`

你也可以传入一个配置对象：

~~~ts
customLightbox = {
  component: CustomLightboxComponent,
  inputs: {
    mode: "compact",
  },
};
~~~

## 模板与 Angular 组件 {#templates-and-angular-components}

模板函数可以返回常规字符串/HTML（Scheduler 的原生行为），也可以返回使用 `templateComponent(...)` 创建的 Angular 组件描述符。

~~~ts
import { templateComponent } from "@dhtmlx/trial-angular-scheduler";
import { EventTextTemplateComponent } from "./event-text-template.component";

templates = {
  event_text: (_start: Date, _end: Date, event: any) =>
    templateComponent(EventTextTemplateComponent, { event }),
};
~~~

可用于支持模板的 Scheduler 区域，例如事件文本、事件样式类、刻度和表头。

## 标记、筛选器、视图、模态框与事件框渲染 {#markers-filters-views-modals-and-event-box-rendering}

这些输入通常用于帮助自定义 Scheduler。

~~~html
<dhx-scheduler
  [events]="events"
  [markers]="markers"
  [filter]="eventFilter"
  [views]="views"
  [modals]="modals"
  [eventBoxRenderer]="eventBoxRenderer">
</dhx-scheduler>
~~~

说明：

- `filter` 接受 `(event: Event) => boolean` 函数或 `null`。
- `views` 注册 Timeline、Units 或 Grid 配置。
- `markers` 与 Scheduler 的标记时间段保持同步。
- `modals` 可以覆盖删除和重复事件的确认对话框。
- `eventBoxRenderer` 可以返回字符串、`HTMLElement` 或 Angular 模板描述符。

## 导出的类型与辅助函数 {#exported-types-and-helpers}

包装器包中有用的公开导出：

- `DhxSchedulerComponent`
- `DhxSchedulerModule`
- `templateComponent(...)`
- `isAngularTemplateRenderable(...)`
- `AngularSchedulerDataConfig`
- `AngularSchedulerEventHandlers`
- `BatchChanges`, `DataCallbackChange`
- `Event`, `SerializedEvent`
- `SchedulerConfig`, `SchedulerXY`, `SchedulerPlugins`
- `SchedulerViewsProp`, `TimelineViewConfig`, `UnitsViewConfig`, `GridViewConfig`
- `EventFilter`, `EventBoxRenderer`
- `CustomLightboxConfig`, `CustomLightboxProps`
- `SchedulerModals`
- `Marker`
- `SchedulerStatic`

### `Event` 与 `SerializedEvent` {#event-vs-serializedevent}

- **`Event`**：当应用状态存储 `Date` 对象时使用。
- **`SerializedEvent`**：当应用状态镜像带有字符串日期的 API 负载时使用。

每个界面选择一种表示形式，以保证差异对比、快照和后端负载的可预测性。

## 继续阅读 {#continue-with}

- [Angular Scheduler 概览](integrations/angular/overview.md)
- [Angular Scheduler 中的数据绑定与管理基础](integrations/angular/state/state-management-basics.md)
- [在 Angular Scheduler 中使用 RxJS](integrations/angular/state/rxjs.md)
- [dhtmlxScheduler 与 Angular 集成指南](integrations/angular/js-scheduler-angular.md)
