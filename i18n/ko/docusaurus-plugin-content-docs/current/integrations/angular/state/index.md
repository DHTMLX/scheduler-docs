---
title: "데이터 및 상태 관리"
description: "Angular Scheduler에서 Angular가 관리하는 데이터 흐름 또는 Scheduler가 관리하는 데이터 흐름을 선택하고 구현하는 방법."
---

이 섹션에서는 Angular Scheduler 데이터를 Angular UI, RxJS 스토어 및 백엔드 동작과 일관되게 유지하는 방법을 설명합니다.

## 시작하기 {#start-here}

먼저 [데이터 바인딩 및 상태 관리 기초](integrations/angular/state/state-management-basics.md)를 읽으세요.

해당 문서에서는 다음 내용을 설명합니다:

- Angular 상태/스토어를 원본 데이터(source of truth)로 사용하는 방식,
- Scheduler를 원본 데이터로 사용하는 방식,
- `data.save` 및 `data.batchSave` 콜백 계약.

## 데이터 소유 모델 선택하기 {#pick-your-data-ownership-model}

다음과 같은 경우 **Angular 상태 또는 스토어를 원본 데이터로 사용**하세요:

- 주변 Angular UI가 항상 Scheduler 상태를 반영해야 하는 경우,
- RxJS 서비스/스토어나 중앙 상태 레이어를 사용하는 경우,
- 원시 편집 처리량보다 예측 가능한 단방향 업데이트가 더 중요한 경우.

다음과 같은 경우 **Scheduler를 원본 데이터로 사용**하세요:

- 페이지가 Scheduler 중심인 경우,
- 업데이트 양이 많은 경우,
- Scheduler 측에서 발생하는 빈번한 변경으로 인한 애플리케이션 스토어의 잦은 갱신을 줄이고 싶은 경우.

## RxJS 튜토리얼 {#rxjs-tutorial}

`BehaviorSubject`, `AsyncPipe`, 실행 취소/다시 실행 및 `data.batchSave`를 기반으로 한 실용적인 스토어 기반 구현은 [RxJS와 함께 Angular Scheduler 사용하기](integrations/angular/state/rxjs.md)를 참조하세요.

## 최소 시작 패턴 {#minimal-starter-pattern}

~~~ts
readonly dataConfig: AngularSchedulerDataConfig = {
  batchSave: (changes) => this.schedulerState.applyBatch(changes),
};
~~~

`schedulerState`는 주입된 `schedulerStateService`입니다(서비스 구조는 [RxJS 튜토리얼](integrations/angular/state/rxjs.md) 참조). 한 번의 사용자 동작으로 많은 작업/링크 업데이트가 생성될 수 있는 경우 이 패턴을 사용하세요.

## 성능 참고 {#performance-note}

여러 업데이트가 있는 작업에는 건별 `data.save` 대신 `data.batchSave`를 사용하세요. 그래야 Angular 상태 업데이트가 그룹 단위 일괄 처리로 이루어집니다.

콜백 구조와 장단점은 [기초](integrations/angular/state/state-management-basics.md#callback-contracts)에 문서화되어 있습니다.
