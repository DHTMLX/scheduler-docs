---
title: Schnellstart mit dem Angular Scheduler
sidebar_label: Schnellstart
description: "Schritt-für-Schritt-Anleitung zur Darstellung des offiziellen Angular-Scheduler-Wrappers in einer eigenständigen Angular-App."
---

# Schnellstart mit dem Angular Scheduler

:::note
Dieses Tutorial behandelt den Angular-Wrapper, der in den Editionen **Commercial, Enterprise und Ultimate** von DHTMLX Scheduler enthalten ist.
Wenn Sie die Edition **Individual** oder **GPL** verwenden, folgen Sie stattdessen der alternativen Anleitung:
[dhtmlxScheduler mit Angular](integrations/angular/js-scheduler-angular.md).
:::

Diese Anleitung stellt einen funktionsfähigen Angular Scheduler in einer eigenständigen Angular-Anwendung dar. Dazu wird der Scheduler in einer eigenen Angular-Komponente erstellt, die in die App-Shell eingebunden wird.

Ein vollständiges funktionierendes Projekt, das diesem Tutorial folgt, finden Sie [auf GitHub](https://github.com/DHTMLX/angular-scheduler-quick-start).

## 1. Angular-Projekt erstellen {#1-create-an-angular-project}

Erstellen Sie eine eigenständige Angular-App mit der Angular CLI:

~~~bash
ng new angular-scheduler-quick-start --standalone --routing=false --style=css
cd angular-scheduler-quick-start
~~~

Falls die Angular CLI noch nicht installiert ist, installieren Sie sie zuerst (`npm install -g @angular/cli`).

## 2. Angular Scheduler installieren {#2-install-angular-scheduler}

Installieren Sie den Angular Scheduler wie in der [Installationsanleitung](integrations/angular/installation.md) beschrieben.

In diesem Tutorial verwenden wir das Evaluierungspaket:

~~~bash
npm install @dhtmlx/trial-angular-scheduler
~~~

oder

~~~bash
yarn add @dhtmlx/trial-angular-scheduler
~~~

Wenn Sie bereits das Professional-Paket verwenden, ersetzen Sie `@dhtmlx/trial-angular-scheduler` durch `@dhx/angular-scheduler` in den Befehlen und Importen.

## 3. Globale Styles hinzufügen {#3-add-global-styles}

Öffnen Sie `src/styles.css` und fügen Sie die Scheduler-Styles hinzu:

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

Diese Schnellstart-Anleitung verwendet einen globalen CSS-Import. Daher benötigen Sie `ViewEncapsulation.None` in der Scheduler-Komponente nicht.

Falls Sie den CSS-Import des Schedulers oder Überschreibungen für interne Scheduler-Klassen später in ein Komponenten-Stylesheet verschieben, kann die Standardkapselung von Angular diese Selektoren einschränken. Setzen Sie in diesem Fall `encapsulation: ViewEncapsulation.None` für diese Komponente oder belassen Sie die Styles global.

## 4. Demo-Daten hinzufügen {#4-add-demo-data}

Erstellen Sie `src/app/demo-data.ts`:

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

## 5. Scheduler-Komponente erstellen {#5-create-a-scheduler-component}

Erstellen Sie `src/app/scheduler.component.ts`:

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

## 6. Scheduler in der App-Shell darstellen {#6-render-scheduler-in-the-app-shell}

Ersetzen Sie `src/app/app.ts`:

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

Wenn Ihr Angular-Projekt `app.component.ts` anstelle von `app.ts` verwendet, wenden Sie denselben Komponentencode dort an und behalten Sie den Klassennamen bei, den Ihr `main.ts` erwartet.

## 7. App starten {#7-start-the-app}

~~~bash
ng serve
~~~

Öffnen Sie `http://localhost:4200`. Sie sollten den Scheduler in der Wochenansicht mit den Demo-Events sehen. Änderungen werden über `data.save` protokolliert.

Wenn Sie den Scheduler zu einer bestehenden App hinzufügen, behalten Sie Ihre App-Shell bei und platzieren `<app-scheduler>` auf der Zielseite oder in der Routen-Komponente. Stellen Sie sicher, dass das übergeordnete Layout dem Scheduler-Bereich eine Höhe gibt.

## Optional: Minimale lokale Speicherverarbeitung {#optional-minimal-local-save-handling}

Ersetzen Sie als nächsten Schritt das Logging durch die Synchronisierung eines lokalen Arrays:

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

Für gruppierte Aktualisierungen verwenden Sie bevorzugt `data.batchSave` und verarbeiten alle Änderungen in einer einzigen State-Transaktion.

## GitHub-Demo-Repository {#github-demo-repository}

Ein vollständiges funktionierendes Projekt, das diesem Tutorial folgt, ist [auf GitHub verfügbar](https://github.com/DHTMLX/angular-scheduler-quick-start).

## Weiter mit {#continue-with}

- [Übersicht über den Angular Scheduler](integrations/angular/overview.md)
- [Verwenden von DHTMLX-Scheduler-Eigenschaften im Angular Scheduler](integrations/angular/configuration-props.md)
- [Grundlagen der Datenbindung und -verwaltung im Angular Scheduler](integrations/angular/state/state-management-basics.md)
