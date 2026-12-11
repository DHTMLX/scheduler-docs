---
title: "dhtmlxScheduler mit Angular"
sidebar_label: Low-Level-Integration
description: "Schritt-für-Schritt-Anleitung zur Verwendung des JS-DHTMLX-Scheduler in Angular ohne den offiziellen Angular-Wrapper."
---

# dhtmlxScheduler mit Angular

:::note
Dieses Tutorial zeigt, wie Sie den JS-DHTMLX-Scheduler direkt in einer Angular-App ohne den offiziellen Wrapper verwenden.

Wenn Sie Angular-Eingaben und -Ausgaben, vom Wrapper verwaltete Synchronisierung und die Unterstützung für Angular-Template-Komponenten wünschen, verwenden Sie stattdessen [Angular Scheduler](integrations/angular.md).
:::

Sie sollten mit grundlegenden Angular-Konzepten vertraut sein (Komponenten, Lebenszyklus-Hooks, Services). Falls nicht, beginnen Sie mit der [Angular-Dokumentation](https://angular.dev/overview).

DHTMLX Scheduler ist mit Angular kompatibel. Das zugehörige Demo-Repository finden Sie auf GitHub: [DHTMLX Scheduler mit Angular – Demo](https://github.com/DHTMLX/angular-scheduler-demo).

## Projekt erstellen {#creating-a-project}

Installieren Sie vorab [Node.js](https://nodejs.org/en/) und [Angular CLI](https://angular.dev/tools/cli).

~~~bash
ng new my-angular-scheduler-app --standalone --routing=false --style=css
cd my-angular-scheduler-app
~~~

Starten Sie die App einmal, um zu prüfen, ob das Projekt funktioniert:

- npm: `npm start`
- yarn: `yarn start`
- oder CLI: `ng serve`

Die App sollte unter `http://localhost:4200` erreichbar sein.

![Scheduler mit Angular](/img/scheduler_angular_front.png)

## Scheduler erstellen {#creating-scheduler}

Jetzt holen wir den Code des DHTMLX Scheduler. Beenden Sie die App zuerst, indem Sie in der Kommandozeile **Strg+C** drücken.
Danach installieren Sie das Scheduler-Paket.

## Schritt 1: Paketinstallation {#step-1-package-installation}

Die PRO-Versionen der Bibliothek sind für die Installation über **npm/yarn** aus unserem privaten Repository verfügbar. Folgen Sie [dieser Anleitung](guides/installation.md#npm---evaluation-and-pro-versions), um Zugriff zu erhalten.

Nachdem Sie die Evaluierungsversion des Schedulers erhalten haben, installieren Sie sie mit den folgenden Befehlen:

- für npm:

~~~
npm install @dhx/trial-scheduler
~~~

- für yarn:

~~~
yarn add @dhx/trial-scheduler
~~~

Alternativ können Sie, da das ZIP-Paket der Bibliothek als **npm**-Modul aufgebaut ist, [es aus einem lokalen Ordner installieren](guides/installation.md#installing-the-package-from-a-local-folder).

## Schritt 2: Komponente erstellen {#step-2-component-creation}

Jetzt erstellen wir eine Komponente, um einen Scheduler in die Anwendung einzufügen. Legen Sie im Verzeichnis ***src/app/*** den Ordner ***scheduler*** an, fügen Sie ihm neue Dateien hinzu und nennen Sie sie ***scheduler.component.ts***, ***scheduler.component.css*** und ***scheduler.component.html***.

Die neu erstellte Datei ***scheduler.component.html*** im Ordner ***scheduler*** enthält das Template für den Scheduler. Fügen Sie dort folgende Zeilen ein:


~~~html title="scheduler/scheduler.component.html"
<div #scheduler_here style="width: 100%; height:100vh"></div>
~~~

Die Styles des Schedulers deklarieren wir in einer separaten Datei namens ***scheduler.component.css***. Die Standard-Styles können etwa so aussehen:


~~~css title="scheduler/scheduler.component.css"
@import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
:host {
   display: block;
   position: relative;
   height: 100%;
   width: 100%;
}
~~~

Damit der Scheduler-Container den gesamten Platz des Body einnimmt, fügen Sie der Datei ***styles.css*** im Ordner ***src*** folgende Styles hinzu:


~~~css title="src/styles.css"
html,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

### Quelldateien importieren {#importing-source-files}

Öffnen Sie die Dateien ***scheduler.component.ts*** und ***scheduler.component.css*** und importieren Sie die Quelldateien des Schedulers. Beachten Sie Folgendes:

- Wenn Sie das Scheduler-Paket aus einem lokalen Ordner installiert haben, sehen Ihre Importpfade so aus:


~~~js title="scheduler.component.ts"
import { Scheduler, SchedulerStatic } from 'dhtmlx-scheduler';
~~~


~~~js title="scheduler.component.css"
@import "@dhtmlx-scheduler/codebase/dhtmlxscheduler.css";
~~~

- Wenn Sie sich für die Testversion entschieden haben, sollten die Importpfade wie folgt lauten:


~~~js title="scheduler.component.ts"
import { Scheduler, SchedulerStatic } from '@dhx/trial-scheduler';
~~~

~~~js title="scheduler.component.css"
@import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
~~~

In diesem Tutorial verwenden wir die **Testversion** des Schedulers.

### Container festlegen und Scheduler hinzufügen {#setting-the-container-and-adding-scheduler}

Um den Scheduler auf der Seite anzuzeigen, müssen wir den Container festlegen, in dem die Komponente dargestellt wird. Verwenden Sie den folgenden Code:


~~~js title="scheduler.component.ts"
import { Scheduler, SchedulerStatic } from "@dhx/trial-scheduler";
import { Component, ElementRef, OnInit, OnDestroy, 
    ViewChild, ViewEncapsulation } from "@angular/core";

@Component({
  encapsulation: ViewEncapsulation.None,
  selector: "scheduler",
  styleUrls: ["./scheduler.component.css"],
  templateUrl: 'scheduler.component.html'
})

export class SchedulerComponent implements OnInit, OnDestroy {
  @ViewChild("scheduler_here", { static: true }) schedulerContainer!: ElementRef;
  private _scheduler?: SchedulerStatic;

  ngOnInit() {
    let scheduler = Scheduler.getSchedulerInstance();
    scheduler.init(
      this.schedulerContainer.nativeElement,
      new Date(2027, 9, 7),
      "week", 
    );
    this._scheduler = scheduler;
  }

  ngOnDestroy() {
    if (this._scheduler) this._scheduler.destructor();
  }
}
~~~

Im obigen Code haben wir die Methode **ngOnInit()** von Angular verwendet und außerdem die Methode **ngOnDestroy()** angegeben, die den Aufruf [**scheduler.destructor()**](api/method/destructor.md) enthält, um die Komponente zu bereinigen, wenn sie nicht mehr benötigt wird.

## Schritt 3: Scheduler in die App einfügen {#step-3-adding-scheduler-into-the-app}

Nun fügen wir die Komponente in unsere App ein. Öffnen Sie ***src/app/app.ts*** und ersetzen Sie den Standardinhalt durch die Scheduler-Komponente, indem Sie den folgenden Code einfügen:


~~~js  title="src/app/app.ts"
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<scheduler></scheduler>`,
})
export class App {}
~~~

Starten Sie danach die App mit:

```bash
ng serve
```

Sie sollten nun einen leeren Scheduler auf einer Seite sehen. 

![Scheduler in eine Anwendung einbinden](/img/scheduler_angular_init.png)

## Schritt 4: Daten bereitstellen {#step-4-providing-data}

Erstellen Sie `src/app/demo-data.ts` mit einem kleinen Datensatz:

```
export function getData() {
  return [
    {
      id: 1,
      start_date: new Date('2027-10-06T02:00:00Z'),
      end_date: new Date('2027-10-06T10:20:00Z'),
      text: 'Product Strategy Hike',
    },
    {
      id: 2,
      start_date: new Date('2027-10-07T12:00:00Z'),
      end_date: new Date('2027-10-07T16:00:00Z'),
      text: 'Agile Meditation and Release',
    },
    {
      id: 3,
      start_date: new Date('2027-10-07T06:00:00Z'),
      end_date: new Date('2027-10-07T11:00:00Z'),
      text: 'Tranquil Tea Time',
    },
  ];
}
```
Importieren Sie nun die Daten in der `Scheduler`-Komponente und parsen Sie sie:

~~~ts title="src/app/scheduler/scheduler.component.ts"
import { getData } from '../demo-data';

...
let scheduler = Scheduler.getSchedulerInstance();
scheduler.init(
  this.schedulerContainer.nativeElement,
  new Date(2027, 9, 7),
  "week", 
);
scheduler.parse(getData());
this._scheduler = scheduler;

~~~

Wenn Sie die Seite der App nun erneut öffnen, sehen Sie einen Scheduler mit Ereignissen.

![Scheduler mit Angular-Ereignissen](/img/scheduler_angular_events.png)

## Schritt 5: Daten speichern {#step-5-saving-data}

Um Änderungen im Scheduler zu erfassen, können Sie einen [dataProcessor](https://docs.dhtmlx.com/dataprocessor__index.html)-Handler verwenden, der die Kommunikation mit dem serverseitigen Backend ermöglicht. Der Handler kann entweder als Funktion oder als Router-Objekt deklariert werden.
dhtmlxScheduler akzeptiert eine Promise-Antwort vom Handler, sodass Ihr Scheduler den Abschluss einer Aktion korrekt verarbeitet. 

Sie können einen **DataProcessor** über die API-Methode **createDataProcessor()** erstellen und Änderungen wie folgt erfassen:

~~~
scheduler.createDataProcessor(function(entity, action, data, id) {​
    scheduler.message(`${​entity} ${​action}`);
});
~~~

Wenn Ihr Service die Event-ID nach dem Erstellen eines neuen Datensatzes ändert (was üblicherweise geschieht), stellen Sie sicher, dass Ihr Promise ein Objekt mit **(id: databaseId)** oder **(tid: databaseId)** als Ergebnis zurückgibt, damit der Scheduler die neue Datenbank-ID auf den Datensatz anwenden kann.
[Lesen Sie mehr über die Serverseite](guides/server-integration.md).

Der Angular Scheduler ist nun einsatzbereit. Sie können sich [das vollständige Demo auf GitHub ansehen](https://github.com/DHTMLX/angular-scheduler-demo).

## XSS-, CSRF- und SQL-Injection-Angriffe {#xss-csrf-and-sql-injection-attacks}

Beachten Sie, dass der Scheduler keine Mittel bereitstellt, um eine Anwendung vor verschiedenen Bedrohungen wie SQL-Injections oder XSS- und CSRF-Angriffen zu schützen. Die Verantwortung für die Sicherheit der Anwendung liegt bei den Entwicklern, die das Backend implementieren.

Lesen Sie den Artikel [Anwendungssicherheit](guides/app-security.md), um die anfälligsten Stellen der Komponente und die Maßnahmen zur Verbesserung der Sicherheit Ihrer Anwendung kennenzulernen.
