---
title: "React Scheduler Lovable 스타터 따라 하기"
sidebar_label: "Lovable 스타터 따라 하기"
description: "고정된 프롬프트 순서와 Supabase 백엔드를 사용해 Lovable에서 DHTMLX React Scheduler 리소스 예약 데모를 재현하기"
---

# React Scheduler Lovable 스타터 따라 하기

이 가이드는 Supabase 백엔드를 갖춘 리소스 예약 앱인 [React Scheduler Lovable 스타터](https://github.com/DHTMLX/react-scheduler-lovable-starter)를 자신의 Lovable 워크스페이스에서 재현하는 방법을 설명합니다. 게시된 저장소와 그 [`docs/`](https://github.com/DHTMLX/react-scheduler-lovable-starter/tree/main/docs) 폴더가 기준 자료이며, 이 페이지는 각 구성 요소가 어떻게 연결되는지 설명하는 시작점입니다.

## 완성 후 얻을 수 있는 것 {#what-you-get-at-the-end}

다음 기능을 갖춘 작동하는 앱입니다:

- 라우팅된 셸(Dashboard, Calendar, Resources, Reports, Settings)
- 예약을 위한 Scheduler Timeline 워크스페이스
- Supabase에서 불러온 위치별 리소스 및 예약
- 영구적인 예약 CRUD
- 시리즈 행, 예외 행, 삭제된 발생 묘비(tombstone)를 포함한 반복 예약 지원
- 상태, 리소스, 유형 필터
- 생성, 수정, 삭제 작업에 대한 실행 취소/다시 실행
- 리소스별 영업시간 강조 표시
- 같은 리소스의 겹치는 예약에 대한 충돌 차단
- 근무 시간 외 경고
- 데모 전용 역할 모델(viewer / scheduler / admin)
- Supabase 스키마, 데모 정책, 시드 데이터

이 스타터는 Lovable 스택을 대상으로 합니다. React 19 + TypeScript + Vite + TanStack Start + TanStack Router + Tailwind + shadcn/ui를 기반으로 하고, 그 위에 TanStack Query, Zustand, Supabase, DHTMLX React Scheduler가 추가되어 있습니다.

## 사전 준비 사항 {#prerequisites}

- Lovable 계정
- Supabase 프로젝트(무료 등급으로 충분합니다)
- 선택 사항: 결과물을 로컬에서 실행하려면 Node.js 19 이상과 npm

## 레시피를 사용하는 두 가지 방법 {#two-ways-to-use-the-recipe}

[`docs/`](https://github.com/DHTMLX/react-scheduler-lovable-starter/tree/main/docs) 폴더는 두 가지 대상을 위해 제공됩니다:

1. **처음부터 빌드 재현.** Lovable에 프롬프트를 순서대로 보내세요. 동일한 앱 셸, Scheduler Timeline 구성, Supabase 스키마, 예약 워크플로를 얻게 됩니다. 패턴을 배우고 싶다면 이 방법을 권장합니다.
2. **게시된 저장소를 시작 템플릿으로 사용.** GitHub 저장소를 복제하고 자신의 Supabase 프로젝트를 가리키도록 설정하면 Lovable 프롬프트를 모두 건너뛸 수 있습니다. 실행 가능한 스타터만 필요하다면 이 방법이 더 빠릅니다.

## Lovable에서 빌드 재현하기 {#reproducing-the-build-in-lovable}

전체 프롬프트 순서는 <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/00-build-plan.md">docs/00-build-plan.md</a>에 있습니다. 대략적인 흐름은 다음과 같습니다:

1. <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/01-create-app-shell.md">01-create-app-shell.md</a> 프롬프트를 실행하여 라우트, 탐색, 자리 표시자 페이지, 프로젝트 아키텍처 파일을 생성하세요.
2. <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/00-knowledge.md">00-knowledge.md</a>의 내용을 Lovable 프로젝트의 Knowledge Base에 붙여 넣으세요. 이렇게 하면 React Scheduler 패키지 이름, CSS 가져오기, 명시적 컨테이너 높이, 날짜 처리 규칙, 반복 이벤트 규칙, Timeline 설정, Supabase 매핑 경계가 고정됩니다.
3. 03단계 전에 백엔드를 결정하세요. 이 스타터는 Supabase를 사용합니다. 백엔드가 없는 변형을 원하면 Supabase 단계를 건너뛰고 모의 데이터만 유지하면 됩니다.
4. `02`부터 `11`까지 나머지 프롬프트를 순서대로 실행하세요. 각 프롬프트는 하나의 기능 영역을 다룹니다. Scheduler 핵심, Supabase 읽기 경로, CRUD, 권한, 브라우저 검증, Scheduler UX, 충돌 검사, 최종 검증, 이벤트 스타일링, 보조 앱 페이지가 여기에 해당합니다.

일반적으로 프롬프트 기준 11단계로 작동하는 앱이 완성됩니다. 정확한 프롬프트와 범위는 저장소에 버전 관리되어 있습니다.

## 필요할 수 있는 수동 수정 {#manual-fixes-you-may-need}

생성된 코드는 처음부터 완벽한 경우가 드뭅니다. 특히 Scheduler 영속성과 Timeline 동작 부분에서 그렇습니다. 저장소는 원래 빌드 중에 적용된 모든 수동 편집을 <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/00-manual-edits.md">docs/00-manual-edits.md</a>에 기록합니다. 이 파일은 알려진 문제 목록이자, 생성된 결과가 원하는 패턴에서 벗어날 때 자신만의 Lovable 빌드 로그를 유지하는 방법의 예로 참고할 수 있습니다.

현재 기록된 수정 사항은 CRUD 경계에서의 Scheduler 날짜 정규화, 실행 취소/다시 실행 ID 조정, Timeline 저장소 동기화, 반복 이벤트 영속성을 다룹니다.

## Supabase 설정 {#supabase-setup}

저장소의 [`db/`](https://github.com/DHTMLX/react-scheduler-lovable-starter/tree/main/db) 폴더에는 스키마와 결정적 시드 데이터가 순서가 지정된 SQL 파일로 들어 있습니다. Supabase SQL 편집기에서 순서대로 적용한 다음, 프로젝트 설정에서 Vite 및 서버 환경 변수를 채우세요.

로컬 개발을 위해 `.env.example`를 `.env`로 복사하고 다음을 설정하세요:

- `VITE_APP_SUPABASE_URL`
- `VITE_APP_SUPABASE_PUBLISHABLE_KEY`
- `APP_SUPABASE_URL`
- `APP_SUPABASE_SERVICE_ROLE_KEY`

브라우저 클라이언트는 `VITE_APP_*` 값을 읽습니다. 서버 클라이언트는 서버 측 생성, 업데이트, 삭제 작업에 service role key를 사용합니다.

이 스키마는 여러 위치, 위치별 리소스, 데모 사용자, Scheduler 이벤트를 지원합니다. `events` 테이블은 일반 예약, 반복 시리즈 행, 수정된 발생, 삭제된 발생 묘비를 하나의 테이블에 저장합니다.

## 프로덕션으로 전환 {#going-to-production}

이 스타터는 공개 체험판 패키지 `@dhtmlx/trial-react-scheduler`를 사용합니다. 프로토타입이 프로덕션 승인을 받으면 공식 [DHTMLX React Scheduler 설치 가이드](https://docs.dhtmlx.com/scheduler/integrations/react/installation/)에 따라 상용 React Scheduler 패키지로 교체하세요.

이 스타터의 권한은 데모 전용입니다. 앱을 최종 사용자에게 공개하기 전에 데모 신원 확인 흐름을 실제 인증으로 교체하세요.

## 다음으로 읽을 내용 {#what-to-read-next}

- [DHTMLX MCP Server](/integrations/ai-tools/mcp-server/) - 정확한 API 참조를 위해 Lovable에 MCP 연결
- [React Scheduler 설치](/integrations/react/installation/) - 프라이빗 레지스트리 설정 및 체험판에서 상용 패키지로의 교체
- [React Scheduler 개요](/integrations/react/overview/) - 기반 컴포넌트 참조
