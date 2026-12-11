---
title: Angular Scheduler에서 DHTMLX Scheduler 속성 사용하기
sidebar_label: 구성
description: "Angular Scheduler 입력, 출력, 콜백 계약 및 Angular 전용 템플릿/사용자 정의 도우미에 대한 전체 참조."
---

# Angular Scheduler에서 DHTMLX Scheduler 속성 사용하기

이 페이지에서는 `@dhtmlx/trial-angular-scheduler`와 `@dhx/angular-scheduler`의 공개 래퍼 인터페이스를 설명합니다.

## 사용 가능한 입력 {#available-inputs}

<table>
  <thead>
    <tr>
      <th>입력</th>
      <th>유형</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>`events`</td>
      <td>`Array<Event \| SerializedEvent>`</td>
      <td>Scheduler에 렌더링되는 이벤트 컬렉션입니다.</td>
    </tr>
    <tr>
      <td>`date`</td>
      <td>`Date \| string`</td>
      <td>선택한 뷰를 렌더링하는 데 사용되는 활성 날짜입니다.</td>
    </tr>
    <tr>
      <td>`view`</td>
      <td>`string`</td>
      <td>활성 Scheduler 뷰입니다. 기본값은 `"week"`입니다.</td>
    </tr>
    <tr>
      <td>`markers`</td>
      <td>`Marker[]`</td>
      <td>시간 마커와 차단된 시간 구간입니다.</td>
    </tr>
    <tr>
      <td>`plugins`</td>
      <td>`SchedulerPlugins`</td>
      <td>플러그인 활성화 맵입니다(예: `{ recurring: true, timeline: true }`).</td>
    </tr>
    <tr>
      <td>`data`</td>
      <td>`AngularSchedulerDataConfig \| null`</td>
      <td>전송 콜백: `load`, `save`, `batchSave`.</td>
    </tr>
    <tr>
      <td>`locale`</td>
      <td>`string \| Record<string, any>`</td>
      <td>로케일 이름 또는 로케일 객체입니다. 기본값은 `"en"`입니다.</td>
    </tr>
    <tr>
      <td>`theme`</td>
      <td>`string`</td>
      <td>Scheduler 스킨 이름입니다. 기본값은 `"terrace"`입니다.</td>
    </tr>
    <tr>
      <td>`templates`</td>
      <td>`AngularSchedulerTemplates`</td>
      <td>`scheduler.templates`에 병합됩니다. 템플릿 함수는 Angular 템플릿 디스크립터를 반환할 수 있습니다.</td>
    </tr>
    <tr>
      <td>`config`</td>
      <td>`SchedulerConfig`</td>
      <td>`scheduler.config`에 병합됩니다.</td>
    </tr>
    <tr>
      <td>`xy`</td>
      <td>`SchedulerXY`</td>
      <td>`scheduler.xy` 크기 조정 옵션에 병합됩니다.</td>
    </tr>
    <tr>
      <td>`filter`</td>
      <td>`EventFilter`</td>
      <td>표시되는 이벤트를 필터링하는 데 사용되는 조건자입니다.</td>
    </tr>
    <tr>
      <td>`modals`</td>
      <td>`SchedulerModals \| null`</td>
      <td>기본 제공 확인 대화 상자를 재정의합니다.</td>
    </tr>
    <tr>
      <td>`eventBoxRenderer`</td>
      <td>`EventBoxRenderer \| null`</td>
      <td>이벤트 박스 요소를 위한 사용자 정의 렌더러입니다.</td>
    </tr>
    <tr>
      <td>`views`</td>
      <td>`SchedulerViewsProp`</td>
      <td>Timeline, Units 또는 Grid 뷰 구성을 등록합니다.</td>
    </tr>
    <tr>
      <td>`customLightbox`</td>
      <td>`CustomLightboxConfig \| Type<any> \| null`</td>
      <td>기본 제공 라이트박스를 Angular 컴포넌트로 대체합니다.</td>
    </tr>
    <tr>
      <td>`on<EventName>`</td>
      <td>`SchedulerCallback`</td>
      <td>Scheduler 이벤트 핸들러 입력입니다(예: `[onViewChange]` 또는 `[onBeforeLightbox]`).</td>
    </tr>
  </tbody>
</table>


## 출력 및 인스턴스 접근 {#output-and-instance-access}

### `(ready)` {#ready}

래퍼는 초기화와 초기 동기화가 끝난 후 `ready` 출력을 한 번 내보냅니다.

이벤트 페이로드 구조:

~~~ts
{ instance: SchedulerStatic }
~~~

~~~html
<dhx-scheduler [events]="events" (ready)="onReady($event)"></dhx-scheduler>
~~~

~~~ts
onReady(event: { instance: SchedulerStatic }): void {
  event.instance.setCurrentView(new Date(), "week");
}
~~~

