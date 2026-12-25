---
title: "Vue Scheduler"
sidebar_label: Vue Scheduler
description: "Installieren, konfigurieren und verwenden Sie DHTMLX Scheduler in Vue mit dem offiziellen Wrapper."
image: /img/frameworks/vue.png
---

Vue Scheduler ist der offizielle Vue-Wrapper für DHTMLX Scheduler. Er unterstützt Vue 3 und behält den vollen Zugriff auf die Scheduler-API bei, während er Vue-freundliche Props, Events und Composables ergänzt.

## Was der Wrapper bietet {#what-you-get-with-the-wrapper}

- Deklarative Einrichtung über Props (`events`, `date`, `view`, `config`, `templates`, `plugins`, `theme`, `locale`, `markers`, `views`, `xy` und `filter`.)
- Datensynchronisation für Ereignisse
- Verknüpfung der Scheduler-Ereignisse über die `on<EventName>`-Props
- Einstiegspunkt im Vue-Lebenszyklus über `@ready`
- Zugriff über die Component-Ref auf die zugrunde liegende `instance`
- Typisierte Hilfs-Factorys und Composables für gängige Wrapper-Workflows

~~~vue
<script setup lang="ts">
import VueScheduler from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";
</script>

<template>
  <div :style="{ height: '600px' }">
    <VueScheduler :events="events" />
  </div>
</template>
~~~

Wenn Sie zuerst die Architektur und die Übersicht der Funktionen lesen möchten, beginnen Sie mit [Übersicht über Vue Scheduler](integrations/vue/overview.md).

## Empfohlener Lernpfad {#recommended-learning-path}

Gehen Sie in dieser Reihenfolge vor, wenn Sie neu beim Wrapper sind:

1. [Installation](integrations/vue/installation.md) zur Auswahl des Paketkanals und für die Imports
2. [Schnellstart](integrations/vue/quick-start.md), um Ihren ersten Scheduler darzustellen
3. [Konfigurationsreferenz](integrations/vue/configuration-props.md) für Details zu Props und Callbacks
4. [Datenbindung und Grundlagen der Zustandsverwaltung](integrations/vue/state/state-management-basics.md), um ein Datenbesitzmodell zu wählen
5. [Pinia-Integrations-Tutorial](integrations/vue/state/pinia.md) für eine store-gesteuerte Umsetzung
6. [Anpassungsmuster](integrations/vue/customization-patterns.md) für Templates, Lightbox, Konfiguration und Themes

## Wrapper vs. Low-Level-JS-Integration {#wrapper-vs-low-level-js-integration}

Wählen Sie den Integrationsweg danach, wie viel Lebenszyklus- und Synchronisationslogik Sie selbst verwalten möchten.

- Verwenden Sie den **offiziellen Wrapper** (`@dhtmlx/trial-vue-scheduler` oder `@dhx/vue-scheduler`) für Vue-Props/Events, vom Wrapper verwaltete Synchronisation und typisierte Hilfs-APIs.
- Verwenden Sie die **Low-Level-JS-Integration** nur, wenn Sie die direkte Kontrolle über den Instanz-Lebenszyklus und die manuelle API-Steuerung wünschen.

Für den Low-Level-Weg verwenden Sie [dhtmlxScheduler mit Vue.js (Low-Level-Integration)](integrations/vue/js-scheduler-vue.md).

## Einstiegspunkt für Daten und Zustandsverwaltung {#data-and-state-management-entry-point}

Beginnen Sie mit dem Abschnitt zum Zustand, wenn Sie bereits wissen, dass Sie eine Synchronisation mit Store/Backend benötigen:

- [Datenverwaltung und Zustand](integrations/vue/state.md)
- [Datenbindung und Grundlagen der Zustandsverwaltung](integrations/vue/state/state-management-basics.md)
- [Verwendung von Vue Scheduler mit Pinia](integrations/vue/state/pinia.md)

## Beispiele und Evaluierungsressourcen {#examples-and-evaluation-resources}

Sehen Sie sich die öffentlichen Vue-Scheduler-Beispiele an – lauffähige Demos des Wrappers:

- [Live-Demo](https://dhtmlx.github.io/vue-scheduler-examples/) – alle Wrapper-Funktionen im Browser
- [GitHub-Repository](https://github.com/DHTMLX/vue-scheduler-examples) – Quelle für jedes Beispiel aus der Übersicht

Minimale Starter-Projekte (jeweils eine Wrapper-Funktion):

- [vue-scheduler-quick-start](https://github.com/DHTMLX/vue-scheduler-quick-start) – die kleinstmögliche Einrichtung, entspricht dem [Schnellstart](integrations/vue/quick-start.md)
- [vue-scheduler-pinia-starter](https://github.com/DHTMLX/vue-scheduler-pinia-starter) – Pinia-Store mit `batchSave` und Undo/Redo auf Store-Ebene, entspricht dem [Pinia-Tutorial](integrations/vue/state/pinia.md)

Wenn Sie Vue Scheduler evaluieren, bietet die Evaluierungsseite technischen Support während des Evaluierungszeitraums. Siehe [Installation](integrations/vue/installation.md).