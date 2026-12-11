---
title: Verwenden der DHTMLX-Scheduler-Eigenschaften in VueScheduler
sidebar_label: Konfiguration
description: "Referenz für VueScheduler-Props, Daten- und Lebenszyklus-Verträge sowie exportierte Vue-Helfer und Composables."
---

# Verwenden der DHTMLX-Scheduler-Eigenschaften in VueScheduler

Diese Seite dokumentiert die öffentliche Vue-Wrapper-Schnittstelle für `@dhtmlx/trial-vue-scheduler` und `@dhx/vue-scheduler`.

Verwenden Sie sie als Referenz nach [Übersicht](integrations/vue/overview.md) oder [Schnellstart](integrations/vue/quick-start.md).

## Verfügbare Props {#available-props}

<table>
  <thead>
    <tr>
      <th>Prop</th>
      <th>Typ</th>
      <th>Beschreibung</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>`events`</td>
      <td>`Array<Event | SerializedEvent>`</td>
      <td>Ereignissammlung, die im Scheduler gerendert wird.</td>
    </tr>
    <tr>
      <td>`view`</td>
      <td>`"day" \| "week" \| "month" \| "year" \| ...`</td>
      <td>Aktive Scheduler-Ansicht.</td>
    </tr>
    <tr>
      <td>`date`</td>
      <td>`Date | string`</td>
      <td>Aktives Datum, das zum Rendern der ausgewählten Ansicht verwendet wird.</td>
    </tr>
    <tr>
      <td>`markers`</td>
      <td>`Marker[]`</td>
      <td>Zeitmarkierungen (zum Beispiel Blöcke mit arbeitsfreier Zeit).</td>
    </tr>
    <tr>
      <td>`plugins`</td>
      <td>`SchedulerPlugins`</td>
      <td>Aktiviert Scheduler-Plugins wie `recurring`, `collision`, `timeline`, `units`, `tooltip`, `quick_info` usw. Übergeben Sie sie als `{ recurring: true, collision: true }`.</td>
    </tr>
    <tr>
      <td>`data`</td>
      <td>`VueSchedulerDataConfig | null`</td>
      <td>Callbacks und URLs zum Laden von Daten und zur Behandlung von Änderungen.</td>
    </tr>
    <tr>
      <td>`locale`</td>
      <td>`string | Record&lt;string, any&gt;`</td>
      <td>Locale-Name oder Locale-Objekt. Standardmäßig `"en"`.</td>
    </tr>
    <tr>
      <td>`theme`</td>
      <td>`string`</td>
      <td>Skin-Name. Aktiver Skin: `"terrace"` (Standard)</td>
    </tr>
    <tr>
      <td>`templates`</td>
      <td>`Record<string, Function>`</td>
      <td>Wird mit <code>scheduler.templates</code> zusammengeführt.</td>
    </tr>
    <tr>
      <td>`config`</td>
      <td>`SchedulerConfig`</td>
      <td>Wird mit <code>scheduler.config</code> zusammengeführt.</td>
    </tr>
    <tr>
      <td>`xy`</td>
      <td>`SchedulerXY`</td>
      <td>Einstellungen für die Größe der Benutzeroberfläche (zum Beispiel zum Ausblenden der integrierten Navigation mit `nav_height: 0`).</td>
    </tr>
    <tr>
      <td>`filter`</td>
      <td>`(event: Event) => boolean`</td>
      <td>Filtert die im Scheduler angezeigten Ereignisse.</td>
    </tr>
    <tr>
      <td>`modals`</td>
      <td>`SchedulerModals | null`</td>
      <td>Überschreibt die integrierten Bestätigungsdialoge zum Löschen.</td>
    </tr>
    <tr>
      <td>`eventBoxRenderer`</td>
      <td>`EventBoxRenderer | null`</td>
      <td>Benutzerdefinierter Renderer für das Element der Ereignisbox.</td>
    </tr>
    <tr>
      <td>`views`</td>
      <td>`SchedulerViewsProp`</td>
      <td>Registriert Konfigurationen für die verfügbaren Ansichten. Verwenden Sie die Formen `TimelineViewConfig`, `UnitsViewConfig` oder `GridViewConfig`.</td>
    </tr>
    <tr>
      <td>`customLightbox`</td>
      <td>`Component | null`</td>
      <td>Benutzerdefinierte Vue-Komponente für den Ereignis-Editor.</td>
    </tr>
    <tr>
      <td>`templateWrapper`</td>
      <td>`(node: VNode) => VNode`</td>
      <td>Umschließt Template-Vue-Elemente mit App-weiten Providern (zum Beispiel einem ThemeProvider), um Flackern beim Server-Side-Rendering zu vermeiden.</td>
    </tr>
    <tr>
      <td>`on<EventName>`-Listener</td>
      <td>`(...args) => any`</td>
      <td>Vue-Listener-Props, die Scheduler-Ereignissen zugeordnet sind, zum Beispiel `:onBeforeLightbox` oder `:onViewChange`.</td>
    </tr>
  </tbody>
