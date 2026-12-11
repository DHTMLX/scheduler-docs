---
title: Verwenden von DHTMLX-Scheduler-Eigenschaften im Angular Scheduler
sidebar_label: Konfiguration
description: "Vollständige Referenz der Eingaben, der Ausgabe und der Callback-Verträge des Angular Scheduler sowie der Angular-spezifischen Hilfsfunktionen für Templates und Anpassungen."
---

# Verwenden von DHTMLX-Scheduler-Eigenschaften im Angular Scheduler

Diese Seite beschreibt die öffentliche Wrapper-Oberfläche von `@dhtmlx/trial-angular-scheduler` und `@dhx/angular-scheduler`.

## Verfügbare Eingaben {#available-inputs}

<table>
  <thead>
    <tr>
      <th>Eingabe</th>
      <th>Typ</th>
      <th>Beschreibung</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>`events`</td>
      <td>`Array<Event \| SerializedEvent>`</td>
      <td>Ereigniskollektion, die im Scheduler angezeigt wird.</td>
    </tr>
    <tr>
      <td>`date`</td>
      <td>`Date \| string`</td>
      <td>Aktives Datum, das für die ausgewählte Ansicht verwendet wird.</td>
    </tr>
    <tr>
      <td>`view`</td>
      <td>`string`</td>
      <td>Aktive Scheduler-Ansicht. Standardmäßig `"week"`.</td>
    </tr>
    <tr>
      <td>`markers`</td>
      <td>`Marker[]`</td>
      <td>Zeitmarkierungen und blockierte Zeitspannen.</td>
    </tr>
    <tr>
      <td>`plugins`</td>
      <td>`SchedulerPlugins`</td>
      <td>Aktivierungszuordnung der Plugins, zum Beispiel `{ recurring: true, timeline: true }`.</td>
    </tr>
    <tr>
      <td>`data`</td>
      <td>`AngularSchedulerDataConfig \| null`</td>
      <td>Transport-Callbacks: `load`, `save`, `batchSave`.</td>
    </tr>
    <tr>
      <td>`locale`</td>
      <td>`string \| Record<string, any>`</td>
      <td>Locale-Name oder Locale-Objekt. Standardmäßig `"en"`.</td>
    </tr>
    <tr>
      <td>`theme`</td>
      <td>`string`</td>
      <td>Name des Scheduler-Skins. Standardmäßig `"terrace"`.</td>
    </tr>
    <tr>
      <td>`templates`</td>
      <td>`AngularSchedulerTemplates`</td>
      <td>Wird in `scheduler.templates` zusammengeführt. Template-Funktionen können Angular-Template-Beschreibungen zurückgeben.</td>
    </tr>
    <tr>
      <td>`config`</td>
      <td>`SchedulerConfig`</td>
      <td>Wird in `scheduler.config` zusammengeführt.</td>
    </tr>
    <tr>
      <td>`xy`</td>
      <td>`SchedulerXY`</td>
      <td>Wird in die Größenoptionen von `scheduler.xy` zusammengeführt.</td>
    </tr>
    <tr>
      <td>`filter`</td>
      <td>`EventFilter`</td>
      <td>Prädikat zum Filtern der angezeigten Ereignisse.</td>
    </tr>
    <tr>
      <td>`modals`</td>
      <td>`SchedulerModals \| null`</td>
      <td>Überschreibt die integrierten Bestätigungsdialoge.</td>
    </tr>
    <tr>
      <td>`eventBoxRenderer`</td>
      <td>`EventBoxRenderer \| null`</td>
      <td>Benutzerdefinierter Renderer für Elemente der Ereignisbox.</td>
    </tr>
    <tr>
      <td>`views`</td>
      <td>`SchedulerViewsProp`</td>
      <td>Registriert Konfigurationen für Timeline-, Units- oder Grid-Ansichten.</td>
    </tr>
    <tr>
      <td>`customLightbox`</td>
      <td>`CustomLightboxConfig \| Type<any> \| null`</td>
      <td>Ersetzt die integrierte Lightbox durch eine Angular-Komponente.</td>
    </tr>
    <tr>
      <td>`on<EventName>`</td>
      <td>`SchedulerCallback`</td>
      <td>Eingabe für Scheduler-Event-Handler, zum Beispiel `[onViewChange]` oder `[onBeforeLightbox]`.</td>
    </tr>
  </tbody>
</table>


## Ausgabe und Zugriff auf die Instanz {#output-and-instance-access}

### `(ready)` {#ready}

Der Wrapper gibt `ready` einmal nach der Initialisierung und der ersten Synchronisierung aus.

Struktur der Ereignis-Payload:

~~~ts
{ instance: SchedulerStatic }
~~~

~~~html
<dhx-scheduler [events]="events" (ready)="onReady($event)"></dhx-scheduler>
~~~

