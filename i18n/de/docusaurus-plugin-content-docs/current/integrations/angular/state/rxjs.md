---
title: Angular Scheduler mit RxJS verwenden
sidebar_label: RxJS
description: "Schritt-für-Schritt-Anleitung zur Integration des Angular Scheduler mit einem RxJS-State-Service über BehaviorSubject und data.batchSave."
---

# Angular Scheduler + RxJS-Tutorial

Dieses Tutorial zeigt ein praxisnahes Angular-Muster für die zustandsgesteuerte Verwaltung des Schedulers mit einem injizierbaren RxJS-Service.

Das Ergebnis:

- ein `BehaviorSubject` hält Events, aktives Datum, aktive Ansicht und Verlauf,
- die Shell-Komponente stellt ein View-Modell mit `AsyncPipe` bereit,
- Bearbeitungen im Scheduler fließen über `data.batchSave` in den Store,
- Undo/Redo und die Toolbar-Navigation werden im selben Service behandelt.

Ein vollständiges funktionierendes Projekt, das diesem Tutorial folgt, finden Sie auf GitHub: [angular-scheduler-rxjs-starter](https://github.com/DHTMLX/angular-scheduler-rxjs-starter).

## Voraussetzungen {#prerequisites}

- Angular-App mit installiertem Angular Scheduler (siehe [Installation](integrations/angular/installation.md)).
- Funktionierende Darstellung des Wrappers (siehe [Schnellstart](integrations/angular/quick-start.md)).
- Grundkenntnisse in Angular-Dependency-Injection und RxJS.

Dieses Tutorial verwendet das Evaluierungspaket `@dhtmlx/trial-angular-scheduler`. Wenn Sie bereits das Professional-Paket verwenden, ersetzen Sie es in den Importen durch `@dhx/angular-scheduler`.

## Projektstruktur {#project-layout}

Der Starter teilt das Feature in eine kleine Anzahl von Dateien auf:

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

`SchedulerStore` wird von `SchedulerDemoComponent` bereitgestellt, sodass jede dargestellte Demo-Shell eigene, isolierte Events sowie einen eigenen Undo/Redo-Verlauf erhält.

## 1. Seed-Daten definieren {#1-define-seed-data}

Erstellen Sie `src/app/scheduler-demo.data.ts`:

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

## 2. Store aufbauen {#2-build-the-store}

Erstellen Sie `src/app/scheduler-demo.store.ts`:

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

Warum diese Struktur funktioniert:

- Der Store kopiert Event-Datumswerte beim Bereitstellen des States, sodass Bearbeitungen im Scheduler die Verlaufs-Snapshots nicht per Referenz verändern können.
- `dataConfig.batchSave` ist stabil und delegiert alle gruppierten Änderungen an den Store.
- `pushHistory()` ermöglicht das Rückgängigmachen von Event-Bearbeitungen, Datumsänderungen und Ansichtswechseln.
- ID-Vergleiche verwenden `String()`, weil Event-IDs im Scheduler Strings oder Zahlen sein können.

## 3. Die Scheduler-Ansichtskomponente erstellen {#3-create-the-scheduler-view-component}

Erstellen Sie `src/app/components/scheduler/scheduler-view.component.ts`:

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

Erstellen Sie `src/app/components/scheduler/scheduler-view.component.html`:

~~~html title="src/app/components/scheduler/scheduler-view.component.html"
<dhx-scheduler
  [events]="events"
  [date]="date"
  [view]="view"
  [data]="data"
  [xy]="xy">
</dhx-scheduler>
~~~

Die Ansichtskomponente ist bewusst schlank. Sie weiß nur, wie Eingaben an den Wrapper übergeben werden.

## 4. Eine benutzerdefinierte Toolbar-Komponente erstellen {#4-build-a-custom-toolbar-component}

`src/app/components/toolbar/toolbar.component.ts` ist eine rein darstellende Komponente: Eingaben für den aktuellen State, Ausgaben für die Absicht des Benutzers. Sie kennt den Store nicht.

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
Eine einfach gehaltene Toolbar bedeutet, dass die Shell ändern kann, woher der State stammt (anderer Store, andere Eingabenamen), ohne die Toolbar anzupassen.

## 5. Die Shell zusammensetzen {#5-compose-the-shell}

Erstellen Sie `src/app/scheduler-demo.component.ts`:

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

Erstellen Sie `src/app/scheduler-demo.component.html`:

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

Das Toolbar-Markup kann wie im Starter-Projekt in eine eigene Komponente ausgelagert werden. Halten Sie sie rein darstellend: Eingaben für den aktuellen State, Ausgaben für die Absicht des Benutzers.

## 6. In die App einbinden {#6-wire-it-into-the-app}

Binden Sie die Shell als Root-Ansicht oder als Routenziel ein:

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

## 7. Datenfluss und Begründung {#7-data-flow-and-rationale}

Bei einer typischen Bearbeitung, etwa beim Ziehen eines Events:

1. Der Benutzer bearbeitet ein Event im Scheduler.
2. Der Scheduler sendet Änderungen auf niedriger Ebene aus.
3. Der Wrapper bündelt sie und ruft `data.batchSave(changes)` auf.
4. Die Shell leitet den stabilen Callback an `SchedulerStore.applyBatch(changes)` weiter.
5. Der Store wendet alle Event-Änderungen in einer Transaktion an.
6. Der Store übergibt einen Snapshot an `past`, leert `future` und sendet den neuen State aus.
7. `vm$` gibt ein neues View-Modell aus, und Angular bindet die geänderten `<dhx-scheduler>`-Eingaben neu.

Auf diese Weise bleibt der Angular-State die maßgebliche Quelle, und die Verarbeitung vieler Scheduler-Aktionen bleibt effizient.

## Häufige Fallstricke {#common-pitfalls}

- **`data.save` verwenden, wenn eine Benutzeraktion viele Änderungen auf niedriger Ebene erzeugen kann.** `data.batchSave` fasst gruppierte Bearbeitungen zu einer einzigen Store-Aktualisierung zusammen.
- **`vm.events` direkt in einer Komponente verändern.** Das direkte Verändern von View-Modell-Arrays kann den aktuellen State und den Verlauf beschädigen.
- **Snapshot-Arrays ohne Kopie wiederverwenden.** Undo/Redo sollte unabhängige Kopien wiederherstellen.
- **Imperative `instance`-Mutationen mit kontrollierten `events`-Aktualisierungen mischen.** Wenn Sie Events über die Instanz hinzufügen oder löschen, aktualisieren Sie auch den Store.

## Weiter mit {#continue-with}

- [Grundlagen der Datenbindung und -verwaltung im Angular Scheduler](integrations/angular/state/state-management-basics.md)
- [Verwenden von DHTMLX-Scheduler-Eigenschaften im Angular Scheduler](integrations/angular/configuration-props.md)
- [Übersicht über den Angular Scheduler](integrations/angular/overview.md)
