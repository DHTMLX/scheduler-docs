---
title: "테마 CSS 변수"
sidebar_label: "테마 CSS 변수"
---

# 테마 CSS 변수

이 페이지는 스킨을 사용자 정의할 때 유용한 주요 Scheduler 테마 CSS 변수를 나열합니다.
기본값은 `scheduler/sources/css/src/themes/variables.less`에 정의되어 있으며, 다른 테마 파일은 이 목록의 일부를 재정의합니다.
애플리케이션이나 사용자 정의 스킨에서 이러한 변수를 재정의하는 예는 [스킨 사용자 정의](guides/custom-skins.md)를 참조하세요.

:::tip
기본 타이포그래피, 색상, 컨테이너, 팝업, 테두리, 반경, 간격 및 이벤트 변수부터 시작하세요. "기본값" 또는 "다음에서 파생됨"으로 설명된 변수는 기본적으로 다른 CSS 변수를 상속합니다. Scheduler의 해당 부분이 테마의 나머지 부분과 의도적으로 달라야 할 때만 직접 재정의하세요.
:::

## 테마 식별자 {#theme-identity}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-theme` | Scheduler가 CSS 변수 기반 스킨을 감지하는 데 사용하는 활성 Scheduler 테마 이름을 저장합니다. |

## 타이포그래피 {#typography}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-font-family` | Scheduler 컨테이너와 상속된 UI 요소에 사용되는 기본 글꼴 패밀리를 설정합니다. |
| `--dhx-scheduler-font-size` | Scheduler 텍스트와 파생 타이포그래피 토큰에 사용되는 기본 글꼴 크기를 설정합니다. |
| `--dhx-scheduler-heading-font-size` | 현재 날짜 레이블과 팝업 제목 같은 강조 제목의 글꼴 크기를 설정합니다. 기본적으로 `--dhx-scheduler-font-size`에서 파생됩니다. |
| `--dhx-scheduler-heading-font-weight` | Scheduler 제목과 섹션 레이블의 글꼴 두께를 설정합니다. |
| `--dhx-scheduler-important-font-size` | 도구 모음 및 Quick Info 날짜 레이블 같은 강조 텍스트의 글꼴 크기를 설정합니다. 기본값은 `--dhx-scheduler-font-size`입니다. |
| `--dhx-scheduler-important-line-height` | 강조 텍스트 블록의 줄 높이를 설정합니다. |
| `--dhx-scheduler-important-font-weight` | 강조 텍스트와 탐색 레이블의 글꼴 두께를 설정합니다. |
| `--dhx-scheduler-regular-font-size` | 팝업, 툴팁 및 일반 콘텐츠의 일반 본문 텍스트 크기를 설정합니다. 기본값은 `--dhx-scheduler-font-size`입니다. |
| `--dhx-scheduler-regular-font-weight` | Scheduler 콘텐츠의 일반 본문 텍스트 두께를 설정합니다. |
| `--dhx-scheduler-regular-line-height` | 일반 본문 텍스트의 줄 높이를 설정합니다. |
| `--dhx-scheduler-caption-font-size` | 눈금, 월별 이벤트 및 이벤트 제목에 사용되는 작은 캡션 텍스트 크기를 설정합니다. 기본적으로 `--dhx-scheduler-font-size`에서 파생됩니다. |
| `--dhx-scheduler-caption-font-weight` | 눈금과 월별 이벤트에 사용되는 작은 캡션 텍스트 두께를 설정합니다. |
| `--dhx-scheduler-caption-line-height` | 작은 캡션 텍스트의 줄 높이를 설정합니다. |

