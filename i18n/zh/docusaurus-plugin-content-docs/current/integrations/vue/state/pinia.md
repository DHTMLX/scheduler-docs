---
title: 在 Vue Scheduler 中使用 Pinia
sidebar_label: Pinia
description: "Vue Scheduler 的分步 Pinia 集成：store 结构、回调绑定以及可选的 store 级撤销/重做。"
---

# Vue Scheduler + Pinia 教程

本教程展示如何使用 Pinia 实现由 store 驱动的 Vue Scheduler 集成。它遵循与公开 Vue 示例相同的架构：store 持有 `events`，封装回调将 scheduler 中的编辑推回 store。

## 前提条件 {#prerequisites}

- Vue 3 项目
- 已安装 Pinia（或允许添加 Pinia）
- 已安装 Vue Scheduler 包
- 已阅读 [Vue Scheduler 中的数据绑定与状态管理](integrations/vue/state/state-management-basics.md)

## 1. 安装并注册 Pinia {#1-install-and-register-pinia}

如果尚未安装 Pinia:

~~~bash
npm install pinia
~~~

在 `src/main.ts` 中注册 Pinia:

~~~ts title="src/main.ts"
import { createApp } from "vue";
import { createPinia } from "pinia";
import App from "./App.vue";

createApp(App).use(createPinia()).mount("#app");
~~~

## 2. 安装 Vue Scheduler {#2-install-vue-scheduler}

请按照 [安装 Vue Scheduler](integrations/vue/installation.md) 中的说明安装 Vue Scheduler。

本教程使用评估包：

~~~bash
npm install @dhtmlx/trial-vue-scheduler
~~~

或

~~~bash
yarn add @dhtmlx/trial-vue-scheduler
~~~

如果您已在使用专业版包，请在命令和导入中将 `@dhtmlx/trial-vue-scheduler` 替换为 `@dhx/vue-scheduler`。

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

## 4. 创建基础 Scheduler store {#4-create-a-basic-scheduler-store}

创建 `src/stores/schedulerStore.ts`:

~~~ts title="src/stores/schedulerStore.ts"
import { defineStore } from "pinia";
import type { BatchChanges, Event } from "@dhtmlx/trial-vue-scheduler";
import { mainDate, schedulerEvents } from "../demoData";

type SchedulerView = "day" | "week" | "month";

const cloneDate = (value: Date | string | null | undefined): Date | string | null | undefined => {
  if (value instanceof Date) {
    return new Date(value.getTime());
  }
  return value;
};

const cloneEvent = (event: Event): Event => {
  const next: Event = { ...event };
  next.start_date = cloneDate(event.start_date) as Event["start_date"];
  next.end_date = cloneDate(event.end_date) as Event["end_date"];
  next.original_start = cloneDate(event.original_start) as Event["original_start"];
  return next;
};

const applyEventChange = (events: Event[], change: NonNullable<BatchChanges["events"]>[number]) => {
  if (change.action === "delete") {
    return events.filter(event => String(event.id) !== String(change.id));
  }

  const nextEvent = cloneEvent(change.data as Event);
  const exists = events.some(event => String(event.id) === String(change.id));

  if (change.action === "update") {
    return events.map(event => String(event.id) === String(change.id) ? { ...cloneEvent(event), ...nextEvent } : cloneEvent(event));
  }

  if (exists) {
    return events.map(event => String(event.id) === String(nextEvent.id) ? nextEvent : cloneEvent(event));
  }

  return [...events.map(cloneEvent), nextEvent];
};

export const useSchedulerStore = defineStore("scheduler", {
  state: () => ({
    events: schedulerEvents.map(cloneEvent),
    date: mainDate,
    view: "week" as SchedulerView,
  }),
  actions: {
    setView(view: SchedulerView) {
      if (this.view === view) {
        return;
      }
      this.view = view;
    },
    setDate(date: Date) {
      if (+this.date === +date) {
        return;
      }
      this.date = new Date(date.getTime());
    },
    applyBatch(changes: BatchChanges) {
      if (!changes.events?.length) {
        return;
      }

      this.events = changes.events.reduce(
        (nextEvents, change) => applyEventChange(nextEvents, change),
        this.events.map(cloneEvent)
      );
    },
  }
});
~~~

