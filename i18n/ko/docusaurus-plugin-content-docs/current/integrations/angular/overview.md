---
title: Angular Scheduler 개요
sidebar_label: 개요
description: "Angular Scheduler 아키텍처 개요: 기능, 데이터 흐름, 이벤트, 라이프사이클 및 사용자 정의 패턴."
---

# Angular Scheduler 개요

Angular Scheduler는 DHTMLX Scheduler의 공식 Angular 래퍼입니다. Scheduler를 타입이 지정된 입력/출력을 갖는 Angular 컴포넌트(`<dhx-scheduler>`)로 제공하며, 기본 Scheduler 인스턴스에 대한 접근을 유지합니다.

설치와 프로젝트 설정이 먼저 필요하면 [Angular Scheduler 빠른 시작](integrations/angular/quick-start.md)부터 시작하세요.


## 핵심 기능 {#core-capabilities}

래퍼는 간단한 통합과 고급 통합 모두를 위해 만들어졌습니다:

- `events`, `date`, `view`, `config`, `templates`, `plugins`, `theme`, `locale`를 사용한 선언형 설정.
- `events`을 통한 제어형 이벤트 동기화.
- `data.save` 및 `data.batchSave`를 통한 변경 처리.
- `on<EventName>` 입력을 통한 콜백 연결.
- `(ready)`를 통한 라이프사이클 신호와 초기화된 Scheduler 인스턴스에 대한 접근.
- Angular 기반 사용자 정의 훅: `customLightbox`, `eventBoxRenderer`, `modals` 및 `templateComponent(...)`.
- `views`를 통해 Timeline, Units 및 Grid 구성을 위한 추가 뷰 등록.

## 기본 래퍼 사용법 {#basic-wrapper-usage}

달력 데이터, 구성 및 이벤트 처리에는 입력을 사용하세요.

~~~ts
import { Component } from "@angular/core";
import {
  DhxSchedulerComponent,
  type AngularSchedulerDataConfig,
  type Event,
  type SchedulerConfig,
} from "@dhx/angular-scheduler";

@Component({
  selector: "app-scheduler",
  standalone: true,
  imports: [DhxSchedulerComponent],
  template: `
    <dhx-scheduler
      [events]="events"
      [date]="date"
      [config]="config"
      [data]="data"
      view="week">
    </dhx-scheduler>
  `,
})
export class SchedulerComponent {
  date = new Date("2026-05-18T00:00:00");
  events: Event[] = [
    {
      id: 1,
      text: "Planning",
      start_date: new Date("2026-05-18T09:00:00"),
      end_date: new Date("2026-05-18T10:30:00"),
    },
  ];

  config: SchedulerConfig = {
    first_hour: 8,
    last_hour: 20,
    time_step: 30,
  };

  data: AngularSchedulerDataConfig = {
    save: (entity, action, item, id) => {
      console.log("[scheduler save]", entity, action, item, id);
    },
  };
}
~~~

전체 입력 목록은 [구성 참조](integrations/angular/configuration-props.md)를 사용하세요.

## 데이터 소유 모델 선택하기 {#choose-a-data-ownership-model}

래퍼는 두 가지 주요 데이터 소유 모델을 지원합니다.

- **Angular 상태 또는 스토어를 원본 데이터(source of truth)로 사용**: `events`을 전달하고, `data.save` 또는 `data.batchSave`을 통해 편집을 처리한 다음, Angular 상태를 업데이트합니다.
- **Scheduler를 원본 데이터로 사용**: `events`을 생략하고, `data.load`를 통해 데이터를 로드하며, Scheduler와 백엔드가 실시간 데이터 라이프사이클을 관리하도록 합니다.

Angular가 데이터를 소유하는 경우에는, 애플리케이션의 나머지 부분이 Scheduler 변경에 반응할 수 있도록 타입이 지정된 `SerializedEvent[]` 상태를 사용하는 것이 좋습니다.

데이터 소유에 대한 전체 가이드는 [데이터 바인딩 및 상태 관리 기초](integrations/angular/state/state-management-basics.md)를 참조하세요.

## 이벤트 처리 {#handle-events}

