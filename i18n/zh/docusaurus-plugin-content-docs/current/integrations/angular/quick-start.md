---
title: Angular Scheduler 快速入门
sidebar_label: 快速入门
description: "在独立 Angular 应用中渲染官方 Angular Scheduler 包装器的分步指南。"
---

# Angular Scheduler 快速入门

:::note
本教程适用于 DHTMLX Scheduler **Commercial、Enterprise 和 Ultimate** 版本中包含的 Angular 包装器。
如果你使用的是 **Individual** 或 **GPL** 版本，请参阅替代指南：
[如何在 Angular 中开始使用](integrations/angular/js-scheduler-angular.md)。
:::

本指南将在独立的 Angular 应用中渲染一个可用的 Angular Scheduler。它在专用的 Angular 组件中创建 Scheduler，并将该组件挂载到应用外壳中。

在 GitHub 上查看遵循本教程的 [完整可用项目](https://github.com/DHTMLX/angular-scheduler-quick-start)。

## 1. 创建 Angular 项目 {#1-create-an-angular-project}

使用 Angular CLI 创建一个独立的 Angular 应用：

~~~bash
ng new angular-scheduler-quick-start --standalone --routing=false --style=css
cd angular-scheduler-quick-start
~~~

如果尚未安装 Angular CLI，请先安装它（`npm install -g @angular/cli`）。

## 2. 安装 Angular Scheduler {#2-install-angular-scheduler}

按照 [安装指南](integrations/angular/installation.md) 中的说明安装 Angular Scheduler。

本教程使用评估包：

~~~bash
npm install @dhtmlx/trial-angular-scheduler
~~~

或

~~~bash
yarn add @dhtmlx/trial-angular-scheduler
~~~

如果你已在使用专业包，请在命令和导入中将 `@dhtmlx/trial-angular-scheduler` 替换为 `@dhx/angular-scheduler`。

## 3. 添加全局样式 {#3-add-global-styles}

打开 `src/styles.css`，并添加 Scheduler 样式：

~~~css title="src/styles.css"
@import "@dhtmlx/trial-angular-scheduler/dist/angular-scheduler.css";

html,
body {
  height: 100%;
  margin: 0;
}

app-root {
  display: block;
  height: 100vh;
}
~~~

本快速入门使用全局 CSS 导入，因此在 Scheduler 组件中无需 `ViewEncapsulation.None`。

如果你之后将 Scheduler CSS 导入或针对 Scheduler 内部类的覆盖样式移至组件样式表中，Angular 默认的样式封装可能会限定这些选择器的作用范围。在这种情况下，请在该组件上设置 `encapsulation: ViewEncapsulation.None`，或将样式保持为全局样式。

## 4. 添加演示数据 {#4-add-demo-data}

创建 `src/app/demo-data.ts`：

~~~ts title="src/app/demo-data.ts"
import type { Event } from "@dhtmlx/trial-angular-scheduler";

export const mainDate = new Date("2026-08-15T00:00:00Z");

export const schedulerEvents: Event[] = [
  { id: 1, start_date: new Date("2026-08-10T02:00:00Z"), end_date: new Date("2026-08-10T10:20:00Z"), text: "Product Strategy Hike" },
  { id: 2, start_date: new Date("2026-08-10T12:00:00Z"), end_date: new Date("2026-08-10T16:00:00Z"), text: "Agile Meditation and Release" },
  { id: 3, start_date: new Date("2026-08-11T06:00:00Z"), end_date: new Date("2026-08-11T11:00:00Z"), text: "Tranquil Tea Time" },
  { id: 4, start_date: new Date("2026-08-11T11:30:00Z"), end_date: new Date("2026-08-11T19:00:00Z"), text: "Sprint Review and Retreat" },
  { id: 5, start_date: new Date("2026-08-12T01:00:00Z"), end_date: new Date("2026-08-12T03:00:00Z"), text: "Kayaking Workshop" },
  { id: 6, start_date: new Date("2026-08-12T06:00:00Z"), end_date: new Date("2026-08-12T08:00:00Z"), text: "Stakeholder Sunset Yoga Session" },
  { id: 7, start_date: new Date("2026-08-12T07:00:00Z"), end_date: new Date("2026-08-12T12:00:00Z"), text: "Roadmap Alignment Walk" },
  { id: 8, start_date: new Date("2026-08-12T13:00:00Z"), end_date: new Date("2026-08-12T18:00:00Z"), text: "Mindful Team Building" },
  { id: 9, start_date: new Date("2026-08-13T01:00:00Z"), end_date: new Date("2026-08-13T18:00:00Z"), text: "Cross-Functional Expedition" },
  { id: 10, start_date: new Date("2026-08-13T14:00:00Z"), end_date: new Date("2026-08-13T20:00:00Z"), text: "User Feedback Picnic" },
  { id: 11, start_date: new Date("2026-08-14T03:00:00Z"), end_date: new Date("2026-08-14T08:00:00Z"), text: "Demo and Showcase" },
  { id: 12, start_date: new Date("2026-08-14T11:00:00Z"), end_date: new Date("2026-08-14T17:00:00Z"), text: "Quality Assurance Spa Day" },
  { id: 13, start_date: new Date("2026-08-15T01:00:00Z"), end_date: new Date("2026-08-15T03:00:00Z"), text: "Motion Cycling Adventure" },
  { id: 14, start_date: new Date("2026-08-15T10:00:00Z"), end_date: new Date("2026-08-15T16:00:00Z"), text: "Competitor Analysis Beach Day" },
  { id: 15, start_date: new Date("2026-08-16T02:00:00Z"), end_date: new Date("2026-08-16T06:00:00Z"), text: "Creativity Painting Retreat" },
];
~~~

## 5. 创建 Scheduler 组件 {#5-create-a-scheduler-component}

创建 `src/app/scheduler.component.ts`：

~~~ts title="src/app/scheduler.component.ts"
import { Component } from "@angular/core";
import {
  DhxSchedulerComponent,
  type AngularSchedulerDataConfig,
  type Event,
  type SchedulerConfig,
} from "@dhtmlx/trial-angular-scheduler";
import { mainDate, schedulerEvents } from "./demo-data";

@Component({
  selector: "app-scheduler",
  standalone: true,
  imports: [DhxSchedulerComponent],
  host: { style: "display:block;height:100%;" },
  template: `
    <dhx-scheduler
      [events]="events"
      [date]="date"
      [config]="config"
      [data]="dataConfig"
      view="week">
    </dhx-scheduler>
  `,
})
export class SchedulerComponent {
  events: Event[] = schedulerEvents;
  date = mainDate;

  config: SchedulerConfig = {
    first_hour: 6,
    last_hour: 22,
  };

  dataConfig: AngularSchedulerDataConfig = {
    save: (entity, action, data, id) => {
      console.log("[data.save]", entity, action, data, id);
    },
  };
}
~~~

## 6. 在应用外壳中渲染 Scheduler {#6-render-scheduler-in-the-app-shell}

替换 `src/app/app.ts`：

~~~ts title="src/app/app.ts"
import { Component } from "@angular/core";
import { SchedulerComponent } from "./scheduler.component";

@Component({
  selector: "app-root",
  standalone: true,
  imports: [SchedulerComponent],
  template: `<app-scheduler></app-scheduler>`,
})
export class App {}
~~~

如果你的 Angular 项目使用 `app.component.ts` 而不是 `app.ts`，请在那里应用相同的组件代码，并保持 `main.ts` 所要求的类名。

## 7. 启动应用 {#7-start-the-app}

~~~bash
ng serve
~~~

打开 `http://localhost:4200`。你应当看到以周视图渲染的 Scheduler，并显示演示事件。编辑操作将通过 `data.save` 记录。

如果你要将 Scheduler 添加到现有应用中，请保留当前的应用外壳，并将 `<app-scheduler>` 放置在目标页面或路由组件中。请确保父级布局为 Scheduler 区域提供高度。

## 可选：最简本地保存处理 {#optional-minimal-local-save-handling}

作为下一步，请将日志记录替换为本地数组同步：

~~~ts title="src/app/scheduler.component.ts"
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
~~~

对于分组更新，建议使用 `data.batchSave`，并在一次状态事务中处理所有变更。

## GitHub 演示仓库 {#github-demo-repository}

遵循本教程的完整可用项目 [在 GitHub 上提供](https://github.com/DHTMLX/angular-scheduler-quick-start)。

## 继续阅读 {#continue-with}

- [Angular Scheduler 概览](integrations/angular/overview.md)
- [配置参考](integrations/angular/configuration-props.md)
- [Angular Scheduler 中的数据绑定与管理基础](integrations/angular/state/state-management-basics.md)
