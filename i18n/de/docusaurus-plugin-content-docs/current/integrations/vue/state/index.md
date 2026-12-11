---
title: "Datenverwaltung und Zustand"
description: "Wie Sie einen von Vue oder vom Scheduler verwalteten Datenfluss in Vue Scheduler auswählen und umsetzen."
---

Dieser Abschnitt erklärt, wie Sie die Daten von Vue Scheduler konsistent mit Ihrer Vue-Oberfläche, Ihrem Store und dem Verhalten Ihres Backends halten.

## Einstieg {#start-here}

Lesen Sie zuerst [Datenbindung und Grundlagen der Zustandsverwaltung](integrations/vue/state/state-management-basics.md).

Dieser Leitfaden behandelt:

- Vue-Zustand/Store als Quelle der Wahrheit
- Scheduler als Quelle der Wahrheit
- `data.save`- und `data.batchSave`-Callback-Verträge

## Wählen Sie Ihr Datenbesitzmodell {#pick-your-data-ownership-model}

Verwenden Sie **Vue-Zustand oder Store als Quelle der Wahrheit**, wenn:

- die umgebende Vue-Oberfläche den neuesten Zustand des Schedulers widerspiegeln muss
- Sie bereits Pinia oder einen anderen Store als maßgeblichen Zustand verwenden
- vorhersehbare unidirektionale Aktualisierungen wichtiger sind als reiner Bearbeitungsdurchsatz

Verwenden Sie **Scheduler als Quelle der Wahrheit**, wenn:

- die Seite scheduler-zentriert ist
- das Aktualisierungsvolumen hoch ist
- Sie den Store-Aufwand bei häufigen Änderungen auf Scheduler-Seite reduzieren möchten

## Pinia-Tutorial {#pinia-tutorial}

Verwenden Sie [Verwendung von Vue Scheduler mit Pinia](integrations/vue/state/pinia.md) für eine store-gesteuerte Umsetzung mit `batchSave` und optionalem Undo/Redo auf Store-Ebene.

Ein lauffähiges Begleitprojekt finden Sie [als vue-scheduler-pinia-starter auf GitHub](https://github.com/DHTMLX/vue-scheduler-pinia-starter).

## Minimales Starter-Muster {#minimal-starter-pattern}

~~~ts
const data = {
  batchSave: schedulerStore.applyBatch(changes)
};
~~~

Verwenden Sie dieses Muster, wenn eine Aktion im Scheduler viele Aktualisierungen von Ereignissen auslösen kann.