---
title: Vue Scheduler의 데이터 바인딩 및 상태 관리
sidebar_label: 기초
description: "Vue Scheduler의 데이터 소유 모델을 선택하고, 저장 콜백을 연결하며, 상태 동기화 함정을 피하는 방법."
---

# Vue Scheduler의 데이터 바인딩 및 상태 관리

이 가이드는 앱이 Scheduler 데이터를 어디에서 소유할지, 그리고 이벤트 편집을 어떻게 동기화할지 결정하는 데 도움을 줍니다. 페이지마다 하나의 소유 모델을 선택하고 일관되게 유지하세요.

Vue Scheduler는 두 가지 일반적인 모델을 지원합니다:

1. **Vue 상태/스토어를 원본 데이터로 사용**(대부분의 앱에 가장 좋은 기본값)
2. **Scheduler를 원본 데이터로 사용**(차트가 많은 페이지를 위한 성능 중심 방식)

## 멘탈 모델 {#mental-model}

래퍼는 속성을 실행 중인 Scheduler 인스턴스에 동기화합니다. 사용자가 이벤트를 편집하면 다음 중 무엇을 할지 결정해야 합니다:

- 래퍼 콜백이 Vue 상태를 업데이트하는 경우(Vue 소유 모델), 또는
- Scheduler/백엔드가 변경을 직접 처리하는 경우(Scheduler 소유 모델)

가장 큰 함정은 소유권이 섞이는 것입니다. Vue와 Scheduler 인스턴스가 둘 다 원본 데이터처럼 동작하면 오래된 데이터로 덮어쓰일 가능성이 큽니다.

## Vue 상태 또는 스토어를 원본 데이터로 사용 {#vue-state-or-store-as-source-of-truth}

이 모델에서는:

- Vue 상태(또는 예를 들어 Pinia)가 `events`를 소유합니다
- 래퍼는 속성을 통해 배열을 받습니다
- Scheduler 편집은 `data.save` 또는 `data.batchSave`를 통해 수집됩니다
- 콜백 핸들러가 상태를 업데이트합니다
- 업데이트된 상태가 다시 래퍼로 흘러갑니다

### 적합한 경우 {#best-for}

- Scheduler 상태를 반영해야 하는 주변 Vue UI가 있는 페이지
- 이미 Pinia나 중앙 집중식 상태 계층을 사용하는 앱
- 예측 가능한 단방향 데이터 흐름을 원하는 팀

### 장단점 {#tradeoffs}

- 무거운 작업에서 애플리케이션 상태 업데이트가 더 많습니다
- 하나의 Scheduler 작업에서 많은 편집이 일어날 때 동기화 작업이 더 많습니다

### 피해야 할 패턴 {#avoid-these-patterns}

- Vue 상태의 오래된 배열을 계속 전달하면서 `instance`를 통해 데이터를 변경하는 것
- 래퍼 콜백을 무시하고 Scheduler 편집 내용이 Vue 상태에 자동으로 저장되기를 기대하는 것

### 예시: 스토어/Vue 소유 흐름 {#example-storevue-owned-flow}

~~~vue
<script setup lang="ts">
import { ref } from "vue";
import VueScheduler, {
  type VueSchedulerDataConfig
} from "@dhtmlx/trial-vue-scheduler";

const events = ref<SerializedEvent[]>([]);

const data: VueSchedulerDataConfig = {
  save: (entity, action, item, id) => {
    if (entity === "event") {
      if (action === "create") events.value = [...events.value, item as Event];
      if (action === "update") events.value = events.value.map(t => String(t.id) === String(id) ? item as Event : t);
      if (action === "delete") events.value = events.value.filter(t => String(t.id) !== String(id));
    }
  }
};
</script>

<template>
  <VueScheduler :events="events" :data="data" />
</template>
~~~

여러 변경이 있는 작업에는 `data.batchSave`로 옮겨 가서 변경 사항을 그룹 배치로 적용하세요.

