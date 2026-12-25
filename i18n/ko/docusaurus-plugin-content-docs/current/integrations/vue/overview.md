---
title: Vue Scheduler 개요
sidebar_label: 개요
description: "Vue Scheduler의 아키텍처 수준 개요: 기능, 데이터 흐름, 리스너, 라이프사이클, 커스터마이징 확장 지점."
---

# Vue Scheduler 개요

Vue Scheduler는 DHTMLX Scheduler의 공식 Vue 래퍼입니다. Vue에 친숙한 컴포지션 패턴과 기반 Scheduler 엔진의 전체 기능을 결합합니다.

설치 방법을 먼저 알고 싶다면 [Vue Scheduler 빠른 시작](integrations/vue/quick-start.md)부터 시작하세요.

## 래퍼의 동작 방식 {#how-the-wrapper-works}

Vue Scheduler는 DHTMLX Scheduler 엔진을 감싼 래퍼입니다. 래퍼는 Vue 컴포넌트 API를 제공하지만, 스케줄러 동작과 저수준 메서드의 원천은 여전히 기반 엔진입니다.

래퍼 계층은 세 가지 일을 처리합니다:

- Vue 라이프사이클에 맞춰 Scheduler 인스턴스를 초기화하고 파기합니다
- 선택된 Vue 속성을 현재 Scheduler 인스턴스에 동기화합니다
- 래퍼 전용 확장 지점(`on<EventName>` 리스너, `@ready`, `customLightbox`, `eventBoxRenderer`, 컴포저블)을 노출합니다

즉, 대부분의 통합 작업은 선언적으로 처리하면서도 필요할 때는 `instance`로 내려갈 수 있습니다.

## 핵심 기능 {#core-capabilities}

래퍼는 기본적인 통합 시나리오와 고급 통합 시나리오를 모두 다룹니다:

- 속성을 이용한 선언적 설정(`events`, `date`, `view`, `config`, `templates`, `plugins`, `theme`, `locale`)
- `events`를 통한 제어된 이벤트 동기화
- `events`를 생략했을 때 `data.load`를 통한 Scheduler 주도 데이터 로딩
- `data.save`와 `data.batchSave`를 통한 변경 처리
- Vue `on<EventName>` 리스너와 `useSchedulerEvent`를 통한 콜백 연결
- `@ready`를 통한 일회성 라이프사이클 훅
- Vue 기반 커스터마이징 훅(`customLightbox`, `eventBoxRenderer`, `modals`)
- 반복 패턴을 위한 타입이 지정된 헬퍼와 컴포저블

## 시나리오: 기본 래퍼 설정 {#scenario-basic-wrapper-setup}

캘린더 데이터, 설정, 템플릿 커스터마이징에는 속성을 사용하세요.

~~~vue
<script setup lang="ts">
import {
  VueScheduler,
  defineSchedulerConfig,
  defineSchedulerTemplates,
  type Event
} from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

const events: Event[] = [
  {
    id: 1,
    text: "Planning",
    start_date: new Date("2026-05-18T09:00:00"),
    end_date: new Date("2026-05-18T10:30:00"),
    classname: "event-planning"
  }
];

const config = defineSchedulerConfig({
  first_hour: 8,
  last_hour: 20,
  time_step: 30
});

const templates = defineSchedulerTemplates({
  event_class: (_start, _end, event) => event.classname || ""
});
</script>

<template>
  <div :style="{ height: '600px' }">
    <VueScheduler
      :events="events"
      :date="new Date('2026-05-18T00:00:00')"
      view="week"
      :config="config"
      :templates="templates"
    />
  </div>
</template>
~~~

전체 속성 목록은 [구성 참조](integrations/vue/configuration-props.md)를 사용하세요.

## 데이터 소유 모델 선택 {#choose-a-data-ownership-model}

래퍼는 두 가지 주요 데이터 소유 모델을 지원합니다.

