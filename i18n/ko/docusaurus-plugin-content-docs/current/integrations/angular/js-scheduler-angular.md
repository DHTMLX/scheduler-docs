---
title: "Angular에서 dhtmlxScheduler 사용하기"
sidebar_label: 저수준 통합
description: "Angular 공식 래퍼 없이 JS DHTMLX Scheduler를 Angular에서 사용하는 단계별 가이드."
---

# Angular에서 dhtmlxScheduler 사용하기

:::note
이 튜토리얼에서는 공식 래퍼 없이 Angular 앱에서 JS DHTMLX Scheduler를 직접 사용하는 방법을 보여줍니다.

Angular 입력/출력, 래퍼가 관리하는 동기화, Angular 템플릿 컴포넌트 지원이 필요하면 [Angular Scheduler](integrations/angular.md)를 대신 사용하세요.
:::

Angular의 기본 개념(컴포넌트, 라이프사이클 훅, 서비스)에 익숙해야 합니다. 익숙하지 않다면 [Angular 문서](https://angular.dev/overview)부터 시작하세요.

DHTMLX Scheduler는 Angular와 호환됩니다. 관련 데모 저장소는 GitHub에서 확인할 수 있습니다: [Angular와 함께 사용하는 DHTMLX Scheduler 데모](https://github.com/DHTMLX/angular-scheduler-demo).

## 프로젝트 만들기 {#creating-a-project}

시작하기 전에 [Node.js](https://nodejs.org/en/)와 [Angular CLI](https://angular.dev/tools/cli)를 설치하세요.

~~~bash
ng new my-angular-scheduler-app --standalone --routing=false --style=css
cd my-angular-scheduler-app
~~~

프로젝트가 정상적으로 작동하는지 확인하려면 앱을 한 번 시작하세요:

- npm: `npm start`
- yarn: `yarn start`
- 또는 CLI: `ng serve`

앱은 `http://localhost:4200`에서 열 수 있습니다.

![Angular에서 Scheduler 사용하기](/img/scheduler_angular_front.png)

## Scheduler 만들기 {#creating-scheduler}

이제 DHTMLX Scheduler 코드를 가져오겠습니다. 먼저 명령줄에서 **Ctrl+C**를 눌러 앱을 중지하세요. 그런 다음 Scheduler 패키지 설치를 진행합니다.

## 1단계. 패키지 설치 {#step-1-package-installation}

라이브러리의 PRO 버전은 **npm/yarn** 설치용으로 비공개 저장소에서 제공됩니다. 접근 권한을 얻으려면 [이 안내](guides/installation.md#npm---evaluation-and-pro-versions)를 따르세요.

Scheduler 평가판을 받은 후에는 다음 명령으로 설치할 수 있습니다:

- npm의 경우:

~~~
npm install @dhx/trial-scheduler
~~~

- yarn의 경우:

~~~
yarn add @dhx/trial-scheduler
~~~

또는 라이브러리의 zip 패키지는 **npm** 모듈 구조이므로 [로컬 폴더에서 설치](guides/installation.md#installing-the-package-from-a-local-folder)할 수 있습니다.

## 2단계. 컴포넌트 만들기 {#step-2-component-creation}

이제 애플리케이션에 Scheduler를 추가할 컴포넌트를 만들겠습니다. ***src/app/*** 디렉터리에 ***scheduler*** 폴더를 만들고, 그 안에 ***scheduler.component.ts***, ***scheduler.component.css***, ***scheduler.component.html*** 파일을 만드세요.

***scheduler*** 폴더에 새로 만든 ***scheduler.component.html*** 파일에는 Scheduler의 템플릿이 들어갑니다. 여기에 다음 코드를 추가하세요:


~~~html title="scheduler/scheduler.component.html"
<div #scheduler_here style="width: 100%; height:100vh"></div>
~~~

Scheduler 스타일은 ***scheduler.component.css*** 별도 파일에 선언합니다. 기본 스타일은 다음과 같을 수 있습니다:


~~~css title="scheduler/scheduler.component.css"
@import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
:host {
   display: block;
   position: relative;
   height: 100%;
   width: 100%;
}
~~~

Scheduler 컨테이너가 본문 전체 공간을 차지하도록 하려면 ***src*** 폴더의 ***styles.css*** 파일에 다음 스타일을 추가하세요:


~~~css title="src/styles.css"
html,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

### 소스 파일 임포트 {#importing-source-files}

***scheduler.component.ts***와 ***scheduler.component.css*** 파일을 열고 Scheduler 소스 파일을 임포트하세요. 다음 사항에 유의하세요:

- Scheduler 패키지를 로컬 폴더에서 설치한 경우, 임포트 경로는 다음과 같습니다:


~~~js title="scheduler.component.ts"
import { Scheduler, SchedulerStatic } from 'dhtmlx-scheduler';
~~~


~~~js title="scheduler.component.css"
@import "@dhtmlx-scheduler/codebase/dhtmlxscheduler.css";
~~~

- 체험판 버전을 선택한 경우, 임포트 경로는 다음과 같아야 합니다:


~~~js title="scheduler.component.ts"
import { Scheduler, SchedulerStatic } from '@dhx/trial-scheduler';
~~~

~~~js title="scheduler.component.css"
@import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
~~~

이 튜토리얼에서는 Scheduler **체험판** 버전을 사용합니다.

### 컨테이너 설정 및 Scheduler 추가 {#setting-the-container-and-adding-scheduler}

페이지에 Scheduler를 표시하려면 컴포넌트를 렌더링할 컨테이너를 설정해야 합니다. 아래 코드를 사용하세요:


~~~js title="scheduler.component.ts"
import { Scheduler, SchedulerStatic } from "@dhx/trial-scheduler";
import { Component, ElementRef, OnInit, OnDestroy, 
    ViewChild, ViewEncapsulation } from "@angular/core";

@Component({
  encapsulation: ViewEncapsulation.None,
  selector: "scheduler",
  styleUrls: ["./scheduler.component.css"],
  templateUrl: 'scheduler.component.html'
})

export class SchedulerComponent implements OnInit, OnDestroy {
  @ViewChild("scheduler_here", { static: true }) schedulerContainer!: ElementRef;
  private _scheduler?: SchedulerStatic;

  ngOnInit() {
    let scheduler = Scheduler.getSchedulerInstance();
    scheduler.init(
      this.schedulerContainer.nativeElement,
      new Date(2027, 9, 7),
      "week", 
    );
    this._scheduler = scheduler;
  }

  ngOnDestroy() {
    if (this._scheduler) this._scheduler.destructor();
  }
}
~~~

위 코드에서는 Angular의 **ngOnInit()** 메서드를 사용했으며, 더 이상 필요하지 않을 때 컴포넌트를 정리하기 위해 [**scheduler.destructor()**](api/method/destructor.md) 호출을 포함하는 **ngOnDestroy()** 메서드도 지정했습니다.

## 3단계. 앱에 Scheduler 추가하기 {#step-3-adding-scheduler-into-the-app}

이제 컴포넌트를 앱에 추가하겠습니다. ***src/app/app.ts***를 열고, 기본 콘텐츠 대신 아래 코드를 삽입해 Scheduler 컴포넌트를 사용하세요:


~~~js  title="src/app/app.ts"
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<scheduler></scheduler>`,
})
export class App {}
~~~

이후 다음 명령으로 앱을 시작하면:

```bash
ng serve
```

페이지에 빈 Scheduler가 표시되어야 합니다. 

![앱에 Scheduler 추가하기](/img/scheduler_angular_init.png)

## 4단계. 데이터 제공하기 {#step-4-providing-data}

작은 데이터셋으로 `src/app/demo-data.ts`을 만드세요:

```
export function getData() {
  return [
    {
      id: 1,
      start_date: new Date('2027-10-06T02:00:00Z'),
      end_date: new Date('2027-10-06T10:20:00Z'),
      text: 'Product Strategy Hike',
    },
    {
      id: 2,
      start_date: new Date('2027-10-07T12:00:00Z'),
      end_date: new Date('2027-10-07T16:00:00Z'),
      text: 'Agile Meditation and Release',
    },
    {
      id: 3,
      start_date: new Date('2027-10-07T06:00:00Z'),
      end_date: new Date('2027-10-07T11:00:00Z'),
      text: 'Tranquil Tea Time',
    },
  ];
}
```
이제 `Scheduler` 컴포넌트에서 데이터를 가져와 파싱하세요:

~~~ts title="src/app/scheduler/scheduler.component.ts"
import { getData } from '../demo-data';

...
let scheduler = Scheduler.getSchedulerInstance();
scheduler.init(
  this.schedulerContainer.nativeElement,
  new Date(2027, 9, 7),
  "week", 
);
scheduler.parse(getData());
this._scheduler = scheduler;

~~~

이제 앱 페이지를 다시 열면 이벤트가 포함된 Scheduler가 보여야 합니다.

![Angular Scheduler 이벤트](/img/scheduler_angular_events.png)

## 5단계. 데이터 저장하기 {#step-5-saving-data}

Scheduler에서 발생한 변경을 캡처하려면 서버 측 백엔드와 “통신”할 수 있는 [dataProcessor](https://docs.dhtmlx.com/dataprocessor__index.html) 핸들러를 사용할 수 있습니다. 핸들러는 함수 또는 라우터 객체로 선언할 수 있습니다. dhtmlxScheduler는 핸들러의 Promise 응답을 받으므로 Scheduler가 작업 완료를 올바르게 처리합니다. 

**createDataProcessor()** API 메서드를 통해 **DataProcessor**를 만들고 다음과 같이 변경을 캡처할 수 있습니다:

~~~
scheduler.createDataProcessor(function(entity, action, data, id) {​
    scheduler.message(`${​entity} ${​action}`);
});
~~~

서비스가 새 레코드를 만든 뒤 이벤트 id를 변경하는 경우(보통 그렇습니다), Scheduler가 새 데이터베이스 id를 레코드에 적용할 수 있도록 Promise가 **(id: databaseId)** 또는 **(tid: databaseId)** 객체를 결과로 반환해야 합니다. [서버 측에 대한 자세한 정보](guides/server-integration.md)를 확인하세요.

Angular Scheduler 준비가 끝났습니다. [GitHub에서 전체 데모 확인하기](https://github.com/DHTMLX/angular-scheduler-demo)를 참고하세요.

## XSS, CSRF 및 SQL 인젝션 공격 {#xss-csrf-and-sql-injection-attacks}

Scheduler는 SQL 인젝션, XSS, CSRF 공격 같은 다양한 위협으로부터 애플리케이션을 보호하는 수단을 제공하지 않습니다. 애플리케이션의 보안을 유지할 책임은 백엔드를 구현하는 개발자에게 있다는 점에 유의하세요.

컴포넌트에서 가장 취약한 지점과 애플리케이션 안전성을 높이는 방법을 알아보려면 [애플리케이션 보안](guides/app-security.md) 문서를 확인하세요.
