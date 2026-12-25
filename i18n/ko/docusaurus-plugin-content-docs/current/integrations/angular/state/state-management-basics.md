---
title: Angular Scheduler의 데이터 바인딩 및 관리 기초
sidebar_label: 기초
description: "적합한 데이터 소유 모델을 선택하고, 콜백 계약을 구현하며, Angular Scheduler에서 동기화 함정을 피하는 방법."
---

# Angular Scheduler의 데이터 바인딩 및 상태 관리

Angular Scheduler는 두 가지 데이터 소유 모델을 지원합니다:

1. **Angular 상태를 원본 데이터로 사용**(대부분의 애플리케이션에 권장).
2. **Scheduler를 원본 데이터로 사용**(특수한 페이지를 위한 성능 중심 방식).

페이지나 기능 영역마다 한 가지 모델을 선택하고 일관되게 유지하세요.

## Angular 상태 또는 스토어를 원본 데이터로 사용 {#angular-state-or-store-as-source-of-truth}

이 모델에서는:

- 컴포넌트 상태 또는 RxJS 스토어가 `events`를 소유합니다.
- 래퍼는 입력을 통해 배열을 받습니다.
- 차트 변경은 `data.save` 또는 `data.batchSave`를 통해 캡처됩니다.
- 콜백은 상태/스토어를 업데이트하고, 새 배열이 `<dhx-scheduler>`로 다시 흘러갑니다.

### 적합한 경우 {#best-for}

- 차트와 항상 동기화되어야 하는 툴바/폼이 있는 Angular 페이지.
- 이미 서비스와 RxJS를 중심으로 구축된 팀 코드베이스.
- 예측 가능한 상태 전환과 더 쉬운 디버깅이 필요한 경우.

### 장단점 {#tradeoffs}

- 무거운 Scheduler 작업에서 더 많은 애플리케이션 상태 업데이트가 발생합니다.
- 대량 편집 중 동기화 작업이 더 자주 발생합니다.

### 피해야 할 안티 패턴 {#anti-patterns-to-avoid}

- `instance`를 통해 데이터를 변경하면서 Angular 상태에 있는 오래된 `events` 배열을 계속 전달하는 것.
- `data.save` / `data.batchSave`를 무시하고 Scheduler 편집이 자동으로 앱 상태에 유지되기를 기대하는 것.

### 전체 흐름 예제(컴포넌트 상태) {#full-flow-example-component-state}

~~~ts
import { Component } from "@angular/core";
import {
  DhxSchedulerComponent,
  type AngularSchedulerDataConfig,
  type Event,
} from "@dhtmlx/trial-angular-scheduler";

@Component({
  selector: "app-scheduler",
  standalone: true,
  imports: [DhxSchedulerComponent],
  template: `<dhx-scheduler [events]="events" [data]="dataConfig"></dhx-scheduler>`,
})
export class SchedulerComponent {
  events: Event[] = [
    {
      id: 1,
      text: "Planning",
      start_date: new Date("2026-05-18T09:00:00"),
      end_date: new Date("2026-05-18T10:30:00"),
    },
  ];

  dataConfig: AngularSchedulerDataConfig = {
    save: (entity, action, item, id) => {
      if (entity !== "event") return;

      if (action === "create") {
        this.events = [...this.events, item as Event];
        return;
      }

      if (action === "update") {
        this.events = this.events.map(event =>
          String(event.id) === String(id) ? { ...(item as Event) } : event
        );
        return;
      }

      if (action === "delete") {
        this.events = this.events.filter(event => String(event.id) !== String(id));
      }
    },
  };
}
~~~

## Scheduler를 원본 데이터로 사용 {#scheduler-as-source-of-truth}

이 모델에서는 차트와 백엔드가 런타임 데이터 라이프사이클의 대부분을 소유합니다.

### 적합한 경우 {#best-for-1}

- 매우 큰 데이터셋.
- Scheduler 중심 화면.
- 빈번한 앱 스토어 업데이트가 비용이 큰 무거운 편집 또는 연쇄 편집.

### 장단점 {#tradeoffs-1}

- Angular 서비스/컴포넌트에서 실시간 차트 상태를 즉시 확인하기 어렵습니다.
- 가끔 발생하는 입력 업데이트와 명령형 작업을 함께 사용할 때 추가적인 주의가 필요합니다.

### 피해야 할 안티 패턴 {#anti-patterns-to-avoid-1}

- 재동기화 계획 없이 부분적으로만 미러링하는 것.
- 사용자가 차트에서 데이터를 이미 변경한 뒤 오래된 서버 스냅샷을 다시 전달하는 것.

### 서버 전송 예제 {#server-transport-example}

