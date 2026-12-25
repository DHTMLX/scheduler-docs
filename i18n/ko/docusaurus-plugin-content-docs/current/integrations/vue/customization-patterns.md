---
title: Vue Scheduler 커스터마이징
sidebar_label: 커스터마이징
description: "Vue Scheduler의 커스터마이징 패턴: 템플릿, 사용자 정의 라이트박스, 모달, 이벤트, ready 훅, 템플릿 감싸기."
---

# Vue Scheduler 커스터마이징

이 가이드는 Vue 래퍼의 주요 커스터마이징 계층과 각각을 사용하는 시점을 다룹니다. 래퍼를 렌더링할 수 있게 된 후 애플리케이션에 맞는 UI나 동작이 필요할 때 사용하세요.

이 페이지와 함께 사용하세요:

- [Vue Scheduler 개요](integrations/vue/overview.md)
- [구성 참조](integrations/vue/configuration-props.md)

## 적합한 커스터마이징 계층 선택 {#choose-the-right-customization-layer}

과제를 해결하는 가장 비용이 적은 옵션부터 시작하세요:

- 시각적 출력과 내장 동작 변경에는 `config`와 `templates`를 사용하세요
- Scheduler 전체의 스킨과 언어 전환에는 `theme`와 `locale`를 사용하세요
- 문자열 대신 대화형 또는 컴포저블 Vue 요소가 필요할 때는 임의의 템플릿 함수 안에서 `h()`로 Vue `VNode`를 반환하세요. 여기에는 `templates.event_text`, `templates.tooltip_text`, 스케일/타임라인 셀 템플릿, 그리고 열의 `template`/`label`이 포함됩니다
- 상호작용 규칙과 시작 오케스트레이션에는 `on<EventName>`와 `@ready`를 사용하세요
- 삭제 확인 제어에는 `modals`를 사용하세요
- 편집 UI가 애플리케이션 고유해야 하고 모달에 들어갈 수 있을 때는 `customLightbox`를 사용하세요

UI를 커스터마이징하는 동안에도 데이터 소유 모델은 하나로 유지하세요. Scheduler가 데이터를 편집한다면 Vue 상태 전략도 그와 맞아야 합니다.

## 템플릿 기반 시각 커스터마이징 {#template-driven-visual-customization}

이벤트 텍스트, CSS 클래스, 스케일 레이블, 그리드 출력에는 `templates`를 사용하세요.

~~~vue
<script setup lang="ts">
const templates = {
  event_text: (_start: Date, _end: Date, event: Event) => `#${event.id}: ${event.text}`,
  event_class: (_start: Date, _end: Date, event: Event) => (event.priority === "high" ? "event--high" : "")
};
</script>

<template>
  <VueScheduler :events="events" :templates="templates" />
</template>
~~~

변경 사항이 네이티브 Scheduler 템플릿 API에 깔끔하게 대응될 때 이 방법을 사용하세요.

## 테마, 로케일, 템플릿 내부의 Vue 컴포넌트 {#themes-locales-and-vue-components-inside-templates}

Scheduler 스킨과 언어를 전환하려면 `theme` 및 `locale` 속성을 사용하세요. 임의의 템플릿 함수에서 Vue `VNode`를 반환하려면 `h()`를 사용하세요. 타임라인 쪽의 `templates` 속성(`event_text`, `tooltip_text`, `timeline_cell_content`, ...)에서 모두 가능합니다. 래퍼는 결과를 올바른 위치(이벤트, 스케일 셀, 툴팁)에 마운트합니다.

- `theme`는 내장 스킨 이름(예: `"terrace"`, `"dark"`)을 받습니다
- `locale`는 로케일 코드(`"en"`, `"es"`, `"de"`, `"cn"`, ...) 또는 전체 로케일 객체를 받습니다
- 임의의 템플릿 함수는 일반 문자열/HTML(네이티브 Scheduler 템플릿 형태)을 반환하거나 Vue 컴포넌트를 위해 `h(Component, props)`를 반환할 수 있습니다
- 렌더링된 컴포넌트의 Vue 이벤트 속성(`onToggle`, `onClick`, ...)을 통해 상호작용을 연결하세요. 템플릿에서 하는 것과 같은 방식입니다

~~~vue
<script setup lang="ts">
import { h, ref } from "vue";
import { VueScheduler, defineSchedulerTemplates } from "@dhtmlx/trial-vue-scheduler";
import type { Marker, SchedulerConfig, VueSchedulerProps } from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

import EventTextBox from "../../components/EventTextBox.vue";
import { templateDate, templateEvents } from "../shared/demoData";

const theme = ref<"terrace" | "dark">("terrace");
const locale = ref<"en" | "es">("en");

const templates = defineSchedulerTemplates({
  event_class: (_start: Date, _end: Date, event: any) => `templates-${event.classname || ""}`,
  event_text: (_start: Date, _end: Date, event: any) => h(EventTextBox, { event })
});

const config: SchedulerConfig = {
  first_hour: 6,
  last_hour: 22,
  hour_size_px: 60,
  mark_now: false
};

function switchTheme() {
  theme.value = theme.value === "terrace" ? "dark" : "terrace";
}