该 store 只保留一个数据来源：

- `events` 是规范数据
- `date` 与 `view` 是相互独立的状态
- `applyBatch` 是封装回调的入口点

## 5. 将 store 状态绑定到 `VueScheduler` {#5-bind-store-state-to-vuescheduler}

创建 `src/components/Scheduler.vue`:

~~~vue title="src/components/Scheduler.vue"
<script setup lang="ts">
import { computed } from "vue";
import { storeToRefs } from "pinia";
import { VueScheduler } from "@dhtmlx/trial-vue-scheduler";
import type { SchedulerXY } from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

import { useSchedulerStore } from "../stores/schedulerStore";

const schedulerStore = useSchedulerStore();
const { events, date, view } = storeToRefs(schedulerStore);

const data = {
  batchSave: schedulerStore.applyBatch
};

const xy: SchedulerXY = {
  nav_height: 0
};

const formattedDate = computed(() =>
  date.value.toLocaleDateString(undefined, {
    weekday: "short",
    year: "numeric",
    month: "short",
    day: "numeric"
  })
);

function addDate(step: number) {
  const next = new Date(date.value);
  if (view.value === "day") {
    next.setDate(next.getDate() + step);
  } else if (view.value === "week") {
    next.setDate(next.getDate() + step * 7);
  } else {
    next.setMonth(next.getMonth() + step);
  }
  schedulerStore.setDate(next);
}
</script>

<template>
  <section class="demo-panel">
    <div class="demo-toolbar timeline-toolbar">
      <button :class="{ active: view === 'day' }" type="button" @click="schedulerStore.setView('day')">
        Day
      </button>
      <button :class="{ active: view === 'week' }" type="button" @click="schedulerStore.setView('week')">
        Week
      </button>
      <button :class="{ active: view === 'month' }" type="button" @click="schedulerStore.setView('month')">
        Month
      </button>
      <span class="toolbar-spacer" />
      <span class="toolbar-date">{{ formattedDate }}</span>
      <span class="toolbar-spacer" />
      <button type="button" @click="addDate(-1)">&lt;</button>
      <button type="button" @click="schedulerStore.setDate(new Date())">Today</button>
      <button type="button" @click="addDate(1)">&gt;</button>
    </div>

    <VueScheduler :events="events" :date="date" :view="view" :data="data" :xy="xy" />
  </section>
</template>
~~~

这是封装的核心绑定逻辑：

- store 的值 -> 封装 props
- `batchSave` -> store action
- store action -> 新状态 -> 再次作为封装 props

## 6. 在应用外壳中渲染 Scheduler {#6-render-scheduler-in-the-app-shell}

将 `src/App.vue` 替换为：

~~~vue title="src/App.vue"
<script setup lang="ts">
import Scheduler from './components/Scheduler.vue'
</script>

<template>
  <div :style="{ height: '100vh', width: '100vw' }">
    <Scheduler />
  </div>
</template>
~~~

## 7. 验证数据流 {#7-verify-the-data-flow}

使用以下流程以获得可预测的更新：

1. store 暴露 `events`、`date` 和 `view`。
2. `VueScheduler` 根据 props 进行渲染。
3. 用户在 scheduler 中的编辑会触发 `data.batchSave`。
4. store action（`applyBatch`）合并这些变更。
5. 更新后的状态回流到 `VueScheduler`。

除非您同时更新 store，否则请勿将其与直接修改实例的方式混用。

## 8.（可选）添加 store 级撤销/重做 {#8-optional-add-store-level-undoredo}

如果您希望在保持 Pinia 作为数据来源的同时支持撤销/重做，请使用此方式。

### 8.1 将 store 替换为带历史记录的版本 {#81-replace-the-store-with-a-history-version}

将第 2 步中的 store 替换为此版本。

