---
title: "Möglichkeiten zur Installation des Schedulers"
sidebar_label: "Möglichkeiten zur Installation des Schedulers"
---

# Möglichkeiten zur Installation des Schedulers 

Sie können den Paketmanager [npm](https://www.npmjs.com/) verwenden, um das dhtmlxScheduler-Paket in Ihr Projekt zu installieren.

Alternativ können Sie die benötigten JS- und CSS-Dateien direkt über ein CDN einbinden.

:::tip Verwenden Sie ein Frontend-Framework?
Wenn Sie mit React, Angular oder Vue arbeiten, verwenden Sie das dedizierte Wrapper-Paket und dessen Installationsanleitung anstelle der Core-Bibliothek:

- [React Scheduler-Installation](integrations/react/installation.md)
- [Angular Scheduler-Installation](integrations/angular/installation.md)
- [Vue Scheduler-Installation](integrations/vue/installation.md)

Der Rest dieser Anleitung behandelt die JavaScript-Core-Bibliothek.
:::

## npm - Evaluierungs- und PRO-Versionen {#npm---evaluation-and-pro-versions}

Die Evaluierungs- und Professional-Builds werden in der privaten DHTMLX-npm-Registry unter dem Scope `@dhx` veröffentlicht. Richten Sie zuerst den `@dhx`-Scope auf die Registry ein:

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
~~~

**Professional Evaluierungs-Version**

Der Evaluierungs-Build ist voll funktionsfähig, zeigt jedoch ein Wasserzeichen an, das auf den Evaluierungsmodus hinweist. Installieren Sie ihn mit npm:

~~~bash
npm install @dhx/trial-scheduler
~~~

Sie können außerdem eine [offizielle Evaluierung starten](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml) auf der Website. Eine formelle Testphase bietet kostenlosen technischen Support für den 30-tägigen Evaluierungszeitraum und enthält herunterladbare Offline-Beispiele.

**Professional-Version**

Der Professional-Build ist für den Produktiveinsatz bestimmt und erfordert eine aktive kommerzielle Lizenz. Nachdem Sie eine Lizenz erworben haben, generieren Sie Ihre npm-Zugangsdaten im [Client-Bereich](https://dhtmlx.com/clients/) und melden sich bei der Registry an:

~~~bash
npm login --registry=https://npm.dhtmlx.com --scope=@dhx
~~~

Installieren Sie anschließend das Paket:

~~~bash
npm install @dhx/scheduler
~~~

Nach Ablauf Ihres Abonnements können Sie weiterhin die Paketversionen installieren, auf die Sie während der Gültigkeit Ihres Abonnements Zugriff hatten. Um neuere Versionen zu erhalten, verlängern Sie Ihr Abonnement. Siehe [Verwendung von Paketen nach Ablauf Ihres Abonnements](guides/using-packages-after-subscription-expires.md).

## Umstieg vom Testpaket auf das kommerzielle Paket

Die meisten Projekte starten mit dem Evaluierungspaket und wechseln, sobald eine kommerzielle Lizenz vorliegt. Beide Pakete verwenden dieselbe API, daher ist der Wechsel größtenteils mechanisch:

1. [Konfigurieren Sie die private Registry und melden Sie sich an](#npm---evaluation-and-pro-versions) mit Ihren kommerziellen Zugangsdaten.
2. Ersetzen Sie in `package.json` die Abhängigkeit `@dhx/trial-scheduler` durch `@dhx/scheduler` (behalten Sie die benötigte Version bei).
3. Aktualisieren Sie jeden Verweis auf `@dhx/trial-scheduler` in Ihrem Code auf `@dhx/scheduler` - einschließlich des Stylesheet-Imports, falls Ihr Setup die CSS separat importiert.
4. Führen Sie `npm install` aus und erstellen Sie das Projekt neu.

Durchsuchen Sie das Projekt nach verbleibenden Erwähnungen von `@dhx/trial-scheduler` - der CSS-Import wird am ehesten vergessen. Informationen darüber, wie Sie prüfen, ob keine Evaluierungsdateien mehr vorhanden sind, finden Sie unter [Testversion deinstallieren](#uninstall-trial-version). Sobald das Wasserzeichen verschwunden ist und sich die Benutzeroberfläche identisch verhält, ist der Wechsel abgeschlossen.

## npm - Standard Free Version {#npmstandardfreeversion}

Die Standardversion des Schedulers kann von [npmjs.com](https://www.npmjs.com/package/dhtmlx-scheduler) mit folgendem Befehl installiert werden:

~~~html
npm install dhtmlx-scheduler
~~~

:::note
Nur die Standardversion des Schedulers ist auf [npmjs.com](https://www.npmjs.com/package/dhtmlx-scheduler) verfügbar
:::

## CDN {#cdn}

Das Einbinden der JS- und CSS-Dateien über ein CDN erfolgt durch direktes Verlinken der Dateien **dhtmlxscheduler.js** und **dhtmlxscheduler.css**:

~~~html
<link rel="stylesheet" href="https://cdn.dhtmlx.com/scheduler/edge/dhtmlxscheduler.css" 
    type="text/css"> 
<script src="https://cdn.dhtmlx.com/scheduler/edge/dhtmlxscheduler.js" 
    type="text/javascript"></script>  
~~~

Eine vollständige Liste der CDN-Links für verschiedene dhtmlxScheduler-Versionen finden Sie in einem [separaten Artikel](guides/cdn-links-list.md).

## Paket herunterladen

### Standard-Edition

[Laden Sie das Paket der kostenlosen dhtmlxScheduler Standard-Edition herunter](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml).

### PRO-Version

Wenn Sie die PRO-Version der Komponente besitzen, gehen Sie zum [Client-Bereich](https://dhtmlx.com/clients/) und laden Sie das PRO-Paket von dort herunter.

Entpacken Sie das heruntergeladene Paket unabhängig von der Version in einen Ordner Ihres Projekts. Binden Sie anschließend die Dateien **dhtmlxscheduler.js** und **dhtmlxscheduler.css** in eine Seite ein. Achten Sie darauf, dass Sie korrekte relative Pfade zu diesen Dateien festlegen:

~~~html
<script type="text/javascript" src="codebase/dhtmlxscheduler.js"></script>
<link rel="stylesheet" href="codebase/dhtmlxscheduler.css">
~~~

## PRO Edition zum Projekt hinzufügen {#adding-pro-edition-into-project}

### **Pro-Version installieren**

:::note
Bevor Sie die Pro-Version des Schedulers installieren, sollten Sie [die Testversion deinstallieren](#uninstall-trial-version) (falls Sie sie installiert haben)
:::

Alle öffentlichen Quellen (CDN und npm) enthalten die Standard-Edition der Komponente, die unter der GPL-Lizenz verteilt wird. Die Professional- und Evaluierungs-Builds werden über die oben beschriebene [private npm-Registry](#npm---evaluation-and-pro-versions) installiert. Falls dies keine Option ist, gibt es zwei weitere Möglichkeiten, die Pro-Version zu Ihrem Projekt hinzuzufügen:
 
- Die Pro-Version manuell zu Ihrem Projekt hinzufügen
- Die Pro-Version per npm aus einem lokalen Verzeichnis installieren

### Installation des Pakets aus einem lokalen Ordner {#installing-the-package-from-a-local-folder}

Bei Verwendung von **npm** kann das Pro-Paket aus einem lokalen Ordner mit den Befehlen [`npm install ./local_path`](https://docs.npmjs.com/cli/install/) oder [`npm link`](https://docs.npmjs.com/cli/link/) installiert werden.
Hier sind die Schritt-für-Schritt-Anleitungen für beide Varianten:

#### npm install

1. Kopieren Sie das Scheduler-Paket in ein lokales Verzeichnis
2. Wechseln Sie in Ihr Projektverzeichnis
3. Führen Sie `npm install ../scheduler-local-package-path` aus

#### npm link

1. Kopieren Sie das Scheduler-Paket in ein lokales Verzeichnis
2. Führen Sie `npm link` im Paketordner aus
3. Wechseln Sie in Ihr Projektverzeichnis
4. Führen Sie `npm link dhtmlx-scheduler` aus

Einen detaillierten Vergleich zwischen der Standard- und der PRO-Version von dhtmlxScheduler finden Sie im zugehörigen Artikel [Standard vs PRO Library Versions](guides/editions-comparison.md).

### **Testversion deinstallieren** {#uninstall-trial-version}

Die korrekte Vorgehensweise, um die Pro-Version zu installieren, besteht darin, das Paket der Testversion zu entfernen:

~~~js
npm uninstall @dhx/trial-scheduler
~~~

Anschließend müssen Sie gründlich prüfen, ob sich in Ihren Anwendungen irgendwo die Datei *dhtmlxscheduler.js* befindet.

**Für Linux und macOS** können Sie die folgenden Befehle im Terminal verwenden:

~~~js
grep -rin "dhtmlxScheduler v"
grep -rin evaluation
~~~

**Für Windows** können Sie die folgenden Befehle in der Eingabeaufforderung verwenden:

~~~js
findstr /mis "dhtmlxScheduler v" path_to_your_app\*
findstr /mis "evaluation" path_to_your_app\*
~~~

Danach können Sie die Pro-Version des Schedulers wie oben beschrieben installieren.
