---
title: Vue Scheduler에서 DHTMLX Scheduler 속성 사용하기
sidebar_label: 구성
description: "VueScheduler 속성, 데이터/라이프사이클 계약, 내보낸 Vue 헬퍼 및 컴포저블에 대한 참조입니다."
---

# Vue Scheduler에서 DHTMLX Scheduler 속성 사용하기

이 페이지는 `@dhtmlx/trial-vue-scheduler` 및 `@dhx/vue-scheduler`를 위한 공개 Vue 래퍼 인터페이스를 설명합니다.

[Vue Scheduler 개요](integrations/vue/overview.md) 또는 [Vue Scheduler 빠른 시작](integrations/vue/quick-start.md)을 읽은 후 참고 자료로 사용하세요.

## 사용 가능한 속성 {#available-props}

<table>
  <thead>
    <tr>
      <th>속성</th>
      <th>타입</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>`events`</td>
      <td>`Array<Event | SerializedEvent>`</td>
      <td>Scheduler에 렌더링되는 이벤트 컬렉션입니다.</td>
    </tr>
    <tr>
      <td>`view`</td>
      <td>`"day" \| "week" \| "month" \| "year" \| ...`</td>
      <td>활성 Scheduler 뷰입니다.</td>
    </tr>
    <tr>
      <td>`date`</td>
      <td>`Date | string`</td>
      <td>선택한 뷰를 렌더링하는 데 사용되는 활성 날짜입니다.</td>
    </tr>
    <tr>
      <td>`markers`</td>
      <td>`Marker[]`</td>
      <td>시간 마커(예: 근무 외 시간 블록)입니다.</td>
    </tr>
    <tr>
      <td>`plugins`</td>
      <td>`SchedulerPlugins`</td>
      <td>예를 들어 `recurring`, `collision`, `timeline`, `units`, `tooltip`, `quick_info` 등 Scheduler 플러그인을 활성화합니다. `{ recurring: true, collision: true }` 형태로 전달합니다.</td>
    </tr>
    <tr>
      <td>`data`</td>
      <td>`VueSchedulerDataConfig | null`</td>
      <td>데이터 로딩 및 변경 처리를 위한 콜백/URL입니다.</td>
    </tr>
    <tr>
      <td>`locale`</td>
      <td>`string | Record&lt;string, any&gt;`</td>
      <td>로케일 이름 또는 로케일 객체입니다. 기본값은 `"en"`입니다.</td>
    </tr>
    <tr>
      <td>`theme`</td>
      <td>`string`</td>
      <td>스킨 이름입니다. 활성 스킨: `"terrace"`(기본값)</td>
    </tr>
    <tr>
      <td>`templates`</td>
      <td>`Record<string, Function>`</td>
      <td><code>scheduler.templates</code>에 병합됩니다.</td>
    </tr>
    <tr>
      <td>`config`</td>
      <td>`SchedulerConfig`</td>
      <td><code>scheduler.config</code>에 병합됩니다.</td>
    </tr>
    <tr>
      <td>`xy`</td>
      <td>`SchedulerXY`</td>
      <td>UI 크기 설정입니다(예: `nav_height: 0`로 기본 탐색 숨기기).</td>
    </tr>
    <tr>
      <td>`filter`</td>
      <td>`(event: Event) => boolean`</td>
      <td>Scheduler에 표시되는 이벤트를 필터링합니다.</td>
    </tr>
    <tr>
      <td>`modals`</td>
      <td>`SchedulerModals | null`</td>
      <td>내장 삭제 확인 대화 상자를 재정의합니다.</td>
    </tr>
    <tr>
      <td>`eventBoxRenderer`</td>
      <td>`EventBoxRenderer | null`</td>
      <td>이벤트 박스 요소를 위한 사용자 정의 렌더러입니다.</td>
    </tr>
    <tr>
      <td>`views`</td>
      <td>`SchedulerViewsProp`</td>
      <td>사용 가능한 뷰의 구성을 등록합니다. `TimelineViewConfig`, `UnitsViewConfig`, 또는 `GridViewConfig` 형태를 사용하세요.</td>
    </tr>
    <tr>
      <td>`customLightbox`</td>
      <td>`Component | null`</td>
      <td>사용자 정의 Vue 이벤트 편집기 컴포넌트입니다.</td>
    </tr>
    <tr>
      <td>`templateWrapper`</td>
      <td>`(node: VNode) => VNode`</td>
      <td>서버 측 렌더링 중 깜박임을 방지하기 위해 템플릿 Vue 요소를 앱 수준 제공자(예: ThemeProvider)로 감쌉니다.</td>
    </tr>
    <tr>
      <td>`on<EventName>` 리스너</td>
      <td>`(...args) => any`</td>
      <td>Scheduler 이벤트에 매핑되는 Vue 리스너 속성입니다(예: `:onBeforeLightbox` 또는 `:onViewChange`).</td>
    </tr>
  </tbody>
