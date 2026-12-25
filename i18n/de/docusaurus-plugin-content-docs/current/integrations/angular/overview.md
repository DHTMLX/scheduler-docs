---
title: Übersicht über den Angular Scheduler
sidebar_label: Übersicht
description: "Architekturübersicht über den Angular Scheduler: Funktionen, Datenfluss, Events, Lebenszyklus und Anpassungsmuster."
---

# Übersicht über den Angular Scheduler

Der Angular Scheduler ist der offizielle Angular-Wrapper für DHTMLX Scheduler. Er stellt den Scheduler als Angular-Komponente (`<dhx-scheduler>`) mit typisierten Eingaben und Ausgaben bereit und behält den Zugriff auf die zugrunde liegende Scheduler-Instanz.

Wenn Sie zuerst Installation und Projekteinrichtung benötigen, beginnen Sie mit [Schnellstart mit dem Angular Scheduler](integrations/angular/quick-start.md).


## Kernfunktionen {#core-capabilities}

Der Wrapper ist für einfache wie auch für fortgeschrittene Angular-Integrationen gedacht:

- Deklarative Einrichtung mit `events`, `date`, `view`, `config`, `templates`, `plugins`, `theme` und `locale`.
- Kontrollierte Ereignissynchronisierung über `events`.
- Änderungsbehandlung über `data.save` und `data.batchSave`.
- Callback-Verknüpfung über `on<EventName>`-Eingaben.
- Lebenszyklussignal über `(ready)` mit Zugriff auf die initialisierte Scheduler-Instanz.
- Angular-basierte Anpassungs-Hooks: `customLightbox`, `eventBoxRenderer`, `modals` und `templateComponent(...)`.
- Zusätzliche Ansichtsregistrierung über `views` für Timeline-, Units- und Grid-Konfigurationen.

## Grundlegende Verwendung des Wrappers {#basic-wrapper-usage}

Verwenden Sie Eingaben für Kalenderdaten, Konfiguration und Ereignisbehandlung.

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

Die vollständige Liste der Eingaben finden Sie unter [Verwenden von DHTMLX-Scheduler-Eigenschaften im Angular Scheduler](integrations/angular/configuration-props.md).

## Datenbesitzmodell wählen {#choose-a-data-ownership-model}

Der Wrapper unterstützt zwei grundlegende Datenbesitzmodelle.

- **Angular-State oder Store als maßgebliche Quelle**: Übergeben Sie `events`, verarbeiten Sie Änderungen über `data.save` oder `data.batchSave` und aktualisieren Sie den Angular-State.
- **Scheduler als maßgebliche Quelle**: Lassen Sie `events` weg, laden Sie die Daten über `data.load` und überlassen Sie dem Scheduler und Ihrem Backend den Lebenszyklus der Live-Daten.

Wenn Angular die Daten verwaltet, verwenden Sie bevorzugt typisierten `SerializedEvent[]`-State, damit der Rest Ihrer Anwendung auf Änderungen im Scheduler reagieren kann.

Vollständige Hinweise zur Datenverwaltung finden Sie unter [Grundlagen der Datenbindung und -verwaltung im Angular Scheduler](integrations/angular/state/state-management-basics.md).

## Events behandeln {#handle-events}

Verwenden Sie `on<EventName>`-Eingaben für Scheduler-Callbacks und `(ready)` für die einmalige Einrichtung nach der Initialisierung.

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

Verwenden Sie Event-Eingaben für das Interaktionsverhalten. Verwenden Sie `(ready)` für Logik, die eine initialisierte Instanz erfordert.

## ViewChild-Zugriff und imperative Grenzen {#viewchild-access-and-imperative-boundaries}

Wenn Eingaben nicht ausreichen, greifen Sie über `@ViewChild` auf die Wrapper-Instanz zu und verwenden anschließend `.instance`.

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

Wenn Sie Event-Daten über `instance` verändern, halten Sie den Angular-State synchron. Andernfalls kann die nächste kontrollierte `events`-Aktualisierung diese Änderungen überschreiben.

## Fortgeschrittene Erweiterungspunkte {#advanced-extension-points}

### Benutzerdefinierte Lightbox-Komponente {#custom-lightbox-component}

Verwenden Sie `customLightbox`, um die integrierte Event-Lightbox durch eine Angular-Komponente zu ersetzen.

~~~html
<dhx-scheduler [events]="events" [customLightbox]="CustomLightboxComponent"></dhx-scheduler>
~~~

Ihre benutzerdefinierte Komponente sollte die Eingaben `data`, `onSave`, `onCancel` und `onDelete` akzeptieren.

### Benutzerdefiniertes Rendering der Ereignisbox {#custom-event-box-rendering}

Rendern Sie die Event-Boxen des Schedulers selbst mit `eventBoxRenderer`:

~~~ts
eventBoxRenderer = ({ event }) => `#${event.id}: ${event.text}`;
~~~

### Benutzerdefinierter Ablauf für Bestätigungen beim Löschen und bei Wiederholungen {#custom-delete-and-recurrence-confirmation-flow}

Überschreiben Sie Bestätigungen mit `modals`:

~~~ts
modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete ${event.text}?`)) callback();
  },
};
~~~

### Filtern {#filtering}

Verwenden Sie die Eingabe `filter`, um festzulegen, welche Events angezeigt werden sollen:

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


### Zusätzliche Scheduler-Ansichten {#extra-scheduler-views}

Verwenden Sie `views`, um [Timeline](views/timeline.md)-, [Units](views/units.md)- oder [Grid](views/grid.md)-Ansichten zu konfigurieren, und aktivieren Sie bei Bedarf die erforderlichen Plugins über `plugins`.

## Verwandte Artikel {#related-articles}

- [Verwenden von DHTMLX-Scheduler-Eigenschaften im Angular Scheduler](integrations/angular/configuration-props.md)
- [Grundlagen der Datenbindung und -verwaltung im Angular Scheduler](integrations/angular/state/state-management-basics.md)
- [Angular Scheduler mit RxJS verwenden](integrations/angular/state/rxjs.md)
- [dhtmlxScheduler mit Angular](integrations/angular/js-scheduler-angular.md)