function switchLocale() {
  locale.value = locale.value === "en" ? "es" : "en";
}
</script>

<template>
  <div class="demo-panel">
    <div class="demo-toolbar sample-actions">
      <button @click="switchTheme">Switch Theme</button>
      <button @click="switchLocale">Switch Locale</button>
    </div>
    <VueScheduler
      :date="templateDate"
      :events="templateEvents"
      :templates="templates"
      :config="config"
      :theme="theme"
      :locale="locale"
    />
  </div>
</template>
~~~

## 이벤트 폼 교체(`customLightbox`) {#replace-the-event-form-customlightbox}

내장 라이트박스로는 부족하고 이벤트 편집을 위한 Vue 컴포넌트가 필요할 때 `customLightbox`를 사용하세요.

~~~vue
<script setup lang="ts">
...
import CustomLightbox from "./CustomLightbox.vue";
</script>

<template>
  <VueScheduler 
    :customLightbox="CustomLightbox" 
  />
</template>
~~~

사용자 정의 컴포넌트는 다음을 받습니다:

- `data`
- `onSave(event)`
- `onCancel()`
- `onDelete()`
- `schedulerInstance`

~~~vue title='CustomLightbox.vue'
<script setup lang="ts">
import { ref, watch } from "vue";

const props = defineProps<{
  data: any;
  onSave: (event: any) => void;
  onCancel: () => void;
  onDelete: () => void;
}>();

const description = ref(props.data?.text || "");

watch(
  () => props.data,
  next => {
    description.value = next?.text || "";
  },
  { immediate: true }
);

function save() {
  props.onSave({ ...props.data, text: description.value });
}
</script>

<template>
  <div class="modal-backdrop lightbox" data-cy="custom-lightbox" @click.self="props.onCancel">
    <div class="custom-lightbox-dialog">
      <div class="custom-lightbox-title">Edit Event</div>
      <label class="custom-lightbox-label" for="event_text">Description</label>
      <textarea id="event_text" v-model="description" class="custom-lightbox-textarea" autofocus />
      <div class="custom-lightbox-actions">
        <button data-cy="custom-lightbox-save" @click="save">Save</button>
        <button @click="props.onCancel">Cancel</button>
        <button @click="props.onDelete">Delete</button>
      </div>
    </div>
  </div>
</template>
~~~


## 라이트박스를 라우트로 교체하기 {#replace-the-lightbox-with-a-route}

이벤트 편집기에 자체 페이지, 딥 링크 가능한 URL, 또는 모달에 맞지 않는 레이아웃이 필요할 때 이 패턴을 사용하세요. `customLightbox`를 제공하는 대신 라이트박스 이벤트를 가로채고 별도의 Vue Router 뷰로 이동하세요.

라우트 기반 편집기의 경우 `onBeforeLightbox(eventId)`로 내장 라이트박스를 막은 다음 편집기 라우트로 이동하세요.

~~~ts
function beforeLightbox(eventId: string | number) {
  router.push(`/scheduler/editor/${eventId}`);
  return false;
}
~~~

~~~vue
<VueScheduler :events="events" :onBeforeLightbox="beforeLightbox" />
~~~

공유 스토어나 부모 상태를 사용하여 편집기가 Scheduler에 전달된 같은 `events` 배열을 업데이트하도록 하세요.

모달 방식의 교체에는 [`customLightbox`](#replace-the-event-form-customlightbox)를 사용하는 것이 좋습니다.

## 사용자 정의 삭제 확인 모달 {#custom-delete-confirmation-modals}

내장 이벤트 삭제 확인을 교체하려면 `modals`를 사용하세요.

~~~ts
const modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete ${event.text}?`)) {
      callback();
    }
  },
  onRecurrenceConfirm: context => {
    return context.options.includes("series") ? "series" : "occurrence";
  }
};
~~~

~~~vue
<VueScheduler :events="events" :modals="modals" />
~~~

note:::
반복 동작을 커스터마이징할 때는 `recurring` 플러그인을 활성화하세요.
:::

## 타임라인, 유닛, 그리드 뷰 {#timeline-units-and-grid-views}

`views` 속성으로 고급 뷰를 구성하세요. 타임라인 속성의 전체 목록은 [여기](api/method/createtimelineview.md)에서 확인하세요.

~~~ts
const views = {
  timeline: {
    name: "rooms",
    render: "bar",
    y_property: "room_id",
    y_unit: [
      { key: 1, label: "Room 1" },
      { key: 2, label: "Room 2" }
    ],
    x_unit: "hour",
    x_step: 1,
    x_size: 12
  }
};
~~~

~~~vue
<VueScheduler
  :events="events"
  :plugins="{ timeline: true }"
  :views="views"
  view="rooms"
/>
~~~


## 다음 읽을거리 {#continue-with}

- [Vue Scheduler 개요](integrations/vue/overview.md)
- [구성 참조](integrations/vue/configuration-props.md)
- [데이터 바인딩 및 상태 관리 기초](integrations/vue/state/state-management-basics.md)
- [Pinia와 함께 Vue Scheduler 사용하기](integrations/vue/state/pinia.md)