</table>

## 데이터 컬렉션 및 동기화 {#data-collections-and-synchronization}

Vue 상태가 원본 데이터(source of truth)일 때는 `events` 속성을 사용하세요:

~~~vue
<VueScheduler
  :events="events"
/>
~~~

동기화 동작 요약:

- events 업데이트는 보통 차이 기반(diff-based)입니다
- 큰 변경의 경우 래퍼가 reset/re-parse 방식으로 전환할 수 있습니다

모델 선택과 콜백 전략은 [데이터 바인딩 및 상태 관리 기초](integrations/vue/state/state-management-basics.md)를 참고하세요.

## 구성, 템플릿, 플러그인, 테마, 로케일 {#config-templates-plugins-theme-locale}

명령형 API 호출 없이 Scheduler를 설정하려면 이 속성들을 사용하세요.

~~~vue
<script setup lang="ts">
const config: SchedulerConfig = {
  first_hour: 6,
  last_hour: 22
};

const templates = {
  event_text: (_start: Date, _end: Date, event: Event) => `#${event.id}: ${event.text}`
};
</script>

<template>
  <VueScheduler
    :config="config"
    :templates="templates"
    theme="terrace"
    locale="en"
  />
</template>
~~~

## 이벤트, 라이프사이클 및 인스턴스 접근 {#events-lifecycle-and-instance-access}

### `on<EventName>` {#on}

Scheduler 이벤트에는 Vue `on<EventName>` 리스너 속성을 사용하세요:

~~~vue
<script>
...
function beforeLightbox(eventId: string | number) {
  // your custom code here
  const event = schedulerRef.value?.instance?.getEvent(eventId);
  if (event?.$new) {
    return handleEventCreated(event);
  }
  return handleEditEvent(eventId);
}
...
</script>


<VueScheduler
  :events="events"
  :onBeforeLightbox="beforeLightbox"
  @ready="handleReady"
/>
~~~

### `@ready` {#ready}

`ready(instance)`는 초기화와 첫 동기화 후 한 번 실행됩니다:

~~~vue
<VueScheduler :events="events" @ready="onReady" />
~~~

### 컴포넌트 ref를 통한 `instance` {#instance-via-component-ref}

~~~ts
import { ref } from "vue";
import type { VueSchedulerRef } from "@dhtmlx/trial-vue-scheduler";

const schedulerRef = ref<VueSchedulerRef | null>(null);

function showAlert() {
  schedulerRef.value?.instance?.alert({
    title:"Alert",
    type:"alert-error",
    text:"You can't do this"
  });
}
~~~

속성으로 구현하기 어려운 고급 작업에 이 방법을 사용하세요.

## 데이터 전송: `load`, `save`, `batchSave` {#data-transport-load-save-batchsave}

`data` 속성 형태:

~~~ts
interface VueSchedulerDataConfig {
  load?: string | ((scheduler: SchedulerStatic) => DataSet | Promise<DataSet>);
  save?: string | RouterFunction;
  batchSave?: (changes: BatchChanges) => void;
}
~~~

### `load` {#load}

- URL 문자열 -> `scheduler.load(url)`
- 함수 -> 동기 또는 비동기 데이터셋을 반환

### `save` {#save}

dataProcessor를 통한 변경별 콜백 또는 라우터 전송입니다.

### `batchSave` {#batchsave}

업데이트가 많은 경우를 위한 그룹 콜백:

