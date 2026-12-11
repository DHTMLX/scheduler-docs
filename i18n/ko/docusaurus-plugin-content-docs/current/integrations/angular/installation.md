---
title: Angular Scheduler 설치
sidebar_label: 설치
description: "npm 또는 yarn으로 Angular Scheduler 평가판 또는 정식판을 설치하는 방법."
---

# Angular Scheduler 설치

Angular Scheduler는 두 가지 배포판으로 제공됩니다:

1. **평가판**은 npm에서 공개적으로 제공되며, 체험판 워터마크가 포함됩니다. 선택적으로 기술 지원에 접근할 수 있는 무료 평가 기간과 함께 사용할 수 있습니다.
2. **정식(상용) 버전**은 비공개 DHTMLX npm 저장소에서 제공되며 프로덕션 사용을 위한 것입니다.

두 패키지 모두 동일한 래퍼 API를 포함합니다.

## 평가 패키지 설치하기(공개 npm) {#install-the-evaluation-package-public-npm}

평가판 빌드는 npm에서 [@dhtmlx/trial-angular-scheduler](https://www.npmjs.com/package/@dhtmlx/trial-angular-scheduler)로 제공됩니다:

~~~bash
npm install @dhtmlx/trial-angular-scheduler
~~~

또는 Yarn 사용:

~~~bash
yarn add @dhtmlx/trial-angular-scheduler
~~~

이 빌드는 완전히 작동하지만, 라이브러리가 평가 모드로 실행 중임을 알리는 메시지가 표시됩니다.

## 정식 패키지 설치하기(비공개 npm) {#install-the-professional-package-private-npm}

정식 버전은 프로덕션 애플리케이션을 위한 것이며 상용 라이선스와 전체 기술 지원을 포함합니다.

상용 라이선스를 구매한 후에는 [고객 영역](https://dhtmlx.com/clients/)에서 비공개 npm 자격 증명을 생성할 수 있습니다.

로그인 아이디와 비밀번호를 생성한 후 npm을 구성하세요:

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
npm login --registry=https://npm.dhtmlx.com --scope=@dhx --auth-type=legacy
~~~

그다음 정식 패키지를 설치하세요:

~~~bash
npm install @dhx/angular-scheduler
~~~

또는 Yarn 사용:

~~~bash
yarn add @dhx/angular-scheduler
~~~

## Angular 프로젝트 요구 사항 {#angular-project-requirements}

래퍼의 피어 의존성은 현재 다음을 요구합니다:

- `@angular/common >= 19.0.0`
- `@angular/core >= 19.0.0`
- `rxjs >= 6.0.0`


## 임포트 매트릭스 {#import-matrix}

설치한 패키지 채널과 일치하는 임포트를 사용하세요.

| 패키지 | 컴포넌트 임포트 | CSS 임포트 |
| --- | --- | --- |
| `@dhtmlx/trial-angular-scheduler` | `import { DhxSchedulerComponent } from "@dhtmlx/trial-angular-scheduler";` | `@import "@dhtmlx/trial-angular-scheduler/dist/angular-scheduler.css";` |
| `@dhx/angular-scheduler` | `import { DhxSchedulerComponent } from "@dhx/angular-scheduler";` | `@import "@dhx/angular-scheduler/dist/angular-scheduler.css";` |

전역 Angular 스타일(예: `src/styles.css`)에 CSS 임포트를 추가하세요.

Scheduler 스타일은 라이브러리 전역 스타일이며 Angular 컴포넌트 범위 지정이 필요하지 않으므로, Angular 앱에서는 이 방식을 기본으로 권장합니다.

## 전역 CSS 임포트와 컴포넌트 CSS 임포트 비교 {#global-vs-component-css-import}

- **전역 임포트:** 위 매트릭스의 래퍼 CSS 경로를 `src/styles.css`에서 임포트합니다(또는 `angular.json` `styles`에 등록합니다). 별도의 컴포넌트 캡슐화 설정은 필요하지 않습니다.
- **컴포넌트 스타일시트 임포트:** 같은 CSS를 컴포넌트 `styleUrl`에서 임포트할 수 있지만, Angular의 기본 `ViewEncapsulation.Emulated`가 선택자 범위를 지정하여 Scheduler 내부 `.dhx-*` 스타일이나 재정의가 기대대로 적용되지 않을 수 있습니다.

Scheduler CSS를 컴포넌트 스타일시트에서 임포트하거나, 해당 스타일시트에서 내부 Scheduler 클래스(예: `.dhx-scheduler-root`)에 대한 재정의를 정의하는 경우 다음을 설정하세요:

~~~ts
import { Component, ViewEncapsulation } from '@angular/core';

@Component({
  // ...
  encapsulation: ViewEncapsulation.None,
})
export class SchedulerPageComponent {}
~~~

컴포넌트 임포트 방식은 주로 독립된 데모/예제에 사용하세요. 프로덕션 앱에서는 전역 임포트를 권장합니다.

## 체험판 패키지에서 정식 패키지로 전환하기 {#moving-from-the-trial-package-to-the-professional-one}

대부분의 프로젝트는 체험판 패키지로 시작하고, 프로토타입이 승인되어 상용 라이선스가 준비되면 나중에 전환합니다. 두 패키지는 같은 API를 공유하므로 전환은 대부분 기계적인 작업입니다. 패키지 이름과 CSS 임포트를 바꾸고 다시 설치하면 됩니다.

위에서 설명한 대로 비공개 레지스트리를 구성한 후, 코드의 모든 임포트를 업데이트하세요:


~~~ts
// before
import { DhxSchedulerComponent } from "@dhtmlx/trial-angular-scheduler";
~~~

~~~css
@import "@dhtmlx/trial-angular-scheduler/dist/angular-scheduler.css";
~~~

~~~ts
// after
import { DhxSchedulerComponent } from "@dhx/angular-scheduler";
~~~

~~~css
@import "@dhx/angular-scheduler/dist/angular-scheduler.css";
~~~

프로젝트에서 `@dhtmlx/trial-angular-scheduler`에 대한 나머지 언급을 검색하세요. 특히 CSS 임포트 경로는 가장 놓치기 쉽습니다. `package.json`의 의존성을 교체한 다음 `npm install`을 실행하고 앱을 실행하세요. 워터마크가 사라지고 나머지 UI가 동일하게 동작하면 전환이 끝난 것입니다.

## CI 또는 공유 빌드 환경에서 레지스트리 사용하기 {#using-the-registry-from-ci-or-shared-build-environments}

`npm login`은 개발자 컴퓨터에서는 잘 작동하지만, CI 러너와 기타 공유 빌드 환경은 보통 대화형 로그인을 실행할 수 없습니다. 이런 환경에서는 로그인된 컴퓨터에서 비대화형 액세스 토큰을 생성하세요:


~~~bash
npm token create --registry=https://npm.dhtmlx.com
~~~

npm이 비밀번호를 요청합니다. 비공개 저장소 로그인에 사용한 것과 같은 비밀번호, 즉 고객 영역의 비밀번호를 입력하세요.

토큰은 터미널 출력에 한 번만 표시되므로 세션을 닫기 전에 복사하세요. 나중에는 다시 확인할 수 없습니다. 그다음 빌드가 읽을 수 있는 `.npmrc` 파일을 통해 토큰을 노출하세요.


~~~ini
@dhx:registry=https://npm.dhtmlx.com
//npm.dhtmlx.com/:_authToken=${DHTMLX_NPM_TOKEN}
~~~

`DHTMLX_NPM_TOKEN`을 CI 공급자(GitHub Actions, GitLab 등)에 시크릿으로 설정하면 토큰이 커밋되지 않습니다. 같은 방식을 Docker 빌드에도 적용할 수 있습니다. 이미지에 토큰을 포함하지 말고 빌드 시점에 주입하세요.

CI에서 `npm install`이 `npm.dhtmlx.com`에 대해 401 또는 403으로 실패하면, 시크릿이 없거나 만료되었거나, `.npmrc` 파일이 npm이 기대하는 위치에 없는 경우입니다(프로젝트 루트가 가장 안전한 위치입니다).


## 다음으로 읽을 내용 {#what-to-read-next}

- [Angular Scheduler 빠른 시작](integrations/angular/quick-start.md)
- [Angular Scheduler 개요](integrations/angular/overview.md)
- [구성 참조](integrations/angular/configuration-props.md)
