---
title: Vue Scheduler 설치
sidebar_label: 설치
description: "npm 또는 yarn으로 Vue Scheduler의 평가판 또는 프로페셔널 버전을 설치하는 방법."
---

# Vue Scheduler 설치

Vue Scheduler는 두 가지 배포판으로 제공됩니다:

1. **평가 버전** npm에서 공개적으로 제공되며, 체험판 워터마크가 포함되어 있고, 선택적으로 기술 지원에 접근할 수 있는 무료 평가 기간과 함께 사용할 수 있습니다.
2. **프로페셔널(상업용) 버전** DHTMLX의 프라이빗 npm 저장소에서 제공되며, 프로덕션 사용을 위한 것입니다.

두 패키지는 동일한 API를 제공합니다.

## 사전 요구 사항 {#prerequisites}

- Vue 3 프로젝트(또는 Vue 3를 추가할 계획인 프로젝트)
- Node.js 설치
- npm 또는 Yarn 사용 가능
- DHTMLX 프라이빗 npm 접근 권한(프로페셔널 패키지에만 필요)

## 평가 패키지 설치(공개 npm) {#install-the-evaluation-package-public-npm}

평가 빌드는 npm에서 [@dhtmlx/trial-vue-scheduler](https://www.npmjs.com/package/@dhtmlx/trial-vue-scheduler)로 제공됩니다:

~~~bash
npm install @dhtmlx/trial-vue-scheduler
~~~

또는 Yarn으로:

~~~bash
yarn add @dhtmlx/trial-vue-scheduler
~~~

이 빌드는 모든 기능이 작동하지만, 라이브러리가 평가 모드로 실행 중임을 알리는 메시지가 표시됩니다.

### 선택 사항: 전체 평가 기간 시작(권장) {#optional-start-a-full-evaluation-period-recommended}

trial 패키지는 제한 없이 설치되지만, 다음 주소에서 공식 평가를 시작할 수도 있습니다:
[https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml).

정식 평가를 시작하면 평가 기간 동안 무료 기술 지원을 받을 수 있습니다.

**오프라인 예제 다운로드(zip)**

평가 양식에는 오프라인에서 바로 사용할 수 있는 예제가 담긴 ZIP 다운로드도 포함되어 있습니다.

추가 예제와 데모 프로젝트는 [GitHub의 Vue Scheduler 데모](https://github.com/DHTMLX/?q=vue-scheduler&type=all&language=&sort=)에서도 확인할 수 있습니다.

## 프로페셔널 패키지 설치(프라이빗 npm) {#install-the-professional-package-private-npm}

프로페셔널 버전은 프로덕션 애플리케이션에 사용되며, 상업용 라이선스와 전체 기술 지원 접근을 포함합니다.

상업용 라이선스를 얻은 후 [고객 영역](https://dhtmlx.com/clients/)에서 프라이빗 npm 자격 증명을 생성하세요.

npm을 구성하세요:

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
npm login --registry=https://npm.dhtmlx.com --scope=@dhx --auth-type=legacy
~~~

그다음 프로페셔널 패키지를 설치하세요:

~~~bash
npm install @dhx/vue-scheduler
~~~

또는 Yarn으로:

~~~bash
yarn add @dhx/vue-scheduler
~~~

## 일치하는 임포트 사용 {#use-the-matching-imports}

설치한 패키지와 일치하는 임포트를 사용하세요.

| 패키지 | 컴포넌트 임포트 | CSS 임포트 |
| --- | --- | --- |
| `@dhtmlx/trial-vue-scheduler` | `import { VueScheduler } from "@dhtmlx/trial-vue-scheduler";` | `import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";` |
| `@dhx/vue-scheduler` | `import { VueScheduler } from "@dhx/vue-scheduler";` | `import "@dhx/vue-scheduler/dist/vue-scheduler.css";` |

## 버전 요구 사항 확인 {#check-version-requirements}

래퍼 피어 종속성:

- `vue >= 3.2.25`

## 평가 패키지에서 상업용 패키지로 전환 {#moving-from-the-trial-package-to-the-commercial-one}

대부분의 프로젝트는 평가 패키지로 시작하고, 프로토타입이 승인되고 상업용 라이선스가 준비되면 나중에 전환합니다. 두 패키지는 같은 API를 공유하므로 전환은 대체로 기계적인 작업입니다. 패키지 이름을 바꾸고, CSS 임포트를 바꾸고, 다시 설치하면 됩니다.

위에 나온 대로 프라이빗 레지스트리를 구성한 후, 코드의 모든 임포트를 업데이트하세요:

~~~ts
// before
import { VueScheduler } from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

// after
import { VueScheduler } from "@dhx/vue-scheduler";
import "@dhx/vue-scheduler/dist/vue-scheduler.css";
~~~

프로젝트에서 `@dhtmlx/trial-vue-scheduler`에 대한 남은 언급을 검색하세요(CSS 임포트 경로 포함). `package.json`의 종속성을 교체한 다음, 다시 설치하고 앱을 실행하세요.

### CI 또는 공유 빌드 환경에서 레지스트리 사용 {#using-the-registry-from-ci-or-shared-build-environments}

`npm login`는 개발자 컴퓨터에서는 잘 작동하지만, CI 러너와 기타 공유 빌드 환경은 대개 대화형 로그인을 실행할 수 없습니다. 이런 환경에서는 로그인된 컴퓨터에서 비대화형 액세스 토큰을 생성하세요:

~~~bash
npm token create --registry=https://npm.dhtmlx.com
~~~

npm이 비밀번호를 요청합니다. 프라이빗 저장소 로그인에 사용한 것과 같은 비밀번호, 즉 고객 영역의 비밀번호를 사용하세요.

토큰은 터미널 출력에 한 번만 표시되므로 세션을 닫기 전에 복사하세요. 나중에는 다시 가져올 수 없습니다. 그런 다음 빌드가 읽을 수 있는 `.npmrc` 파일을 통해 토큰을 노출하세요.


~~~ini
@dhx:registry=https://npm.dhtmlx.com
//npm.dhtmlx.com/:_authToken=${DHTMLX_NPM_TOKEN}
~~~

`DHTMLX_NPM_TOKEN`를 CI 제공자(GitHub Actions, GitLab 등)의 시크릿으로 설정하면 토큰이 커밋되지 않습니다. 같은 패턴을 Docker 빌드에도 사용할 수 있습니다. 이미지에 토큰을 포함시키지 말고 빌드 시점에 주입하세요.

CI에서 `npm install`가 `npm.dhtmlx.com`에 대해 401 또는 403으로 실패하면, 시크릿이 없거나 만료되었거나, `.npmrc` 파일이 npm이 찾는 위치에 없는 경우입니다(프로젝트 루트가 가장 안전한 위치입니다).

## 다음으로 읽을 내용 {#what-to-read-next}

- [Vue Scheduler 빠른 시작](integrations/vue/quick-start.md)
- [Vue Scheduler 개요](integrations/vue/overview.md)
- [구성 참조](integrations/vue/configuration-props.md)
