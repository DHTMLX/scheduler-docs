---
title: "Angular Scheduler"
sidebar_label: Angular Scheduler
description: "Installieren, konfigurieren und verwenden Sie DHTMLX Scheduler in Angular mit dem offiziellen Wrapper."
image: /img/frameworks/angular.png
---

Der Angular Scheduler ist der offizielle Angular-Wrapper für DHTMLX Scheduler. Er bietet eine eigenständige Angular-Komponenten-API und behält den Zugriff auf die vollständige Scheduler-Engine bei.

## Was Sie mit dem Wrapper erhalten {#what-you-get-with-the-wrapper}

- Deklarative Eingaben für `events`, `date`, `view`, `config`, `templates`, `plugins`, `theme`, `locale`, `markers`, `views`, `xy` und `filter`.
- Kontrollierte Ereignissynchronisierung über die `events`-Eingabe.
- Optionales, vom Scheduler verwaltetes Laden über `data.load`.
- Änderungsbehandlung über `data.save` und `data.batchSave`.
- Verknüpfung von Scheduler-Events über `on<EventName>`-Eingaben.
- Zugriff auf den Angular-Lebenszyklus über `(ready)` und Zugriff auf die Komponenteninstanz über `@ViewChild`.
- Rendering von Angular-Komponenten in Templates und Event-Boxen über `templateComponent(...)`.
- Angular-Hooks für eine benutzerdefinierte Lightbox und Modals zum Bearbeiten von Ereignissen und für Bestätigungen.

~~~ts
import { Component } from "@angular/core";
import { DhxSchedulerComponent, type Event } from "@dhx/angular-scheduler";

@Component({
  selector: "app-root",
  standalone: true,
  imports: [DhxSchedulerComponent],
  template: `
    <div style="height: 600px;">
      <dhx-scheduler [events]="events" view="week"></dhx-scheduler>
    </div>
  `,
})
export class AppComponent {
  events: Event[] = [
    {
      id: 1,
      text: "Planning",
      start_date: new Date("2026-05-18T09:00:00"),
      end_date: new Date("2026-05-18T10:30:00"),
    },
  ];
}
~~~

Wenn Sie zuerst die Architektur und die Übersicht der Funktionen kennenlernen möchten, lesen Sie [Übersicht über den Angular Scheduler](integrations/angular/overview.md).

## Empfohlener Lernpfad {#recommended-learning-path}

Befolgen Sie diese Reihenfolge, wenn Sie neu im Wrapper sind:

1. [Installation](integrations/angular/installation.md) für die Auswahl des Paketkanals und die Importe.
2. [Schnellstart](integrations/angular/quick-start.md), um Ihren ersten Scheduler darzustellen.
3. [Verwenden von DHTMLX-Scheduler-Eigenschaften im Angular Scheduler](integrations/angular/configuration-props.md) für Eingaben, Events, Templates und Details zu Daten-Callbacks.
4. [Grundlagen der Datenbindung und -verwaltung im Angular Scheduler](integrations/angular/state/state-management-basics.md), um ein Datenbesitzmodell auszuwählen.
5. [Angular Scheduler mit RxJS verwenden](integrations/angular/state/rxjs.md) zur Umsetzung eines storegesteuerten Musters mit `BehaviorSubject` und `AsyncPipe`.

## Wrapper im Vergleich zur low-level JS-Integration {#wrapper-vs-low-level-js-integration}

Wählen Sie den Integrationsweg danach, wie viel Angular-Lebenszyklus- und Synchronisierungslogik Sie selbst verwalten möchten.

- Verwenden Sie den **offiziellen Wrapper** (`@dhtmlx/trial-angular-scheduler` oder `@dhx/angular-scheduler`) für Angular-Eingaben, die Lebenszyklus-Integration und die vom Wrapper verwaltete Synchronisierung.
- Verwenden Sie die **low-level JS-Integration** nur, wenn Sie die direkte Kontrolle über den Instanzlebenszyklus, das Markup und die manuelle API-Steuerung wünschen.

Für den Low-Level-Weg verwenden Sie [dhtmlxScheduler mit Angular](integrations/angular/js-scheduler-angular.md).

## Einstiegspunkt für Daten und State Management {#data-and-state-management-entry-point}

Beginnen Sie mit dem Abschnitt zum State, wenn Sie bereits wissen, dass Sie Store- oder Backend-Synchronisierung benötigen:

- [Daten und State Management](integrations/angular/state.md)
- [Grundlagen der Datenbindung und -verwaltung im Angular Scheduler](integrations/angular/state/state-management-basics.md)
- [Angular Scheduler mit RxJS verwenden](integrations/angular/state/rxjs.md)

## Beispiele und Evaluierungsressourcen {#examples-and-evaluation-resources}

Durchsuchen Sie die öffentlichen Angular-Scheduler-Beispiele mit lauffähigen Demos des Wrappers:

- [Live-Demo](https://dhtmlx.github.io/angular-scheduler-examples/)
- [GitHub-Repository](https://github.com/DHTMLX/angular-scheduler-examples)

Wenn Sie den Angular Scheduler evaluieren, bietet die Evaluierungsseite während des Evaluierungszeitraums Zugang zum technischen Support. Siehe [Installation](integrations/angular/installation.md).
