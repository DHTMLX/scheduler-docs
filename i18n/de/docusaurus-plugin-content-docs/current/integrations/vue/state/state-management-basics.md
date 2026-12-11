---
title: Datenbindung und Zustandsverwaltung in Vue Scheduler
sidebar_label: Grundlagen
description: "Wählen Sie ein Datenbesitzmodell für Vue Scheduler, verbinden Sie Speicher-Callbacks und vermeiden Sie Probleme bei der Zustandssynchronisation."
---

# Datenbindung und Zustandsverwaltung in Vue Scheduler

Dieser Leitfaden hilft Ihnen zu entscheiden, wo Ihre Anwendung die Scheduler-Daten besitzt und wie Ereignisbearbeitungen synchron bleiben. Wählen Sie pro Seite ein Besitzmodell und behalten Sie es konsequent bei.

Vue Scheduler unterstützt zwei übliche Modelle:

1. **Vue-Zustand/Store als Quelle der Wahrheit** (bester Standard für die meisten Anwendungen)
2. **Scheduler als Quelle der Wahrheit** (leistungsorientiert für diagrammlastige Seiten)

## Mentales Modell {#mental-model}

Der Wrapper synchronisiert Props in eine aktive Scheduler-Instanz. Wenn Benutzer Ereignisse bearbeiten, entscheiden Sie, ob:

- der Wrapper-Callback den Vue-Zustand aktualisiert (Vue-verwaltetes Modell), oder
- der Scheduler bzw. das Backend Änderungen direkt verarbeitet (Scheduler-verwaltetes Modell)

Die Hauptfalle ist gemischter Besitz. Wenn Vue und die Scheduler-Instanz beide als Quelle der Wahrheit agieren, drohen veraltete Daten, die andere überschreiben.

## Vue-Zustand oder Store als Quelle der Wahrheit {#vue-state-or-store-as-source-of-truth}

In diesem Modell:

- besitzt der Vue-Zustand (zum Beispiel Pinia) `events`
- erhält der Wrapper Arrays über Props
- werden Scheduler-Bearbeitungen über `data.save` oder `data.batchSave` erfasst
- aktualisieren Callback-Handler den Zustand
- fließt der aktualisierte Zustand zurück in den Wrapper

### Geeignet für {#best-for}

- Seiten mit umgebender Vue-Oberfläche, die den Zustand des Schedulers widerspiegeln muss
- Apps, die bereits Pinia oder eine zentrale Zustandsschicht verwenden
- Teams, die einen vorhersehbaren unidirektionalen Datenfluss wünschen

### Abwägungen {#tradeoffs}

- mehr Aktualisierungen des Anwendungszustands bei aufwendigen Vorgängen
- mehr Synchronisationsaufwand, wenn in einer Scheduler-Aktion viele Bearbeitungen stattfinden

### Diese Muster vermeiden {#avoid-these-patterns}

- Daten über `instance` verändern, während weiterhin veraltete Arrays aus dem Vue-Zustand übergeben werden
- Wrapper-Callbacks ignorieren und erwarten, dass Scheduler-Bearbeitungen automatisch im Vue-Zustand gespeichert werden

### Beispiel: Store-/Vue-verwalteter Ablauf {#example-storevue-owned-flow}

~~~vue
<script setup lang="ts">
import { ref } from "vue";
import VueScheduler, {
  type VueSchedulerDataConfig
} from "@dhtmlx/trial-vue-scheduler";

const events = ref<SerializedEvent[]>([]);

const data: VueSchedulerDataConfig = {
  save: (entity, action, item, id) => {
    if (entity === "event") {
      if (action === "create") events.value = [...events.value, item as Event];
      if (action === "update") events.value = events.value.map(t => String(t.id) === String(id) ? item as Event : t);
      if (action === "delete") events.value = events.value.filter(t => String(t.id) !== String(id));
    }
  }
};
</script>

<template>
  <VueScheduler :events="events" :data="data" />
</template>
~~~

Für Vorgänge mit mehreren Änderungen wechseln Sie zu `data.batchSave` und wenden die Änderungen in gruppierten Stapeln an.