~~~ts
dataConfig = {
  save: async (entity: string, action: string, item: any, id: string | number) => {
    if (entity !== "event") return;

    if (action === "create") {
      const response = await fetch("/api/events", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(item),
      });

      const created = await response.json();
      return { id: created.id };
    }

    if (action === "update") {
      await fetch(`/api/events/${id}`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(item),
      });
      return;
    }

    if (action === "delete") {
      await fetch(`/api/events/${id}`, { method: "DELETE" });
    }
  },
};
~~~

백엔드가 생성 시 임시 ID를 교체한다면, Scheduler가 클라이언트 ID와 서버 ID를 조정할 수 있도록 `{ id: realId }`를 반환하세요.

## 콜백 계약 {#callback-contracts}

### `data.save` {#datasave}

`save`는 `scheduler.createDataProcessor(save)`에 전달되며 건별 페이로드를 받습니다.

일반적인 함수 구조:

~~~ts
(entity: string, action: string, data: any, id: string | number) => any
~~~

Scheduler 이벤트 CRUD의 경우:

- `entity`는 `"event"`입니다,
- `action`은 `"create" | "update" | "delete"`입니다,
- `data`는 생성, 수정 또는 삭제된 이벤트입니다,
- `id`는 영향을 받은 이벤트 id입니다.

### `data.batchSave`를 사용한 일괄 업데이트 {#bulk-updates-with-databatchsave}

짧은 시간에 많은 변경이 발생할 때 `data.batchSave`가 유용합니다.

다음과 같은 경우에 사용하세요:

- 그룹 변경을 보내 요청 수를 줄이고 싶은 경우.
- 하나의 리듀서 또는 스토어 트랜잭션에서 업데이트를 처리하고 싶은 경우.

~~~ts
dataConfig = {
  batchSave: async changes => {
    await fetch("/api/events/batch", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(changes),
    });
  },
};
~~~

단순한 건별 로직에는 `save`를, 그룹 단위 동기화에는 `batchSave`를 사용하세요.

## Angular 상태로 데이터 로딩 {#loading-data-into-angular-state}

Angular 주도 모델에서는 Scheduler가 Angular 상태에서 데이터를 가져옵니다. 일반적인 소스는 다음과 같습니다:

- 로컬 컴포넌트 필드,
- 서비스 상태,
- RxJS 스토어,
- API 호출.

### 로컬 상태 소스 {#local-state-source}

~~~ts
events: Event[] = seedEvents;
date = new Date("2026-05-18T00:00:00");
view = "week";
~~~

~~~html
<dhx-scheduler [events]="events" [date]="date" [view]="view"></dhx-scheduler>
~~~

### RxJS 스토어 소스 {#rxjs-store-source}

모든 스토어는 같은 흐름을 따릅니다:

- 옵저버블이 상태를 읽습니다,
- `AsyncPipe`가 뷰 모델을 풀어냅니다,
- 입력이 Scheduler에 전달됩니다,
- `data.save` 또는 `data.batchSave`가 스토어 메서드를 호출합니다.

~~~html
@if (vm$ | async; as vm) {
  <dhx-scheduler
    [events]="vm.events"
    [date]="vm.date"
    [view]="vm.view"
    [data]="dataConfig">
  </dhx-scheduler>
}
~~~

완전한 예제는 [RxJS와 함께 Angular Scheduler 사용하기](integrations/angular/state/rxjs.md)를 참조하세요.

### API 로딩 소스 {#api-loading-source}

~~~ts
async ngOnInit(): Promise<void> {
  const response = await fetch("/api/events");
  const payload = await response.json();
  this.events = payload.events || [];
}
~~~

Angular가 데이터를 소유하는 경우에는 Angular 상태로 로딩한 다음 `events`를 래퍼에 전달하는 방식을 권장합니다.

## Scheduler를 원본 데이터로 사용 {#scheduler-as-source-of-truth-1}

이 모드에서 Angular는 컴포넌트를 렌더링하지만 정식(canonical) 이벤트 상태는 보유하지 않습니다.

### URL 전송 예제 {#url-transport-example}

~~~html
<dhx-scheduler
  [data]="{
    load: '/api/scheduler/load',
    save: '/api/scheduler/save'
  }">
</dhx-scheduler>
~~~

### 콜백 전송 예제 {#callback-transport-example}

~~~ts
dataConfig = {
  load: async () => {
    const response = await fetch("/api/scheduler/load");
    return response.json();
  },
  save: async (entity, action, item, id) => {
    await fetch("/api/scheduler/save", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ entity, action, item, id }),
    });
  },
};
~~~

Scheduler가 주요 런타임 스토어로 남을 수 있고 Angular가 모든 개별 업데이트를 렌더링할 필요가 없을 때 이 방식을 사용하세요.

## 다음 단계 {#whats-next}

- [RxJS와 함께 Angular Scheduler 사용하기](integrations/angular/state/rxjs.md)
- [Angular Scheduler 구성](integrations/angular/configuration-props.md)
- [서버 통합](guides/server-integration.md)
