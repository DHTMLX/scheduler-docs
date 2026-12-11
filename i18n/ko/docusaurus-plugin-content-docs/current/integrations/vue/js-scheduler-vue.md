---
title: "dhtmlxScheduler와 Vue.js"
sidebar_label: "저수준 통합"
description: "공식 Vue 래퍼 없이 Vue 앱에서 JS DHTMLX Scheduler를 사용하는 단계별 가이드입니다."
---

# dhtmlxScheduler와 Vue.js

:::note
이 튜토리얼은 공식 래퍼 없이 Vue 앱에서 JS DHTMLX Scheduler 패키지를 직접 사용하는 방법을 보여줍니다.

Vue props/events, 래퍼가 관리하는 동기화, 래퍼 컴포저블이 필요하다면 대신 [Vue Scheduler](integrations/vue.md)를 사용하세요.
:::

이 페이지는 저수준 통합을 위한 것입니다. Scheduler 인스턴스를 직접 초기화하고 관리합니다.

## 사전 요구 사항

- Node.js 설치
- Vue 3 기본 지식(컴포넌트, ref, 라이프사이클 훅)
- Vue 3 프로젝트(이 튜토리얼에서는 Vite로 만드는 방법을 보여줍니다)

## Vue 프로젝트 생성

Vite로 Vue 3 앱을 만드세요:

~~~bash
npm create vue@latest scheduler-vue-app
cd scheduler-vue-app
~~~

의존성을 설치하고 개발 서버를 한 번 시작해 프로젝트가 정상적으로 작동하는지 확인하세요:

- npm:

~~~bash
npm install
npm run dev
~~~

- yarn:

~~~bash
yarn install
yarn dev
~~~

이제 Vue 프로젝트가 **http://localhost:5173** 주소에서 실행되고 있어야 합니다.

![Scheduler Vue.js 앱 실행 화면](/img/scheduler_vue_app_run.png)

## Scheduler 생성

이제 DHTMLX Scheduler 코드를 가져와야 합니다. 먼저 명령줄에서 **Ctrl+C**를 눌러 앱을 중지하세요. 그다음 Scheduler 패키지 설치를 진행합니다.

## 1단계. 패키지 설치

