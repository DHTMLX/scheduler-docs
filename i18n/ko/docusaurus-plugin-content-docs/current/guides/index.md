---
title: "가이드"
sidebar_label: "가이드"
---

# 가이드

가이드 정보는 문서의 주요 부분을 차지하며 dhtmlxScheduler를 실제로 사용하는 데 도움을 줍니다.
이 장은 간단한 작업과 복잡한 작업을 모두 수행하는 데 도움이 되는 작업 중심 매뉴얼로 구성되어 있습니다.
아티클은 핵심 절차와 문제 해결 활동에 중점을 둡니다.

dhtmlxScheduler 라이브러리의 Standard 버전과 PRO 버전에서 사용할 수 있는 [기능](guides/editions-comparison.md)을 확인하세요.

<div className="guidesList">

## 페이지에 Scheduler 만들기 {#creating-scheduler-on-a-page}

Scheduler를 설치하고 초기화하는 방법을 보여 주며, 사용 가능한 확장 기능 목록을 제공합니다.

- ### [Scheduler 초기화](guides/initialization.md)
- ### [Scheduler 설치 방법](guides/installation.md)
- ### [확장 기능 전체 목록](guides/extensions-list.md)

## 프레임워크로 시작하기 (프런트엔드) {#getting-started-with-frameworks-front-end}

프런트엔드에서 표준 Scheduler를 구축하고 구성하는 방법을 설명합니다.

- ### [일반 JS/HTML의 Scheduler](guides/initialization.md)
- ### [Angular를 사용한 Scheduler](integrations/angular/js-scheduler-angular.md)
- ### [React를 사용한 Scheduler](integrations/react/js-scheduler-react.md)
- ### [Vue.js를 사용한 Scheduler](integrations/vue/js-scheduler-vue.md)
- ### [Svelte를 사용한 Scheduler](integrations/svelte/howtostart-svelte.md)

## 서버 측 시작하기 {#getting-started-on-server-side}

다양한 서버 측 플랫폼에서 표준 Scheduler를 구축하고 실행하는 방법을 보여 줍니다.

- ### [ASP.NET Core를 사용한 Scheduler](integrations/dotnet/howtostart-dotnet-core.md)
- ### [Node.js를 사용한 Scheduler](integrations/node/howtostart-nodejs.md)
- ### [ASP.NET MVC를 사용한 Scheduler](integrations/dotnet/howtostart-dotnet.md)
- ### [PHP를 사용한 Scheduler](integrations/php/howtostart-plain-php.md)
- ### [Laravel을 사용한 Scheduler](integrations/php/howtostart-php-laravel.md)
- ### [Slim을 사용한 Scheduler](integrations/php/howtostart-php-slim4.md)
- ### [Salesforce LWC를 사용한 Scheduler](integrations/salesforce/howtostart-salesforce.md)
- ### [Ruby on Rails를 사용한 Scheduler](integrations/other/howtostart-ruby.md)

## 프레임워크 버전 {#framework-versions}

Scheduler를 최신 프런트엔드 프레임워크에 통합하는 방법을 알아보세요.

- ### [React Scheduler 개요](integrations/react/overview.md)

## Scheduler 구성 {#configuring-scheduler}

Scheduler를 구성하고, 여러 Scheduler를 만들고, UI를 현지화하며, 접근성을 활성화하는 방법을 보여 줍니다.

- ### [모바일 반응형 Scheduler](guides/touch-support.md)
- ### [공통 구성](guides/configuration.md)
- ### [Scheduler 마크업](guides/scheduler-markup.md)
- ### [RTL 모드](guides/rtl-mode.md)
- ### [현지화](guides/localization.md)
- ### [페이지에 여러 Scheduler 배치](guides/multiple-per-page.md)
- ### [접근성](guides/accessibility.md)

## 데이터 로드 및 저장 {#loading-and-storing-data}

