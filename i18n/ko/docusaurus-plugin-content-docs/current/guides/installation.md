---
title: "스케줄러 설치 방법"
sidebar_label: "스케줄러 설치 방법"
---

# 스케줄러 설치 방법

dhtmlxScheduler 패키지를 프로젝트에 추가하는 방법에는 여러 가지가 있습니다. [npm](https://www.npmjs.com/) 패키지 매니저를 사용할 수 있습니다.

또는, CDN에서 필요한 JS와 CSS 파일을 직접 포함할 수도 있습니다.

:::tip 프런트엔드 프레임워크를 사용하시나요?
React, Angular 또는 Vue로 빌드하는 경우, 코어 라이브러리 대신 전용 래퍼 패키지와 해당 설치 가이드를 사용하세요:

- [React Scheduler 설치](integrations/react/installation.md)
- [Angular Scheduler 설치](integrations/angular/installation.md)
- [Vue Scheduler 설치](integrations/vue/installation.md)

이 가이드의 나머지 부분은 코어 JavaScript 라이브러리를 다룹니다.
:::

## npm - 평가판 및 PRO 버전 {#npm---evaluation-and-pro-versions}

평가판 및 Professional 빌드는 `@dhx` 스코프 아래 DHTMLX 프라이빗 npm 레지스트리에 게시되어 있습니다. 먼저 `@dhx` 스코프가 해당 레지스트리를 가리키도록 설정하세요:

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
~~~

**프로페셔널 평가판 버전**

평가판 빌드는 모든 기능을 사용할 수 있지만, 평가 모드에서 실행 중임을 나타내는 워터마크가 표시됩니다. npm으로 설치하려면 다음을 실행하세요:

~~~bash
npm install @dhx/trial-scheduler
~~~

웹사이트에서 [공식 평가를 시작](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml)할 수도 있습니다. 정식 체험판은 30일 평가 기간 동안 무료 기술 지원을 제공하며, 다운로드 가능한 오프라인 예제도 포함합니다.

**프로페셔널 버전**

Professional 빌드는 프로덕션용이며 유효한 상용 라이선스가 필요합니다. 라이선스를 구매한 후, [Client's Area](https://dhtmlx.com/clients/)에서 npm 자격 증명을 생성하고 레지스트리에 로그인하세요:

~~~bash
npm login --registry=https://npm.dhtmlx.com --scope=@dhx
~~~

그런 다음 패키지를 설치합니다:

~~~bash
npm install @dhx/scheduler
~~~

프라이빗 npm 접근은 Scheduler 라이선스가 유효한 동안에만 가능합니다.

구독이 만료된 후에도, 구독이 유효했던 동안 사용할 수 있었던 패키지 버전은 계속 설치할 수 있습니다. 최신 버전을 받으려면 구독을 갱신하세요. 자세한 내용은 [구독 만료 후 패키지 사용](guides/using-packages-after-subscription-expires.md)을 참조하세요.

## 체험판 패키지에서 상용 패키지로 전환하기

대부분의 프로젝트는 평가판 패키지로 시작한 후 상용 라이선스를 갖추면 전환합니다. 두 패키지는 동일한 API를 공유하므로, 전환은 대부분 기계적인 작업입니다:

1. [프라이빗 레지스트리를 구성하고 로그인](#npm---evaluation-and-pro-versions)합니다. 상용 자격 증명을 사용하세요.
2. `package.json`에서 `@dhx/trial-scheduler` 의존성을 `@dhx/scheduler`로 교체합니다(필요한 버전은 유지하세요).
3. 코드에서 `@dhx/trial-scheduler`를 참조하는 모든 부분을 `@dhx/scheduler`로 변경합니다. 설정에서 CSS를 별도로 import하는 경우 스타일시트 import도 포함합니다.
4. `npm install`을 실행하고 다시 빌드합니다.

프로젝트에서 남아 있는 `@dhx/trial-scheduler` 언급을 검색하세요. CSS import는 가장 놓치기 쉽습니다. 평가판 파일이 남아 있지 않은지 확인하려면 [체험판 패키지 제거](#uninstall-trial-version)를 참조하세요. 워터마크가 사라지고 UI가 동일하게 동작하면 전환이 완료된 것입니다.

## npm - 표준 무료 버전 {#npmstandardfreeversion}

Scheduler의 표준 버전은 [npmjs.com](https://www.npmjs.com/package/dhtmlx-scheduler)에서 아래 명령어로 설치할 수 있습니다:

~~~html
npm install dhtmlx-scheduler
~~~

:::note
Scheduler의 표준 버전만 [npmjs.com](https://www.npmjs.com/package/dhtmlx-scheduler)에서 제공됩니다.
:::

## CDN {#cdn}

CDN에서 JS와 CSS 파일을 포함하려면 **dhtmlxscheduler.js**와 **dhtmlxscheduler.css** 파일을 직접 링크하면 됩니다:

~~~html
<link rel="stylesheet" href="https://cdn.dhtmlx.com/scheduler/edge/dhtmlxscheduler.css" 
    type="text/css"> 
<script src="https://cdn.dhtmlx.com/scheduler/edge/dhtmlxscheduler.js" 
    type="text/javascript"></script>  
~~~

다양한 dhtmlxScheduler 버전에 대한 CDN 링크 전체 목록은 [별도 문서](guides/cdn-links-list.md)에서 확인할 수 있습니다.

## 패키지 다운로드

### 표준 에디션

무료 dhtmlxScheduler 표준 에디션의 [패키지를 다운로드](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml)하세요.

### PRO 버전

컴포넌트의 PRO 버전을 보유하고 있다면 [Client Area](https://dhtmlx.com/clients/)에 방문하여 PRO 패키지를 다운로드하세요.

버전에 상관없이, 다운로드한 패키지를 프로젝트의 폴더에 압축 해제하세요. 그런 다음 페이지에 **dhtmlxscheduler.js**와 **dhtmlxscheduler.css** 파일을 포함하세요. 이 파일들에 대해 올바른 상대 경로를 설정했는지 확인하세요:

~~~html
<script type="text/javascript" src="codebase/dhtmlxscheduler.js"></script>
<link rel="stylesheet" href="codebase/dhtmlxscheduler.css">
~~~

## PRO 에디션을 프로젝트에 추가하기 {#adding-pro-edition-into-project}

### **Pro 버전 설치**

:::note
Scheduler의 Pro 버전을 설치하기 전에, (설치한 적이 있다면) [체험판 패키지를 제거](#uninstall-trial-version)하세요.
:::

CDN과 npm 등 공개 소스에는 GPL 라이선스로 배포되는 컴포넌트의 표준 에디션이 포함되어 있습니다. Professional 및 평가판 빌드는 위에서 설명한 [프라이빗 npm 레지스트리](#npm---evaluation-and-pro-versions)에서 설치합니다. 이 방법을 사용할 수 없다면, Pro 버전을 프로젝트에 추가하는 다른 두 가지 방법이 있습니다:
 
- Pro 버전을 수동으로 프로젝트에 추가
- 로컬 디렉터리에서 npm을 통해 Pro 버전 설치

### 로컬 폴더에서 패키지 설치하기 {#installing-the-package-from-a-local-folder}

**npm**을 사용할 때, Pro 패키지는 [`npm install ./local_path`](https://docs.npmjs.com/cli/install/) 또는 [`npm link`](https://docs.npmjs.com/cli/link/) 명령어로 로컬 폴더에서 설치할 수 있습니다.  
아래는 두 가지 방법에 대한 단계별 안내입니다:

#### npm install

1. Scheduler 패키지를 로컬 디렉터리에 복사합니다.
2. 프로젝트 디렉터리로 이동합니다.
3. `npm install ../scheduler-local-package-path` 명령을 실행합니다.

#### npm link

1. Scheduler 패키지를 로컬 디렉터리에 복사합니다.
2. 패키지 폴더에서 `npm link`를 실행합니다.
3. 프로젝트 디렉터리로 이동합니다.
4. `npm link dhtmlx-scheduler`를 실행합니다.

dhtmlxScheduler의 표준 버전과 PRO 버전의 상세 비교는 관련 문서 [Standard vs PRO Library Versions](guides/editions-comparison.md)에서 확인할 수 있습니다.

### **체험판 패키지 제거** {#uninstall-trial-version}

Pro 버전을 설치하는 올바른 방법은 체험판 패키지를 제거하는 것입니다:

~~~js
npm uninstall @dhx/trial-scheduler
~~~

그런 다음 애플리케이션 어디에도 *dhtmlxscheduler.js* 파일이 남아 있지 않은지 꼼꼼히 확인해야 합니다.

**Linux 및 macOS**의 경우 터미널에서 다음 명령어를 사용할 수 있습니다:

~~~js
grep -rin "dhtmlxScheduler v"
grep -rin evaluation
~~~

**Windows**의 경우 명령 프롬프트에서 다음 명령어를 사용할 수 있습니다:

~~~js
findstr /mis "dhtmlxScheduler v" path_to_your_app\*
findstr /mis "evaluation" path_to_your_app\*
~~~

그 후 위에서 설명한 대로 Scheduler의 Pro 버전을 설치할 수 있습니다.
