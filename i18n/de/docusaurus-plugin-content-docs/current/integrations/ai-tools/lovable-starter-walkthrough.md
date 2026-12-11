---
title: "Lovable-Starter-Walkthrough für React Scheduler"
sidebar_label: "Lovable-Starter-Walkthrough"
description: "Die Ressourcenbuchungs-Demo des DHTMLX React Scheduler in Lovable mit einer festen Abfolge von Prompts und einem Supabase-Backend nachbauen"
---

# Lovable-Starter-Walkthrough für React Scheduler

Diese Anleitung erklärt, wie Sie den [React Scheduler Lovable Starter](https://github.com/DHTMLX/react-scheduler-lovable-starter) (eine Ressourcenbuchungs-App mit Supabase-Backend) in Ihrem eigenen Lovable-Workspace nachbauen. Das veröffentlichte Repository und dessen [`docs/`](https://github.com/DHTMLX/react-scheduler-lovable-starter/tree/main/docs)-Ordner sind die maßgebliche Quelle. Diese Seite ist der Einstiegspunkt und erklärt, wie die einzelnen Teile zusammenspielen.

## Was Sie am Ende erhalten {#what-you-get-at-the-end}

Eine funktionierende App mit:

- einer Routing-Shell (Dashboard, Kalender, Ressourcen, Berichte, Einstellungen)
- einem Scheduler-Timeline-Arbeitsbereich für die Ressourcenbuchung
- standortbezogenen Ressourcen und Buchungen, geladen aus Supabase
- dauerhafter CRUD-Funktionalität für Buchungen
- Unterstützung wiederkehrender Buchungen mit Serienzeilen, Ausnahmezeilen und Markierungen für gelöschte Vorkommen
- Filter nach Status, Ressource und Typ
- Rückgängig und Wiederholen für Erstellen, Aktualisieren und Löschen
- ressourcenspezifischer Hervorhebung der Geschäftszeiten
- Konfliktsperre für überlappende Buchungen auf derselben Ressource
- Warnungen bei Buchungen außerhalb der Arbeitszeiten
- einem nur für die Demo gedachten Rollenmodell (Betrachter / Planer / Administrator)
- einem Supabase-Schema, Demo-Richtlinien und Seed-Daten

Der Starter basiert auf dem Lovable-Stack: React 19 + TypeScript + Vite + TanStack Start + TanStack Router + Tailwind + shadcn/ui. Darauf kommen TanStack Query, Zustand, Supabase und DHTMLX React Scheduler hinzu.

## Voraussetzungen {#prerequisites}

- Ein Lovable-Konto
- Ein Supabase-Projekt (der kostenlose Tarif genügt)
- Optional: Node.js 19+ und npm, falls Sie das Ergebnis lokal ausführen möchten

## Zwei Wege, das Rezept zu nutzen {#two-ways-to-use-the-recipe}

Der [`docs/`](https://github.com/DHTMLX/react-scheduler-lovable-starter/tree/main/docs)-Ordner richtet sich an zwei Zielgruppen:

1. **Build von Grund auf nachbauen.** Senden Sie die Prompts der Reihe nach an Lovable. Am Ende erhalten Sie dieselbe App-Shell, dieselbe Konfiguration der Scheduler-Timeline, dasselbe Supabase-Schema und denselben Buchungsablauf. Dieser Weg wird empfohlen, wenn Sie das Muster verstehen möchten.
2. **Das veröffentlichte Repository als Startvorlage nutzen.** Klonen Sie das GitHub-Repository, richten Sie es auf Ihr eigenes Supabase-Projekt aus und überspringen Sie die Lovable-Prompts vollständig. Das geht schneller, wenn Sie einfach einen laufenden Starter möchten.

## Build in Lovable nachbauen {#reproducing-the-build-in-lovable}

Die vollständige Prompt-Abfolge finden Sie in <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/00-build-plan.md">docs/00-build-plan.md</a>. Der grobe Ablauf:

1. Führen Sie den Prompt <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/01-create-app-shell.md">01-create-app-shell.md</a> aus, um Routen, Navigation, Platzhalterseiten und die Architekturdatei des Projekts anzulegen.
2. Fügen Sie den Inhalt von <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/00-knowledge.md">00-knowledge.md</a> in die Knowledge Base Ihres Lovable-Projekts ein. Damit werden der Paketname des React Scheduler, der CSS-Import, eine explizite Containerhöhe, die Regeln zur Datumsbehandlung und zu wiederkehrenden Ereignissen, die Timeline-Einrichtung sowie die Grenzen der Supabase-Zuordnung festgelegt.
3. Legen Sie Ihr Backend fest, bevor Sie zu Schritt 03 übergehen. Der Starter verwendet Supabase. Wenn Sie eine Variante ohne Backend möchten, überspringen Sie die Supabase-Schritte und behalten nur die Mock-Daten.
4. Führen Sie die übrigen Prompts der Reihe nach von `02` bis `11` aus. Jeder Prompt deckt einen Funktionsbereich ab: Scheduler-Kern, Supabase-Lesepfad, CRUD, Berechtigungen, Browserprüfung, Scheduler-UX, Konfliktprüfungen, abschließende Prüfung, Ereignisgestaltung und weitere App-Seiten.

Ein typischer Durchlauf ergibt in 11 Schritten, jeweils einem Prompt, eine funktionierende App. Die genauen Prompts und ihr Umfang sind im Repository versioniert.

## Manuelle Korrekturen, die Sie eventuell benötigen {#manual-fixes-you-may-need}

Generierter Code ist beim ersten Versuch selten perfekt, besonders bei der Persistenz des Schedulers und beim Timeline-Verhalten. Das Repository erfasst jede manuelle Änderung, die beim ursprünglichen Build vorgenommen wurde, in <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/00-manual-edits.md">docs/00-manual-edits.md</a>. Betrachten Sie diese Datei sowohl als Liste bekannter Probleme als auch als Beispiel dafür, wie Sie ein eigenes Build-Protokoll für Lovable führen, wenn die generierte Ausgabe vom gewünschten Muster abweicht.

Die bisher erfassten Korrekturen betreffen die Normalisierung von Scheduler-Datumswerten an der CRUD-Grenze, die Abstimmung der IDs bei Rückgängig und Wiederholen, die Synchronisierung des Timeline-Stores und die Persistenz wiederkehrender Ereignisse.

## Supabase-Einrichtung {#supabase-setup}

Der Ordner [`db/`](https://github.com/DHTMLX/react-scheduler-lovable-starter/tree/main/db) im Repository enthält das Schema und deterministische Seed-Daten als geordnete SQL-Dateien. Führen Sie sie in dieser Reihenfolge im Supabase-SQL-Editor aus und tragen Sie anschließend die Umgebungsvariablen für Vite und Server aus Ihren Projekteinstellungen ein.

Kopieren Sie für die lokale Entwicklung `.env.example` nach `.env` und setzen Sie:

- `VITE_APP_SUPABASE_URL`
- `VITE_APP_SUPABASE_PUBLISHABLE_KEY`
- `APP_SUPABASE_URL`
- `APP_SUPABASE_SERVICE_ROLE_KEY`

Der Browser-Client liest die Werte von `VITE_APP_*`. Der Server-Client verwendet den Service-Role-Schlüssel für serverseitige Erstell-, Aktualisierungs- und Löschvorgänge.

Das Schema unterstützt mehrere Standorte, standortbezogene Ressourcen, Demo-Benutzer und Scheduler-Ereignisse. Die Tabelle `events` speichert einfache Buchungen, Serienzeilen für Wiederholungen, geänderte Vorkommen und Markierungen für gelöschte Vorkommen in einer einzigen Tabelle.

## Vor dem Produktivbetrieb {#going-to-production}

Der Starter verwendet das öffentliche Testpaket `@dhtmlx/trial-react-scheduler`. Wenn der Prototyp für den Produktivbetrieb freigegeben ist, wechseln Sie gemäß dem offiziellen [Installationsleitfaden für DHTMLX React Scheduler](https://docs.dhtmlx.com/scheduler/integrations/react/installation/) zum kommerziellen React-Scheduler-Paket.

Die Berechtigungen im Starter dienen nur der Demonstration. Ersetzen Sie den Demo-Identitätsablauf durch eine echte Authentifizierung, bevor Sie die App Endnutzern zur Verfügung stellen.

## Weiterführende Themen {#what-to-read-next}

- [DHTMLX-MCP-Server](/integrations/ai-tools/mcp-server/): MCP mit Lovable verbinden, um genaue API-Referenzen zu erhalten
- [React Scheduler installieren](/integrations/react/installation/): Einrichtung der privaten Registry und Wechsel vom Testpaket zum kommerziellen Paket
- [Übersicht React Scheduler](/integrations/react/overview/): die zugrunde liegende Komponentenreferenz
