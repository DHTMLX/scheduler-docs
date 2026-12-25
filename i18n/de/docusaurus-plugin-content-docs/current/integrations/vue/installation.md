---
title: Installation von Vue Scheduler
sidebar_label: Installation
description: "So installieren Sie die Evaluierungs- oder die Professional-Version von Vue Scheduler über npm oder Yarn."
---

# Installation von Vue Scheduler

Vue Scheduler ist in zwei Distributionen verfügbar:

1. **Evaluierungsversion** – öffentlich auf npm verfügbar, enthält ein Testwasserzeichen und kann optional mit einem kostenlosen Evaluierungszeitraum kombiniert werden, der Zugang zum technischen Support gewährt.
2. **Professional-Version (kommerziell)** – im privaten npm-Repository von DHTMLX verfügbar und für den Produktiveinsatz bestimmt.

Beide Pakete enthalten dieselbe API.

## Voraussetzungen {#prerequisites}

- Vue-3-Projekt (oder ein Projekt, in dem Sie Vue 3 ergänzen möchten)
- Node.js installiert
- npm oder Yarn verfügbar
- Privater npm-Zugang zu DHTMLX (nur für das Professional-Paket)

## Das Evaluierungspaket installieren (öffentliches npm) {#install-the-evaluation-package-public-npm}

Der Evaluierungs-Build ist auf npm als [@dhtmlx/trial-vue-scheduler](https://www.npmjs.com/package/@dhtmlx/trial-vue-scheduler) verfügbar:

~~~bash
npm install @dhtmlx/trial-vue-scheduler
~~~

oder mit Yarn:

~~~bash
yarn add @dhtmlx/trial-vue-scheduler
~~~

Dieser Build ist voll funktionsfähig, zeigt jedoch eine Meldung an, dass die Bibliothek im Evaluierungsmodus läuft.

### Optional: einen vollständigen Evaluierungszeitraum starten (empfohlen) {#optional-start-a-full-evaluation-period-recommended}

Das Testpaket lässt sich ohne Einschränkungen installieren. Sie können aber auch eine offizielle Evaluierung über die Website starten, unter
[https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml).

Eine formale Evaluierung bietet Ihnen während des Testzeitraums kostenlosen technischen Support.

**Offline-Beispiele herunterladen (ZIP)**

Das Evaluierungsformular enthält außerdem ein herunterladbares ZIP-Archiv mit offline nutzbaren Beispielen.

Weitere Beispiele und Demo-Projekte finden Sie auf GitHub unter [Vue Scheduler Demos auf GitHub](https://github.com/DHTMLX/?q=vue-scheduler&type=all&language=&sort=).

## Das Professional-Paket installieren (privates npm) {#install-the-professional-package-private-npm}

Die Professional-Version wird für Produktionsanwendungen eingesetzt und umfasst die kommerzielle Lizenz sowie vollen Zugang zum technischen Support.

Sobald Sie eine kommerzielle Lizenz haben, erzeugen Sie private npm-Zugangsdaten im [Kundenbereich](https://dhtmlx.com/clients/).

Konfigurieren Sie npm:

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
npm login --registry=https://npm.dhtmlx.com --scope=@dhx --auth-type=legacy
~~~

Installieren Sie dann das Professional-Paket:

~~~bash
npm install @dhx/vue-scheduler
~~~

oder mit Yarn:

~~~bash
yarn add @dhx/vue-scheduler
~~~

## Die passenden Imports verwenden {#use-the-matching-imports}

Verwenden Sie Imports, die zu dem installierten Paket passen.

| Paket | Komponenten-Import | CSS-Import |
| --- | --- | --- |
| `@dhtmlx/trial-vue-scheduler` | `import { VueScheduler } from "@dhtmlx/trial-vue-scheduler";` | `import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";` |
| `@dhx/vue-scheduler` | `import { VueScheduler } from "@dhx/vue-scheduler";` | `import "@dhx/vue-scheduler/dist/vue-scheduler.css";` |

## Versionsanforderungen prüfen {#check-version-requirements}

Peer-Dependency des Wrappers:

- `vue >= 3.2.25`

## Vom Testpaket zur kommerziellen Version wechseln {#moving-from-the-trial-package-to-the-commercial-one}

Die meisten Projekte starten mit dem Testpaket und wechseln später, sobald der Prototyp genehmigt und eine kommerzielle Lizenz vorhanden ist. Beide Pakete teilen dieselbe API, daher ist der Wechsel im Wesentlichen mechanisch: Paketnamen austauschen, CSS-Import austauschen und neu installieren.

Nachdem Sie die private Registry wie oben beschrieben konfiguriert haben, aktualisieren Sie jeden Import im Code:

~~~ts
// before
import { VueScheduler } from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

// after
import { VueScheduler } from "@dhx/vue-scheduler";
import "@dhx/vue-scheduler/dist/vue-scheduler.css";
~~~

Durchsuchen Sie Ihr Projekt nach verbleibenden Verweisen auf `@dhtmlx/trial-vue-scheduler`, einschließlich des CSS-Importpfads. Ersetzen Sie die Abhängigkeit in `package.json`, installieren Sie anschließend neu und starten Sie die App.

### Die Registry in CI oder gemeinsam genutzten Build-Umgebungen verwenden {#using-the-registry-from-ci-or-shared-build-environments}

`npm login` funktioniert auf dem Entwicklerrechner einwandfrei. CI-Runner und andere gemeinsam genutzte Build-Umgebungen können jedoch in der Regel keine interaktive Anmeldung durchführen. Erzeugen Sie dafür auf einem angemeldeten Rechner ein nicht interaktives Zugriffstoken:

~~~bash
npm token create --registry=https://npm.dhtmlx.com
~~~

npm fragt nach einem Passwort. Verwenden Sie dasselbe Passwort, mit dem Sie sich am privaten Repository angemeldet haben – das Passwort aus dem Kundenbereich.

Das Token wird einmal in der Terminalausgabe angezeigt. Kopieren Sie es, bevor Sie die Sitzung schließen, da es später nicht mehr abgerufen werden kann. Stellen Sie es anschließend über eine `.npmrc`-Datei bereit, die der Build lesen kann:


~~~ini
@dhx:registry=https://npm.dhtmlx.com
//npm.dhtmlx.com/:_authToken=${DHTMLX_NPM_TOKEN}
~~~

Legen Sie `DHTMLX_NPM_TOKEN` als Secret beim CI-Anbieter (GitHub Actions, GitLab usw.) fest, damit das Token nie committet wird. Dasselbe Muster funktioniert für Docker-Builds: Übergeben Sie das Token zur Build-Zeit, statt es in das Image einzubauen.

Wenn `npm install` in CI mit einem Fehler 401 oder 403 gegen `npm.dhtmlx.com` fehlschlägt, fehlt das Secret, es ist abgelaufen, oder die `.npmrc`-Datei liegt nicht dort, wo npm sie erwartet (das Projektstammverzeichnis ist der sicherste Ort).

## Als Nächstes lesen {#what-to-read-next}

- [Schnellstart mit Vue Scheduler](integrations/vue/quick-start.md)
- [Übersicht über Vue Scheduler](integrations/vue/overview.md)
- [Konfigurationsreferenz](integrations/vue/configuration-props.md)