### `@ViewChild`를 통한 `instance` {#instance-via-viewchild}

직접적인 명령형 접근이 필요하면 `@ViewChild(DhxSchedulerComponent)`를 사용하세요.

~~~ts
@ViewChild(DhxSchedulerComponent) schedulerComponent?: DhxSchedulerComponent;

showToday(): void {
  this.schedulerComponent?.instance?.setCurrentView(new Date(), "week");
}
~~~

## 데이터 컬렉션 및 동기화 {#data-collections-and-synchronization}

Angular 상태 또는 RxJS 스토어가 원본 데이터(source of truth)일 때는 `events`를 사용하세요.

~~~html
<dhx-scheduler [events]="events" [date]="date" [view]="view"></dhx-scheduler>
~~~

동기화 동작 요약:

- 일반적인 변경의 경우 이벤트 업데이트는 diff 기반으로 처리됩니다,
- diff를 안전하게 또는 효과적으로 적용할 수 없으면 래퍼가 재설정한 뒤 다시 파싱할 수 있습니다,
- Scheduler가 로컬에서 생성한 삭제는 다음 제어형 `events` 입력과 조정됩니다.

모델별 장단점은 [데이터 바인딩 및 상태 관리 기초](integrations/angular/state/state-management-basics.md)를 참조하세요.

## 구성, 템플릿, 플러그인, 테마, 로케일 {#config-templates-plugins-theme-locale}

명령형 `instance` 호출 대신 이러한 입력을 사용해 Scheduler를 선언적으로 설정하세요.

~~~ts
config = {
  first_hour: 7,
  last_hour: 21,
  time_step: 30,
};

templates = {
  event_class: (_start: Date, _end: Date, event: any) =>
    event.classname ? `event-${event.classname}` : "",
};

plugins = {
  recurring: true,
  timeline: true,
};
~~~

~~~html
<dhx-scheduler
  [config]="config"
  [templates]="templates"
  [plugins]="plugins"
  [locale]="locale"
  [theme]="theme">
</dhx-scheduler>
~~~


## 이벤트 핸들러 입력 {#event-handler-inputs}

Scheduler 이벤트 핸들러는 `on<EventName>` 입력으로 전달합니다.

~~~ts
onViewChange = (mode: string, date: Date) => {
  console.log("view changed", mode, date);
};

onBeforeLightbox = (eventId: string | number) => {
  console.log("opening editor", eventId);
  return true;
};
~~~

~~~html
<dhx-scheduler
  [events]="events"
  [onViewChange]="onViewChange"
  [onBeforeLightbox]="onBeforeLightbox">
</dhx-scheduler>
~~~

래퍼는 일반적인 Scheduler 이벤트에 대해 타입이 지정된 입력을 제공하며, 이를 기본 `attachEvent` API를 통해 적용합니다.

## 데이터 전송: `load`, `save`, `batchSave` {#data-transport-load-save-batchsave}

`data` 입력 구조:

~~~ts
interface AngularSchedulerDataConfig {
  load?: string | ((scheduler: SchedulerStatic) => Event[] | SerializedEvent[] | { data?: Event[] | SerializedEvent[] } | Promise<Event[] | SerializedEvent[] | { data?: Event[] | SerializedEvent[] }>);
  save?: string | RouterFunction;
  batchSave?: (changes: BatchChanges) => void;
}
~~~

### `load` {#load}

- URL 문자열: 래퍼가 Scheduler `scheduler.load(url)`를 호출합니다
- 함수: 래퍼가 Scheduler 인스턴스와 함께 함수를 호출하고, 반환된 동기/비동기 데이터셋을 파싱합니다.

~~~ts
dataConfig = {
  load: async () => {
    const response = await fetch("/api/scheduler");
    return response.json();
  },
};
~~~

`load`는 초기 로딩용입니다. Scheduler가 실시간 런타임 데이터를 소유하거나, 래퍼가 초기 원격 데이터셋을 파싱하기를 원할 때 사용하세요.

### `save` {#save}

Scheduler 데이터 처리를 통해 연결되는 변경별 콜백 또는 전송입니다(`scheduler.createDataProcessor(save)`을 통해 연결).

~~~ts
dataConfig = {
  save: (entity, action, data, id) => {
    console.log(entity, action, data, id);
  },
};
~~~

Scheduler 이벤트 CRUD의 경우 `entity`는 `"event"`이고, `action`은 보통 `"create"`, `"update"` 또는 `"delete"`입니다.

### `batchSave` {#batchsave}

짧은 시간 창 안에서 발생한 여러 변경을 묶어 처리하는 그룹 콜백입니다.

~~~ts
import type { BatchChanges } from "@dhx/angular-scheduler";

dataConfig = {
  batchSave: (changes: BatchChanges) => {
    if (changes.events?.length) {
      console.log("event changes", changes.events);
    }
  },
};
~~~

