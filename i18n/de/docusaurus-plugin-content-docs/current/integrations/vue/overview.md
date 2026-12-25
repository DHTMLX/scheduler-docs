---
title: Übersicht über Vue Scheduler
sidebar_label: Übersicht
description: "Architekturübersicht über Vue Scheduler: Funktionen, Datenfluss, Listener, Lebenszyklus und Erweiterungspunkte für Anpassungen."
---

# Übersicht über Vue Scheduler

Vue Scheduler ist der offizielle Vue-Wrapper für DHTMLX Scheduler. Er verbindet Vue-freundliche Kompositionsmuster mit dem vollen Zugriff auf die zugrunde liegende Scheduler-Engine.

Wenn Sie zuerst die Einrichtung benötigen, beginnen Sie mit [Schnellstart mit Vue Scheduler](integrations/vue/quick-start.md).

## So funktioniert der Wrapper {#how-the-wrapper-works}

Vue Scheduler ist ein Wrapper um die Scheduler-Engine von DHTMLX. Der Wrapper bietet eine Vue-Komponenten-API, doch die zugrunde liegende Engine bleibt die Quelle für das Scheduler-Verhalten und für die Low-Level-Methoden.

Die Wrapper-Schicht übernimmt drei Aufgaben:

- initialisiert und zerstört die Scheduler-Instanz im Vue-Lebenszyklus
- synchronisiert ausgewählte Vue-Props in die aktuelle Scheduler-Instanz
- stellt wrapper-spezifische Erweiterungspunkte bereit (`on<EventName>`-Listener, `@ready`, `customLightbox`, `eventBoxRenderer`, Composables)

Damit können Sie für die meisten Integrationsaufgaben deklarativ arbeiten und bei Bedarf dennoch direkt auf `instance` zurückgreifen.

## Zentrale Funktionen {#core-capabilities}

Der Wrapper deckt sowohl einfache als auch erweiterte Integrationsszenarien ab:

- Deklarative Einrichtung über Props (`events`, `date`, `view`, `config`, `templates`, `plugins`, `theme`, `locale`)
- Gesteuerte Ereignissynchronisation über `events`
- Vom Scheduler verwaltetes Laden über `data.load`, wenn `events` weggelassen wird
- Verarbeitung von Änderungen über `data.save` und `data.batchSave`
- Callback-Verknüpfung über Vue-`on<EventName>`-Listener und `useSchedulerEvent`
- Einmaliger Lebenszyklus-Hook über `@ready`
- Vue-basierte Anpassungs-Hooks (`customLightbox`, `eventBoxRenderer`, `modals`)
- Typisierte Hilfsfunktionen und Composables für wiederkehrende Muster

## Szenario: einfache Wrapper-Einrichtung {#scenario-basic-wrapper-setup}

Verwenden Sie Props für Kalenderdaten, Konfiguration und Template-Anpassungen.

~~~vue
<script setup lang="ts">
import {
  VueScheduler,
  defineSchedulerConfig,
  defineSchedulerTemplates,
  type Event
} from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

const events: Event[] = [
  {
    id: 1,
    text: "Planning",
    start_date: new Date("2026-05-18T09:00:00"),
    end_date: new Date("2026-05-18T10:30:00"),
    classname: "event-planning"
  }
];

const config = defineSchedulerConfig({
  first_hour: 8,
  last_hour: 20,
  time_step: 30
});

const templates = defineSchedulerTemplates({
  event_class: (_start, _end, event) => event.classname || ""
});
</script>

<template>
  <div :style="{ height: '600px' }">
    <VueScheduler
      :events="events"
      :date="new Date('2026-05-18T00:00:00')"
      view="week"
      :config="config"
      :templates="templates"
    />
  </div>
</template>
~~~

Die vollständige Prop-Liste finden Sie in der [Konfigurationsreferenz](integrations/vue/configuration-props.md).

## Ein Datenbesitzmodell wählen {#choose-a-data-ownership-model}

Der Wrapper unterstützt zwei Hauptmodelle für den Datenbesitz.

