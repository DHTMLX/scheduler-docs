---
title: "데이터 및 상태 관리"
description: "Vue Scheduler에서 Vue가 관리하는 데이터 흐름과 Scheduler가 관리하는 데이터 흐름을 선택하고 구현하는 방법."
---

이 섹션은 Vue Scheduler 데이터를 Vue UI, 스토어, 백엔드 동작과 일관되게 유지하는 방법을 설명합니다.

## 시작하기 {#start-here}

먼저 [데이터 바인딩 및 상태 관리 기초](integrations/vue/state/state-management-basics.md)를 읽으세요.

해당 가이드는 다음 내용을 다룹니다:

- Vue 상태/스토어가 원본 데이터(source of truth)인 경우
- Scheduler가 원본 데이터(source of truth)인 경우
- `data.save` 및 `data.batchSave` 콜백 계약

## 데이터 소유 모델 선택 {#pick-your-data-ownership-model}

다음과 같은 경우 **Vue 상태 또는 스토어를 원본 데이터로 사용**하세요:

- 주변 Vue UI가 최신 스케줄러 상태를 반영해야 하는 경우
- 이미 Pinia나 다른 스토어를 권위 있는 상태로 사용하는 경우
- 원시 편집 처리량보다 예측 가능한 단방향 업데이트가 더 중요한 경우

다음과 같은 경우 **Scheduler를 원본 데이터로 사용**하세요:

- 페이지가 스케줄러 중심인 경우
- 업데이트 양이 많은 경우
- Scheduler 쪽의 잦은 변경에서 스토어 교체를 줄이고 싶은 경우

## Pinia 튜토리얼 {#pinia-tutorial}

`batchSave`를 사용한 스토어 기반 구현과 선택적인 스토어 수준 실행 취소/다시 실행은 [Pinia와 함께 Vue Scheduler 사용하기](integrations/vue/state/pinia.md)를 참고하세요.

실행 가능한 동반 프로젝트는 [GitHub의 vue-scheduler-pinia-starter](https://github.com/DHTMLX/vue-scheduler-pinia-starter)에 있습니다.

## 최소 시작 패턴 {#minimal-starter-pattern}

~~~ts
const data = {
  batchSave: schedulerStore.applyBatch(changes)
};
~~~

하나의 Scheduler 작업으로 여러 이벤트 업데이트가 발생할 수 있을 때 이 패턴을 사용하세요.