## 기본 색상 {#base-colors}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-base-colors-primary` | 활성 컨트롤, 날짜 선택기 강조 표시 및 기본 작업 스타일의 주요 강조 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-primary-hover` | 기본 컨트롤과 날짜 선택기 호버 상태의 호버 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-primary-active` | 기본 컨트롤의 활성 또는 눌린 상태 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-primary-lighter` | 윤곽선 버튼의 호버 상태와 은은한 강조 표시에 사용되는 밝은 강조 채우기 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-warning` | 경고 메시지에 사용되는 경고 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-error` | 삭제 버튼, 오류 메시지 및 관련 상태에 사용되는 위험 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-error-hover` | 위험 컨트롤의 호버 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-error-active` | 위험 컨트롤의 활성 또는 눌린 상태 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-error-lighter` | 위험 윤곽선 호버 상태에 사용되는 밝은 위험 채우기 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-error-text` | 오류 색상 배경을 가진 컨트롤의 텍스트 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-success` | 테마 팔레트에서 의미상의 성공 색상 토큰을 정의합니다. |
| `--dhx-scheduler-base-colors-white` | 컨트롤과 선택된 날짜 선택기 셀에 사용되는 흰색 토큰을 설정합니다. |
| `--dhx-scheduler-base-colors-select` | 현재 날짜, 선택된 행, 교차 그리드 행의 선택되거나 강조된 배경 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-hover-color` | 테마 팔레트에서 공유 호버 배경 토큰을 정의합니다. |
| `--dhx-scheduler-base-colors-border` | 그리드 선, 눈금 및 양식 컨트롤의 기본 테두리 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-icons` | 기본 아이콘 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-icons-hover` | 호버된 아이콘 버튼의 아이콘 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-icons-active` | 활성 아이콘 버튼의 아이콘 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-disabled` | 컨트롤과 차단된 시간 영역의 비활성 배경 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-readonly` | 라이트박스에서 읽기 전용 값의 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-icons`입니다. |
| `--dhx-scheduler-base-colors-text-light` | 탐색, 눈금 및 정렬 표시기에 사용되는 보조 텍스트 색상을 설정합니다. |
| `--dhx-scheduler-base-colors-text-base` | Scheduler 컨테이너와 파생 요소에 사용되는 주요 텍스트 색상 토큰을 설정합니다. |
| `--dhx-scheduler-base-colors-background` | Scheduler 컨테이너에 사용되는 주요 배경 색상 토큰을 설정합니다. |

## 컨테이너 및 팝업 표면 {#container-and-popup-surfaces}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-container-background` | Scheduler 컨테이너 배경을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-background`입니다. |
| `--dhx-scheduler-container-color` | Scheduler 컨테이너 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-text-base`입니다. |
| `--dhx-scheduler-popup-background` | 팝업, 툴팁, Quick Info, 날짜 선택기 및 라이트박스 파생 표면의 배경을 설정합니다. 기본값은 `--dhx-scheduler-container-background`입니다. |
| `--dhx-scheduler-popup-color` | 팝업, 툴팁, Quick Info, 날짜 선택기 및 라이트박스 파생 표면의 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-container-color`입니다. |
| `--dhx-scheduler-popup-border` | 팝업 스타일 표면의 테두리를 설정합니다. |
| `--dhx-scheduler-popup-border-radius` | 팝업 스타일 표면의 테두리 반경을 설정합니다. 기본값은 `--dhx-scheduler-border-radius`입니다. |

## 레이아웃, 테두리 및 그림자 {#layout-borders-and-shadows}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-base-module` | 이벤트 패딩과 크기 조정 핸들 같은 작은 치수에 사용되는 기본 크기 단위를 설정합니다. |
| `--dhx-scheduler-base-padding` | Scheduler 컨트롤, 눈금, 월별 셀 및 양식 전반에 사용되는 기본 간격 단위를 설정합니다. |
| `--dhx-scheduler-border-radius` | Scheduler 컨트롤, 이벤트, 탭 및 프레임이 있는 UI 요소에 사용되는 공통 테두리 반경을 설정합니다. 기본값은 `--dhx-scheduler-base-module`입니다. |
| `--dhx-scheduler-box-shadow-s` | Quick Info, 날짜 선택기 및 선택된 이벤트 메뉴에 사용되는 작은 그림자를 설정합니다. |
| `--dhx-scheduler-box-shadow-m` | 툴팁, 미니 캘린더, 전역 팁 및 정보 메시지에 사용되는 중간 그림자를 설정합니다. |
| `--dhx-scheduler-box-shadow-l` | 모달 상자에 사용되는 큰 그림자를 설정합니다. |
| `--dhx-scheduler-toolbar-height` | Scheduler 탐색 줄의 최소 높이를 설정합니다. |
| `--dhx-scheduler-navline-font-color` | 탐색 줄의 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-text-light`입니다. |
| `--dhx-scheduler-default-border` | 데이터 영역, 눈금 셀, 월별 셀 및 목록 행에 사용되는 기본 테두리를 설정합니다. 기본적으로 `--dhx-scheduler-base-colors-border`에서 파생됩니다. |
| `--dhx-scheduler-header-border` | 헤더 및 눈금 영역에 사용되는 테두리를 설정합니다. 기본값은 `--dhx-scheduler-default-border`입니다. |
| `--dhx-scheduler-halfhour-border` | 정시 행 사이의 내부 시간 슬롯에 대한 테두리 스타일을 설정합니다. 기본적으로 `--dhx-scheduler-base-colors-border`에서 파생됩니다. |

## 이벤트 {#events}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-event-text-primary` | 기본 이벤트 배경 위에 배치된 이벤트 텍스트의 기본 텍스트 색상 토큰을 설정합니다. |
| `--dhx-scheduler-event-blue` | 미리 정의된 파란색 이벤트 배경 그라데이션을 설정합니다. |
| `--dhx-scheduler-event-green` | 미리 정의된 초록색 이벤트 배경 그라데이션을 설정합니다. |
| `--dhx-scheduler-event-violet` | 미리 정의된 보라색 이벤트 배경 그라데이션을 설정합니다. |
| `--dhx-scheduler-event-yellow` | 미리 정의된 노란색 이벤트 배경 그라데이션을 설정합니다. |
| `--dhx-scheduler-event-background` | 일, 주, 타임라인, 아젠다, 연도 및 맵 뷰에서 렌더링되는 이벤트의 기본 배경을 설정합니다. 기본값은 `--dhx-scheduler-event-blue`입니다. |
| `--dhx-scheduler-event-border` | 렌더링된 이벤트 상자와 막대의 테두리를 설정합니다. |
| `--dhx-scheduler-event-color` | 렌더링된 이벤트 상자와 막대의 기본 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-event-text-primary`입니다. |
| `--dhx-scheduler-event-marker-color` | 압축된 캘린더 셀에서 사용되는 작은 이벤트 마커의 색상을 설정합니다. 기본값은 `--dhx-scheduler-event-background`입니다. |
| `--dhx-scheduler-event-title-font-size` | 이벤트 제목/헤더 줄의 글꼴 크기를 설정합니다. 기본값은 `--dhx-scheduler-caption-font-size`입니다. |
| `--dhx-scheduler-event-title-line-height` | 이벤트 제목/헤더 줄의 줄 높이를 설정합니다. 기본값은 `--dhx-scheduler-caption-line-height`입니다. |
| `--dhx-scheduler-event-text-font-size` | 이벤트 본문 텍스트의 글꼴 크기를 설정합니다. 기본값은 `--dhx-scheduler-regular-font-size`입니다. |
| `--dhx-scheduler-event-text-line-height` | 이벤트 본문 텍스트의 줄 높이를 설정합니다. 기본값은 `--dhx-scheduler-regular-line-height`입니다. |
| `--dhx-scheduler-event-text-font-weight` | 이벤트 본문 텍스트의 글꼴 두께를 설정합니다. 기본값은 `--dhx-scheduler-regular-font-weight`입니다. |
| `--dhx-scheduler-event-bar-font-size` | 이벤트 막대와 작은 이벤트에 사용되는 압축 글꼴 크기를 설정합니다. 기본값은 `--dhx-scheduler-caption-font-size`입니다. |
| `--dhx-scheduler-event-bar-line-height` | 이벤트 막대와 작은 이벤트에 사용되는 압축 줄 높이를 설정합니다. 기본값은 `--dhx-scheduler-caption-line-height`입니다. |
| `--dhx-scheduler-event-menu-background` | 선택된 이벤트 작업 메뉴의 배경을 설정합니다. 기본값은 `--dhx-scheduler-popup-background`입니다. |
| `--dhx-scheduler-event-menu-color` | 선택된 이벤트 작업 메뉴의 텍스트 및 아이콘 색상을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-primary`입니다. |

