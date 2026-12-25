---
title: Vue Scheduler 快速入门
sidebar_label: 快速入门
description: "在 Vue 3 + Vite 应用中渲染官方 Vue Scheduler 封装的分步指南。"
---

# Vue Scheduler 快速入门

:::note
本教程涵盖 DHTMLX Scheduler **Commercial、Enterprise 和 Ultimate** 版本所包含的 Vue 封装。
如果您使用的是 **Individual** 或 **GPL** 版本，请按照替代指南操作：
[dhtmlxScheduler 与 Vue.js 集成指南](integrations/vue/js-scheduler-vue.md)。
:::

**Vue Scheduler** 组件是 **DHTMLX Scheduler** 的官方封装。
本指南将引导您创建一个小型 Vue 3 + Vite 应用，并使用 trial 包渲染一个基础的 Scheduler。

如果您是 Vue 新手，请先阅读官方 [Vue 文档](https://vuejs.org/guide/introduction.html)。 

查看 [GitHub 上遵循本教程的完整可运行项目](https://github.com/DHTMLX/vue-scheduler-quick-start)。

## 前提条件 {#prerequisites}

- 已安装 Node.js
- npm 或 Yarn
- Vue 3 项目（本页介绍如何使用 Vite 创建）
- Vue Scheduler 包的访问权限（评估版或专业版）

## 1. 创建 Vue 3 项目 {#1-create-a-vue-3-project}

使用官方 Vue 脚手架工具创建项目：

~~~bash
npm create vite@latest vue-scheduler-quick-start -- --template vue-ts
cd vue-scheduler-quick-start
npm install
~~~

如果您更喜欢 Yarn，请将安装步骤替换为 `yarn`。

## 2. 安装 Vue Scheduler {#2-install-vue-scheduler}

请按照 [Vue Scheduler 安装指南](integrations/vue/installation.md) 中的说明安装 Vue Scheduler。

本教程使用评估包：

评估版：

~~~bash
npm install @dhtmlx/trial-vue-scheduler
~~~

或

~~~bash
yarn add @dhtmlx/trial-vue-scheduler
~~~

以下示例使用评估包。如果您安装的是专业版包，请将导入替换为 `@dhx/vue-scheduler`。

## 3. 添加演示数据 {#3-add-demo-data}

创建 `src/demoData.ts`:

~~~ts title="src/demoData.ts"
import type { Event } from "@dhtmlx/trial-vue-scheduler";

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

## 4. 创建 Scheduler 组件 {#4-create-a-scheduler-component}

创建 `src/components/Scheduler.vue`:

~~~vue title="src/components/Scheduler.vue"
<script setup lang="ts">
import { ref } from "vue";
import {
  VueScheduler,
  type Event,
  type SchedulerConfig,
  type VueSchedulerDataConfig,
} from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";
import { mainDate, schedulerEvents } from "../demoData";

const events = ref<Event[]>(schedulerEvents);

const config: SchedulerConfig = {
  first_hour: 6,
  last_hour: 22,
};

const data: VueSchedulerDataConfig = {
  save: (entity, action, item, id) => {
    console.log("[data.save]", entity, action, item, id);
  },
};
</script>

<template>
  <div :style="{ height: '100vh', width: '100vw' }">
    <VueScheduler :events="events" :date="mainDate" view="week" :config="config" :data="data" />
  </div>
</template>
~~~

如果您使用专业版包，请同时替换两个导入：

- `@dhtmlx/trial-vue-scheduler` -> `@dhx/vue-scheduler`
- `@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css` -> `@dhx/vue-scheduler/dist/vue-scheduler.css`

## 5. 在应用外壳中渲染 Scheduler {#5-render-scheduler-in-the-app-shell}

将 `src/App.vue` 中的默认内容替换为：

~~~vue title="src/App.vue"
<script setup lang="ts">
import Scheduler from "./components/Scheduler.vue";
</script>

<template>
  <Scheduler />
</template>
~~~

## 6. 启动应用 {#6-start-the-app}

运行开发服务器：

~~~bash
npm run dev
~~~

打开 Vite 输出的本地 URL。您应该能看到以周视图渲染的 Scheduler，并显示演示事件。

## 7.（可选）用本地保存处理替换日志记录 {#7-optional-replace-logging-with-local-save-handling}

当您希望在添加后端或 store 之前，让 Vue 状态与 scheduler 的编辑保持同步时，请使用此方式。更新 `src/components/Scheduler.vue`。

~~~ts
const data: VueSchedulerDataConfig = {
  save: (entity, action, item, id) => {
    if (entity !== "event") return;

    if (action === "create") {
      events.value = [...events.value, item as Event];
      return;
    }

    if (action === "update") {
      events.value = events.value.map(event => (event.id === id ? { ...(item as Event) } : event));
      return;
    }

    if (action === "delete") {
      events.value = events.value.filter(event => event.id !== id);
    }
  }
};
~~~

## 结果 {#result}

您现在拥有一个 Vue 3 应用，其中渲染了官方 Vue Scheduler 封装，并具备以下功能：

- 响应式 `events` props
- 用于用户编辑的 `data.save` 回调绑定

## GitHub 演示仓库 {#github-demo-repository}

遵循本教程的完整可运行项目 [已在 GitHub 上提供](https://github.com/DHTMLX/vue-scheduler-quick-start)。

## 接下来阅读 {#what-to-read-next}

- [配置参考](integrations/vue/configuration-props.md)
- [Vue Scheduler 中的数据绑定与状态管理](integrations/vue/state/state-management-basics.md)
- [Vue Scheduler 自定义](integrations/vue/customization-patterns.md)
