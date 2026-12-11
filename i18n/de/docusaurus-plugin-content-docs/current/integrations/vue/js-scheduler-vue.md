---
title: "dhtmlxScheduler mit Vue.js"
sidebar_label: "Low-Level-Integration"
description: "Schritt-für-Schritt-Anleitung zur Verwendung des JS DHTMLX Scheduler in einer Vue-App ohne den offiziellen Vue-Wrapper."
---

# dhtmlxScheduler mit Vue.js

:::note
Diese Anleitung zeigt, wie Sie das JS-Paket DHTMLX Scheduler direkt in einer Vue-App ohne den offiziellen Wrapper verwenden.

Wenn Sie Vue-Props/Events, vom Wrapper verwaltete Synchronisation und Wrapper-Composables möchten, verwenden Sie stattdessen [Vue Scheduler](integrations/vue.md).
:::

Diese Seite behandelt die Low-Level-Integration. Sie initialisieren und verwalten die Scheduler-Instanz selbst.

## Voraussetzungen

- Node.js installiert
- Grundkenntnisse in Vue 3 (Komponenten, Refs, Lifecycle-Hooks)
- Ein Vue-3-Projekt (diese Anleitung zeigt, wie Sie es mit Vite erstellen)

## Vue-Projekt erstellen

Erstellen Sie eine Vue-3-App mit Vite:

~~~bash
npm create vue@latest scheduler-vue-app
cd scheduler-vue-app
~~~

Installieren Sie die Abhängigkeiten und starten Sie den Entwicklungsserver einmal, um zu prüfen, dass das Projekt funktioniert:

- npm:

~~~bash
npm install
npm run dev
~~~

- yarn:

~~~bash
yarn install
yarn dev
~~~

Ihr Vue-Projekt sollte nun unter **http://localhost:5173** laufen.

![Scheduler Vue.js App läuft](/img/scheduler_vue_app_run.png)

## Scheduler erstellen

Bevor Sie den Scheduler hinzufügen, stoppen Sie die laufende App, indem Sie **Strg+C** im Terminal drücken. Danach fahren Sie mit der Installation des Scheduler-Pakets fort.

## Schritt 1. Paketinstallation