:::note
이벤트별 `color` 및 `textColor` 값은 인라인 CSS 변수를 통해 `--dhx-scheduler-event-background` 및 `--dhx-scheduler-event-color` 값을 재정의합니다.
:::

## 라이트박스 및 양식 컨트롤 {#lightbox-and-form-controls}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-control-height` | 버튼, 입력 및 선택 컨트롤의 기본 높이를 설정합니다. |
| `--dhx-scheduler-checkbox-height` | 라이트박스의 체크박스 스타일 입력 높이를 설정합니다. |
| `--dhx-scheduler-lightbox_font-family` | 라이트박스 내부에서 사용되는 글꼴 패밀리를 설정합니다. 기본값은 `--dhx-scheduler-font-family`입니다. |
| `--dhx-scheduler-lightbox-font-size` | 라이트박스 내부에서 사용되는 기본 글꼴 크기를 설정합니다. 기본값은 `--dhx-scheduler-important-font-size`입니다. |
| `--dhx-scheduler-lightbox-font-weight` | 라이트박스 내부에서 사용되는 기본 글꼴 두께를 설정합니다. 기본값은 `--dhx-scheduler-important-font-weight`입니다. |
| `--dhx-scheduler-lightbox-background` | 라이트박스 배경 색상을 설정합니다. 기본값은 `--dhx-scheduler-popup-background`입니다. |
| `--dhx-scheduler-lightbox-border` | 라이트박스 바깥쪽 테두리를 설정합니다. 기본값은 `--dhx-scheduler-popup-border`입니다. |
| `--dhx-scheduler-lightbox-control-border` | 라이트박스 입력, 선택 및 텍스트 영역의 테두리를 설정합니다. 기본값은 `--dhx-scheduler-default-border`입니다. |
| `--dhx-scheduler-lightbox-color` | 라이트박스 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-popup-color`입니다. |
| `--dhx-scheduler-lightbox-title-background` | 라이트박스 제목 표시줄 배경을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-select`입니다. |
| `--dhx-scheduler-lightbox-title-color` | 라이트박스 제목 표시줄 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-lightbox-color`입니다. |
| `--dhx-scheduler-lightbox-title-font-size` | 라이트박스 제목 글꼴 크기를 설정합니다. 기본값은 `--dhx-scheduler-heading-font-size`입니다. |
| `--dhx-scheduler-lightbox-max-width` | 라이트박스의 기본 최대 너비를 설정합니다. |
| `--dhx-scheduler-lightbox-wide-max-width` | 넓은 라이트박스 레이아웃의 최대 너비를 설정합니다. |
| `--dhx-scheduler-lightbox-width` | 기본 및 넓은 라이트박스 레이아웃에서 사용되는 활성 라이트박스 너비 토큰을 설정합니다. 기본값은 `--dhx-scheduler-lightbox-max-width`입니다. |

## 눈금 및 캘린더 뷰 {#scales-and-calendar-views}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-scale-color` | 일, 주, 월 및 타임라인 눈금 레이블의 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-container-color`입니다. |
| `--dhx-scheduler-timescale-background` | 시간 눈금 홀더와 월별 셀의 배경을 설정합니다. 기본값은 `--dhx-scheduler-container-background`입니다. |
| `--dhx-scheduler-timescale-today-background` | 시간 눈금, 월별 셀 및 날짜 선택기 셀에서 현재 날짜에 사용되는 배경을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-select`입니다. |
| `--dhx-scheduler-hours-font-size` | 일 및 주 뷰의 시간 레이블 글꼴 크기를 설정합니다. 기본값은 `--dhx-scheduler-caption-font-size`입니다. |
| `--dhx-scheduler-hours-font-weight` | 일 및 주 뷰의 시간 레이블 글꼴 두께를 설정합니다. 기본값은 `--dhx-scheduler-caption-font-weight`입니다. |
| `--dhx-scheduler-inactive-month-color` | 활성 월 밖의 날짜 색상을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-icons`입니다. |
| `--dhx-scheduler-month-header-color` | 월별 셀 헤더의 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-container-color`입니다. |
| `--dhx-scheduler-month-day-header-padding` | 월별 셀의 요일 헤더 패딩을 설정합니다. 기본적으로 `--dhx-scheduler-base-padding`에서 파생됩니다. |
| `--dhx-scheduler-month-event-marker-size` | 월, Quick Info 및 날짜 선택기 UI에서 작은 이벤트 마커의 크기를 설정합니다. 기본적으로 `--dhx-scheduler-base-module`에서 파생됩니다. |
| `--dhx-scheduler-list-line-height` | 레거시 아젠다 및 그리드 행의 행 높이와 줄 높이를 설정합니다. |