- **Vue-Zustand/Store als Quelle der Wahrheit**: übergeben Sie `events`, verarbeiten Sie Bearbeitungen über `data.save` oder `data.batchSave` und aktualisieren Sie den Vue-Zustand.
- **Scheduler als Quelle der Wahrheit**: lassen Sie `events` weg, laden Sie Daten über `data.load` und überlassen Sie dem Scheduler und Ihrem Backend den Datenlebenszyklus.

Wenn Vue die Daten besitzt, verwenden Sie bevorzugt typisierten `SerializedEvent[]`-Zustand, damit andere Vue-Komponenten auf Änderungen im Scheduler reagieren können.

Die Abwägungen und Callback-Verträge finden Sie unter [Datenbindung und Grundlagen der Zustandsverwaltung](integrations/vue/state/state-management-basics.md).

## Ereignisse und Startlogik verarbeiten {#handle-events-and-startup-logic}

Verwenden Sie Vue-`on<Eventname>`-Listener für Scheduler-Callbacks und `@ready` für die einmalige Einrichtung nach der Initialisierung.

~~~vue
<script setup lang="ts">
import type { SchedulerStatic } from "@dhtmlx/trial-vue-scheduler";

function beforeLightbox(eventId: string | number) {
  console.log("before lightbox", eventId);
  return true;
}

function onReady(instance: SchedulerStatic) {
  console.log("ready", instance);
}
</script>

<template>
  <VueScheduler :onBeforeLightbox="beforeLightbox" @ready="onReady" />
</template>
~~~

Verwenden Sie Listener für das Interaktionsverhalten. Verwenden Sie `@ready` für Initialisierungslogik, die eine aktive Instanz benötigt.

## Die imperative Grenze überschreiten {#cross-the-imperative-boundary}

Verwenden Sie eine Component-Ref, wenn Sie Methoden benötigen, die sich über Props nicht sinnvoll abbilden lassen.

~~~vue
<script setup lang="ts">
import { onMounted, ref } from "vue";
import { VueScheduler, type VueSchedulerRef } from "@dhtmlx/trial-vue-scheduler";

const schedulerRef = ref<VueSchedulerRef | null>(null);

onMounted(() => {
  const scheduler = schedulerRef.value?.instance;
  schedulerRef.message({ 
    text:"Scheduler is mounted"
  });
});
</script>

<template>
  <VueScheduler ref="schedulerRef" />
</template>
~~~

Wenn Sie Ereignisdaten über `instance` verändern, halten Sie den externen Zustand synchron. Andernfalls kann der nächste kontrollierte Listener diese Änderungen überschreiben.

## Fortgeschrittene Erweiterungspunkte {#advanced-extension-points}

### Benutzerdefinierte Lightbox {#custom-lightbox-component}

Ersetzen Sie das integrierte Ereignisformular durch eine Vue-Komponente:

~~~vue
<VueScheduler :events="events" :customLightbox="CustomLightbox" :data="data" />
~~~

### Benutzerdefinierte Darstellung der Ereignisbox {#custom-event-box-rendering}

Stellen Sie Scheduler-Ereignisboxen selbst mit `eventBoxRenderer` dar:

~~~ts
const eventBoxRenderer = ({ event }) => `#${event.id}: ${event.text}`;
~~~

### Benutzerdefinierter Ablauf für Lösch- und Wiederholungsbestätigungen {#custom-delete-and-recurrence-confirmation-flow}

Überschreiben Sie die Bestätigungen mit `modals`:

~~~ts
const modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete ${event.text}?`)) callback();
  }
};
~~~

### Zusätzliche Scheduler-Ansichten {#extra-scheduler-views}

Verwenden Sie `views`, um [Timeline](views/timeline.md)-, [Units](views/units.md)- oder [Grid](views/grid.md)-Ansichten zu konfigurieren, und aktivieren Sie bei Bedarf die erforderlichen Plugins über `plugins`.

## Verwandte Artikel {#related-articles}

- [Konfigurationsreferenz](integrations/vue/configuration-props.md)
- [Anpassungsmuster](integrations/vue/customization-patterns.md)
- [Datenbindung und Grundlagen der Zustandsverwaltung](integrations/vue/state/state-management-basics.md)
- [Verwendung von Vue Scheduler mit Pinia](integrations/vue/state/pinia.md)
- [DHTMLX-Scheduler-Leitfäden](guides.md)