~~~ts title="src/stores/schedulerStore.ts"
import { defineStore } from "pinia";
import type { BatchChanges, Event } from "@dhtmlx/trial-vue-scheduler";
import { mainDate, schedulerEvents } from "../demoData";

type SchedulerView = "day" | "week" | "month";

type Snapshot = {
  events: Event[];
  date: Date;
  view: SchedulerView;
};

type HistoryState = {
  events: Event[];
  date: Date;
  view: SchedulerView;
  past: Snapshot[];
  future: Snapshot[];
  maxHistory: number;
};

const cloneDate = (value: Date | string | null | undefined): Date | string | null | undefined => {
  if (value instanceof Date) {
    return new Date(value.getTime());
  }
  return value;
};

const cloneEvent = (event: Event): Event => {
  const next: Event = { ...event };
  next.start_date = cloneDate(event.start_date) as Event["start_date"];
  next.end_date = cloneDate(event.end_date) as Event["end_date"];
  next.original_start = cloneDate(event.original_start) as Event["original_start"];
  return next;
};

const createSnapshot = (state: HistoryState): Snapshot => ({
  events: state.events.map(cloneEvent),
  date: new Date(state.date.getTime()),
  view: state.view
});

const applyEventChange = (events: Event[], change: NonNullable<BatchChanges["events"]>[number]) => {
  if (change.action === "delete") {
    return events.filter(event => String(event.id) !== String(change.id));
  }

  const nextEvent = cloneEvent(change.data as Event);
  const exists = events.some(event => String(event.id) === String(change.id));

  if (change.action === "update") {
    return events.map(event => String(event.id) === String(change.id) ? { ...cloneEvent(event), ...nextEvent } : cloneEvent(event));
  }

  if (exists) {
    return events.map(event => String(event.id) === String(nextEvent.id) ? nextEvent : cloneEvent(event));
  }

  return [...events.map(cloneEvent), nextEvent];
};

export const useSchedulerStore = defineStore("scheduler", {
  state: () => ({
    events: schedulerEvents.map(cloneEvent),
    date: mainDate,
    view: "week" as SchedulerView,
    past: [] as Snapshot[],
    future: [] as Snapshot[],
    maxHistory: 50
  }),
  getters: {
    canUndo: state => state.past.length > 0,
    canRedo: state => state.future.length > 0
  },
  actions: {
    pushHistory() {
      this.past = [...this.past, createSnapshot(this)];
      if (this.past.length > this.maxHistory) {
        this.past = this.past.slice(this.past.length - this.maxHistory);
      }
      this.future = [];
    },
    restoreSnapshot(snapshot: Snapshot) {
      this.events = snapshot.events.map(cloneEvent);
      this.date = new Date(snapshot.date.getTime());
      this.view = snapshot.view;
    },
    setView(view: SchedulerView) {
      if (this.view === view) {
        return;
      }
      this.pushHistory();
      this.view = view;
    },
    setDate(date: Date) {
      if (+this.date === +date) {
        return;
      }
      this.pushHistory();
      this.date = new Date(date.getTime());
    },
    applyBatch(changes: BatchChanges) {
      if (!changes.events?.length) {
        return;
      }

      this.pushHistory();
      this.events = changes.events.reduce(
        (nextEvents, change) => applyEventChange(nextEvents, change),
        this.events.map(cloneEvent)
      );
    },
    undo() {
      if (this.past.length === 0) {
        return;
      }

      const previous = this.past[this.past.length - 1];
      const current = createSnapshot(this);

      this.past = this.past.slice(0, -1);
      this.future = [current, ...this.future];
      this.restoreSnapshot(previous);
    },
    redo() {
      if (this.future.length === 0) {
        return;
      }

      const next = this.future[0];
      const current = createSnapshot(this);

      this.future = this.future.slice(1);
      this.past = [...this.past, current];
      if (this.past.length > this.maxHistory) {
        this.past = this.past.slice(this.past.length - this.maxHistory);
      }
      this.restoreSnapshot(next);
    }
  }
});
~~~

### 8.2 为组件添加撤销/重做按钮 {#82-add-undoredo-buttons-to-the-component}