~~~ts
onReady(event: { instance: SchedulerStatic }): void {
  event.instance.setCurrentView(new Date(), "week");
}
~~~

### `instance` über `@ViewChild` {#instance-via-viewchild}

Verwenden Sie `@ViewChild(DhxSchedulerComponent)`, wenn Sie direkten imperativen Zugriff benötigen.

~~~ts
@ViewChild(DhxSchedulerComponent) schedulerComponent?: DhxSchedulerComponent;

showToday(): void {
  this.schedulerComponent?.instance?.setCurrentView(new Date(), "week");
}
~~~

## Datenkollektionen und Synchronisierung {#data-collections-and-synchronization}

Verwenden Sie `events`, wenn der Angular-State oder ein RxJS-Store Ihre maßgebliche Datenquelle ist.

~~~html
<dhx-scheduler [events]="events" [date]="date" [view]="view"></dhx-scheduler>
~~~

Zusammenfassung des Synchronisierungsverhaltens:

- Ereignisaktualisierungen erfolgen bei routinemäßigen Änderungen diffbasiert,
- der Wrapper kann zurücksetzen und neu parsen, wenn ein Diff nicht sicher oder nicht wirksam ist,
- lokale, vom Scheduler selbst erzeugte Entfernungen werden mit der nächsten kontrollierten `events`-Eingabe abgeglichen.

Modellabwägungen finden Sie unter [Grundlagen der Datenbindung und -verwaltung im Angular Scheduler](integrations/angular/state/state-management-basics.md).

## Konfiguration, Templates, Plugins, Theme, Locale {#config-templates-plugins-theme-locale}

Verwenden Sie diese Eingaben für die deklarative Einrichtung des Schedulers anstelle imperativer `instance`-Aufrufe.

~~~ts
config = {
  first_hour: 7,
  last_hour: 21,
  time_step: 30,
};

templates = {
  event_class: (_start: Date, _end: Date, event: any) =>
    event.classname ? `event-${event.classname}` : "",
};

plugins = {
  recurring: true,
  timeline: true,
};
~~~

~~~html
<dhx-scheduler
  [config]="config"
  [templates]="templates"
  [plugins]="plugins"
  [locale]="locale"
  [theme]="theme">
</dhx-scheduler>
~~~


## Event-Handler-Eingaben {#event-handler-inputs}

Übergeben Sie Scheduler-Event-Handler als `on<EventName>`-Eingaben.

~~~ts
onViewChange = (mode: string, date: Date) => {
  console.log("view changed", mode, date);
};

onBeforeLightbox = (eventId: string | number) => {
  console.log("opening editor", eventId);
  return true;
};
~~~

~~~html
<dhx-scheduler
  [events]="events"
  [onViewChange]="onViewChange"
  [onBeforeLightbox]="onBeforeLightbox">
</dhx-scheduler>
~~~

Der Wrapper stellt typisierte Eingaben für gängige Scheduler-Events bereit und wendet sie über die zugrunde liegende `attachEvent`-API an.

## Datentransport: `load`, `save`, `batchSave` {#data-transport-load-save-batchsave}

Struktur der `data`-Eingabe:

~~~ts
interface AngularSchedulerDataConfig {
  load?: string | ((scheduler: SchedulerStatic) => Event[] | SerializedEvent[] | { data?: Event[] | SerializedEvent[] } | Promise<Event[] | SerializedEvent[] | { data?: Event[] | SerializedEvent[] }>);
  save?: string | RouterFunction;
  batchSave?: (changes: BatchChanges) => void;
}
~~~

### `load` {#load}

- URL-Zeichenfolge: Der Wrapper ruft `scheduler.load(url)` des Schedulers auf
- Funktion: Der Wrapper ruft sie mit der Scheduler-Instanz auf und parst den zurückgegebenen synchronen oder asynchronen Datensatz.

~~~ts
dataConfig = {
  load: async () => {
    const response = await fetch("/api/scheduler");
    return response.json();
  },
};
~~~

`load` ist für das initiale Laden vorgesehen. Verwenden Sie es, wenn der Scheduler die Live-Laufzeitdaten verwaltet oder wenn der Wrapper einen initialen Remote-Datensatz parsen soll.

### `save` {#save}

Callback oder Transport pro Änderung, der über die Datenverarbeitung des Schedulers verbunden ist (verbunden über `scheduler.createDataProcessor(save)`).

~~~ts
dataConfig = {
  save: (entity, action, data, id) => {
    console.log(entity, action, data, id);
  },
};
~~~

Für CRUD-Operationen auf Scheduler-Events ist `entity` `"event"`, und `action` ist meist `"create"`, `"update"` oder `"delete"`.

### `batchSave` {#batchsave}

Gruppierter Callback für mehrere Änderungen innerhalb eines kurzen Zeitfensters.

~~~ts
import type { BatchChanges } from "@dhx/angular-scheduler";

