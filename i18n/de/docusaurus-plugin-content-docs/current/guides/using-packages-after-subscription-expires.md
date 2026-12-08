---
title: "Verwendung von Paketen nach Ablauf Ihres Abonnements"
sidebar_label: "Nach Ablauf des Abonnements"
description: "Was mit Ihrem Zugriff auf die kostenpflichtigen npm-Pakete @dhx von DHTMLX Scheduler geschieht, wenn Ihr Abonnement endet, und wie Sie diese sichern."
---

# Verwendung von Paketen nach Ablauf Ihres Abonnements

Die kostenpflichtigen Scheduler-Pakete - die kommerzielle JavaScript-Bibliothek (`@dhx/scheduler`) und der React-Wrapper (`@dhx/react-scheduler`) - werden in der privaten Registry unter `https://npm.dhtmlx.com` gehostet. Ihr Konto in dieser Registry bleibt nach Ablauf Ihres Abonnements aktiv: Sie können sich weiterhin anmelden und die Paketversionen installieren, auf die Sie während der Laufzeit Ihres Abonnements Zugriff hatten. Um neuere Versionen zu erhalten, verlängern Sie Ihr Abonnement.

Die Versionen, auf die Sie gemäß Ihrer Lizenz Anspruch haben, bleiben für Sie nutzbar. Ein lokales Backup ist optional. Es ermöglicht Ihnen, diese Versionen ohne Zugriff auf `npm.dhtmlx.com` zu installieren - zum Beispiel in einer Offline-Build-Umgebung oder aus Ihrer eigenen Registry.

:::note
Dies gilt nur für die kostenpflichtigen `@dhx`-Pakete. Die öffentlichen Pakete `dhtmlx-scheduler` (Standard) und `@dhtmlx/trial-*` (Evaluierung) liegen in der öffentlichen npm-Registry und sind nicht betroffen.
:::

## Pakete sichern

### 1. Pakete in einem temporären Projekt installieren

~~~bash
mkdir dhtmlx-backup
cd dhtmlx-backup
npm init -y
npm install <your-dhtmlx-packages>   # z. B. npm install @dhx/scheduler @dhx/react-scheduler
~~~

### 2. Jede Bibliothek packen

Die installierten Bibliotheken befinden sich in `node_modules/@dhx`. Führen Sie für jedes Paket, das Sie behalten möchten, `npm pack` aus:

~~~bash
cd node_modules/@dhx/<package-name>
npm pack
~~~

Dadurch wird eine `.tgz`-Datei im aktuellen Verzeichnis erzeugt (zum Beispiel `dhx-scheduler-9.0.10.tgz`). Kopieren Sie die erzeugten `.tgz`-Dateien an einen sicheren Ort - zum Beispiel in einen Ordner `./lib/` in Ihrem Projekt.

## Die gesicherten Pakete verwenden

Verweisen Sie in der `package.json` Ihres Projekts auf die lokalen `.tgz`-Dateien statt auf die Registry:

~~~json
"dependencies": {
  "@dhx/scheduler": "file:./lib/dhx-scheduler-9.0.10.tgz"
}
~~~

Führen Sie danach wie gewohnt `npm install` aus. npm löst die Abhängigkeit aus der lokalen Datei auf, daher ist kein Zugriff auf die Registry erforderlich.

## Veröffentlichung in Ihrer eigenen privaten Registry

Wenn Sie Ihre eigene npm-Registry betreiben, können Sie die gesicherten Pakete dort erneut veröffentlichen, anstatt lokale Dateien zu referenzieren. Entpacken Sie das Paket in einen neuen Ordner (oder kopieren Sie es aus `node_modules/@dhx/<package-name>`), öffnen Sie dessen `package.json` und setzen Sie `publishConfig` auf Ihre Registry:

~~~json
"publishConfig": {
  "registry": "https://your.registry.example.com"
}
~~~

Veröffentlichen Sie es anschließend:

~~~bash
npm publish
~~~

## Wenn Sie nicht auf Ihre Pakete zugreifen können

Wenn Sie sich nicht bei `npm.dhtmlx.com` anmelden oder die Versionen, auf die Sie Anspruch haben, nicht installieren können, schreiben Sie uns an [info@dhtmlx.com](mailto:info@dhtmlx.com), und wir senden Ihnen die neuesten Versionen, auf die Sie Anspruch haben.
