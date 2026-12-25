---
title: "Daten und State Management"
description: "Wie Sie den von Angular verwalteten oder vom Scheduler verwalteten Datenfluss im Angular Scheduler auswählen und umsetzen."
---

Dieser Abschnitt erklärt, wie Sie die Daten des Angular Scheduler mit Ihrer Angular-Oberfläche, RxJS-Stores und dem Verhalten Ihres Backends konsistent halten.

## Einstieg {#start-here}

Lesen Sie zuerst [Grundlagen der Datenbindung und -verwaltung im Angular Scheduler](integrations/angular/state/state-management-basics.md).

Dieser Artikel erklärt:

- Angular-State oder Store als maßgebliche Quelle,
- Scheduler als maßgebliche Quelle,
- `data.save`- und `data.batchSave`-Callback-Verträge.

## Datenbesitzmodell auswählen {#pick-your-data-ownership-model}

Verwenden Sie **Angular-State oder Store als maßgebliche Quelle**, wenn:

- die umgebende Angular-Oberfläche den Zustand des Schedulers immer widerspiegeln muss,
- Sie einen RxJS-Service bzw. Store oder eine zentrale State-Schicht verwenden,
- vorhersagbare, unidirektionale Aktualisierungen wichtiger sind als der reine Durchsatz bei Bearbeitungen.

Verwenden Sie **Scheduler als maßgebliche Quelle**, wenn:

- die Seite auf den Scheduler ausgerichtet ist,
- das Aktualisierungsvolumen hoch ist,
- Sie die Store-Aktivität der Anwendung bei häufigen Änderungen im Scheduler reduzieren möchten.

## RxJS-Tutorial {#rxjs-tutorial}

Verwenden Sie [Angular Scheduler mit RxJS verwenden](integrations/angular/state/rxjs.md) für eine praxisnahe, storegesteuerte Umsetzung, die auf `BehaviorSubject`, `AsyncPipe`, Undo/Redo und `data.batchSave` aufbaut.

## Minimales Startmuster {#minimal-starter-pattern}

~~~ts
readonly dataConfig: AngularSchedulerDataConfig = {
  batchSave: (changes) => this.schedulerState.applyBatch(changes),
};
~~~

Dabei ist `schedulerState` ein injizierter `schedulerStateService` (die Struktur des Service finden Sie im [RxJS-Tutorial](integrations/angular/state/rxjs.md)). Verwenden Sie dieses Muster, wenn eine Benutzeraktion viele Aufgaben- oder Verknüpfungsaktualisierungen erzeugen kann.

## Hinweis zur Leistung {#performance-note}

Für Vorgänge mit mehreren Aktualisierungen verwenden Sie bevorzugt `data.batchSave` statt einzelner `data.save`, damit die Aktualisierungen des Angular-States gebündelt erfolgen.

Form und Abwägungen der Callbacks sind in [Grundlagen](integrations/angular/state/state-management-basics.md#callback-contracts) dokumentiert.