~~~ts
const data = {
  batchSave: changes => {
    if (changes.events?.length) {
      console.log("events changes", changes.events);
    }
  }
};
~~~

하나의 Scheduler 작업으로 여러 업데이트가 발생할 수 있는 경우 `batchSave`를 사용하세요.

## 커스터마이징 훅 {#customization-hooks}

### `customLightbox` {#customlightbox}

내장 이벤트 폼 UI를 Vue 컴포넌트로 교체하세요.

### `modals` {#modals}

삭제 확인을 재정의하고 `callback()`를 호출하여 삭제를 확인하세요.

~~~ts
const modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete event ${event.text}?`)) callback();
  }
};
~~~

실제 예시는 [커스터마이징 패턴](integrations/vue/customization-patterns.md)을 참고하세요.

## 이벤트 필터링 {#filtering-events}

다음 속성들은 고급 타임라인 뷰에서 함께 자주 사용됩니다:

~~~vue
<script setup lang="ts">
  ...
  const query = ref("");
  const eventFilter = computed(() => {
    const value = query.value.trim().toLowerCase();
    return (event: any) => {
      if (!value) {
        return true;
      }
      return String(event.text || "").toLowerCase().includes(value);
    };
  });
</script>

<template>
  <VueScheduler
    ...
    :filter="eventFilter"
    ...
  />
</template>
~~~

## 내보낸 헬퍼 및 컴포저블 {#exported-helpers-and-composables}

패키지는 기본 `VueScheduler` 컴포넌트 내보내기와 이름이 지정된 내보내기를 모두 제공합니다.

`@dhtmlx/trial-vue-scheduler` 또는 `@dhx/vue-scheduler`에서:

### 타입 내보내기 {#type-exports}

래퍼 패키지 자체(`@dhx/vue-scheduler` 또는 `@dhtmlx/trial-vue-scheduler`)에서 모든 타입을 가져오세요. 래퍼는 기반 Scheduler 엔진을 포함하며, 엔진의 타입을 Vue 전용 타입과 함께 다시 내보냅니다. 따라서 설치하거나 가져올 별도의 `@dhx/scheduler` 패키지는 없습니다.

**래퍼 소유 타입**

| 내보내기 | 설명 |
|--------|------------|
| `SerializedEvent` | `Date \| string` 날짜를 사용하는 사용자 대상 이벤트 형태입니다. 스토어 상태, 초기 데이터, `save`/`batchSave` 페이로드에 사용하세요. |
| `VueSchedulerRef` | 컴포넌트 ref를 통해 노출되는 값의 타입 - `{ instance: SchedulerStatic \| null }`. |
| `VueSchedulerDataConfig` | `data` 속성의 형태(`load`, `save`, `batchSave`). |
| `BatchChanges` | `data.batchSave`에 전달되는 인수 - 그룹화된 `events` 변경. |
| `DataCallbackChange` | `BatchChanges` 버킷 안의 개별 변경 항목 - `{ entity, action, data, id }`. |
| `Marker` | `markers` 속성 항목의 형태. |
| `SchedulerModals` | `modals` 속성의 형태 - `onBeforeEventDelete` 및 `onRecurrenceConfirm` 콜백 시그니처. |
| `CustomLightboxProps` | 사용자 `customLightbox` 컴포넌트가 받는 속성(`data`, `onSave`, `onCancel`, `onDelete`, `schedulerInstance`). |
| `VueSchedulerEventHandlers` | `events` 속성의 타입 - 알려진 이벤트와 문자열 키를 가진 사용자 정의 이벤트. |

**Scheduler 엔진에서 자주 사용되는 타입**

래퍼는 기반 Scheduler 엔진의 모든 타입을 다시 내보냅니다. 아래 타입은 래퍼 코드에서 가장 자주 사용되며, 각 항목은 코어 타입이 Vue API의 어디에 나타나는지 보여줍니다.

| 내보내기 | 래퍼 코드에서 나타나는 위치 |
|--------|------------|
| `Event` | `$`로 시작하는 속성을 포함하는 런타임 이벤트 형태입니다. 이벤트 핸들러, 템플릿 콜백, 필터 함수에서 사용됩니다. |
| `SchedulerStatic` | `schedulerRef.value?.instance`의 타입과 `@ready` 인수. |
| `SchedulerConfigOptions` | `config` 속성에 전달되는 객체의 형태. |
| `SchedulerPlugins` | `plugins` 속성에 전달되는 객체의 형태. |

그 밖의 Scheduler 엔진 타입도 모두 래퍼에서 내보내집니다. 독립 실행형 라이브러리에서 `@dhx/scheduler`로 가져올 수 있는 이름이라면, 여기서는 `@dhx/vue-scheduler`에서 가져올 수 있습니다.

소유한 데이터(Pinia 상태, `ref<>`, API 응답, 초기 리터럴)에는 `SerializedEvent`를 사용하세요. Scheduler가 소유한 데이터(이벤트 핸들러, 템플릿 콜백, 필터 함수 내부)에는 `Event`를 사용하세요. 이 경우 런타임 이벤트 객체에는 내부 `$` 접두사 속성이 포함됩니다.

### 컴포저블 {#composables}

래퍼는 일반적인 인스턴스 측 호출을 ref를 인식하고 라이프사이클에 안전한 형태로 감싸는 다섯 개의 컴포저블을 제공합니다. 각 컴포저블은 `Ref<VueSchedulerRef | null>`을 받아 인스턴스가 사용 가능해질 때까지 기다릴 수 있습니다.


#### `useSchedulerEvent(schedulerRef, eventName, handler)` {#useschedulereventschedulerref-eventname-handler}

단일 Scheduler 이벤트를 라이프사이클에 안전한 수명으로 연결합니다. 컴포넌트가 언마운트되면 핸들러가 자동으로 분리되고, `schedulerRef`, `eventName`, `handler`가 변경되면 다시 연결됩니다. 수동 제어를 위해 `{ detach }`를 반환합니다.

~~~ts
import { useSchedulerEvent } from "@dhtmlx/trial-vue-scheduler";

const { detach } = useSchedulerEvent(schedulerRef, "onDblClick", id => {
  console.log("dbl-click", id);
});

// Optional: detach early
// detach();
~~~

일회성 리스너가 `events` 맵에 잘 맞지 않는 경우(예: 로컬 상태에 따라 업데이트하거나 구독을 해제해야 하는 리스너)에 이 방식을 사용하세요.

#### `useSchedulerActions(schedulerRef)` {#usescheduleractionsschedulerref}

래퍼에 안전한 명령형 작업을 반환합니다:

| 메서드 | 시그니처 | 참고 |
|--------|-----------|-------|
| `render()` | `() => void` | 대량 변경을 위해 강제로 다시 그립니다. |
| `exportToPDF(config?: ExportConfig)` | `() => void` | `plugins: { export_api: true }`가 필요합니다. 내보내기 옵션은 `config`를 통해 전달합니다. |
| `exportToPNG(config?: ExportConfig)` | `() => void` | `plugins: { export_api: true }`가 필요합니다. 내보내기 옵션은 `config`를 통해 전달합니다. |
| `exportToExcel(config?)` | `(config?: object) => void` | `plugins: { export_api: true }`가 필요합니다. 내보내기 옵션은 `config`를 통해 전달합니다. |
| `exportToICal(config?: ExportConfig)` | `() => void` | `plugins: { export_api: true }`가 필요합니다. 내보내기 옵션은 `config`를 통해 전달합니다. |

~~~ts
import { ref } from "vue";
import { useSchedulerActions, type VueSchedulerRef } from "@dhtmlx/trial-vue-scheduler";

const schedulerRef = ref<VueSchedulerRef | null>(null);
const actions = useSchedulerActions(schedulerRef);

const exportPdf = () => actions.exportToPDF();
const exportExcel = () => actions.exportToExcel();
~~~

## 다음으로 읽을 내용 {#what-to-read-next}

- [Vue Scheduler 개요](integrations/vue/overview.md)
- [커스터마이징 패턴](integrations/vue/customization-patterns.md)
- [데이터 바인딩 및 상태 관리 기초](integrations/vue/state/state-management-basics.md)
- [Pinia와 함께 Vue Scheduler 사용하기](integrations/vue/state/pinia.md)