## 타임라인, 그리드 및 아젠다 {#timeline-grid-and-agenda}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-agenda-date-column-width` | 레거시 아젠다 뷰의 날짜 열 너비를 설정합니다. |
| `--dhx-scheduler-agenda-date-width` | 최신 아젠다 뷰의 날짜 헤더 열 너비를 설정합니다. |
| `--dhx-scheduler-agenda-event-date-width` | 최신 아젠다 뷰에서 이벤트 시간 열의 최소 너비를 설정합니다. |
| `--dhx-scheduler-grid-event-background` | 그리드 뷰 이벤트 행의 배경을 설정합니다. |
| `--dhx-scheduler-grid-event-text` | 그리드 뷰 이벤트 행의 텍스트 색상을 설정합니다. |
| `--dhx-scheduler-timeline-folder-background` | 타임라인 및 트리 타임라인 뷰에서 폴더 행과 폴더 셀의 배경을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-disabled`입니다. |
| `--dhx-scheduler-timeline-folder-color` | 타임라인 폴더 레이블의 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-primary`입니다. |
| `--dhx-scheduler-treetimeline-level-padding` | 트리 타임라인 레이블에서 중첩된 각 수준의 들여쓰기 단위를 설정합니다. |
| `--dhx-scheduler-week-agenda-scale-height` | 주간 아젠다 뷰의 요일 헤더 높이를 설정합니다. |
| `--dhx-scheduler-week-agenda-scale-font-size` | 주간 아젠다 뷰의 요일 헤더 글꼴 크기를 설정합니다. 기본값은 `--dhx-scheduler-important-font-size`입니다. |
| `--dhx-scheduler-week-agenda-scale-font-weight` | 주간 아젠다 뷰의 요일 헤더 글꼴 두께를 설정합니다. 기본값은 `--dhx-scheduler-heading-font-weight`입니다. |

