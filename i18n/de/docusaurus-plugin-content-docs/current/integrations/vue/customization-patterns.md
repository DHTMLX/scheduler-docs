---
title: Anpassung von Vue Scheduler
sidebar_label: Anpassung
description: "Anpassungsmuster für Vue Scheduler: Templates, benutzerdefinierte Lightbox, Modals, Ereignisse, Ready-Hook und Template-Wrapping."
---

# Anpassung von Vue Scheduler

Dieser Leitfaden behandelt die wichtigsten Anpassungsebenen im Vue-Wrapper und zeigt, wann Sie welche verwenden sollten. Nutzen Sie ihn, sobald Sie den Wrapper darstellen können und anwendungsspezifische UI oder ein angepasstes Verhalten benötigen.

Verwenden Sie diese Seite zusammen mit:

- [Übersicht über Vue Scheduler](integrations/vue/overview.md)
- [Konfigurationsreferenz](integrations/vue/configuration-props.md)

## Die richtige Anpassungsebene wählen {#choose-the-right-customization-layer}

Beginnen Sie mit der Option, die die Aufgabe mit dem geringsten Aufwand löst:

- Verwenden Sie `config` und `templates` für visuelle Ausgabe und Änderungen am integrierten Verhalten
- Verwenden Sie `theme` und `locale` für scheduler-weite Wechsel von Skin und Sprache
- Geben Sie eine Vue-`VNode` aus `h()` innerhalb jeder Template-Funktion zurück – `templates.event_text`, `templates.tooltip_text`, Templates für Skalen- und Timeline-Zellen sowie Spalten-`template`/`label` –, wenn Sie statt eines Strings ein interaktives oder kombinierbares Vue-Element benötigen
- Verwenden Sie `on<EventName>` und `@ready` für Interaktionsregeln und die Steuerung des Starts
- Verwenden Sie `modals` für die Steuerung der Lösch-Bestätigung
- Verwenden Sie `customLightbox`, wenn die Bearbeitungs-UI anwendungsspezifisch sein muss und in ein Modal passt

Behalten Sie beim Anpassen der UI ein Modell für den Datenbesitz bei. Bearbeitet der Scheduler Daten, muss Ihre Vue-Zustandsstrategie dazu passen.

## Visuelle Anpassung über Templates {#template-driven-visual-customization}

Verwenden Sie `templates` für Ereignistexte, CSS-Klassen, Skalenbeschriftungen und die Rasterausgabe.

~~~vue
<script setup lang="ts">
const templates = {
  event_text: (_start: Date, _end: Date, event: Event) => `#${event.id}: ${event.text}`,
  event_class: (_start: Date, _end: Date, event: Event) => (event.priority === "high" ? "event--high" : "")
};
</script>

<template>
  <VueScheduler :events="events" :templates="templates" />
</template>
~~~

Nutzen Sie dies, wenn sich Ihre Änderungen sauber auf die nativen Template-APIs des Schedulers abbilden lassen.

## Themes, Locales und Vue-Komponenten in Templates {#themes-locales-and-vue-components-inside-templates}

Verwenden Sie die Props `theme` und `locale` für den Wechsel von Skin und Sprache des Schedulers. Verwenden Sie `h()`, um Vue-`VNode`-Elemente aus jeder Template-Funktion zurückzugeben, einschließlich der timelineseitigen Prop `templates` (`event_text`, `tooltip_text`, `timeline_cell_content`, ...). Der Wrapper fügt das Ergebnis an der richtigen Stelle ein – im Ereignis, in der Skalenzelle oder im Tooltip.

- `theme` akzeptiert die integrierten Skin-Namen (zum Beispiel `"terrace"`, `"dark"`)
- `locale` akzeptiert einen Locale-Code (`"en"`, `"es"`, `"de"`, `"cn"`, ...) oder ein vollständiges Locale-Objekt
- Jede Template-Funktion kann entweder einen einfachen String/HTML (die native Template-Form des Schedulers) oder `h(Component, props)` für eine Vue-Komponente zurückgeben
- Verbinden Sie die Interaktion (`onToggle`, `onClick`, ...) über Vue-Event-Props an der gerenderten Komponente, so wie Sie es auch in einem Template tun würden

~~~vue
<script setup lang="ts">
import { h, ref } from "vue";
import { VueScheduler, defineSchedulerTemplates } from "@dhtmlx/trial-vue-scheduler";
import type { Marker, SchedulerConfig, VueSchedulerProps } from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

import EventTextBox from "../../components/EventTextBox.vue";
import { templateDate, templateEvents } from "../shared/demoData";

const theme = ref<"terrace" | "dark">("terrace");
const locale = ref<"en" | "es">("en");

const templates = defineSchedulerTemplates({
  event_class: (_start: Date, _end: Date, event: any) => `templates-${event.classname || ""}`,
  event_text: (_start: Date, _end: Date, event: any) => h(EventTextBox, { event })
});

const config: SchedulerConfig = {
  first_hour: 6,
  last_hour: 22,
  hour_size_px: 60,
  mark_now: false
};

function switchTheme() {
  theme.value = theme.value === "terrace" ? "dark" : "terrace";
}

function switchLocale() {
  locale.value = locale.value === "en" ? "es" : "en";
}
</script>

