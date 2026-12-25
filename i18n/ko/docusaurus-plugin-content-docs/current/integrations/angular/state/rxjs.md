---
title: RxJS와 함께 Angular Scheduler 사용하기
sidebar_label: RxJS
description: "BehaviorSubject와 data.batchSave를 사용해 Angular Scheduler를 RxJS 상태 서비스와 통합하는 단계별 가이드."
---

# Angular Scheduler + RxJS 튜토리얼

이 튜토리얼은 주입 가능한 RxJS 서비스를 사용해 상태 기반 Scheduler 관리를 구현하는 실용적인 Angular 패턴을 보여줍니다.

결과:

- `BehaviorSubject`는 이벤트, 활성 날짜, 활성 뷰 및 히스토리를 보관합니다,
- 셸 컴포넌트는 `AsyncPipe`를 포함한 뷰 모델을 노출합니다,
- Scheduler 편집은 `data.batchSave`를 통해 스토어로 흘러들어갑니다,
- 실행 취소/다시 실행과 툴바 탐색은 같은 서비스에서 처리됩니다.

이 튜토리얼을 따라 만든 완전한 작업 프로젝트는 GitHub에 있습니다: [angular-scheduler-rxjs-starter](https://github.com/DHTMLX/angular-scheduler-rxjs-starter).

## 사전 요구 사항 {#prerequisites}

- Angular Scheduler가 설치된 Angular 앱([설치](integrations/angular/installation.md) 참조).
- 래퍼 렌더링이 정상 작동하는 상태([빠른 시작](integrations/angular/quick-start.md) 참조).
- Angular 의존성 주입과 RxJS에 대한 기본 지식.

이 튜토리얼은 평가 패키지 `@dhtmlx/trial-angular-scheduler`를 사용합니다. 정식 패키지를 이미 사용 중이라면 임포트에서 `@dhx/angular-scheduler`로 바꾸세요.

## 프로젝트 구조 {#project-layout}

스타터는 기능을 몇 개의 파일로 나눕니다:

~~~text
src/app/
  scheduler-demo.component.*        <-- feature shell and DHTMLX Scheduler host
  scheduler-demo.store.ts           <-- RxJS state, batch flow, history
  scheduler-demo.data.ts            <-- initial events
  components/
    scheduler/
      scheduler-view.component.ts
      scheduler-view.component.html
    toolbar/
      toolbar.component.ts
      toolbar.component.html
~~~

`SchedulerStore`는 `SchedulerDemoComponent`가 제공하므로, 렌더링된 각 데모 셸은 분리된 이벤트와 실행 취소/다시 실행 히스토리를 가집니다.

## 1. 시드 데이터 정의 {#1-define-seed-data}

`src/app/scheduler-demo.data.ts`을 만드세요:

~~~ts title="src/app/scheduler-demo.data.ts"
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

## 2. 스토어 구현 {#2-build-the-store}

`src/app/scheduler-demo.store.ts`을 만드세요:

~~~ts title="src/app/scheduler-demo.store.ts"
import { Injectable } from "@angular/core";
import type { AngularSchedulerDataConfig, BatchChanges, Event } from "@dhtmlx/trial-angular-scheduler";
import { BehaviorSubject, map } from "rxjs";
import { mainDate, schedulerEvents } from "./scheduler-demo.data";

export type SchedulerView = "day" | "week" | "month";

interface Snapshot {
  events: Event[];
  date: Date;
  view: SchedulerView;
}

interface SchedulerStoreState {
  events: Event[];
  date: Date;
  view: SchedulerView;
  past: Snapshot[];
  future: Snapshot[];
}

export interface SchedulerViewModel {
  events: Event[];
  date: Date;
  view: SchedulerView;
  formattedDate: string;
  canUndo: boolean;
  canRedo: boolean;
}

const cloneDate = (value: unknown): Date | undefined => {
  if (value instanceof Date) return new Date(value.getTime());
  if (typeof value === "string") return new Date(value);
  return undefined;
};

const cloneEvent = (event: Event): Event => ({
  ...event,
  start_date: cloneDate(event.start_date),
  end_date: cloneDate(event.end_date),
});

@Injectable()
export class SchedulerStore {
  private readonly maxHistory = 50;
  private readonly stateSubject = new BehaviorSubject<SchedulerStoreState>(this.createInitialState());
  private readonly state$ = this.stateSubject.asObservable();

  readonly vm$ = this.state$.pipe(map(state => this.createViewModel(state)));

  readonly dataConfig: AngularSchedulerDataConfig = {
    batchSave: changes => this.applyBatch(changes),
  };

  setView(view: SchedulerView): void {
    const state = this.stateSubject.value;
    if (state.view === view) return;

    const withHistory = this.pushHistory(state);
    this.stateSubject.next({ ...withHistory, view });
  }

  setDate(date: Date): void {
    const state = this.stateSubject.value;
    if (state.date.getTime() === date.getTime()) return;

    const withHistory = this.pushHistory(state);
    this.stateSubject.next({ ...withHistory, date: new Date(date) });
  }

  addDate(step: number): void {
    const state = this.stateSubject.value;
    const next = new Date(state.date);

    if (state.view === "day") next.setDate(next.getDate() + step);
    else if (state.view === "week") next.setDate(next.getDate() + step * 7);
    else next.setMonth(next.getMonth() + step);

    this.setDate(next);
  }

  undo(): void {
    const state = this.stateSubject.value;
    if (state.past.length === 0) return;

    const previous = state.past[state.past.length - 1];
    const current = this.createSnapshot(state);
    const restored = this.restoreSnapshot(previous);

    this.stateSubject.next({
      ...state,
      ...restored,
      past: state.past.slice(0, -1),
      future: [current, ...state.future],
    });
  }

  redo(): void {
    const state = this.stateSubject.value;
    if (state.future.length === 0) return;

    const next = state.future[0];
    const current = this.createSnapshot(state);
    const restored = this.restoreSnapshot(next);

    this.stateSubject.next({
      ...state,
      ...restored,
      past: this.trimPast([...state.past, current]),
      future: state.future.slice(1),
    });
  }

  applyBatch(changes: BatchChanges): void {
    const updates = changes.events ?? [];
    if (updates.length === 0) return;

    const state = this.stateSubject.value;
    const withHistory = this.pushHistory(state);
    let events = withHistory.events;

    updates.forEach(change => {
      if (change.action === "delete") {
        events = events.filter(event => String(event.id) !== String(change.id));
        return;
      }

      const nextEvent = cloneEvent(change.data as Event);
      events = events.some(event => String(event.id) === String(change.id))
        ? events.map(event => (String(event.id) === String(change.id) ? nextEvent : event))
        : [...events, nextEvent];
    });

    this.stateSubject.next({ ...withHistory, events });
  }

  private createInitialState(): SchedulerStoreState {
    return {
      events: schedulerEvents.map(cloneEvent),
      date: new Date(mainDate),
      view: "week",
      past: [],
      future: [],
    };
  }

  private createViewModel(state: SchedulerStoreState): SchedulerViewModel {
    return {
      events: state.events.map(cloneEvent),
      date: new Date(state.date),
      view: state.view,
      formattedDate: state.date.toLocaleDateString(undefined, {
        weekday: "short",
        year: "numeric",
        month: "short",
        day: "numeric",
      }),
      canUndo: state.past.length > 0,
      canRedo: state.future.length > 0,
    };
  }

  private pushHistory(state: SchedulerStoreState): SchedulerStoreState {
    return {
      ...state,
      past: this.trimPast([...state.past, this.createSnapshot(state)]),
      future: [],
    };
  }

  private createSnapshot(state: SchedulerStoreState): Snapshot {
    return {
      events: state.events.map(cloneEvent),
      date: new Date(state.date),
      view: state.view,
    };
  }

  private restoreSnapshot(snapshot: Snapshot): Pick<SchedulerStoreState, "events" | "date" | "view"> {
    return {
      events: snapshot.events.map(cloneEvent),
      date: new Date(snapshot.date),
      view: snapshot.view,
    };
  }

  private trimPast(past: Snapshot[]): Snapshot[] {
    return past.length <= this.maxHistory ? past : past.slice(past.length - this.maxHistory);
  }
}
~~~

이 구조가 효과적인 이유:

- 스토어는 상태를 노출할 때 이벤트 날짜를 복제하므로, Scheduler 편집이 히스토리 스냅샷을 참조로 변경할 수 없습니다.
- `dataConfig.batchSave`는 안정적이며 모든 그룹 변경을 스토어에 위임합니다.
- `pushHistory()`는 이벤트 편집, 날짜 변경, 뷰 변경을 실행 취소 가능하게 만듭니다.
- Scheduler 이벤트 ID는 문자열 또는 숫자일 수 있으므로 ID 비교에는 `String()`를 사용합니다.

## 3. Scheduler 뷰 컴포넌트 만들기 {#3-create-the-scheduler-view-component}

`src/app/components/scheduler/scheduler-view.component.ts`을 만드세요:

~~~ts title="src/app/components/scheduler/scheduler-view.component.ts"
import { Component, Input } from "@angular/core";
import {
  DhxSchedulerComponent,
  type AngularSchedulerDataConfig,
  type Event,
  type SchedulerXY,
} from "@dhtmlx/trial-angular-scheduler";
import type { SchedulerView } from "../../scheduler-demo.store";

@Component({
  selector: "app-scheduler-view",
  standalone: true,
  imports: [DhxSchedulerComponent],
  templateUrl: "./scheduler-view.component.html",
})
export class SchedulerViewComponent {
  @Input() events: Event[] = [];
  @Input() date = new Date();
  @Input() view: SchedulerView = "week";
  @Input() data: AngularSchedulerDataConfig | null = null;
  @Input() xy: SchedulerXY = {};
}
~~~

`src/app/components/scheduler/scheduler-view.component.html`을 만드세요:

~~~html title="src/app/components/scheduler/scheduler-view.component.html"
<dhx-scheduler
  [events]="events"
  [date]="date"
  [view]="view"
  [data]="data"
  [xy]="xy">
</dhx-scheduler>
~~~

뷰 컴포넌트는 의도적으로 단순하게 만들어졌습니다. 래퍼에 입력을 전달하는 방법만 알고 있습니다.

## 4. 사용자 정의 툴바 컴포넌트 만들기 {#4-build-a-custom-toolbar-component}

`src/app/components/toolbar/toolbar.component.ts`는 프레젠테이션 전용 컴포넌트입니다. 현재 상태는 입력으로, 사용자의 의도는 출력으로 받습니다. 스토어에 대해서는 알지 못합니다.

```ts title="src/app/components/toolbar/toolbar.component.ts"
import { Component, EventEmitter, Input, Output } from '@angular/core';
import type { SchedulerView } from '../../scheduler-demo.store';

@Component({
  selector: 'app-toolbar',
  standalone: true,
  templateUrl: './toolbar.component.html',
  styleUrl: './toolbar.component.css',
})
export class ToolbarComponent {
  @Input() canUndo = false;
  @Input() canRedo = false;
  @Input() view: SchedulerView = 'week';
  @Input() formattedDate = '';

  @Output() undoClick = new EventEmitter<void>();
  @Output() redoClick = new EventEmitter<void>();
  @Output() viewChange = new EventEmitter<SchedulerView>();
  @Output() dateStep = new EventEmitter<number>();
  @Output() dateChange = new EventEmitter<Date>();

  today(): void {
    this.dateChange.emit(new Date());
  }
}
```

```html title="src/app/components/toolbar/toolbar.component.html"
<div class="demo-toolbar timeline-toolbar">
  <button type="button" [disabled]="!canUndo" (click)="undoClick.emit()">
    Undo
  </button>
  <button type="button" [disabled]="!canRedo" (click)="redoClick.emit()">
    Redo
  </button>
  <button
    type="button"
    [class.active]="view === 'day'"
    (click)="viewChange.emit('day')"
  >
    Day
  </button>
  <button
    type="button"
    [class.active]="view === 'week'"
    (click)="viewChange.emit('week')"
  >
    Week
  </button>
  <button
    type="button"
    [class.active]="view === 'month'"
    (click)="viewChange.emit('month')"
  >
    Month
  </button>
  <span class="toolbar-spacer"></span>
  <span class="toolbar-date">{{ formattedDate }}</span>
  <span class="toolbar-spacer"></span>
  <button type="button" (click)="dateStep.emit(-1)">&lt;</button>
  <button type="button" (click)="today()">Today</button>
  <button type="button" (click)="dateStep.emit(1)">&gt;</button>
</div>
```
툴바를 단순하게 유지하면, 셸이 상태 공급 방식(다른 스토어, 다른 입력 이름 등)을 바꿔도 툴바를 수정할 필요가 없습니다.

## 5. 셸 구성하기 {#5-compose-the-shell}

`src/app/scheduler-demo.component.ts`을 만드세요:

~~~ts title="src/app/scheduler-demo.component.ts"
import { AsyncPipe } from "@angular/common";
import { Component, inject } from "@angular/core";
import { type SchedulerXY } from "@dhtmlx/trial-angular-scheduler";
import { SchedulerViewComponent } from "./components/scheduler/scheduler-view.component";
import { ToolbarComponent } from "./components/toolbar/toolbar.component";
import { SchedulerStore, type SchedulerView } from "./scheduler-demo.store";

@Component({
  selector: "app-scheduler-demo",
  standalone: true,
  imports: [AsyncPipe, ToolbarComponent, SchedulerViewComponent],
  providers: [SchedulerStore],
  templateUrl: "./scheduler-demo.component.html",
  styleUrl: "./scheduler-demo.component.css"
})

export class SchedulerDemoComponent {
  private readonly store = inject(SchedulerStore);

  readonly vm$ = this.store.vm$;
  readonly dataConfig = this.store.dataConfig;
  
  xy: SchedulerXY = { nav_height: 0 };
  
  setView(view: SchedulerView): void {
    this.store.setView(view);
  }

  setDate(date: Date): void {
    this.store.setDate(date);
  }

  addDate(step: number): void {
    this.store.addDate(step);
  }

  undo(): void {
    this.store.undo();
  }

  redo(): void {
    this.store.redo();
  }
}
~~~

`src/app/scheduler-demo.component.html`을 만드세요:

~~~html title="src/app/scheduler-demo.component.html"
@if (vm$ | async; as vm) {
  <section class="demo-panel" data-cy="state-management-demo" data-sample="state-management">
    <app-toolbar
      [canUndo]="vm.canUndo"
      [canRedo]="vm.canRedo"
      [view]="vm.view"
      [formattedDate]="vm.formattedDate"
      (undoClick)="undo()"
      (redoClick)="redo()"
      (viewChange)="setView($event)"
      (dateChange)="setDate($event)"
      (dateStep)="addDate($event)"
    ></app-toolbar>

    <app-scheduler-view
      [events]="vm.events"
      [date]="vm.date"
      [view]="vm.view"
      [data]="dataConfig"
      [xy]="xy"
    ></app-scheduler-view>
  </section>
}

~~~

툴바 마크업은 스타터 프로젝트처럼 별도의 컴포넌트로 분리할 수 있습니다. 프레젠테이션 전용으로 유지하세요: 현재 상태는 입력으로, 사용자 의도는 출력으로 처리합니다.

## 6. 앱에 연결하기 {#6-wire-it-into-the-app}

셸을 루트 뷰 또는 라우트 대상으로 마운트하세요:

~~~ts title="src/app/app.ts"
import { Component } from '@angular/core';
import { SchedulerDemoComponent } from './scheduler-demo.component';

@Component({
  selector: 'app-root',
  imports: [SchedulerDemoComponent],
  standalone: true,
  template: `<app-scheduler-demo></app-scheduler-demo>`,
})

export class App {}
~~~

## 7. 데이터 흐름과 근거 {#7-data-flow-and-rationale}

이벤트를 드래그하는 것처럼 일반적인 편집의 경우:

1. 사용자가 Scheduler에서 이벤트를 편집합니다.
2. Scheduler가 저수준 변경을 내보냅니다.
3. 래퍼가 이를 묶어 `data.batchSave(changes)`를 호출합니다.
4. 셸은 안정적인 콜백을 `SchedulerStore.applyBatch(changes)`에 전달합니다.
5. 스토어는 모든 이벤트 변경을 하나의 트랜잭션에서 적용합니다.
6. 스토어는 스냅샷을 `past`에 푸시하고, `future`를 비운 다음 새 상태를 내보냅니다.
7. `vm$`는 새 뷰 모델을 내보내고, Angular는 변경된 `<dhx-scheduler>` 입력을 다시 바인딩합니다.

이 구조는 Angular 상태를 원본 데이터로 유지하면서도 대량의 Scheduler 동작을 효율적으로 처리합니다.

## 흔한 실수 {#common-pitfalls}

- **한 번의 사용자 동작이 많은 저수준 변경을 만들 수 있는데 `data.save`를 사용하는 것.** `data.batchSave`는 그룹 편집을 하나의 스토어 업데이트로 묶습니다.
- **컴포넌트에서 `vm.events`를 직접 변경하는 것.** 뷰 모델 배열을 제자리에서 변경하면 현재 상태와 히스토리가 손상될 수 있습니다.
- **복제 없이 스냅샷 배열을 재사용하는 것.** 실행 취소/다시 실행은 독립적인 복사본을 복원해야 합니다.
- **명령형 `instance` 변경과 제어형 `events`를 섞는 것.** 인스턴스를 통해 이벤트를 추가하거나 삭제하면 스토어도 업데이트하세요.

## 다음 단계 {#continue-with}

- [데이터 바인딩 및 상태 관리 기초](integrations/angular/state/state-management-basics.md)
- [구성 참조](integrations/angular/configuration-props.md)
- [Angular Scheduler 개요](integrations/angular/overview.md)
