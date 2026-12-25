---
title: "Vue Scheduler"
sidebar_label: Vue Scheduler
description: "공식 래퍼를 사용하여 Vue에서 DHTMLX Scheduler를 설치, 구성 및 사용하기."
image: /img/frameworks/vue.png
---

Vue Scheduler는 DHTMLX Scheduler의 공식 Vue 래퍼입니다. Vue 3를 대상으로 하며, Vue에 친숙한 속성, 이벤트, 컴포저블을 추가하면서도 Scheduler API에 대한 전체 접근을 유지합니다.

## 래퍼의 제공 기능 {#what-you-get-with-the-wrapper}

- 속성을 통한 선언적 설정(`events`, `date`, `view`, `config`, `templates`, `plugins`, `theme`, `locale`, `markers`, `views`, `xy`, 그리고 `filter`.)
- 이벤트 데이터 동기화
- `on<EventName>` 속성을 통한 Scheduler 이벤트 연결
- `@ready`를 통한 Vue 라이프사이클 진입점
- 기반 `instance`에 대한 컴포넌트 ref 접근
- 일반적인 래퍼 작업을 위한 타입이 지정된 헬퍼 팩토리 및 컴포저블

~~~vue
<script setup lang="ts">
import VueScheduler from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";
</script>

<template>
  <div :style="{ height: '600px' }">
    <VueScheduler :events="events" />
  </div>
</template>
~~~

아키텍처와 기능 맵을 먼저 보고 싶다면 [Vue Scheduler 개요](integrations/vue/overview.md)를 읽으세요.

## 권장 학습 경로 {#recommended-learning-path}

래퍼를 처음 사용한다면 다음 순서를 따르세요:

1. 패키지 채널 선택과 임포트는 [설치](integrations/vue/installation.md)를 참고하세요
2. 첫 번째 Scheduler를 렌더링하려면 [빠른 시작](integrations/vue/quick-start.md)을 참고하세요
3. 속성과 콜백에 대한 자세한 내용은 [구성 참조](integrations/vue/configuration-props.md)를 참고하세요
4. 데이터 소유 모델을 선택하려면 [데이터 바인딩 및 상태 관리 기초](integrations/vue/state/state-management-basics.md)를 참고하세요
5. 스토어 중심 구현은 [Pinia 통합 튜토리얼](integrations/vue/state/pinia.md)를 참고하세요
6. 템플릿, 라이트박스, 구성 및 테마는 [커스터마이징 패턴](integrations/vue/customization-patterns.md)을 참고하세요

## 래퍼 대 저수준 JS 통합 {#wrapper-vs-low-level-js-integration}

라이프사이클과 동기화 로직을 직접 관리하고 싶은 정도에 따라 통합 경로를 선택하세요.

- Vue 속성/이벤트, 래퍼가 관리하는 동기화, 타입이 지정된 헬퍼 API가 필요하면 **공식 래퍼**(`@dhtmlx/trial-vue-scheduler` 또는 `@dhx/vue-scheduler`)를 사용하세요.
- 인스턴스 라이프사이클과 수동 API 조정을 직접 제어하고 싶을 때만 **저수준 JS 통합**을 사용하세요.

저수준 방식은 [dhtmlxScheduler와 Vue.js(저수준 통합)](integrations/vue/js-scheduler-vue.md)를 참고하세요.

## 데이터 및 상태 관리 진입점 {#data-and-state-management-entry-point}

스토어/백엔드 동기화가 필요하다는 것을 이미 알고 있다면 상태 섹션부터 시작하세요:

- [데이터 및 상태 관리](integrations/vue/state.md)
- [데이터 바인딩 및 상태 관리 기초](integrations/vue/state/state-management-basics.md)
- [Pinia와 함께 Vue Scheduler 사용하기](integrations/vue/state/pinia.md)

## 예제 및 평가 자료 {#examples-and-evaluation-resources}

래퍼의 실행 가능한 데모는 공개된 Vue Scheduler 예제에서 확인할 수 있습니다:

- [라이브 데모](https://dhtmlx.github.io/vue-scheduler-examples/) - 브라우저에서 실행되는 모든 래퍼 기능
- [GitHub 저장소](https://github.com/DHTMLX/vue-scheduler-examples) - 개요에서 참조되는 모든 샘플의 소스

최소 시작 프로젝트(각각 래퍼 기능 하나씩):

- [vue-scheduler-quick-start](https://github.com/DHTMLX/vue-scheduler-quick-start) - 가장 간단한 설정, [빠른 시작](integrations/vue/quick-start.md)과 일치
- [vue-scheduler-pinia-starter](https://github.com/DHTMLX/vue-scheduler-pinia-starter) - `batchSave`와 스토어 수준 실행 취소/다시 실행을 갖춘 Pinia 스토어, [Pinia 튜토리얼](integrations/vue/state/pinia.md)과 일치

Vue Scheduler를 평가하는 중이라면 평가 페이지에서 평가 기간 동안 기술 지원에 접근할 수 있습니다. [설치](integrations/vue/installation.md)를 참고하세요.