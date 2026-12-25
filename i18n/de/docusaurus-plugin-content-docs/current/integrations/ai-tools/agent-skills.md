---
sidebar_label: Agent Skills
title: Agent Skills
description: "Agent Skills für KI-Assistenten zur Arbeit mit DHTMLX Scheduler installieren"
---

# Agent Skills

KI-Coding-Assistenten wie Claude Code oder Codex können Code für DHTMLX Scheduler generieren, machen bei spezialisierten APIs jedoch oft Fehler: falsche Prop-Namen, fehlende CSS-Importe, falsche Callback-Signaturen oder die Vermischung inkompatibler Datenmuster. Agent Skills beheben dieses Problem, indem sie dem Assistenten die korrekten Muster und bekannten Fallstricke vermitteln, bevor er Code schreibt.

**GitHub:** [DHTMLX/skills](https://github.com/DHTMLX/skills)

## Verfügbare Skills {#available-skills}

### DHTMLX JS Scheduler {#dhtmlx-js-scheduler}

Behandelt die Integration des Core-JavaScript-Schedulers in einfache JavaScript- und TypeScript-Anwendungen. Der Skill erkennt alle Bereitstellungskanäle – das kostenlose `dhtmlx-scheduler`-Paket (die Standard-Edition unter GPL), das `@dhx/trial-scheduler`-Evaluierungspaket, das kommerzielle `@dhx/scheduler`-Paket sowie die Einbindung über `<script>` oder CDN – und passt Anleitungen zu Einrichtung, Daten und Theming an jeden davon an. Vor dem Scaffolding bei einer Standard-Installation kennzeichnet er PRO-exklusive Funktionen.

Lesen Sie die Regeln im [GitHub-Repository](https://github.com/DHTMLX/skills/tree/main/dhtmlx-js-scheduler) durch.

### DHTMLX React Scheduler {#dhtmlx-react-scheduler}

Behandelt die Integration von `@dhtmlx/trial-react-scheduler` und `@dhx/react-scheduler` in React-Anwendungen. Der Skill hilft dem Assistenten, Scheduler zu einem Projekt hinzuzufügen und korrekt einzurichten, CRUD-Operationen anzubinden und das Theming so zu gestalten, dass Scheduler das eigene Theme der App übernimmt und nicht aus dem Takt gerät. Außerdem enthält er bekannte Fallstricke aus realen Projekten und weist den Assistenten an, unbekannte APIs über den [DHTMLX-MCP-Server](integrations/ai-tools/mcp-server.md) zu prüfen, statt sie zu erraten.

Die Skill-Dateien sind lesbares Markdown. Im [GitHub-Repository](https://github.com/DHTMLX/skills/tree/main/dhtmlx-react-scheduler) können Sie genau prüfen, welchen Regeln Ihr Assistent folgt.

## Installation {#installing}

```bash
npx skills add DHTMLX/skills --skill dhtmlx-js-scheduler
npx skills add DHTMLX/skills --skill dhtmlx-react-scheduler
```

### Manuelle Installation {#manual-installation}

Klonen Sie das Repository [DHTMLX/skills](https://github.com/DHTMLX/skills) oder laden Sie es herunter und kopieren Sie den passenden Skill-Ordner (`dhtmlx-js-scheduler` oder `dhtmlx-react-scheduler`) in das Skills-Verzeichnis Ihres Projekts (z. B. `.claude/skills/` für Claude Code, `.cursor/skills/` für Cursor).

## Skills mit MCP verwenden {#using-skills-with-mcp}

Skills und der MCP-Server ergänzen sich. MCP gibt Ihrem Assistenten Zugriff auf aktuelle API-Dokumentation: Methodensignaturen, Eigenschaftswerte, Konfigurationsoptionen. Skills vermitteln ihm die Integrationsmuster, die häufige Fehler verhindern. Für beste Ergebnisse verwenden Sie beides. Die Einrichtungsanleitung finden Sie unter [DHTMLX-MCP-Server](integrations/ai-tools/mcp-server.md).