## 마커 및 차단된 시간 {#markers-and-blocked-time}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-blocked-time-background` | 차단되거나 표시된 시간 구간의 배경을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-disabled`입니다. |
| `--dhx-scheduler-today-marker-color` | 현재 시간 마커 선의 색상을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-error`입니다. |

## 모달 상자 및 메시지 {#modal-boxes-and-messages}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-info-background` | Scheduler 정보 메시지의 배경을 설정합니다. 기본값은 `--dhx-scheduler-popup-background`입니다. |
| `--dhx-scheduler-info-color` | Scheduler 정보 메시지의 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-popup-color`입니다. |
| `--dhx-scheduler-info-border` | Scheduler 정보 메시지의 테두리를 설정합니다. 기본값은 `--dhx-scheduler-popup-border`입니다. |
| `--dhx-scheduler-info-shadow` | Scheduler 정보 메시지의 그림자를 설정합니다. 기본값은 `--dhx-scheduler-box-shadow-m`입니다. |
| `--dhx-scheduler-modal-background` | Scheduler 모달 상자의 배경을 설정합니다. 기본값은 `--dhx-scheduler-popup-background`입니다. |
| `--dhx-scheduler-modal-border` | Scheduler 모달 상자의 테두리를 설정합니다. 기본값은 `--dhx-scheduler-popup-border`입니다. |
| `--dhx-scheduler-modal-padding` | Scheduler 모달 콘텐츠와 컨트롤의 내부 패딩을 설정합니다. |
| `--dhx-scheduler-modal-width` | Scheduler 모달 상자의 너비를 설정합니다. |
| `--dhx-scheduler-modal-border-radius` | Scheduler 모달 상자의 테두리 반경을 설정합니다. 기본값은 `--dhx-scheduler-popup-border-radius`입니다. |
| `--dhx-scheduler-undo-delete-background` | 실행 취소 삭제 정보 메시지의 배경을 설정합니다. 기본값은 `--dhx-scheduler-base-colors-text-base`입니다. |
| `--dhx-scheduler-undo-delete-color` | 실행 취소 삭제 정보 메시지의 텍스트 색상을 설정합니다. 기본값은 `--dhx-scheduler-event-color`입니다. |

## Scheduler 지오메트리 브리지 {#scheduler-geometry-bridge}

| 변수 | 설명 |
| --- | --- |
| `--dhx-scheduler-xy-scale_width` | `scheduler.xy.scale_width`에 대한 CSS 기반 값을 설정합니다. |
| `--dhx-scheduler-xy-bar_height` | `scheduler.xy.bar_height`에 대한 CSS 기반 값을 설정합니다. |
| `--dhx-scheduler-xy-month_head_height` | `scheduler.xy.month_head_height`에 대한 CSS 기반 값을 설정합니다. |
| `--dhx-scheduler-xy-scale_height` | `scheduler.xy.scale_height`에 대한 CSS 기반 값을 설정합니다. |
| `--dhx-scheduler-xy-scroll_width` | `scheduler.xy.scroll_width`에 대한 CSS 기반 값을 설정합니다. |
| `--dhx-scheduler-config-form_wide` | 테마가 CSS를 통해 넓은 라이트박스 양식 설정을 활성화할 수 있도록 합니다. |

:::note
Scheduler는 계산된 스타일에서 지오메트리 브리지 변수를 읽고, 그 숫자 값을 해당 `scheduler.xy` 설정에 적용합니다.
:::
