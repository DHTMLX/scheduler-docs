---
title: Pinia와 함께 Vue Scheduler 사용하기
sidebar_label: Pinia
description: "Vue Scheduler를 위한 단계별 Pinia 통합: 스토어 구조, 콜백 연결, 선택적인 스토어 수준 실행 취소/다시 실행."
---

# Vue Scheduler + Pinia 튜토리얼

이 튜토리얼은 Pinia를 사용하는 스토어 중심 Vue Scheduler 통합을 보여줍니다. 공개된 Vue 샘플과 같은 아키텍처를 따르며, 스토어가 `events`를 소유하고 래퍼 콜백이 Scheduler 편집 내용을 스토어로 다시 전달합니다.

## 사전 요구 사항 {#prerequisites}

- Vue 3 프로젝트
- Pinia 설치(또는 추가 권한)
- Vue Scheduler 패키지 설치
- [데이터 바인딩 및 상태 관리 기초](integrations/vue/state/state-management-basics.md)의 기본 내용 숙지

## 1. Pinia 설치 및 등록 {#1-install-and-register-pinia}

Pinia가 아직 설치되지 않았다면:

~~~bash
npm install pinia
~~~

`src/main.ts`에서 Pinia를 등록하세요:

~~~ts title="src/main.ts"
import { createApp } from "vue";
import { createPinia } from "pinia";
import App from "./App.vue";

createApp(App).use(createPinia()).mount("#app");
~~~

## 2. Vue Scheduler 설치 {#2-install-vue-scheduler}

[Vue Scheduler 설치 가이드](integrations/vue/installation.md)에 설명된 대로 Vue Scheduler를 설치하세요.

이 튜토리얼에서는 평가 패키지를 사용합니다:

~~~bash
npm install @dhtmlx/trial-vue-scheduler
~~~

또는

~~~bash
yarn add @dhtmlx/trial-vue-scheduler
~~~

이미 프로페셔널 패키지를 사용 중이라면 명령과 임포트에서 `@dhtmlx/trial-vue-scheduler`를 `@dhx/vue-scheduler`로 바꾸세요.

## 3. 데모 데이터 추가 {#3-add-demo-data}

`src/demoData.ts`를 만드세요:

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

## 4. 기본 Scheduler 스토어 생성 {#4-create-a-basic-scheduler-store}

`src/stores/schedulerStore.ts`를 만드세요:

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

이 스토어는 하나의 원본 데이터를 유지합니다:

- `events`가 정식 데이터입니다
- `date`와 `view`는 서로 독립적인 상태입니다
- `applyBatch`는 래퍼 콜백의 진입점입니다

## 5. 스토어 상태를 `VueScheduler`에 바인딩 {#5-bind-store-state-to-vuescheduler}

`src/components/Scheduler.vue`를 만드세요:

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

이것이 핵심 래퍼 연결입니다:

- 스토어 값 -> 래퍼 속성
- `batchSave` -> 스토어 액션
- 스토어 액션 -> 새 상태 -> 다시 래퍼 속성

## 6. 앱 셸에 Scheduler 렌더링 {#6-render-scheduler-in-the-app-shell}

`src/App.vue`를 교체하세요:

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

## 7. 데이터 흐름 확인 {#7-verify-the-data-flow}

예측 가능한 업데이트를 위해 다음 흐름을 사용하세요:

1. 스토어는 `events`, `date`, `view`를 노출합니다.
2. `VueScheduler`는 속성으로부터 렌더링합니다.
3. Scheduler에서 사용자가 편집하면 `data.batchSave`가 호출됩니다.
4. 스토어 액션(`applyBatch`)이 변경 사항을 병합합니다.
5. 업데이트된 상태가 다시 `VueScheduler`로 흘러갑니다.

스토어를 함께 업데이트하지 않은 채 인스턴스를 직접 변경하는 방식과 섞지 마세요.

## 8. (선택 사항) 스토어 수준 실행 취소/다시 실행 추가 {#8-optional-add-store-level-undoredo}

Pinia를 원본 데이터로 유지하면서 실행 취소/다시 실행을 사용하려면 이 방법을 사용하세요.

### 8.1 기록 버전 스토어로 교체 {#81-replace-the-store-with-a-history-version}

2단계의 스토어를 이 버전으로 교체하세요.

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

### 8.2 컴포넌트에 실행 취소/다시 실행 버튼 추가 {#82-add-undoredo-buttons-to-the-component}

`src/components/Scheduler.vue`를 업데이트하세요:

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

### 8.3 스토어 수준 기록을 사용하는 이유 {#83-why-this-uses-store-level-history}

스토어가 원본 데이터이므로 스토어 수준 기록을 사용합니다:

- Vue UI와 Scheduler가 같은 상태 전환을 통해 동기화를 유지합니다
- `maxHistory`가 메모리 사용량을 제한합니다
- 새로운 변경이 발생하면 다시 실행 기록이 자동으로 지워집니다
- 두 개의 독립된 기록 시스템을 피할 수 있습니다

## 결과 {#result}

이제 다음과 같은 Pinia 기반 통합이 완성되었습니다:

- Pinia가 `events`를 소유합니다
- `data.batchSave`가 Scheduler 편집 내용을 스토어에 적용합니다
- `VueScheduler`가 스토어 상태로부터 다시 렌더링합니다
- Scheduler 인스턴스로 소유권을 옮기지 않고도 실행 취소/다시 실행을 추가할 수 있습니다

## 자주 하는 실수 {#common-pitfalls}

- Scheduler 편집 후 오래된 API 스냅샷으로 스토어 상태를 교체하는 것
- `batchSave`가 더 적합한데도 대량 작업에 `data.save`를 사용하는 것
- 스토어 소유권과 인스턴스 직접 변경을 섞고 상태를 조정하지 않는 것

## GitHub 데모 저장소 {#github-demo-repository}

이 튜토리얼을 따라 만든 완전한 작동 프로젝트는 [GitHub에 제공됩니다](https://github.com/DHTMLX/vue-scheduler-pinia-starter).

## 다음으로 읽을 내용 {#what-to-read-next}

- [데이터 바인딩 및 상태 관리 기초](integrations/vue/state/state-management-basics.md)
- [구성 참조](integrations/vue/configuration-props.md)
- [Vue Scheduler 개요](integrations/vue/overview.md)
- [커스터마이징 패턴](integrations/vue/customization-patterns.md)