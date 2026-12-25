---
sidebar_label: Agent Skills
title: Agent Skills
description: "为使用 DHTMLX Scheduler 的 AI 助手安装 Agent Skills"
---

# Agent Skills

Claude Code 或 Codex 等 AI 编程助手可以生成 DHTMLX Scheduler 代码，但它们在处理专用 API 时经常出错：属性名称错误、缺少 CSS 导入、回调签名不正确，或混用不兼容的数据模式。Agent Skills 通过在助手编写代码之前教给它正确的模式和已知陷阱来解决这些问题。

**GitHub:** [DHTMLX/skills](https://github.com/DHTMLX/skills)

## 可用的 Skills {#available-skills}

### DHTMLX JS Scheduler {#dhtmlx-js-scheduler}

涵盖将核心 JavaScript Scheduler 集成到原生 JavaScript 和 TypeScript 应用中。该 Skill 能识别所有交付渠道——免费的 `dhtmlx-scheduler` 包（GPL 许可下的 Standard 版）、`@dhx/trial-scheduler` 评估包、商业版 `@dhx/scheduler` 包，以及 `<script>` / CDN 加载——并针对每种渠道调整设置、数据和主题指导，在 Standard 版安装上搭建脚手架之前标明仅限 PRO 的功能。

请查看 [GitHub 仓库](https://github.com/DHTMLX/skills/tree/main/dhtmlx-js-scheduler)中的规则。

### DHTMLX React Scheduler {#dhtmlx-react-scheduler}

涵盖将 `@dhtmlx/trial-react-scheduler` 和 `@dhx/react-scheduler` 集成到 React 应用中。该 Skill 帮助助手将 Scheduler 添加到项目并正确设置、连接 CRUD 操作，并处理主题，使 Scheduler 复用应用自身的主题，而不会与之脱节。它还包含从真实项目中提取的已知陷阱，并指示助手通过 [DHTMLX MCP 服务器](integrations/ai-tools/mcp-server.md) 验证不熟悉的 API，而不是凭猜测行事。

Skill 文件是可读的 Markdown——你可以在 [GitHub 仓库](https://github.com/DHTMLX/skills/tree/main/dhtmlx-react-scheduler)中查看助手将遵循的全部规则。

## 安装 {#installing}

```bash
npx skills add DHTMLX/skills --skill dhtmlx-js-scheduler
npx skills add DHTMLX/skills --skill dhtmlx-react-scheduler
```

### 手动安装 {#manual-installation}

克隆或下载 [DHTMLX/skills](https://github.com/DHTMLX/skills) 仓库，并将相关的 Skill 文件夹（`dhtmlx-js-scheduler` 或 `dhtmlx-react-scheduler`）复制到项目的 skills 目录中（例如，Claude Code 使用 `.claude/skills/`，Cursor 使用 `.cursor/skills/`）。

## 与 MCP 一起使用 Skills {#using-skills-with-mcp}

Skills 与 MCP 服务器相互补充。MCP 让助手能够访问实时 API 文档——方法签名、属性值、配置选项。Skills 则教它避免常见错误的集成模式。为获得最佳效果，请同时使用两者。安装说明请参阅 [DHTMLX MCP 服务器](integrations/ai-tools/mcp-server.md)。
