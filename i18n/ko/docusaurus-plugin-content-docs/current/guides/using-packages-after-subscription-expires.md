---
title: "구독 만료 후 패키지 사용"
sidebar_label: "구독 만료 후"
description: "DHTMLX @dhx Scheduler 유료 npm 패키지에 대한 구독이 종료되면 접근 권한이 어떻게 되는지, 그리고 패키지를 백업하는 방법."
---

# 구독 만료 후 패키지 사용

유료 Scheduler 패키지 - 상용 JavaScript 라이브러리(`@dhx/scheduler`)와 React 래퍼(`@dhx/react-scheduler`) - 는 `https://npm.dhtmlx.com`의 프라이빗 레지스트리에서 호스팅됩니다. 해당 레지스트리의 계정은 구독이 만료된 후에도 활성 상태를 유지합니다. 구독이 유효했던 동안 접근할 수 있었던 패키지 버전은 여전히 로그인하여 설치할 수 있습니다. 최신 버전을 받으려면 구독을 갱신하세요.

라이선스에 따라 사용할 수 있는 버전은 계속 사용할 수 있습니다. 로컬 백업은 선택 사항입니다. 백업이 있으면 `npm.dhtmlx.com`에 접근하지 않고도 이 버전들을 설치할 수 있습니다. 예를 들어 오프라인 빌드 환경이나 자체 레지스트리에서 설치할 때 유용합니다.

:::note
이 내용은 유료 `@dhx` 패키지에만 적용됩니다. 공개 `dhtmlx-scheduler`(표준) 및 `@dhtmlx/trial-*`(평가판) 패키지는 공개 npm 레지스트리에 있으며 영향을 받지 않습니다.
:::

## 패키지 백업하기

### 1. 임시 프로젝트에 패키지 설치

~~~bash
mkdir dhtmlx-backup
cd dhtmlx-backup
npm init -y
npm install <your-dhtmlx-packages>   # 예: npm install @dhx/scheduler @dhx/react-scheduler
~~~

### 2. 각 라이브러리 패키징

설치된 라이브러리는 `node_modules/@dhx`에 있습니다. 보관하려는 각 패키지에 대해 `npm pack`을 실행하세요:

~~~bash
cd node_modules/@dhx/<package-name>
npm pack
~~~

현재 디렉터리에 `.tgz` 파일이 생성됩니다(예: `dhx-scheduler-9.0.10.tgz`). 생성된 `.tgz` 파일을 안전한 위치(예: 프로젝트의 `./lib/` 폴더)에 복사하세요.

## 백업한 패키지 사용하기

레지스트리 대신 프로젝트의 `package.json`에서 로컬 `.tgz` 파일을 참조하세요:

~~~json
"dependencies": {
  "@dhx/scheduler": "file:./lib/dhx-scheduler-9.0.10.tgz"
}
~~~

그런 다음 평소처럼 `npm install`을 실행하세요. npm이 로컬 파일에서 의존성을 해석하므로 레지스트리 접근이 필요하지 않습니다.

## 자체 프라이빗 레지스트리에 게시하기

자체 npm 레지스트리를 운영하는 경우, 로컬 파일을 참조하는 대신 백업한 패키지를 해당 레지스트리에 다시 게시할 수 있습니다. 패키지를 새 폴더에 압축 해제하거나 `node_modules/@dhx/<package-name>`에서 복사한 후, `package.json`을 열고 `publishConfig`가 레지스트리를 가리키도록 설정하세요:

~~~json
"publishConfig": {
  "registry": "https://your.registry.example.com"
}
~~~

그런 다음 게시하세요:

~~~bash
npm publish
~~~

## 패키지에 접근할 수 없는 경우

`npm.dhtmlx.com`에 로그인하거나 자격이 있는 버전을 설치할 수 없는 경우, [info@dhtmlx.com](mailto:info@dhtmlx.com)으로 문의하시면 자격이 있는 최신 버전을 보내드리겠습니다.