Die PRO-Versionen der Bibliothek sind über **npm/yarn** aus unserem privaten Repository verfügbar. Folgen Sie 
[dieser Anleitung](/guides/installation.md#npm---evaluation-and-pro-versions), um Zugriff zu erhalten.

Sobald Sie die Evaluierungsversion des Schedulers haben, installieren Sie diese mit:

- npm:

~~~
npm install @dhx/trial-scheduler
~~~

- yarn:

~~~
yarn add @dhx/trial-scheduler
~~~

Alternativ, da das Bibliotheks-Zip-Paket als **npm**-Modul strukturiert ist, können Sie es auch 
[aus einem lokalen Ordner installieren](/guides/installation.md#installing-the-package-from-a-local-folder).

## Schritt 2. Komponentenerstellung

Erstellen Sie eine Vue-Komponente, um den Scheduler in Ihre App zu integrieren. Fügen Sie eine neue Datei mit dem Namen ***Scheduler.vue*** im Verzeichnis ***src/components/*** hinzu.

### Quell-Dateien importieren

Öffnen Sie ***Scheduler.vue*** und importieren Sie die Scheduler-Quell-Dateien. Abhängig von Ihrer Installationsmethode:

- Bei Installation aus einem lokalen Ordner sehen die Importe so aus:

~~~js title="Scheduler.vue"
import { Scheduler } from "dhtmlx-scheduler";
…
<style>
  @import "@dhtmlx-scheduler/codebase/dhtmlxscheduler.css";
</style>
~~~

- Für die Trial-Version sollten die Importe so aussehen:

~~~js title="Scheduler.vue"
import { Scheduler } from "@dhx/trial-scheduler";
…
<style>
  @import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
</style>
~~~

Dieses Tutorial verwendet die **trial**-Version des Schedulers.

### Container setzen und Scheduler hinzufügen

Um den Scheduler auf der Seite anzuzeigen, setzen Sie das Container-Element. Hier ist der relevante Code:

~~~html  title="Scheduler.vue"
<script>
import { Scheduler } from "@dhx/trial-scheduler";
import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";

export default {
  mounted() {
    let scheduler = Scheduler.getSchedulerInstance();
    let date = scheduler.init(this.$refs.cont, new Date(2026, 9, 6), "week");
    this.scheduler = scheduler;
  },
  unmounted() {
    this.scheduler.destructor();
    this.$refs.cont.innerHTML = "";
  },
};
</script>

<template>
  <div ref="cont" style="width: 100%; height: 100vh"></div>
</template>
~~~

Damit der Scheduler-Container den gesamten Body ausfüllt, entfernen Sie die Standard-Styles aus ***main.css*** im Verzeichnis ***src/assets*** und ersetzen Sie sie durch:

~~~css  title="src/assets/main.css"
#app {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

## Schritt 3. Scheduler zur App hinzufügen

Fügen Sie als Nächstes die Scheduler-Komponente zur App hinzu. Öffnen Sie ***src/App.vue*** und ersetzen Sie den Standardinhalt durch:

~~~html  title="src/App.vue"
<script>
import Scheduler from "./components/Scheduler.vue";

export default {
  components: { Scheduler },
};
</script>

<template>
  <Scheduler/>
</template>
~~~

Wenn Sie die App jetzt starten, sollte ein leerer Scheduler auf der Seite erscheinen:

![Scheduler Vue Init](/img/scheduler_init.png)

## Schritt 4. Daten bereitstellen

Um Ereignisse im Scheduler anzuzeigen, müssen Sie Daten bereitstellen. Erstellen Sie eine Datei namens ***data.js*** im Verzeichnis ***src/*** und fügen Sie einige Beispiel-Ereignisse hinzu:

~~~js title="src/data.js"
export function getData() {
    const data = [
        {
            start_date: "2026-06-10 6:00",
            end_date: "2026-06-10 8:00",
            text: "Event 1",
            id: 1,
        },
        {
            start_date: "2026-06-13 10:00",
            end_date: "2026-06-13 18:00",
            text: "Event 2",
            id: 2,
        },
    ];
    return data;
}
~~~

Übergeben Sie [diese Daten als Props](https://vuejs.org/guide/components/props.html) an die Scheduler-Komponente in ***App.vue***:

~~~html title="App.vue"
<script>
import Scheduler from "./components/Scheduler.vue";
import { getData } from "./data";

export default {
  components: { Scheduler },
  data() {
    return {
      events: getData(),
    };
  },
};
</script>

<template>
  <Scheduler :events="events" />
</template>
~~~

Verwenden Sie dann die Props in der Methode **scheduler.parse()** innerhalb der Scheduler-Komponente:

~~~html title="Scheduler.vue"
<script>
import { Scheduler } from "@dhx/trial-scheduler";
import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";

export default {
  props: ["events"],
  mounted() {
    let scheduler = Scheduler.getSchedulerInstance();
    let date = scheduler.init(this.$refs.cont, new Date(2026, 5, 10), "week");
    scheduler.parse(this.events);

    this.scheduler = scheduler;
  },
  unmounted() {
    this.scheduler.destructor();
    this.$refs.cont.innerHTML = "";
  },
};
</script>

<template>
  <div ref="cont" style="width: 100%; height: 100vh"></div>
</template>
~~~

Nach dem Neuladen der App-Seite wird der Scheduler nun mit Ereignissen angezeigt:

![Scheduler Vue Ereignisse](/img/scheduler_events.png)

## Schritt 5. Daten speichern

Um Änderungen im Scheduler zu verfolgen, können Sie den [dataProcessor](https://docs.dhtmlx.com/dataprocessor__index.html) Handler verwenden, der die Kommunikation mit dem Server-Backend erleichtert. Der Handler kann als Funktion oder als Router-Objekt definiert werden. dhtmlxScheduler unterstützt Promise-Antworten vom Handler, sodass Aktionen korrekt verarbeitet werden.

Erstellen Sie einen **DataProcessor** mit der **createDataProcessor()** API-Methode und erfassen Sie Änderungen wie folgt:

~~~
scheduler.createDataProcessor(function(entity, action, data, id) {​
    scheduler.message(`${​entity} ${​action}`);
});
~~~

Falls Ihr Backend die Event-ID nach dem Erstellen eines neuen Datensatzes ändert (was häufig vorkommt), stellen Sie sicher, dass Ihr Promise ein Objekt mit **(id: databaseId)** oder **(tid: databaseId)** zurückgibt. Dadurch kann der Scheduler den Datensatz mit der neuen Datenbank-ID aktualisieren. Weitere Informationen finden Sie unter [Server Side Integration](/guides/server-integration.md).

Damit ist Ihr Vue Scheduler Setup abgeschlossen. Sie können die vollständige Demo auf GitHub erkunden: [https://github.com/DHTMLX/vue-scheduler-demo](https://github.com/DHTMLX/vue-scheduler-demo).

## XSS-, CSRF- und SQL-Injection-Angriffe

Beachten Sie, dass der Scheduler selbst keinen Schutz vor Bedrohungen wie SQL-Injection, XSS oder CSRF-Angriffen bietet. Die Sicherstellung der Anwendungssicherheit liegt in der Verantwortung der Entwickler, insbesondere bei der Backend-Implementierung.

Lesen Sie den Artikel [Application Security](/guides/app-security.md), um die Schwachstellen der Komponente zu verstehen und Maßnahmen zur Erhöhung der Sicherheit Ihrer Anwendung zu ergreifen.