更新 `src/components/Scheduler.vue`:

~~~vue title="src/components/Scheduler.vue"
<script setup lang="ts">
import { computed } from "vue";
import { storeToRefs } from "pinia";
import { VueScheduler } from "@dhtmlx/trial-vue-scheduler";
import type { SchedulerXY } from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

import { useSchedulerStore } from "../stores/schedulerStore";

const schedulerStore = useSchedulerStore();
const { events, date, view, canUndo, canRedo } = storeToRefs(schedulerStore);

const data = {
  batchSave: schedulerStore.applyBatch
};

const xy: SchedulerXY = {
  nav_height: 0
};

const formattedDate = computed(() =>
  date.value.toLocaleDateString(undefined, {
    weekday: "short",
    year: "numeric",
    month: "short",
    day: "numeric"
  })
);

function addDate(step: number) {
  const next = new Date(date.value);
  if (view.value === "day") {
    next.setDate(next.getDate() + step);
  } else if (view.value === "week") {
    next.setDate(next.getDate() + step * 7);
  } else {
    next.setMonth(next.getMonth() + step);
  }
  schedulerStore.setDate(next);
}
</script>

<template>
  <section class="demo-panel" data-cy="state-management-demo">
    <div class="demo-toolbar timeline-toolbar">
      <button data-cy="state-undo" type="button" :disabled="!canUndo" @click="schedulerStore.undo()">Undo</button>
      <button data-cy="state-redo" type="button" :disabled="!canRedo" @click="schedulerStore.redo()">Redo</button>
      <button data-cy="view-day" :class="{ active: view === 'day' }" type="button" @click="schedulerStore.setView('day')">
        Day
      </button>
      <button data-cy="view-week" :class="{ active: view === 'week' }" type="button" @click="schedulerStore.setView('week')">
        Week
      </button>
      <button data-cy="view-month" :class="{ active: view === 'month' }" type="button" @click="schedulerStore.setView('month')">
        Month
      </button>
      <span class="toolbar-spacer" />
      <span class="toolbar-date">{{ formattedDate }}</span>
      <span class="toolbar-spacer" />
      <button data-cy="state-prev" type="button" @click="addDate(-1)">&lt;</button>
      <button data-cy="state-today" type="button" @click="schedulerStore.setDate(new Date())">Today</button>
      <button data-cy="state-next" type="button" @click="addDate(1)">&gt;</button>
    </div>

    <VueScheduler :events="events" :date="date" :view="view" :data="data" :xy="xy" />
  </section>
</template>
~~~

### 8.3 为何此处使用 store 级历史记录 {#83-why-this-uses-store-level-history}

此处使用 store 级历史记录，因为 store 是数据来源：

- Vue UI 与 scheduler 通过相同的状态转换保持同步
- `maxHistory` 可限制内存占用
- 任何新的变更都会自动清除重做历史
- 您无需维护两套独立的历史系统

## 结果 {#result}

现在，您已拥有基于 Pinia 的集成，其中：

- Pinia 持有 `events`
- `data.batchSave` 将 Scheduler 的编辑应用到 store
- `VueScheduler` 根据 store 状态重新渲染
- 无需将所有权切换到 Scheduler 实例，即可添加撤销/重做

## 常见陷阱 {#common-pitfalls}

- 在 Scheduler 编辑之后，用过时的 API 快照替换 store 状态
- 在 `batchSave` 更合适的情况下，仍对大量操作使用 `data.save`
- 混用 store 所有权与直接实例修改，且未协调状态

## GitHub 演示仓库 {#github-demo-repository}

遵循本教程的完整可运行项目 [已在 GitHub 上提供](https://github.com/DHTMLX/vue-scheduler-pinia-starter)。

## 接下来阅读 {#what-to-read-next}

- [Vue Scheduler 中的数据绑定与状态管理](integrations/vue/state/state-management-basics.md)
- [配置参考](integrations/vue/configuration-props.md)
- [Vue Scheduler 概览](integrations/vue/overview.md)
- [Vue Scheduler 自定义](integrations/vue/customization-patterns.md)