## Scheduler를 원본 데이터로 사용 {#scheduler-as-source-of-truth}

이 모델에서는 Scheduler와 백엔드가 대부분의 데이터 라이프사이클 작업을 소유합니다. Vue는 실시간 미러링을 덜 합니다.

### 적합한 경우 {#best-for-1}

- 매우 큰 데이터셋
- 대량 업데이트 흐름
- 외부 UI가 모든 실시간 변경을 즉시 알 필요가 없는 스케줄러 중심 페이지

### 장단점 {#tradeoffs-1}

- Vue 상태/스토어에서 Scheduler의 실시간 상태가 덜 보입니다
- 속성 스냅샷을 가끔 래퍼로 다시 전달하는 경우 더 엄격한 관리가 필요합니다

### 피해야 할 패턴 {#avoid-these-patterns-1}

- 조정 전략 없이 부분적으로 Vue 상태를 미러링하는 것
- 사용자가 Scheduler를 편집한 뒤 오래된 서버 스냅샷을 다시 전달하는 것

### 예시: Scheduler 소유 전송 {#example-scheduler-owned-transport}

~~~vue
<script setup lang="ts">
import VueScheduler from "@dhtmlx/trial-vue-scheduler";

const data = {
  load: "/api/scheduler/load",
  save: async (entity: string, action: string, payload: any, id: string | number) => {
    const response = await fetch(`/api/scheduler/${entity}`, {
      method: action === "delete" ? "DELETE" : "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ action, payload, id })
    });

    // Create handlers should return the persistent ID when backend remaps it.
    return await response.json();
  }
};
</script>

<template>
  <VueScheduler :data="data" />
</template>
~~~

## 콜백 계약 {#callback-contracts}

이 섹션은 두 소유 모델 모두에서 사용하는 래퍼 콜백 형태를 다룹니다.

### `data.save` {#datasave}

`save`는 `scheduler.createDataProcessor(save)`에 전달되며 한 번에 하나의 변경을 받습니다.

일반적인 함수 형태:

~~~ts
(entity: string, action: string, data: any, id: string | number) => any
~~~

변경이 대부분 단일하고 하나씩 처리하기 쉬운 경우 이 방식을 사용하세요.

### `data.batchSave` {#databatchsave}

`batchSave`는 `events`로 그룹화된 변경을 받습니다:

~~~ts
interface BatchChanges {
  events?: DataCallbackChange[];
}
~~~

요약:

- 가까운 시점의 플러시 배치 처리
- `create` + `update`는 최신 페이로드를 가진 하나의 `create`로 병합할 수 있습니다
- `create` + `delete`는 배치에서 제거할 수 있습니다
- 내부 `!nativeeditor_status`는 페이로드에서 제거됩니다

하나의 사용자 작업이 많은 업데이트를 만들 수 있을 때 이 방식을 사용하세요.

## ID 재매핑과 백엔드 책임 {#id-remapping-and-backend-responsibility}

생성 작업은 보통 임시 클라이언트 측 ID로 시작합니다.

- `save` 모드에서는 Scheduler가 레코드를 재매핑할 수 있도록 백엔드 응답이 영구 ID를 반환해야 합니다.
- `batchSave` 모드에서는 항목별 반환 경로가 없습니다. 서버가 ID를 할당한다면 영속화 작업 흐름에서 재매핑을 명시적으로 처리하세요.

두 모드 모두에서 백엔드 책임은 같습니다:

- 들어오는 페이로드 검증
- 권한 적용
- 권위 있는 ID 저장
- 선택한 전송 모드가 기대하는 데이터 구조 반환

## 다음으로 읽을 내용 {#what-to-read-next}

- [Pinia와 함께 Vue Scheduler 사용하기](integrations/vue/state/pinia.md)
- [구성 참조](integrations/vue/configuration-props.md)
- [커스터마이징 패턴](integrations/vue/customization-patterns.md)