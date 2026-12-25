---
title: Angular Scheduler 빠른 시작
sidebar_label: 빠른 시작
description: "독립형 Angular 앱에서 공식 Angular Scheduler 래퍼를 렌더링하는 단계별 가이드."
---

# Angular Scheduler 빠른 시작

:::note
이 튜토리얼은 DHTMLX Scheduler의 **Commercial, Enterprise 및 Ultimate** 에디션에 포함된 Angular 래퍼를 다룹니다.
**Individual** 또는 **GPL** 에디션을 사용 중이라면 대체 가이드를 따르세요:
[Angular 시작하기](integrations/angular/js-scheduler-angular.md).
:::

이 가이드는 독립형 Angular 애플리케이션에서 작동하는 Angular Scheduler를 렌더링합니다. 전용 Angular 컴포넌트 안에 Scheduler를 만들고, 그 컴포넌트를 앱 셸에 마운트합니다.

이 튜토리얼을 따라 만든 완전한 작업 프로젝트는 [GitHub에서 확인할 수 있습니다](https://github.com/DHTMLX/angular-scheduler-quick-start).

## 1. Angular 프로젝트 만들기 {#1-create-an-angular-project}

독립형 Angular 앱을 만드세요(Angular CLI):

~~~bash
ng new angular-scheduler-quick-start --standalone --routing=false --style=css
cd angular-scheduler-quick-start
~~~

Angular CLI가 아직 설치되지 않았다면 먼저 설치하세요(`npm install -g @angular/cli`).

## 2. Angular Scheduler 설치 {#2-install-angular-scheduler}

[설치 가이드](integrations/angular/installation.md)에 설명된 대로 Angular Scheduler를 설치하세요.

이 튜토리얼에서는 평가 패키지를 사용합니다:

~~~bash
npm install @dhtmlx/trial-angular-scheduler
~~~

또는

~~~bash
yarn add @dhtmlx/trial-angular-scheduler
~~~

이미 정식 패키지를 사용 중이라면 명령과 임포트에서 `@dhtmlx/trial-angular-scheduler`을 `@dhx/angular-scheduler`로 바꾸세요.

## 3. 전역 스타일 추가 {#3-add-global-styles}

`src/styles.css`을 열고 Scheduler 스타일을 추가하세요:

~~~css title="src/styles.css"
@import "@dhtmlx/trial-angular-scheduler/dist/angular-scheduler.css";

html,
body {
  height: 100%;
  margin: 0;
}

app-root {
  display: block;
  height: 100vh;
}
~~~

이 빠른 시작은 전역 CSS 임포트를 사용하므로, Scheduler 컴포넌트에 `ViewEncapsulation.None`을 설정할 필요가 없습니다.

나중에 Scheduler CSS 임포트나 내부 Scheduler 클래스에 대한 재정의를 컴포넌트 스타일시트로 옮기면, Angular의 기본 스타일 캡슐화 때문에 해당 선택자의 범위가 제한될 수 있습니다. 이 경우 해당 컴포넌트에 `encapsulation: ViewEncapsulation.None`를 설정하거나 스타일을 전역으로 유지하세요.

## 4. 데모 데이터 추가 {#4-add-demo-data}

`src/app/demo-data.ts`을 만드세요:

~~~ts title="src/app/demo-data.ts"
import type { Event } from "@dhtmlx/trial-angular-scheduler";

export const mainDate = new Date("2026-08-15T00:00:00Z");

export const schedulerEvents: Event[] = [
  { id: 1, start_date: new Date("2026-08-10T02:00:00Z"), end_date: new Date("2026-08-10T10:20:00Z"), text: "Product Strategy Hike" },
  { id: 2, start_date: new Date("2026-08-10T12:00:00Z"), end_date: new Date("2026-08-10T16:00:00Z"), text: "Agile Meditation and Release" },
  { id: 3, start_date: new Date("2026-08-11T06:00:00Z"), end_date: new Date("2026-08-11T11:00:00Z"), text: "Tranquil Tea Time" },
  { id: 4, start_date: new Date("2026-08-11T11:30:00Z"), end_date: new Date("2026-08-11T19:00:00Z"), text: "Sprint Review and Retreat" },
  { id: 5, start_date: new Date("2026-08-12T01:00:00Z"), end_date: new Date("2026-08-12T03:00:00Z"), text: "Kayaking Workshop" },
  { id: 6, start_date: new Date("2026-08-12T06:00:00Z"), end_date: new Date("2026-08-12T08:00:00Z"), text: "Stakeholder Sunset Yoga Session" },
  { id: 7, start_date: new Date("2026-08-12T07:00:00Z"), end_date: new Date("2026-08-12T12:00:00Z"), text: "Roadmap Alignment Walk" },
  { id: 8, start_date: new Date("2026-08-12T13:00:00Z"), end_date: new Date("2026-08-12T18:00:00Z"), text: "Mindful Team Building" },
  { id: 9, start_date: new Date("2026-08-13T01:00:00Z"), end_date: new Date("2026-08-13T18:00:00Z"), text: "Cross-Functional Expedition" },
  { id: 10, start_date: new Date("2026-08-13T14:00:00Z"), end_date: new Date("2026-08-13T20:00:00Z"), text: "User Feedback Picnic" },
  { id: 11, start_date: new Date("2026-08-14T03:00:00Z"), end_date: new Date("2026-08-14T08:00:00Z"), text: "Demo and Showcase" },
  { id: 12, start_date: new Date("2026-08-14T11:00:00Z"), end_date: new Date("2026-08-14T17:00:00Z"), text: "Quality Assurance Spa Day" },
  { id: 13, start_date: new Date("2026-08-15T01:00:00Z"), end_date: new Date("2026-08-15T03:00:00Z"), text: "Motion Cycling Adventure" },
  { id: 14, start_date: new Date("2026-08-15T10:00:00Z"), end_date: new Date("2026-08-15T16:00:00Z"), text: "Competitor Analysis Beach Day" },
  { id: 15, start_date: new Date("2026-08-16T02:00:00Z"), end_date: new Date("2026-08-16T06:00:00Z"), text: "Creativity Painting Retreat" },
];
~~~

## 5. Scheduler 컴포넌트 만들기 {#5-create-a-scheduler-component}

`src/app/scheduler.component.ts`을 만드세요:

~~~ts title="src/app/scheduler.component.ts"
import { Component } from "@angular/core";
import {
  DhxSchedulerComponent,
  type AngularSchedulerDataConfig,
  type Event,
  type SchedulerConfig,
} from "@dhtmlx/trial-angular-scheduler";
import { mainDate, schedulerEvents } from "./demo-data";

@Component({
  selector: "app-scheduler",
  standalone: true,
  imports: [DhxSchedulerComponent],
  host: { style: "display:block;height:100%;" },
  template: `
    <dhx-scheduler
      [events]="events"
      [date]="date"
      [config]="config"
      [data]="dataConfig"
      view="week">
    </dhx-scheduler>
  `,
})
export class SchedulerComponent {
  events: Event[] = schedulerEvents;
  date = mainDate;

  config: SchedulerConfig = {
    first_hour: 6,
    last_hour: 22,
  };

  dataConfig: AngularSchedulerDataConfig = {
    save: (entity, action, data, id) => {
      console.log("[data.save]", entity, action, data, id);
    },
  };
}
~~~

## 6. 앱 셸에 Scheduler 렌더링하기 {#6-render-scheduler-in-the-app-shell}

`src/app/app.ts`을 교체하세요:

~~~ts title="src/app/app.ts"
import { Component } from "@angular/core";
import { SchedulerComponent } from "./scheduler.component";

@Component({
  selector: "app-root",
  standalone: true,
  imports: [SchedulerComponent],
  template: `<app-scheduler></app-scheduler>`,
})
export class App {}
~~~

Angular 프로젝트가 `app.component.ts` 대신 `app.ts`를 사용한다면, 같은 컴포넌트 코드를 그곳에 적용하고 `main.ts`가 기대하는 클래스 이름을 유지하세요.

## 7. 앱 시작 {#7-start-the-app}

~~~bash
ng serve
~~~

`http://localhost:4200`을 여세요. 데모 이벤트와 함께 주간 뷰로 렌더링된 Scheduler가 보여야 합니다. 편집 내용은 `data.save`를 통해 기록됩니다.

기존 앱에 Scheduler를 추가하는 경우 현재 앱 셸을 유지하고, `<app-scheduler>`을 대상 페이지나 라우트 컴포넌트에 넣으세요. 상위 레이아웃이 Scheduler 영역에 높이를 제공하는지 확인하세요.

## 선택 사항: 최소 로컬 저장 처리 {#optional-minimal-local-save-handling}

다음 단계로, 로깅을 로컬 배열 동기화로 바꾸세요:

~~~ts title="src/app/scheduler.component.ts"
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
~~~

여러 변경을 묶어 처리하려면 `data.batchSave`를 사용하고, 모든 변경을 하나의 상태 트랜잭션에서 처리하세요.

## GitHub 데모 저장소 {#github-demo-repository}

이 튜토리얼을 따라 만든 완전한 작업 프로젝트는 [GitHub에서 제공됩니다](https://github.com/DHTMLX/angular-scheduler-quick-start).

## 다음 단계 {#continue-with}

- [Angular Scheduler 개요](integrations/angular/overview.md)
- [구성 참조](integrations/angular/configuration-props.md)
- [데이터 바인딩 및 상태 관리 기초](integrations/angular/state/state-management-basics.md)