- **Vue 상태/스토어가 원본 데이터**: `events`를 전달하고, 편집은 `data.save` 또는 `data.batchSave`를 통해 처리하며, Vue 상태를 업데이트합니다.
- **Scheduler가 원본 데이터**: `events`를 생략하고, `data.load`를 통해 데이터를 로드하며, Scheduler와 백엔드가 데이터 라이프사이클을 관리하도록 합니다.

Vue가 데이터를 소유하는 경우, Scheduler 변경에 다른 Vue 컴포넌트가 반응할 수 있도록 타입이 지정된 `SerializedEvent[]` 상태를 사용하는 것이 좋습니다.

장단점과 콜백 계약은 [데이터 바인딩 및 상태 관리 기초](integrations/vue/state/state-management-basics.md)를 참고하세요.

## 이벤트와 시작 로직 처리 {#handle-events-and-startup-logic}

Scheduler 콜백에는 Vue `on<Eventname>` 리스너를 사용하고, 초기화 후 일회성 설정에는 `@ready`를 사용하세요.

~~~vue
<script setup lang="ts">
import type { SchedulerStatic } from "@dhtmlx/trial-vue-scheduler";

function beforeLightbox(eventId: string | number) {
  console.log("before lightbox", eventId);
  return true;
}

function onReady(instance: SchedulerStatic) {
  console.log("ready", instance);
}
</script>

<template>
  <VueScheduler :onBeforeLightbox="beforeLightbox" @ready="onReady" />
</template>
~~~

상호작용 동작에는 리스너를 사용하세요. 라이브 인스턴스가 필요한 초기화 로직에는 `@ready`를 사용하세요.

## 명령형 경계 넘기 {#cross-the-imperative-boundary}

속성으로 모델링하기 어려운 메서드가 필요하면 컴포넌트 ref를 사용하세요.

~~~vue
<script setup lang="ts">
import { onMounted, ref } from "vue";
import { VueScheduler, type VueSchedulerRef } from "@dhtmlx/trial-vue-scheduler";

const schedulerRef = ref<VueSchedulerRef | null>(null);

onMounted(() => {
  const scheduler = schedulerRef.value?.instance;
  schedulerRef.message({ 
    text:"Scheduler is mounted"
  });
});
</script>

<template>
  <VueScheduler ref="schedulerRef" />
</template>
~~~

`instance`를 통해 이벤트 데이터를 변경한다면 외부 상태도 동기화하세요. 그렇지 않으면 다음 제어 리스너가 그 변경 사항을 덮어쓸 수 있습니다.

## 고급 확장 지점 {#advanced-extension-points}

### 사용자 정의 라이트박스 컴포넌트 {#custom-lightbox-component}

내장 이벤트 폼을 Vue 컴포넌트로 교체하세요:

~~~vue
<VueScheduler :events="events" :customLightbox="CustomLightbox" :data="data" />
~~~

### 사용자 정의 이벤트 박스 렌더링 {#custom-event-box-rendering}

`eventBoxRenderer`를 사용해 Scheduler 이벤트 박스를 직접 렌더링하세요:

~~~ts
const eventBoxRenderer = ({ event }) => `#${event.id}: ${event.text}`;
~~~

### 사용자 정의 삭제 및 반복 확인 흐름 {#custom-delete-and-recurrence-confirmation-flow}

`modals`로 확인 대화를 재정의하세요:

~~~ts
const modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete ${event.text}?`)) callback();
  }
};
~~~

### 추가 Scheduler 뷰 {#extra-scheduler-views}

`views`를 사용해 [타임라인](views/timeline.md), [유닛](views/units.md), [그리드](views/grid.md) 뷰를 구성하고, 필요하면 `plugins`를 통해 필요한 플러그인을 활성화하세요.

## 관련 문서 {#related-articles}

- [구성 참조](integrations/vue/configuration-props.md)
- [커스터마이징 패턴](integrations/vue/customization-patterns.md)
- [데이터 바인딩 및 상태 관리 기초](integrations/vue/state/state-management-basics.md)
- [Pinia와 함께 Vue Scheduler 사용하기](integrations/vue/state/pinia.md)
- [DHTMLX Scheduler 가이드](guides.md)
