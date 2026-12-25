---
title: "Angular Scheduler"
sidebar_label: Angular Scheduler
description: "공식 래퍼를 사용해 Angular에서 DHTMLX Scheduler를 설치, 구성, 사용하기."
image: /img/frameworks/angular.png
---

Angular Scheduler는 DHTMLX Scheduler의 공식 Angular 래퍼입니다. 전체 Scheduler 엔진에 대한 접근을 유지하면서 독립형(standalone) Angular 컴포넌트 API를 제공합니다.

## 래퍼가 제공하는 기능 {#what-you-get-with-the-wrapper}

- `events`, `date`, `view`, `config`, `templates`, `plugins`, `theme`, `locale`, `markers`, `views`, `xy` 및 `filter`를 위한 선언형 입력.
- `events` 입력을 통한 제어형 이벤트 동기화.
- `data.load`을 통한 Scheduler 관리 로딩(선택 사항).
- `data.save` 및 `data.batchSave`를 통한 변경 처리.
- `on<EventName>` 입력을 통한 Scheduler 이벤트 연결.
- `(ready)`를 통한 Angular 라이프사이클 접근과 `@ViewChild`를 통한 컴포넌트 인스턴스 접근.
- `templateComponent(...)`을 통한 템플릿 및 이벤트 박스의 Angular 컴포넌트 렌더링.
- 이벤트 편집과 확인을 위한 Angular 사용자 정의 라이트박스 및 모달 훅.

~~~ts
import { Component } from "@angular/core";
import { DhxSchedulerComponent, type Event } from "@dhx/angular-scheduler";

@Component({
  selector: "app-root",
  standalone: true,
  imports: [DhxSchedulerComponent],
  template: `
    <div style="height: 600px;">
      <dhx-scheduler [events]="events" view="week"></dhx-scheduler>
    </div>
  `,
})
export class AppComponent {
  events: Event[] = [
    {
      id: 1,
      text: "Planning",
      start_date: new Date("2026-05-18T09:00:00"),
      end_date: new Date("2026-05-18T10:30:00"),
    },
  ];
}
~~~

아키텍처와 기능 개요를 먼저 보려면 [Angular Scheduler 개요](integrations/angular/overview.md)를 읽으세요.

## 권장 학습 경로 {#recommended-learning-path}

래퍼를 처음 사용하는 경우 다음 순서를 따르세요:

1. 패키지 채널 선택과 임포트를 위한 [설치](integrations/angular/installation.md).
2. 첫 번째 Scheduler를 렌더링하기 위한 [빠른 시작](integrations/angular/quick-start.md).
3. 입력, 이벤트, 템플릿 및 데이터 콜백 세부 정보는 [구성 참조](integrations/angular/configuration-props.md).
4. 데이터 소유 모델을 선택하기 위한 [데이터 바인딩 및 상태 관리 기초](integrations/angular/state/state-management-basics.md).
5. [RxJS 통합 튜토리얼](integrations/angular/state/rxjs.md)에서 `BehaviorSubject` 및 `AsyncPipe`로 스토어 기반 패턴을 구현합니다.

## 래퍼와 저수준 JS 통합 비교 {#wrapper-vs-low-level-js-integration}

Angular 라이프사이클과 동기화 로직을 직접 관리하고 싶은 정도에 따라 통합 방식을 선택하세요.

- Angular 입력, 라이프사이클 통합, 래퍼가 관리하는 동기화가 필요하면 **공식 래퍼**(`@dhtmlx/trial-angular-scheduler` 또는 `@dhx/angular-scheduler`)를 사용하세요.
- 인스턴스 라이프사이클, 마크업, 수동 API 조율을 직접 제어하려는 경우에만 **저수준 JS 통합**을 사용하세요.

저수준 방식은 [Angular에서 dhtmlxScheduler 사용하기](integrations/angular/js-scheduler-angular.md)를 참조하세요.

## 데이터 및 상태 관리 진입점 {#data-and-state-management-entry-point}

스토어 또는 백엔드 동기화가 필요하다는 것을 이미 알고 있다면 상태 섹션부터 시작하세요:

- [데이터 및 상태 관리](integrations/angular/state.md)
- [데이터 바인딩 및 상태 관리 기초](integrations/angular/state/state-management-basics.md)
- [RxJS와 함께 Angular Scheduler 사용하기](integrations/angular/state/rxjs.md)

## 예제 및 평가 자료 {#examples-and-evaluation-resources}

래퍼의 실행 가능한 데모는 공개된 Angular Scheduler 예제에서 확인할 수 있습니다:

- [라이브 데모](https://dhtmlx.github.io/angular-scheduler-examples/)
- [GitHub 저장소](https://github.com/DHTMLX/angular-scheduler-examples)

Angular Scheduler를 평가 중이라면, 평가 페이지에서 평가 기간 동안 기술 지원에 접근할 수 있습니다. [설치](integrations/angular/installation.md)를 참조하세요.