라이브러리의 PRO 버전은 프라이빗 저장소에서 **npm/yarn** 설치용으로 제공됩니다. 접근 권한을 얻으려면 [이 안내](guides/installation.md#npm---evaluation-and-pro-versions)를 따르세요.

Scheduler의 Evaluation 버전을 받았다면, 다음 명령으로 설치할 수 있습니다:

- npm:

~~~
npm install @dhx/trial-scheduler
~~~

- yarn:

~~~
yarn add @dhx/trial-scheduler
~~~

또는 라이브러리의 zip 패키지는 **npm** 모듈 구조이므로 [로컬 폴더에서 설치](guides/installation.md#installing-the-package-from-a-local-folder)할 수도 있습니다.

## 2단계. 컴포넌트 생성

이제 앱에 Scheduler를 추가할 Vue 컴포넌트를 만듭니다. ***src/components/*** 디렉토리에 ***Scheduler.vue*** 파일을 새로 만드세요.

### 소스 파일 임포트

새로 만든 ***Scheduler.vue*** 파일을 열고 Scheduler 소스 파일을 임포트하세요. 참고할 점은 다음과 같습니다:

- Scheduler 패키지를 로컬 폴더에서 설치했다면 임포트 경로는 다음과 같습니다:


~~~js title="Scheduler.vue"
import { Scheduler } from "dhtmlx-scheduler";
…
<style>
  @import "@dhtmlx-scheduler/codebase/dhtmlxscheduler.css";
</style>
~~~

- trial 버전을 설치하기로 했다면 임포트 경로는 다음과 같아야 합니다:

~~~js title="Scheduler.vue"
import { Scheduler } from "@dhx/trial-scheduler";
…
<style>
  @import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
</style>
~~~

이 튜토리얼에서는 **trial** 버전의 Scheduler를 사용합니다.

### 컨테이너 설정 및 Scheduler 추가

Scheduler를 페이지에 표시하려면 컴포넌트를 렌더링할 컨테이너를 설정해야 합니다. 아래 코드를 확인하세요:


~~~html  title="Scheduler.vue"
<script>
import { Scheduler } from "@dhx/trial-scheduler";
import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";

export default {
  mounted() {
    let scheduler = Scheduler.getSchedulerInstance();
    let date = scheduler.init(this.$refs.cont, new Date(2026, 9, 6), "week");
    this.scheduler = scheduler;
  },
  unmounted() {
    this.scheduler.destructor();
    this.$refs.cont.innerHTML = "";
  },
};
</script>

<template>
  <div ref="cont" style="width: 100%; height: 100vh"></div>
</template>
~~~

Scheduler 컨테이너가 body 전체 공간을 차지하도록 하려면 ***src/assets*** 폴더의 ***main.css*** 파일에서 기본 스타일을 제거하고 다음 스타일을 추가하세요:


~~~css  title="src/assets/main.css"
#app {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

## 3단계. 앱에 Scheduler 추가

이제 앱에 컴포넌트를 추가할 차례입니다. ***src/App.vue***를 열고 기본 내용 대신 아래 코드를 넣어 Scheduler 컴포넌트를 사용하세요:


~~~html  title="src/App.vue"
<script>
import Scheduler from "./components/Scheduler.vue";

export default {
  components: { Scheduler },
};
</script>

<template>
  <Scheduler/>
</template>
~~~

이후 앱을 시작하면 페이지에 빈 Scheduler가 표시됩니다:

![Scheduler Vue 초기화 화면](/img/scheduler_init.png)

## 4단계. 데이터 제공

Scheduler에 데이터를 추가하려면 데이터 세트를 제공해야 합니다. ***src/*** 디렉토리에 ***data.js*** 파일을 만들고 데이터를 추가하세요:


~~~js title="src/data.js"
export function getData() {
    const data = [
        {
            start_date: "2026-06-10 6:00",
            end_date: "2026-06-10 8:00",
            text: "Event 1",
            id: 1,
        },
        {
            start_date: "2026-06-13 10:00",
            end_date: "2026-06-13 18:00",
            text: "Event 2",
            id: 2,
        },
    ];
    return data;
}
~~~

***App.vue***에서 Scheduler 컴포넌트에 [props로 데이터를 전달](https://vuejs.org/guide/components/props.html)하세요:


~~~html title="App.vue"
<script>
import Scheduler from "./components/Scheduler.vue";
import { getData } from "./data";

export default {
  components: { Scheduler },
  data() {
    return {
      events: getData(),
    };
  },
};
</script>

<template>
  <Scheduler :events="events" />
</template>
~~~

그다음 Scheduler 컴포넌트에서 **scheduler.parse()** 메서드에 props를 사용하세요:


~~~html title="Scheduler.vue"
<script>
import { Scheduler } from "@dhx/trial-scheduler";
import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";

export default {
  props: ["events"],
  mounted() {
    let scheduler = Scheduler.getSchedulerInstance();
    let date = scheduler.init(this.$refs.cont, new Date(2026, 5, 10), "week");
    scheduler.parse(this.events);

    this.scheduler = scheduler;
  },
  unmounted() {
    this.scheduler.destructor();
    this.$refs.cont.innerHTML = "";
  },
};
</script>

<template>
  <div ref="cont" style="width: 100%; height: 100vh"></div>
</template>
~~~

이제 앱 페이지를 다시 열면 이벤트가 표시된 Scheduler가 나타납니다:

![Scheduler Vue 이벤트 화면](/img/scheduler_events.png)

## 5단계. 데이터 저장

Scheduler에서 발생한 변경을 캡처하려면 [dataProcessor](https://docs.dhtmlx.com/dataprocessor__index.html) 핸들러를 사용할 수 있습니다. 이 핸들러를 통해 서버 측 백엔드와 "통신"할 수 있습니다. 핸들러는 함수 또는 라우터 객체로 선언할 수 있습니다. dhtmlxScheduler는 핸들러의 Promise 응답을 받으므로 작업 완료를 올바르게 처리합니다.

**createDataProcessor()** API 메서드로 **DataProcessor**를 만들고 다음과 같이 변경 사항을 캡처할 수 있습니다:

~~~
scheduler.createDataProcessor(function(entity, action, data, id) {​
    scheduler.message(`${​entity} ${​action}`);
});
~~~

서비스가 새 레코드를 만든 뒤 이벤트 ID를 바꾸는 경우(보통 그렇습니다), Promise가 결과로 **(id: databaseId)** 또는 **(tid: databaseId)** 객체를 반환하도록 하세요. 그래야 Scheduler가 레코드에 새 데이터베이스 ID를 적용할 수 있습니다. [서버 측에 대한 자세한 정보](guides/server-integration.md)를 참고하세요.

이제 Vue Scheduler가 준비되었습니다. [GitHub에서 전체 데모](https://github.com/DHTMLX/vue-scheduler-demo)를 확인해 보세요.


## XSS, CSRF 및 SQL 인젝션 공격

Scheduler는 SQL 인젝션, XSS, CSRF 공격과 같은 여러 위협으로부터 애플리케이션을 보호하는 수단을 제공하지 않습니다. 애플리케이션을 안전하게 유지할 책임은 백엔드를 구현하는 개발자에게 있습니다.

컴포넌트의 가장 취약한 지점과 애플리케이션의 안전성을 높이는 방법을 알아보려면 [애플리케이션 보안](guides/app-security.md) 문서를 참고하세요.