dataConfig = {
  batchSave: (changes: BatchChanges) => {
    if (changes.events?.length) {
      console.log("event changes", changes.events);
    }
  },
};
~~~

Zusammenfassung des Warteschlangenverhaltens:

- Bündelung in kurzer Zeit mit einem kleinen Debounce-Fenster,
- Zusammenführung von `create` und `update` zu einem `create` mit der neuesten Payload,
- Entfernen von `create`- und `delete`-Paaren,
- Entfernen interner `!nativeeditor_status` aus den Payloads.

## Benutzerdefinierte Lightbox {#custom-lightbox}

Verwenden Sie `customLightbox`, um die integrierte Event-Lightbox durch eine Angular-Komponente zu ersetzen.

~~~ts
import { CustomLightboxComponent } from "./custom-lightbox.component";

customLightbox = CustomLightboxComponent;
~~~

~~~html
<dhx-scheduler [events]="events" [customLightbox]="customLightbox"></dhx-scheduler>
~~~

Die benutzerdefinierte Komponente erhält vom Wrapper folgende Eingaben:

- `data`
- `onSave(updatedEvent)`
- `onCancel()`
- `onDelete()`
- `schedulerInstance`

Sie können auch ein Konfigurationsobjekt übergeben:

~~~ts
customLightbox = {
  component: CustomLightboxComponent,
  inputs: {
    mode: "compact",
  },
};
~~~

## Templates und Angular-Komponenten {#templates-and-angular-components}

Template-Funktionen können reguläre Strings bzw. HTML zurückgeben (natives Scheduler-Verhalten) oder Angular-Komponentenbeschreibungen, die mit `templateComponent(...)` erstellt wurden.

~~~ts
import { templateComponent } from "@dhtmlx/trial-angular-scheduler";
import { EventTextTemplateComponent } from "./event-text-template.component";

templates = {
  event_text: (_start: Date, _end: Date, event: any) =>
    templateComponent(EventTextTemplateComponent, { event }),
};
~~~

Verwenden Sie dies für Scheduler-Oberflächen mit Template-Unterstützung, etwa Event-Text, Event-Klassen, Skalen und Header.

## Markierungen, Filter, Ansichten, Modals und Rendering der Ereignisbox {#markers-filters-views-modals-and-event-box-rendering}

Diese Eingaben werden in der Regel verwendet, um den Scheduler anzupassen.

~~~html
<dhx-scheduler
  [events]="events"
  [markers]="markers"
  [filter]="eventFilter"
  [views]="views"
  [modals]="modals"
  [eventBoxRenderer]="eventBoxRenderer">
</dhx-scheduler>
~~~

Hinweise:

- `filter` akzeptiert eine `(event: Event) => boolean`-Funktion oder `null`.
- `views` registriert Konfigurationen für Timeline, Units oder Grid.
- `markers` werden mit den markierten Zeitspannen des Schedulers synchronisiert.
- `modals` können Bestätigungen für das Löschen und für Wiederholungen überschreiben.
- `eventBoxRenderer` kann einen String, ein `HTMLElement` oder eine Angular-Template-Beschreibung zurückgeben.

## Exportierte Typen und Hilfsfunktionen {#exported-types-and-helpers}

Nützliche öffentliche Exporte aus dem Wrapper-Paket:

- `DhxSchedulerComponent`
- `DhxSchedulerModule`
- `templateComponent(...)`
- `isAngularTemplateRenderable(...)`
- `AngularSchedulerDataConfig`
- `AngularSchedulerEventHandlers`
- `BatchChanges`, `DataCallbackChange`
- `Event`, `SerializedEvent`
- `SchedulerConfig`, `SchedulerXY`, `SchedulerPlugins`
- `SchedulerViewsProp`, `TimelineViewConfig`, `UnitsViewConfig`, `GridViewConfig`
- `EventFilter`, `EventBoxRenderer`
- `CustomLightboxConfig`, `CustomLightboxProps`
- `SchedulerModals`
- `Marker`
- `SchedulerStatic`

### `Event` oder `SerializedEvent` {#event-vs-serializedevent}

- **`Event`**: Verwenden, wenn der Anwendungszustand `Date`-Objekte speichert.
- **`SerializedEvent`**: Verwenden, wenn der Anwendungszustand API-Payloads mit Datumsangaben als Strings abbildet.

Wählen Sie pro Bildschirm eine Darstellung, damit Diffs, Snapshots und Backend-Payloads vorhersagbar bleiben.

## Weiter mit {#continue-with}

- [Übersicht über den Angular Scheduler](integrations/angular/overview.md)
- [Grundlagen der Datenbindung und -verwaltung im Angular Scheduler](integrations/angular/state/state-management-basics.md)
- [Angular Scheduler mit RxJS verwenden](integrations/angular/state/rxjs.md)
- [dhtmlxScheduler mit Angular](integrations/angular/js-scheduler-angular.md)
