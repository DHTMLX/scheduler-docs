---
title: Installation des Angular Scheduler
sidebar_label: Installation
description: "Installation der Evaluierungs- oder Professional-Version des Angular Scheduler über npm oder Yarn."
---

# Installation des Angular Scheduler

Der Angular Scheduler ist in zwei Distributionen verfügbar:

1. **Evaluierungsversion**: öffentlich auf npm verfügbar, enthält ein Testwasserzeichen und kann optional mit einem kostenlosen Evaluierungszeitraum kombiniert werden, der Zugang zum technischen Support gewährt.
2. **Professional-Version (kommerziell)**: im privaten DHTMLX-npm-Repository verfügbar und für den Produktiveinsatz vorgesehen.

Beide Pakete enthalten dieselbe Wrapper-API.

## Installation des Evaluierungspakets (öffentliches npm) {#install-the-evaluation-package-public-npm}

Der Evaluierungs-Build ist auf npm als [@dhtmlx/trial-angular-scheduler](https://www.npmjs.com/package/@dhtmlx/trial-angular-scheduler) verfügbar:

~~~bash
npm install @dhtmlx/trial-angular-scheduler
~~~

oder mit Yarn:

~~~bash
yarn add @dhtmlx/trial-angular-scheduler
~~~

Dieser Build ist voll funktionsfähig, zeigt jedoch eine Meldung an, dass die Bibliothek im Evaluierungsmodus läuft.

## Installation des Professional-Pakets (privates npm) {#install-the-professional-package-private-npm}

Die Professional-Version wird für Produktivanwendungen verwendet und umfasst die kommerzielle Lizenz sowie den vollen technischen Support.

Sobald Sie eine kommerzielle Lizenz erhalten haben, können Sie Ihre privaten npm-Zugangsdaten im [Kundenbereich](https://dhtmlx.com/clients/) erzeugen.

Nachdem Sie Login und Passwort erzeugt haben, konfigurieren Sie npm:

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
npm login --registry=https://npm.dhtmlx.com --scope=@dhx --auth-type=legacy
~~~

Installieren Sie anschließend das Professional-Paket:

~~~bash
npm install @dhx/angular-scheduler
~~~

oder mit Yarn:

~~~bash
yarn add @dhx/angular-scheduler
~~~

## Anforderungen an das Angular-Projekt {#angular-project-requirements}

Die Peer-Dependencies des Wrappers erfordern derzeit:

- `@angular/common >= 19.0.0`
- `@angular/core >= 19.0.0`
- `rxjs >= 6.0.0`


## Import-Übersicht {#import-matrix}

Verwenden Sie Importe, die zu dem Paketkanal passen, den Sie installiert haben.

| Paket | Komponenten-Import | CSS-Import |
| --- | --- | --- |
| `@dhtmlx/trial-angular-scheduler` | `import { DhxSchedulerComponent } from "@dhtmlx/trial-angular-scheduler";` | `@import "@dhtmlx/trial-angular-scheduler/dist/angular-scheduler.css";` |
| `@dhx/angular-scheduler` | `import { DhxSchedulerComponent } from "@dhx/angular-scheduler";` | `@import "@dhx/angular-scheduler/dist/angular-scheduler.css";` |

Fügen Sie den CSS-Import in Ihre globalen Angular-Styles ein (zum Beispiel `src/styles.css`).

Dies ist der empfohlene Standard für Angular-Apps, da die Scheduler-Styles bibliotheksweite Styles sind und keine Angular-Komponentenkapselung benötigen.

## Globaler und komponentenbezogener CSS-Import {#global-vs-component-css-import}

- **Globaler Import:** Importieren Sie den Wrapper-CSS-Pfad aus der obigen Übersicht in `src/styles.css` (oder registrieren Sie ihn in `angular.json` `styles`). Besondere Einstellungen zur Kapselung sind nicht erforderlich.
- **Import im Komponenten-Stylesheet:** Sie können dasselbe CSS im `styleUrl` einer Komponente importieren, dann kann die Standard-`ViewEncapsulation.Emulated` von Angular Selektoren einschränken und verhindern, dass Styles und Überschreibungen für interne Scheduler-Elemente `.dhx-*` wie erwartet angewendet werden.

Wenn Sie das Scheduler-CSS in einem Komponenten-Stylesheet importieren oder Überschreibungen für interne Scheduler-Klassen (zum Beispiel `.dhx-scheduler-root`) in diesem Stylesheet definieren, setzen Sie:

~~~ts
import { Component, ViewEncapsulation } from '@angular/core';

@Component({
  // ...
  encapsulation: ViewEncapsulation.None,
})
export class SchedulerPageComponent {}
~~~

Verwenden Sie das Komponenten-Importmuster vor allem für in sich geschlossene Demos und Beispiele. Für Produktivanwendungen bevorzugen Sie den globalen Import.

## Umstieg vom Testpaket auf das Professional-Paket {#moving-from-the-trial-package-to-the-professional-one}

Die meisten Projekte starten mit dem Testpaket und wechseln später, sobald der Prototyp genehmigt und eine kommerzielle Lizenz vorhanden ist. Beide Pakete teilen dieselbe API, daher ist der Wechsel größtenteils mechanisch: Paketnamen ersetzen, CSS-Import ersetzen und neu installieren.

Nachdem Sie die private Registry wie oben beschrieben konfiguriert haben, aktualisieren Sie jeden Import im Code:


~~~ts
// before
import { DhxSchedulerComponent } from "@dhtmlx/trial-angular-scheduler";
~~~

~~~css
@import "@dhtmlx/trial-angular-scheduler/dist/angular-scheduler.css";
~~~

~~~ts
// after
import { DhxSchedulerComponent } from "@dhx/angular-scheduler";
~~~

~~~css
@import "@dhx/angular-scheduler/dist/angular-scheduler.css";
~~~

Durchsuchen Sie das Projekt nach verbleibenden Erwähnungen von `@dhtmlx/trial-angular-scheduler`, einschließlich des CSS-Importpfads, da dieser am leichtesten übersehen wird. Ersetzen Sie die Abhängigkeit in `package.json`, führen Sie anschließend `npm install` aus und starten Sie die App. Wenn das Wasserzeichen verschwunden ist und sich der Rest der Oberfläche identisch verhält, ist der Wechsel abgeschlossen.

## Verwendung der Registry aus CI oder gemeinsam genutzten Build-Umgebungen {#using-the-registry-from-ci-or-shared-build-environments}

`npm login` funktioniert auf dem Entwicklerrechner einwandfrei. CI-Runner und andere gemeinsam genutzte Build-Umgebungen können jedoch in der Regel keine interaktive Anmeldung ausführen. Erzeugen Sie dafür auf einem angemeldeten Rechner ein nicht interaktives Zugriffs-Token:


~~~bash
npm token create --registry=https://npm.dhtmlx.com
~~~

npm fragt nach einem Passwort. Verwenden Sie dasselbe Passwort, mit dem Sie sich beim privaten Repository angemeldet haben, also das Passwort aus dem Client Area.

Das Token wird einmal in der Terminal-Ausgabe angezeigt. Kopieren Sie es, bevor Sie die Sitzung schließen, da es später nicht mehr abgerufen werden kann. Hinterlegen Sie es anschließend in einer `.npmrc`-Datei, die der Build lesen kann:


~~~ini
@dhx:registry=https://npm.dhtmlx.com
//npm.dhtmlx.com/:_authToken=${DHTMLX_NPM_TOKEN}
~~~

Hinterlegen Sie `DHTMLX_NPM_TOKEN` als Secret beim CI-Anbieter (GitHub Actions, GitLab usw.), damit das Token nie committet wird. Dasselbe Muster funktioniert für Docker-Builds: Übergeben Sie das Token zur Build-Zeit, statt es in das Image einzubetten.

Wenn `npm install` auf CI mit einem 401- oder 403-Fehler gegen `npm.dhtmlx.com` fehlschlägt, fehlt das Secret, ist abgelaufen oder die `.npmrc`-Datei befindet sich nicht dort, wo npm sie erwartet (das Projektverzeichnis ist der sicherste Ort).


## Was Sie als Nächstes lesen sollten {#what-to-read-next}

- [Schnellstart mit dem Angular Scheduler](integrations/angular/quick-start.md)
- [Übersicht über den Angular Scheduler](integrations/angular/overview.md)
- [Verwenden von DHTMLX-Scheduler-Eigenschaften im Angular Scheduler](integrations/angular/configuration-props.md)