</table>

## Datensammlungen und Synchronisation {#data-collections-and-synchronization}

Verwenden Sie `events`-Props, wenn der Vue-Zustand die Quelle der Wahrheit ist:

~~~vue
<VueScheduler
  :events="events"
/>
~~~

Zusammenfassung des Synchronisationsverhaltens:

- Aktualisierungen von events erfolgen in der Regel diff-basiert
- der Wrapper kann bei großen Änderungen auf Reset/Neu-Parsen umschalten

Informationen zur Modellauswahl und zur Callback-Strategie finden Sie unter [Datenbindung und Grundlagen der Zustandsverwaltung](integrations/vue/state/state-management-basics.md).

## Konfiguration, Templates, Plugins, Theme, Locale {#config-templates-plugins-theme-locale}

Verwenden Sie diese Props für die Scheduler-Einrichtung ohne imperative API-Aufrufe.

~~~vue
<script setup lang="ts">
const config: SchedulerConfig = {
  first_hour: 6,
  last_hour: 22
};

const templates = {
  event_text: (_start: Date, _end: Date, event: Event) => `#${event.id}: ${event.text}`
};
</script>

<template>
  <VueScheduler
    :config="config"
    :templates="templates"
    theme="terrace"
    locale="en"
  />
</template>
~~~

## Ereignisse, Lebenszyklus und Instanzzugriff {#events-lifecycle-and-instance-access}

### `on<EventName>` {#on}

Verwenden Sie die Vue-`on<EventName>`-Listener-Props für Scheduler-Ereignisse:

~~~vue
<script>
...
function beforeLightbox(eventId: string | number) {
  // your custom code here
  const event = schedulerRef.value?.instance?.getEvent(eventId);
  if (event?.$new) {
    return handleEventCreated(event);
  }
  return handleEditEvent(eventId);
}
...
</script>


<VueScheduler
  :events="events"
  :onBeforeLightbox="beforeLightbox"
  @ready="handleReady"
/>
~~~

### `@ready` {#ready}

`ready(instance)` wird einmal nach der Initialisierung und der ersten Synchronisation ausgelöst:

~~~vue
<VueScheduler :events="events" @ready="onReady" />
~~~

### `instance` über Component-Ref {#instance-via-component-ref}

~~~ts
import { ref } from "vue";
import type { VueSchedulerRef } from "@dhtmlx/trial-vue-scheduler";

const schedulerRef = ref<VueSchedulerRef | null>(null);

function showAlert() {
  schedulerRef.value?.instance?.alert({
    title:"Alert",
    type:"alert-error",
    text:"You can't do this"
  });
}
~~~

Verwenden Sie dies für erweiterte Operationen, die sich über Props nicht praktikabel umsetzen lassen.

## Datentransport: `load`, `save`, `batchSave` {#data-transport-load-save-batchsave}

Form der Prop `data`:

~~~ts
interface VueSchedulerDataConfig {
  load?: string | ((scheduler: SchedulerStatic) => DataSet | Promise<DataSet>);
  save?: string | RouterFunction;
  batchSave?: (changes: BatchChanges) => void;
}
~~~

### `load` {#load}

- URL-String -> `scheduler.load(url)`
- Funktion -> gibt einen synchronen oder asynchronen Datensatz zurück

### `save` {#save}

Callback pro Änderung oder Router-Transport über dataProcessor.

