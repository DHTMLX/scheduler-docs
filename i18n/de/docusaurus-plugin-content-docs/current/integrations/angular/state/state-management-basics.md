---
title: Grundlagen der Datenbindung und -verwaltung im Angular Scheduler
sidebar_label: Grundlagen
description: "Wählen Sie das passende Datenbesitzmodell, implementieren Sie Callback-Verträge und vermeiden Sie Synchronisierungsfallen im Angular Scheduler."
---

# Datenbindung und State Management im Angular Scheduler

Der Angular Scheduler unterstützt zwei Datenbesitzmodelle:

1. **Angular-State als maßgebliche Quelle** (für die meisten Anwendungen empfohlen).
2. **Scheduler als maßgebliche Quelle** (auf Leistung ausgerichtet, für spezialisierte Seiten).

Wählen Sie pro Seite bzw. Funktionsbereich ein Modell und halten Sie es konsistent.

## Angular-State oder Store als maßgebliche Quelle {#angular-state-or-store-as-source-of-truth}

In diesem Modell gilt:

- Ihr Komponenten-State oder RxJS-Store verwaltet `events`.
- Der Wrapper erhält Arrays über Eingaben.
- Änderungen am Diagramm werden über `data.save` oder `data.batchSave` erfasst.
- Callbacks aktualisieren Ihren State bzw. Store, und neue Arrays fließen zurück in `<dhx-scheduler>`.

### Geeignet für {#best-for}

- Angular-Seiten mit Toolbars und Formularen, die mit dem Diagramm synchron bleiben müssen.
- Teams, deren Codebasis bereits um Services und RxJS aufgebaut ist.
- Vorhersagbare State-Übergänge und einfacheres Debugging.

### Abwägungen {#tradeoffs}

- Mehr Aktualisierungen des Anwendungs-States bei umfangreichen Scheduler-Operationen.
- Häufigerer Synchronisierungsaufwand bei Massenbearbeitungen.

### Zu vermeidende Anti-Patterns {#anti-patterns-to-avoid}

- Daten über `instance` verändern, während weiterhin ein veraltetes `events`-Array aus dem Angular-State übergeben wird.
- `data.save` / `data.batchSave` ignorieren und erwarten, dass Bearbeitungen im Scheduler automatisch im App-State gespeichert werden.

### Vollständiges Beispiel (Komponenten-State) {#full-flow-example-component-state}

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

## Scheduler als maßgebliche Quelle {#scheduler-as-source-of-truth}

In diesem Modell verwalten das Diagramm und das Backend den größten Teil des Lebenszyklus der Laufzeitdaten.

### Geeignet für {#best-for-1}

- Sehr große Datensätze.
- Scheduler-zentrierte Bildschirme.
- Umfangreiche oder verkettete Bearbeitungen, bei denen häufige Store-Aktualisierungen der Anwendung teuer sind.

### Abwägungen {#tradeoffs-1}

- Geringere unmittelbare Sichtbarkeit des Live-Zustands des Diagramms in Angular-Services und -Komponenten.
- Zusätzliche Sorgfalt erforderlich, wenn gelegentliche Eingabeaktualisierungen mit imperativen Operationen kombiniert werden.

### Zu vermeidende Anti-Patterns {#anti-patterns-to-avoid-1}

- Teilweise Spiegelung ohne klaren Abgleichplan.
- Erneutes Einspeisen veralteter Server-Snapshots, nachdem Benutzer die Daten im Diagramm bereits geändert haben.

### Beispiel für einen Server-Transport {#server-transport-example}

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

Wenn Ihr Backend temporäre IDs beim Erstellen ersetzt, geben Sie `{ id: realId }` zurück, damit der Scheduler Client- und Server-IDs abgleichen kann.

## Callback-Verträge {#callback-contracts}

### `data.save` {#datasave}

`save` wird an `scheduler.createDataProcessor(save)` übergeben und erhält Payloads pro Änderung.

Typische Funktionsstruktur:

~~~ts
(entity: string, action: string, data: any, id: string | number) => any
~~~

Für CRUD-Operationen auf Scheduler-Events gilt:

- `entity` ist `"event"`,
- `action` ist `"create" | "update" | "delete"`,
- `data` ist das erstellte, aktualisierte oder gelöschte Event,
- `id` ist die ID des betroffenen Events.

### Massenaktualisierungen mit `data.batchSave` {#bulk-updates-with-databatchsave}

`data.batchSave` ist nützlich, wenn in kurzer Zeit viele Änderungen ausgelöst werden.

Verwenden Sie es, wenn Sie:

- die Anzahl der Anfragen durch gebündelte Änderungen reduzieren möchten,
- Aktualisierungen in einem einzigen Reducer oder einer Store-Transaktion verarbeiten möchten.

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

Verwenden Sie `save` für einfache Logik pro Änderung und `batchSave` für gruppierte Synchronisierung.

## Daten in den Angular-State laden {#loading-data-into-angular-state}

Im Angular-gesteuerten Modell erhält der Scheduler die Daten aus dem Angular-State. Gängige Quellen sind:

- lokale Komponentenfelder,
- Service-State,
- RxJS-Store,
- API-Aufrufe.

### Lokale State-Quelle {#local-state-source}

~~~ts
events: Event[] = seedEvents;
date = new Date("2026-05-18T00:00:00");
view = "week";
~~~

~~~html
<dhx-scheduler [events]="events" [date]="date" [view]="view"></dhx-scheduler>
~~~

### RxJS-Store-Quelle {#rxjs-store-source}

Jeder Store folgt demselben Ablauf:

- Ein Observable liest den State,
- `AsyncPipe` entpackt ein View-Modell,
- Eingaben speisen den Scheduler,
- `data.save` oder `data.batchSave` ruft Store-Methoden auf.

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

Ein vollständiges Beispiel finden Sie unter [Angular Scheduler mit RxJS verwenden](integrations/angular/state/rxjs.md).

### API-Lade-Quelle {#api-loading-source}

~~~ts
async ngOnInit(): Promise<void> {
  const response = await fetch("/api/events");
  const payload = await response.json();
  this.events = payload.events || [];
}
~~~

Wenn Angular die Daten verwaltet, laden Sie bevorzugt in den Angular-State und übergeben `events` an den Wrapper.

## Scheduler als maßgebliche Quelle {#scheduler-as-source-of-truth-1}

In diesem Modus rendert Angular die Komponente, hält aber keinen kanonischen Event-State.

### Beispiel für URL-Transport {#url-transport-example}

~~~html
<dhx-scheduler
  [data]="{
    load: '/api/scheduler/load',
    save: '/api/scheduler/save'
  }">
</dhx-scheduler>
~~~

### Beispiel für Callback-Transport {#callback-transport-example}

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

Verwenden Sie diesen Ansatz, wenn der Scheduler als primärer Laufzeit-Store bestehen bleiben kann und Angular nicht jede einzelne Aktualisierung darstellen muss.

## Wie geht es weiter {#whats-next}

- [Angular Scheduler mit RxJS verwenden](integrations/angular/state/rxjs.md)
- [Verwenden von DHTMLX-Scheduler-Eigenschaften im Angular Scheduler](integrations/angular/configuration-props.md)
- [Serverseitige Integration](guides/server-integration.md)
