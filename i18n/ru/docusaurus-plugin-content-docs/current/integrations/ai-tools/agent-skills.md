---
sidebar_label: Agent Skills
title: Agent Skills
description: "Установка agent skills для AI-ассистентов, работающих с DHTMLX Scheduler"
---

# Agent Skills

AI-ассистенты для программирования, такие как Claude Code или Codex, могут генерировать код DHTMLX Scheduler, но часто ошибаются в специализированных API: неверные имена свойств, отсутствующие импорты CSS, неправильные сигнатуры callback-функций или смешение несовместимых шаблонов данных. Agent skills решают эту проблему: они обучают ассистента правильным шаблонам и известным ловушкам до того, как он начнёт писать код.

**GitHub:** [DHTMLX/skills](https://github.com/DHTMLX/skills)

## Доступные навыки {#available-skills}

### DHTMLX JS Scheduler {#dhtmlx-js-scheduler}

Охватывает интеграцию основного JavaScript-компонента Scheduler в приложения на чистом JavaScript и TypeScript. Навык распознаёт все способы поставки — бесплатный пакет `dhtmlx-scheduler` (издание Standard по лицензии GPL), пакет для оценки `@dhx/trial-scheduler`, коммерческий пакет `@dhx/scheduler` и загрузку через `<script>` / CDN — и адаптирует рекомендации по настройке, данным и темам к каждому из них, отмечая функции, доступные только в PRO, до создания каркаса на установке Standard.

Ознакомьтесь с правилами в [репозитории GitHub](https://github.com/DHTMLX/skills/tree/main/dhtmlx-js-scheduler).

### DHTMLX React Scheduler {#dhtmlx-react-scheduler}

Охватывает интеграцию `@dhtmlx/trial-react-scheduler` и `@dhx/react-scheduler` в приложения на React. Навык помогает ассистенту добавить Scheduler в проект, правильно его настроить, подключить операции CRUD и оформить тему так, чтобы Scheduler использовал собственную тему приложения и не расходился с ней. Он также включает известные ловушки, собранные на реальных проектах, и направляет ассистента проверять незнакомые API через [сервер DHTMLX MCP](integrations/ai-tools/mcp-server.md), а не угадывать их.

Файлы навыков представляют собой читаемый Markdown: вы можете просмотреть в [репозитории GitHub](https://github.com/DHTMLX/skills/tree/main/dhtmlx-react-scheduler) точные правила, которым будет следовать ваш ассистент.

## Установка {#installing}

```bash
npx skills add DHTMLX/skills --skill dhtmlx-js-scheduler
npx skills add DHTMLX/skills --skill dhtmlx-react-scheduler
```

### Ручная установка {#manual-installation}

Клонируйте или скачайте репозиторий [DHTMLX/skills](https://github.com/DHTMLX/skills) и скопируйте нужную папку навыка (`dhtmlx-js-scheduler` или `dhtmlx-react-scheduler`) в каталог skills вашего проекта (например, `.claude/skills/` для Claude Code или `.cursor/skills/` для Cursor).

## Использование навыков вместе с MCP {#using-skills-with-mcp}

Навыки и сервер MCP дополняют друг друга. MCP даёт вашему ассистенту доступ к актуальной документации API: сигнатурам методов, значениям свойств, параметрам конфигурации. Навыки обучают его шаблонам интеграции, которые предотвращают типичные ошибки. Для лучшего результата используйте оба варианта. Инструкции по настройке см. в разделе [DHTMLX MCP Server](integrations/ai-tools/mcp-server.md).