### `batchSave` {#batchsave}

Gruppierter Callback für Vorgänge mit vielen Aktualisierungen:

~~~ts
const data = {
  batchSave: changes => {
    if (changes.events?.length) {
      console.log("events changes", changes.events);
    }
  }
};
~~~

Verwenden Sie `batchSave`, wenn eine Aktion im Scheduler viele Aktualisierungen auslösen kann.

## Anpassungs-Hooks {#customization-hooks}

### `customLightbox` {#customlightbox}

Ersetzen Sie das integrierte Formular für Ereignisse durch eine Vue-Komponente.

### `modals` {#modals}

Überschreiben Sie die Lösch-Bestätigungen und rufen Sie `callback()` auf, um das Löschen zu bestätigen.

~~~ts
const modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete event ${event.text}?`)) callback();
  }
};
~~~

Praktische Beispiele finden Sie unter [Anpassungsmuster](integrations/vue/customization-patterns.md).

## Ereignisse filtern {#filtering-events}

Diese Props werden in erweiterten Timeline-Ansichten häufig gemeinsam verwendet:

~~~vue
<script setup lang="ts">
  ...
  const query = ref("");
  const eventFilter = computed(() => {
    const value = query.value.trim().toLowerCase();
    return (event: any) => {
      if (!value) {
        return true;
      }
      return String(event.text || "").toLowerCase().includes(value);
    };
  });
</script>

<template>
  <VueScheduler
    ...
    :filter="eventFilter"
    ...
  />
</template>
~~~

## Exportierte Helfer und Composables {#exported-helpers-and-composables}

Das Paket exportiert sowohl eine Standard-Komponente `VueScheduler` als auch benannte Exporte.

Aus `@dhtmlx/trial-vue-scheduler` oder `@dhx/vue-scheduler`:

### Typ-Exporte {#type-exports}

Importieren Sie alle Typen aus dem Wrapper-Paket selbst (`@dhx/vue-scheduler` oder `@dhtmlx/trial-vue-scheduler`). Der Wrapper bündelt die zugrunde liegende Scheduler-Engine und exportiert deren Typen zusammen mit den Vue-spezifischen. Ein separates Paket `@dhx/scheduler` müssen Sie weder installieren noch importieren.

**Vom Wrapper bereitgestellte Typen**

| Export | Beschreibung |
|--------|------------|
| `SerializedEvent` | Benutzerseitige Form eines Ereignisses mit `Date \| string`-Datumswerten. Verwenden Sie sie für Store-Zustand, Anfangsdaten sowie `save`- und `batchSave`-Payloads. |
| `VueSchedulerRef` | Typ des Werts, der über die Component-Ref bereitgestellt wird – `{ instance: SchedulerStatic \| null }`. |
| `VueSchedulerDataConfig` | Form der Prop `data` (`load`, `save`, `batchSave`). |
| `BatchChanges` | Argument, das an `data.batchSave` übergeben wird – gruppierte `events`-Änderungen. |
| `DataCallbackChange` | Einzelner Änderungseintrag in einem `BatchChanges`-Bucket – `{ entity, action, data, id }`. |
| `Marker` | Form der Elemente in der Prop `markers`. |
| `SchedulerModals` | Form der Prop `modals` – `onBeforeEventDelete`- und `onRecurrenceConfirm`-Callback-Signaturen. |
| `CustomLightboxProps` | Props, die Ihre Komponente `customLightbox` erhält (`data`, `onSave`, `onCancel`, `onDelete`, `schedulerInstance`). |
| `VueSchedulerEventHandlers` | Typ der Prop `events` – bekannte Ereignisse plus benutzerdefinierte Ereignisse mit String-Schlüsseln. |

**Häufig verwendete Typen aus der Scheduler-Engine**

Der Wrapper exportiert alle Typen der zugrunde liegenden Scheduler-Engine. Die folgenden kommen im Wrapper-Code am häufigsten vor – jede Zeile ordnet einen Core-Typ dem Ort zu, an dem er in der Vue-API erscheint.

| Export | Verwendung im Wrapper-Code |
|--------|------------|
| `Event` | Laufzeit-Ereignisformen (enthalten `$`-prefixierte Eigenschaften). Verwendet in Event-Handlern, Template-Callbacks und Filterfunktionen. |
| `SchedulerStatic` | Typ von `schedulerRef.value?.instance` und des Arguments `@ready`. |
| `SchedulerConfigOptions` | Form des Objekts, das an die Prop `config` übergeben wird. |
| `SchedulerPlugins` | Form des Objekts, das an die Prop `plugins` übergeben wird. |

Alle anderen Typen der Scheduler-Engine werden ebenfalls vom Wrapper exportiert – wenn Sie einen Namen aus `@dhx/scheduler` in der eigenständigen Bibliothek importieren können, können Sie ihn hier aus `@dhx/vue-scheduler` importieren.

Verwenden Sie `SerializedEvent` für Daten, die Ihnen gehören (Pinia-Zustand, `ref<>`, API-Antworten, Anfangsliterale). Verwenden Sie `Event` für Daten, die der Scheduler verwaltet (in Event-Handlern, Template-Callbacks und Filterfunktionen), wo Laufzeit-Ereignisobjekte interne `$`-prefixierte Eigenschaften enthalten.

### Composables {#composables}

Der Wrapper stellt fünf Composables bereit, die häufige Aufrufe von Instanzmethoden in einer ref-kompatiblen, lebenszyklussicheren Form kapseln. Jedes nimmt `Ref<VueSchedulerRef | null>` entgegen, damit es warten kann, bis die Instanz verfügbar ist.


#### `useSchedulerEvent(schedulerRef, eventName, handler)` {#useschedulereventschedulerref-eventname-handler}

Hängt ein einzelnes Scheduler-Ereignis mit lebenszyklussicherer Lebensdauer an. Der Handler wird beim Unmount der Komponente automatisch entfernt und neu angehängt, wenn `schedulerRef`, `eventName` oder `handler` sich ändern. Gibt `{ detach }` für die manuelle Steuerung zurück.

~~~ts
import { useSchedulerEvent } from "@dhtmlx/trial-vue-scheduler";

const { detach } = useSchedulerEvent(schedulerRef, "onDblClick", id => {
  console.log("dbl-click", id);
});

// Optional: detach early
// detach();
~~~

Verwenden Sie dies, wenn einmalige Listener nicht sauber in die `events`-Map passen (zum Beispiel Listener, die sich anhand lokalen Zustands aktualisieren oder abmelden müssen).

#### `useSchedulerActions(schedulerRef)` {#usescheduleractionsschedulerref}

Gibt Wrapper-sichere imperative Aktionen zurück:

| Methode | Signatur | Hinweise |
|--------|-----------|-------|
| `render()` | `() => void` | Erzwingt ein Neuzeichnen bei Massenänderungen. |
| `exportToPDF(config?: ExportConfig)` | `() => void` | Erfordert `plugins: { export_api: true }`. Exporter-Optionen werden über `config` übergeben. |
| `exportToPNG(config?: ExportConfig)` | `() => void` | Erfordert `plugins: { export_api: true }`. Exporter-Optionen werden über `config` übergeben. |
| `exportToExcel(config?)` | `(config?: object) => void` | Erfordert `plugins: { export_api: true }`. Exporter-Optionen werden über `config` übergeben. |
| `exportToICal(config?: ExportConfig)` | `() => void` | Erfordert `plugins: { export_api: true }`. Exporter-Optionen werden über `config` übergeben. |

~~~ts
import { ref } from "vue";
import { useSchedulerActions, type VueSchedulerRef } from "@dhtmlx/trial-vue-scheduler";

const schedulerRef = ref<VueSchedulerRef | null>(null);
const actions = useSchedulerActions(schedulerRef);

const exportPdf = () => actions.exportToPDF();
const exportExcel = () => actions.exportToExcel();
~~~

## Als Nächstes lesen {#what-to-read-next}

- [Übersicht über Vue Scheduler](integrations/vue/overview.md)
- [Anpassungsmuster](integrations/vue/customization-patterns.md)
- [Datenbindung und Grundlagen der Zustandsverwaltung](integrations/vue/state/state-management-basics.md)
- [Verwendung von Vue Scheduler mit Pinia](integrations/vue/state/pinia.md)