<template>
  <div class="demo-panel">
    <div class="demo-toolbar sample-actions">
      <button @click="switchTheme">Switch Theme</button>
      <button @click="switchLocale">Switch Locale</button>
    </div>
    <VueScheduler
      :date="templateDate"
      :events="templateEvents"
      :templates="templates"
      :config="config"
      :theme="theme"
      :locale="locale"
    />
  </div>
</template>
~~~

## Das Ereignisformular ersetzen (`customLightbox`) {#replace-the-event-form-customlightbox}

Verwenden Sie `customLightbox`, wenn die integrierte Lightbox nicht ausreicht und Sie für die Bearbeitung von Ereignissen eine Vue-Komponente benötigen.

~~~vue
<script setup lang="ts">
...
import CustomLightbox from "./CustomLightbox.vue";
</script>

<template>
  <VueScheduler 
    :customLightbox="CustomLightbox" 
  />
</template>
~~~

Ihre benutzerdefinierte Komponente erhält:

- `data`
- `onSave(event)`
- `onCancel()`
- `onDelete()`
- `schedulerInstance`

~~~vue title='CustomLightbox.vue'
<script setup lang="ts">
import { ref, watch } from "vue";

const props = defineProps<{
  data: any;
  onSave: (event: any) => void;
  onCancel: () => void;
  onDelete: () => void;
}>();

const description = ref(props.data?.text || "");

watch(
  () => props.data,
  next => {
    description.value = next?.text || "";
  },
  { immediate: true }
);

function save() {
  props.onSave({ ...props.data, text: description.value });
}
</script>

<template>
  <div class="modal-backdrop lightbox" data-cy="custom-lightbox" @click.self="props.onCancel">
    <div class="custom-lightbox-dialog">
      <div class="custom-lightbox-title">Edit Event</div>
      <label class="custom-lightbox-label" for="event_text">Description</label>
      <textarea id="event_text" v-model="description" class="custom-lightbox-textarea" autofocus />
      <div class="custom-lightbox-actions">
        <button data-cy="custom-lightbox-save" @click="save">Save</button>
        <button @click="props.onCancel">Cancel</button>
        <button @click="props.onDelete">Delete</button>
      </div>
    </div>
  </div>
</template>
~~~


## Lightbox durch eine Route ersetzen {#replace-the-lightbox-with-a-route}

Verwenden Sie dieses Muster, wenn der Ereignis-Editor eine eigene Seite, eine per Deep-Link erreichbare URL oder ein Layout benötigt, das nicht in ein Modal passt. Statt `customLightbox` anzugeben, fangen Sie die Lightbox-Ereignisse ab und leiten zu einer eigenen Vue-Router-Ansicht weiter.

Für einen routenbasierten Editor verhindern Sie die integrierte Lightbox mit `onBeforeLightbox(eventId)` und navigieren dann zu Ihrer Editor-Route.

~~~ts
function beforeLightbox(eventId: string | number) {
  router.push(`/scheduler/editor/${eventId}`);
  return false;
}
~~~

~~~vue
<VueScheduler :events="events" :onBeforeLightbox="beforeLightbox" />
~~~

Verwenden Sie einen gemeinsamen Store oder den Zustand der übergeordneten Komponente, damit der Editor dasselbe `events`-Array aktualisieren kann, das an den Scheduler übergeben wird.

Für eine modale Ersetzung verwenden Sie bevorzugt [`customLightbox`](#replace-the-event-form-customlightbox).

## Benutzerdefinierte Modals zur Lösch-Bestätigung {#custom-delete-confirmation-modals}

Verwenden Sie `modals`, um die integrierten Lösch-Bestätigungen für Ereignisse zu ersetzen.

~~~ts
const modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete ${event.text}?`)) {
      callback();
    }
  },
  onRecurrenceConfirm: context => {
    return context.options.includes("series") ? "series" : "occurrence";
  }
};
~~~

~~~vue
<VueScheduler :events="events" :modals="modals" />
~~~

note:::
Aktivieren Sie das Plugin `recurring`, wenn Sie das Wiederholungsverhalten anpassen.
:::

## Timeline-, Units- und Grid-Ansichten {#timeline-units-and-grid-views}

Konfigurieren Sie erweiterte Ansichten über die Prop `views`. Die vollständige Liste der Timeline-Eigenschaften finden Sie [hier](api/method/createtimelineview.md).

~~~ts
const views = {
  timeline: {
    name: "rooms",
    render: "bar",
    y_property: "room_id",
    y_unit: [
      { key: 1, label: "Room 1" },
      { key: 2, label: "Room 2" }
    ],
    x_unit: "hour",
    x_step: 1,
    x_size: 12
  }
};
~~~

~~~vue
<VueScheduler
  :events="events"
  :plugins="{ timeline: true }"
  :views="views"
  view="rooms"
/>
~~~


## Weiter mit {#continue-with}

- [Übersicht über Vue Scheduler](integrations/vue/overview.md)
- [Konfigurationsreferenz](integrations/vue/configuration-props.md)
- [Datenbindung und Grundlagen der Zustandsverwaltung](integrations/vue/state/state-management-basics.md)
- [Verwendung von Vue Scheduler mit Pinia](integrations/vue/state/pinia.md)