Scheduler에 데이터를 로드하는 방법과 백엔드와 통합하는 방법을 다룹니다.

- ### [데이터 로드](guides/loading-data.md)
- ### [서버 측 통합](guides/server-integration.md)

## 뷰 구성 {#configuring-views}

Scheduler 뷰와 타임라인을 구성하는 방법을 보여 줍니다.

- ### [뷰 개요](/views/)
- ### [사용자 정의 스케일](guides/custom-scales.md)
- ### [사용자 정의 뷰](guides/custom-views.md)
- ### [날짜 차단 및 표시](guides/limits.md)

## 라이트박스(편집 양식) 구성 {#configuring-lightbox-edit-form}

라이트박스와 편집기 사용에 중점을 둡니다.

- ### [라이트박스 편집기](guides/lightbox-editors.md)
- ### [사용자 정의 편집기](guides/custom-lightbox-editor.md)
- ### [라이트박스 조작](guides/lightbox-editors-manipulations.md)
- ### [완전 사용자 정의 라이트박스](guides/custom-details-form.md)
- ### [버튼 변경](guides/changing-lightbox-buttons.md)

## 이벤트 관리 {#managing-events}

이벤트 객체에 대한 작업을 다룹니다.

- ### [이벤트 객체 작업](guides/event-object-operations.md)
- ### [이벤트 추가 및 삭제](guides/adding-events.md)
- ### [이벤트 필터링](guides/filtering.md)
- ### [드래그 앤 드롭 작업](guides/drag-between.md)
- ### [반복 이벤트](guides/recurring-events.md)
- ### [읽기 전용 모드](guides/readonly.md)
- ### [유효성 검사](guides/validation.md)
- ### [충돌 방지](guides/collisions.md)

## 이벤트 사용자 정의 {#customizing-events}

이벤트의 모양과 동작을 사용자 정의하는 방법을 설명합니다.

- ### [이벤트 박스](guides/custom-events-display.md)
- ### [이벤트 색상](guides/custom-events-color.md)
- ### [이벤트 콘텐츠](guides/custom-events-content.md)
- ### [툴팁](guides/tooltips.md)
- ### [편집 및 선택 막대](guides/customizing-edit-select-bars.md)
- ### [크기 조정](guides/sizing.md)

## 데이터 내보내기 및 가져오기 {#exporting-and-importing-data}

데이터 가져오기와 내보내기를 위한 형식과 기법을 다룹니다.

- ### [Google 캘린더 통합](integrations/google-calendar/google-calendar-sync.md)
- ### [PDF로 내보내기](export/pdf.md)
- ### [PNG로 내보내기](export/png.md)
- ### [Excel 및 iCal로 내보내기](export/excel.md)
- ### [직렬화 형식](export/serialization.md)

## 모양 및 스타일 {#appearance-and-styling}

Scheduler GUI 스타일링 옵션을 소개합니다.

- ### [스킨](guides/skins.md)
- ### [템플릿](guides/templates.md)
- ### [사용자 정의 스킨](guides/custom-skins.md)

## 날짜 작업 {#working-with-dates}

날짜 형식과 날짜 작업을 설명합니다.

- ### [날짜 형식 사양](guides/settings-format.md)
- ### [날짜 작업](guides/date-formats.md)


## 특수 확장 기능 및 에디션 {#special-extensions-and-editions}

선택적 확장 기능을 안내합니다.

- ### [미니 캘린더](guides/minicalendar.md)
- ### [팝업 메시지 및 모달 상자](guides/popups-and-modals.md)
- ### [다중 사용자 실시간 업데이트](guides/multiuser-live-updates.md)
- ### [다중 사용자](guides/multiple-users.md)

## 사용자 인터페이스 가이드 {#user-interface-guide}

최종 사용자의 관점에서 Scheduler 인터페이스를 설명합니다.

- ### [Scheduler 사용자 인터페이스](guides/user-interface.md)

</div> 

