---
title: Schnellstart mit Vue Scheduler
sidebar_label: Schnellstart
description: "Schritt-für-Schritt-Anleitung zum Rendern des offiziellen Vue-Scheduler-Wrappers in einer Vue-3-+-Vite-App."
---

# Schnellstart mit Vue Scheduler

:::note
Dieses Tutorial behandelt den Vue-Wrapper, der in den Editionen **Commercial, Enterprise und Ultimate** von DHTMLX Scheduler enthalten ist. 
Wenn Sie die Edition **Individual** oder **GPL** verwenden, folgen Sie der alternativen Anleitung: 
[Erste Schritte mit Vue](integrations/vue/js-scheduler-vue.md).
:::

Der **Vue Scheduler** ist der offizielle Wrapper für **DHTMLX Scheduler**. 
Diese Anleitung führt Sie durch das Erstellen einer kleinen Vue-3-+-Vite-Anwendung und das Rendern eines einfachen Schedulers mit dem Testpaket.

Wenn Sie neu bei Vue sind, beginnen Sie mit der offiziellen [Vue-Dokumentation](https://vuejs.org/guide/introduction.html). 

Ein vollständiges, funktionierendes Projekt, das diesem Tutorial folgt, finden Sie [auf GitHub](https://github.com/DHTMLX/vue-scheduler-quick-start).

## Voraussetzungen {#prerequisites}

- Node.js installiert
- npm oder Yarn
- Vue-3-Projekt (diese Seite zeigt, wie Sie eines mit Vite erstellen)
- Zugang zum Vue-Scheduler-Paket (Evaluierung oder Professional)

## 1. Vue-3-Projekt erstellen {#1-create-a-vue-3-project}

Erstellen Sie ein Projekt mit dem offiziellen Vue-Scaffolding-Tool:

~~~bash
npm create vite@latest vue-scheduler-quick-start -- --template vue-ts
cd vue-scheduler-quick-start
npm install
~~~

Wenn Sie Yarn bevorzugen, ersetzen Sie den Installationsschritt durch `yarn`.

## 2. Vue Scheduler installieren {#2-install-vue-scheduler}

Installieren Sie Vue Scheduler wie in der [Installationsanleitung für Vue Scheduler](integrations/vue/installation.md) beschrieben.

In diesem Tutorial verwenden wir das Evaluierungspaket:

Für die Evaluierung:

~~~bash
npm install @dhtmlx/trial-vue-scheduler
~~~

oder

~~~bash
yarn add @dhtmlx/trial-vue-scheduler
~~~

Die folgenden Beispiele verwenden das Evaluierungspaket. Wenn Sie das Professional-Paket installiert haben, ersetzen Sie die Imports durch `@dhx/vue-scheduler`.

## 3. Demodaten hinzufügen {#3-add-demo-data}

Erstellen Sie `src/demoData.ts`:

~~~ts title="src/demoData.ts"
import type { Event } from "@dhtmlx/trial-vue-scheduler";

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

## 4. Eine Scheduler-Komponente erstellen {#4-create-a-scheduler-component}

Erstellen Sie `src/components/Scheduler.vue`:

~~~vue title="src/components/Scheduler.vue"
<script setup lang="ts">
import { ref } from "vue";
import {
  VueScheduler,
  type Event,
  type SchedulerConfig,
  type VueSchedulerDataConfig,
} from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";
import { mainDate, schedulerEvents } from "../demoData";

const events = ref<Event[]>(schedulerEvents);

const config: SchedulerConfig = {
  first_hour: 6,
  last_hour: 22,
};

const data: VueSchedulerDataConfig = {
  save: (entity, action, item, id) => {
    console.log("[data.save]", entity, action, item, id);
  },
};
</script>

<template>
  <div :style="{ height: '100vh', width: '100vw' }">
    <VueScheduler :events="events" :date="mainDate" view="week" :config="config" :data="data" />
  </div>
</template>
~~~

Wenn Sie das Professional-Paket verwenden, ersetzen Sie beide Imports:

- `@dhtmlx/trial-vue-scheduler` -> `@dhx/vue-scheduler`
- `@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css` -> `@dhx/vue-scheduler/dist/vue-scheduler.css`

## 5. Scheduler in der App-Shell rendern {#5-render-scheduler-in-the-app-shell}

Ersetzen Sie den Standardinhalt in `src/App.vue`:

~~~vue title="src/App.vue"
<script setup lang="ts">
import Scheduler from "./components/Scheduler.vue";
</script>

<template>
  <Scheduler />
</template>
~~~

## 6. Die App starten {#6-start-the-app}

Starten Sie den Dev-Server:

~~~bash
npm run dev
~~~

Öffnen Sie die lokale URL, die Vite ausgibt. Sie sollten den Scheduler in der Wochenansicht mit den Demo-Ereignissen sehen.

## 7. (Optional) Logging durch lokale Speicherbehandlung ersetzen {#7-optional-replace-logging-with-local-save-handling}

Verwenden Sie dies, wenn der Vue-Zustand mit den Bearbeitungen im Scheduler synchron bleiben soll, bevor Sie ein Backend oder einen Store hinzufügen. Aktualisieren Sie `src/components/Scheduler.vue`.

~~~ts
const data: VueSchedulerDataConfig = {
  save: (entity, action, item, id) => {
    if (entity !== "event") return;

    if (action === "create") {
      events.value = [...events.value, item as Event];
      return;
    }

    if (action === "update") {
      events.value = events.value.map(event => (event.id === id ? { ...(item as Event) } : event));
      return;
    }

    if (action === "delete") {
      events.value = events.value.filter(event => event.id !== id);
    }
  }
};
~~~

## Ergebnis {#result}

Sie haben jetzt eine Vue-3-App, die den offiziellen Vue-Scheduler-Wrapper darstellt, mit:

- reaktiven `events`-Props
- `data.save`-Callback-Verknüpfung für Benutzerbearbeitungen

## GitHub-Demo-Repository {#github-demo-repository}

Ein vollständiges, funktionierendes Projekt, das diesem Tutorial folgt, ist [auf GitHub](https://github.com/DHTMLX/vue-scheduler-quick-start) verfügbar.

## Als Nächstes lesen {#what-to-read-next}

- [Konfigurationsreferenz](integrations/vue/configuration-props.md)
- [Datenbindung und Grundlagen der Zustandsverwaltung](integrations/vue/state/state-management-basics.md)
- [Anpassungsmuster](integrations/vue/customization-patterns.md)
