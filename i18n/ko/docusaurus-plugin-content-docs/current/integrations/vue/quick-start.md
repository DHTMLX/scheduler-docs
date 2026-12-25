---
title: Vue Scheduler 빠른 시작
sidebar_label: 빠른 시작
description: "Vue 3 + Vite 앱에서 공식 Vue Scheduler 래퍼를 렌더링하는 단계별 가이드."
---

# Vue Scheduler 빠른 시작

:::note
이 튜토리얼은 DHTMLX Scheduler의 **Commercial, Enterprise, Ultimate** 에디션에 포함된 Vue 래퍼를 다룹니다.
**Individual** 또는 **GPL** 에디션을 사용 중이라면 대체 가이드를 따르세요:
[Vue로 시작하기](integrations/vue/js-scheduler-vue.md).
:::

**Vue Scheduler** 컴포넌트는 **DHTMLX Scheduler**의 공식 래퍼입니다.
이 가이드는 작은 Vue 3 + Vite 애플리케이션을 만들고, trial 패키지를 사용해 기본 Scheduler를 렌더링하는 과정을 안내합니다.

Vue가 처음이라면 공식 [Vue 문서](https://vuejs.org/guide/introduction.html)부터 시작하세요. 

이 튜토리얼을 따라 만든 완전한 작동 프로젝트는 [GitHub에서 확인할 수 있습니다](https://github.com/DHTMLX/vue-scheduler-quick-start).

## 사전 요구 사항 {#prerequisites}

- Node.js 설치
- npm 또는 Yarn
- Vue 3 프로젝트(이 페이지에서는 Vite로 만드는 방법을 보여줍니다)
- Vue Scheduler 패키지 접근 권한(평가 또는 프로페셔널)

## 1. Vue 3 프로젝트 생성 {#1-create-a-vue-3-project}

공식 Vue 스캐폴딩 도구로 프로젝트를 만드세요:

~~~bash
npm create vite@latest vue-scheduler-quick-start -- --template vue-ts
cd vue-scheduler-quick-start
npm install
~~~

Yarn을 사용한다면 설치 단계를 `yarn`으로 바꾸세요.

## 2. Vue Scheduler 설치 {#2-install-vue-scheduler}

[Vue Scheduler 설치 가이드](integrations/vue/installation.md)에 설명된 대로 Vue Scheduler를 설치하세요.

이 튜토리얼에서는 평가 패키지를 사용합니다:

평가판의 경우:

~~~bash
npm install @dhtmlx/trial-vue-scheduler
~~~

또는

~~~bash
yarn add @dhtmlx/trial-vue-scheduler
~~~

아래 예제는 평가 패키지를 사용합니다. 프로페셔널 패키지를 설치했다면 임포트를 `@dhx/vue-scheduler`로 바꾸세요.

## 3. 데모 데이터 추가 {#3-add-demo-data}

`src/demoData.ts` 파일을 만드세요:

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

## 4. Scheduler 컴포넌트 생성 {#4-create-a-scheduler-component}

`src/components/Scheduler.vue` 파일을 만드세요:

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

프로페셔널 패키지를 사용한다면 두 임포트를 모두 바꾸세요:

- `@dhtmlx/trial-vue-scheduler` -> `@dhx/vue-scheduler`
- `@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css` -> `@dhx/vue-scheduler/dist/vue-scheduler.css`

## 5. 앱 셸에 Scheduler 렌더링 {#5-render-scheduler-in-the-app-shell}

`src/App.vue`의 기본 내용을 교체하세요:

~~~vue title="src/App.vue"
<script setup lang="ts">
import Scheduler from "./components/Scheduler.vue";
</script>

<template>
  <Scheduler />
</template>
~~~

## 6. 앱 시작 {#6-start-the-app}

개발 서버를 실행하세요:

~~~bash
npm run dev
~~~

Vite가 출력하는 로컬 URL을 여세요. 데모 이벤트가 포함된 주간 뷰로 Scheduler가 렌더링된 것을 볼 수 있습니다.

## 7. (선택 사항) 로깅을 로컬 저장 처리로 교체 {#7-optional-replace-logging-with-local-save-handling}

백엔드나 스토어를 추가하기 전에 Scheduler 편집 내용과 Vue 상태를 동기화하고 싶을 때 사용하세요. `src/components/Scheduler.vue`를 업데이트하세요.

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

## 결과 {#result}

다음 기능을 갖춘 Vue 3 앱에서 공식 Vue Scheduler 래퍼가 렌더링됩니다:

- 반응형 `events` 속성
- 사용자 편집을 위한 `data.save` 콜백 연결

## GitHub 데모 저장소 {#github-demo-repository}

이 튜토리얼을 따라 만든 완전한 작동 프로젝트는 [GitHub에 제공됩니다](https://github.com/DHTMLX/vue-scheduler-quick-start).

## 다음으로 읽을 내용 {#what-to-read-next}

- [구성 참조](integrations/vue/configuration-props.md)
- [데이터 바인딩 및 상태 관리 기초](integrations/vue/state/state-management-basics.md)
- [커스터마이징 패턴](integrations/vue/customization-patterns.md)
