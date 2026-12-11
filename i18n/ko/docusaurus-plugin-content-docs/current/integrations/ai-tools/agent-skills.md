---
sidebar_label: 에이전트 스킬
title: 에이전트 스킬
description: "DHTMLX Scheduler로 작업하는 AI 어시스턴트를 위한 에이전트 스킬 설치"
---

# 에이전트 스킬

Claude Code나 Codex 같은 AI 코딩 어시스턴트는 DHTMLX Scheduler 코드를 생성할 수 있지만, 전용 API에서 자주 실수합니다. 예를 들어 잘못된 prop 이름, 누락된 CSS 가져오기, 잘못된 콜백 시그니처, 호환되지 않는 데이터 패턴을 섞어 사용하는 경우가 있습니다. 에이전트 스킬은 코드를 작성하기 전에 어시스턴트에게 올바른 패턴과 알려진 함정을 알려 주어 이 문제를 해결합니다.

**GitHub:** [DHTMLX/skills](https://github.com/DHTMLX/skills)

## 사용 가능한 스킬 {#available-skills}

### DHTMLX JS Scheduler {#dhtmlx-js-scheduler}

핵심 JavaScript Scheduler를 일반 JavaScript 및 TypeScript 애플리케이션에 통합하는 방법을 다룹니다. 이 스킬은 모든 배포 채널을 인식합니다. 무료 `dhtmlx-scheduler` 패키지(GPL에 따른 Standard 에디션), `@dhx/trial-scheduler` 평가 패키지, 상용 `@dhx/scheduler` 패키지, 그리고 `<script>` 및 CDN 로딩이 모두 포함되며, 각 채널에 맞게 설정, 데이터 및 테마 지정 안내를 조정하고, Standard 설치에서 스캐폴딩하기 전에 PRO 전용 기능을 표시합니다.

[GitHub 저장소](https://github.com/DHTMLX/skills/tree/main/dhtmlx-js-scheduler)에서 규칙을 검토하세요.

### DHTMLX React Scheduler {#dhtmlx-react-scheduler}

`@dhtmlx/trial-react-scheduler`와 `@dhx/react-scheduler`를 React 애플리케이션에 통합하는 방법을 다룹니다. 이 스킬은 어시스턴트가 프로젝트에 Scheduler를 추가하고 올바르게 설정하며, CRUD 작업을 연결하고, Scheduler가 앱 자체 테마를 재사용하여 동기화가 어긋나지 않도록 테마를 처리하도록 돕습니다. 또한 실제 프로젝트에서 추출한 알려진 함정을 포함하며, 추측하는 대신 익숙하지 않은 API를 [DHTMLX MCP 서버](integrations/ai-tools/mcp-server.md)를 통해 검증하도록 어시스턴트를 안내합니다.

스킬 파일은 읽기 쉬운 Markdown입니다. [GitHub 저장소](https://github.com/DHTMLX/skills/tree/main/dhtmlx-react-scheduler)에서 어시스턴트가 따를 규칙을 정확히 검토할 수 있습니다.

## 설치 {#installing}

```bash
npx skills add DHTMLX/skills --skill dhtmlx-js-scheduler
npx skills add DHTMLX/skills --skill dhtmlx-react-scheduler
```

### 수동 설치 {#manual-installation}

[DHTMLX/skills](https://github.com/DHTMLX/skills) 저장소를 복제하거나 다운로드한 다음, 관련 스킬 폴더(`dhtmlx-js-scheduler` 또는 `dhtmlx-react-scheduler`)를 프로젝트의 스킬 디렉터리에 복사하세요. 예를 들어 Claude Code는 `.claude/skills/`, Cursor는 `.cursor/skills/`입니다.

## MCP와 함께 스킬 사용 {#using-skills-with-mcp}

스킬과 MCP 서버는 서로 보완적입니다. MCP는 어시스턴트에게 메서드 시그니처, 속성 값, 구성 옵션 등 실시간 API 문서에 대한 접근 권한을 제공합니다. 스킬은 흔한 실수를 막는 통합 패턴을 가르칩니다. 최상의 결과를 얻으려면 둘 다 사용하세요. 설정 방법은 [DHTMLX MCP 서버](integrations/ai-tools/mcp-server.md)를 참조하세요.