## Scheduler als Quelle der Wahrheit {#scheduler-as-source-of-truth}

In diesem Modell übernehmen der Scheduler und das Backend den größten Teil des Datenlebenszyklus. Vue spiegelt die Daten nur in geringem Umfang live.

### Geeignet für {#best-for-1}

- sehr große Datenmengen
- Massenaktualisierungs-Abläufe
- scheduler-zentrierte Seiten, bei denen externe Oberflächen nicht jede Live-Änderung sofort benötigen

### Abwägungen {#tradeoffs-1}

- geringere Sichtbarkeit des Live-Zustands des Schedulers im Vue-Zustand/Store
- mehr Disziplin erforderlich, wenn Sie gelegentlich Prop-Snapshots zurück in den Wrapper schieben

### Diese Muster vermeiden {#avoid-these-patterns-1}

- teilweises Vue-Spiegeln ohne Abgleichstrategie
- erneutes Einspeisen veralteter Server-Snapshots, nachdem Benutzer den Scheduler bearbeitet haben

### Beispiel: Vom Scheduler verwalteter Transport {#example-scheduler-owned-transport}

~~~vue
<script setup lang="ts">
import VueScheduler from "@dhtmlx/trial-vue-scheduler";

const data = {
  load: "/api/scheduler/load",
  save: async (entity: string, action: string, payload: any, id: string | number) => {
    const response = await fetch(`/api/scheduler/${entity}`, {
      method: action === "delete" ? "DELETE" : "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ action, payload, id })
    });

    // Create handlers should return the persistent ID when backend remaps it.
    return await response.json();
  }
};
</script>

<template>
  <VueScheduler :data="data" />
</template>
~~~

## Callback-Verträge {#callback-contracts}

Dieser Abschnitt behandelt die Form der Wrapper-Callbacks, die Sie in beiden Besitzmodellen verwenden.

### `data.save` {#datasave}

`save` wird an `scheduler.createDataProcessor(save)` übergeben und erhält jeweils eine Änderung.

Typische Funktionsform:

~~~ts
(entity: string, action: string, data: any, id: string | number) => any
~~~

Verwenden Sie dies, wenn die Änderungen überwiegend einzeln auftreten und sich leicht nacheinander verarbeiten lassen.

### `data.batchSave` {#databatchsave}

`batchSave` erhält Änderungen, gruppiert in `events`:

~~~ts
interface BatchChanges {
  events?: DataCallbackChange[];
}
~~~

Zusammenfassung:

- kurzes Sammeln von Änderungen zu einem Batch (Flush)
- `create` + `update` können zu einem `create` mit der neuesten Payload zusammengeführt werden
- `create` + `delete` können aus dem Batch entfernt werden
- interne `!nativeeditor_status` wird aus den Payloads entfernt

Verwenden Sie dies, wenn eine Benutzeraktion viele Aktualisierungen auslösen kann.

## ID-Neuzuordnung und Verantwortung des Backends {#id-remapping-and-backend-responsibility}

Erstellungsaktionen beginnen oft mit temporären clientseitigen IDs.

- Im `save`-Modus sollten Backend-Antworten dauerhafte IDs zurückgeben, damit der Scheduler die Datensätze neu zuordnen kann.
- Im `batchSave`-Modus gibt es keinen Rückgabepfad pro Element. Wenn der Server die IDs vergibt, behandeln Sie die Neuzuordnung explizit in Ihrem Persistenz-Workflow.

Die Verantwortung des Backends bleibt in beiden Modi gleich:

- eingehende Payloads validieren
- Berechtigungen durchsetzen
- maßgebliche IDs persistieren
- Datenstrukturen zurückgeben, die der gewählte Transportmodus erwartet

## Als Nächstes lesen {#what-to-read-next}

- [Verwendung von Vue Scheduler mit Pinia](integrations/vue/state/pinia.md)
- [Konfigurationsreferenz](integrations/vue/configuration-props.md)
- [Anpassungsmuster](integrations/vue/customization-patterns.md)