큐 동작 요약:

- 짧은 디바운스 창을 이용한 단기 일괄 처리,
- `create`과 `update` 쌍을 최신 페이로드를 가진 하나의 `create`로 합치기,
- `create`과 `delete` 쌍 제거,
- 페이로드에서 내부 `!nativeeditor_status` 제거.

## 사용자 정의 라이트박스 {#custom-lightbox}

`customLightbox`을 사용하면 기본 이벤트 라이트박스를 Angular 컴포넌트로 대체할 수 있습니다.

~~~ts
import { CustomLightboxComponent } from "./custom-lightbox.component";

customLightbox = CustomLightboxComponent;
~~~

~~~html
<dhx-scheduler [events]="events" [customLightbox]="customLightbox"></dhx-scheduler>
~~~

사용자 정의 컴포넌트는 래퍼로부터 다음 입력을 받습니다:

- `data`
- `onSave(updatedEvent)`
- `onCancel()`
- `onDelete()`
- `schedulerInstance`

구성 객체를 전달할 수도 있습니다:

~~~ts
customLightbox = {
  component: CustomLightboxComponent,
  inputs: {
    mode: "compact",
  },
};
~~~

## 템플릿 및 Angular 컴포넌트 {#templates-and-angular-components}

템플릿 함수는 일반 문자열/HTML(Scheduler 기본 동작)을 반환하거나, `templateComponent(...)`로 생성한 Angular 컴포넌트 디스크립터를 반환할 수 있습니다.

~~~ts
import { templateComponent } from "@dhtmlx/trial-angular-scheduler";
import { EventTextTemplateComponent } from "./event-text-template.component";

templates = {
  event_text: (_start: Date, _end: Date, event: any) =>
    templateComponent(EventTextTemplateComponent, { event }),
};
~~~

이벤트 텍스트, 이벤트 클래스, 스케일, 헤더 등 템플릿을 지원하는 Scheduler 영역에 사용하세요.

## 마커, 필터, 뷰, 모달 및 이벤트 박스 렌더링 {#markers-filters-views-modals-and-event-box-rendering}

이 입력들은 보통 Scheduler를 사용자 정의할 때 사용됩니다.

~~~html
<dhx-scheduler
  [events]="events"
  [markers]="markers"
  [filter]="eventFilter"
  [views]="views"
  [modals]="modals"
  [eventBoxRenderer]="eventBoxRenderer">
</dhx-scheduler>
~~~

참고:

- `filter`는 `(event: Event) => boolean` 함수 또는 `null`을 받습니다.
- `views`는 Timeline, Units 또는 Grid 구성을 등록합니다.
- `markers`는 Scheduler의 표시 시간 구간과 동기화됩니다.
- `modals`는 삭제 및 반복 확인 대화 상자를 재정의할 수 있습니다.
- `eventBoxRenderer`는 문자열, `HTMLElement` 또는 Angular 템플릿 디스크립터를 반환할 수 있습니다.

## 내보낸 타입 및 헬퍼 {#exported-types-and-helpers}

래퍼 패키지의 유용한 공개 내보내기:

- `DhxSchedulerComponent`
- `DhxSchedulerModule`
- `templateComponent(...)`
- `isAngularTemplateRenderable(...)`
- `AngularSchedulerDataConfig`
- `AngularSchedulerEventHandlers`
- `BatchChanges`, `DataCallbackChange`
- `Event`, `SerializedEvent`
- `SchedulerConfig`, `SchedulerXY`, `SchedulerPlugins`
- `SchedulerViewsProp`, `TimelineViewConfig`, `UnitsViewConfig`, `GridViewConfig`
- `EventFilter`, `EventBoxRenderer`
- `CustomLightboxConfig`, `CustomLightboxProps`
- `SchedulerModals`
- `Marker`
- `SchedulerStatic`

### `Event` 대 `SerializedEvent` {#event-vs-serializedevent}

- **`Event`**: 애플리케이션 상태가 `Date` 객체를 저장할 때 사용합니다.
- **`SerializedEvent`**: 애플리케이션 상태가 문자열 날짜를 포함한 API 페이로드를 그대로 반영할 때 사용합니다.

diff, 스냅샷 및 백엔드 페이로드를 예측 가능하게 유지하려면 화면마다 하나의 표현 방식만 선택하세요.

## 다음 단계 {#continue-with}

- [Angular Scheduler 개요](integrations/angular/overview.md)
- [데이터 바인딩 및 상태 관리 기초](integrations/angular/state/state-management-basics.md)
- [RxJS 상태 관리 튜토리얼](integrations/angular/state/rxjs.md)
- [Angular에서 dhtmlxScheduler 사용하기](integrations/angular/js-scheduler-angular.md)