Scheduler 콜백에는 `on<EventName>` 입력을 사용하고, 초기화 후 한 번만 수행하는 설정에는 `(ready)`를 사용하세요.

~~~html
<dhx-scheduler
  [events]="events"
  [onBeforeLightbox]="beforeLightbox"
  (ready)="onReady($event)">
</dhx-scheduler>
~~~

~~~ts
import type { SchedulerStatic } from "@dhtmlx/trial-angular-scheduler";

beforeLightbox = (eventId: string | number) => {
  console.log("before lightbox", eventId);
  return true;
};

onReady(event: { instance: SchedulerStatic }): void {
  console.log("ready", event.instance);
}
~~~

상호작용 동작에는 이벤트 입력을 사용하세요. 초기화된 인스턴스가 필요한 로직에는 `(ready)`를 사용하세요.

## ViewChild 접근과 명령형 경계 {#viewchild-access-and-imperative-boundaries}

입력만으로 부족하면 `@ViewChild`로 래퍼 인스턴스에 접근한 다음 `.instance`를 사용하세요.

~~~ts
import { Component, ViewChild } from "@angular/core";
import { DhxSchedulerComponent } from "@dhx/angular-scheduler";

export class DirectApiDemoComponent {
  @ViewChild(DhxSchedulerComponent) schedulerComponent?: DhxSchedulerComponent;

  showAlert(): void {
    this.schedulerComponent?.instance?.alert({
      title:"Alert",
      type:"alert-error",
      text:"You can't do this"
    });
  }
}
~~~

`instance`를 통해 이벤트 데이터를 변경하면 Angular 상태도 동기화하세요. 그렇지 않으면 다음 제어형 `events` 업데이트가 해당 변경을 덮어쓸 수 있습니다.

## 고급 확장 지점 {#advanced-extension-points}

### 사용자 정의 라이트박스 컴포넌트 {#custom-lightbox-component}

`customLightbox`을 사용하면 기본 이벤트 라이트박스를 Angular 컴포넌트로 대체할 수 있습니다.

~~~html
<dhx-scheduler [events]="events" [customLightbox]="CustomLightboxComponent"></dhx-scheduler>
~~~

사용자 정의 컴포넌트는 `data`, `onSave`, `onCancel` 및 `onDelete` 입력을 받아야 합니다.

### 사용자 정의 이벤트 박스 렌더링 {#custom-event-box-rendering}

`eventBoxRenderer`을 사용해 Scheduler 이벤트 박스를 직접 렌더링하세요:

~~~ts
eventBoxRenderer = ({ event }) => `#${event.id}: ${event.text}`;
~~~

### 사용자 정의 삭제 및 반복 확인 흐름 {#custom-delete-and-recurrence-confirmation-flow}

`modals`로 확인 대화 상자를 재정의하세요:

~~~ts
modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete ${event.text}?`)) callback();
  },
};
~~~

### 필터링 {#filtering}

표시할 이벤트를 지정하려면 `filter` 입력을 사용하세요:

~~~ts
...
query = "";
get eventFilter() {
  const value = this.query.trim().toLowerCase();
  return (event: Event) => !value || String(event.text || "").toLowerCase().includes(value);
}
~~~

~~~html
  <dhx-scheduler
    [events]="events"
    [filter]="eventFilter"
    [views]="views"
  ></dhx-scheduler>
~~~


### 추가 Scheduler 뷰 {#extra-scheduler-views}

`views`을 사용해 [Timeline](views/timeline.md), [Units](views/units.md) 또는 [Grid](views/grid.md) 뷰를 구성하고, 필요한 경우 `plugins`를 통해 필요한 플러그인을 활성화하세요.

## 관련 문서 {#related-articles}

- [구성 참조](integrations/angular/configuration-props.md)
- [데이터 바인딩 및 상태 관리 기초](integrations/angular/state/state-management-basics.md)
- [RxJS와 함께 Angular Scheduler 사용하기](integrations/angular/state/rxjs.md)
- [Angular에서 dhtmlxScheduler 사용하기](integrations/angular/js-scheduler-angular.md)
