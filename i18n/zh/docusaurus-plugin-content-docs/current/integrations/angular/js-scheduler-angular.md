---
title: "dhtmlxScheduler 与 Angular 集成指南"
sidebar_label: 底层集成
description: "在不使用官方 Angular 包装器的情况下，在 Angular 中使用 JS 版 DHTMLX Scheduler 的分步指南。"
---

# dhtmlxScheduler 与 Angular 集成指南

:::note
本教程介绍如何在不使用官方包装器的情况下，直接在 Angular 应用中使用 JS 版 DHTMLX Scheduler。

如果你需要 Angular 输入/输出、由包装器管理的同步以及 Angular 模板组件支持，请改用 [Angular Scheduler](integrations/angular.md)。
:::

你应当熟悉 Angular 的基本概念（组件、生命周期钩子、服务）。如果不熟悉，请先阅读 [Angular 文档](https://angular.dev/overview)。

DHTMLX Scheduler 与 Angular 兼容。你可以在 GitHub 上查看相关演示仓库：[DHTMLX Scheduler 与 Angular 演示](https://github.com/DHTMLX/angular-scheduler-demo)。

## 创建项目 {#creating-a-project}

开始之前，请先安装 [Node.js](https://nodejs.org/en/) 和 [Angular CLI](https://angular.dev/tools/cli)。

~~~bash
ng new my-angular-scheduler-app --standalone --routing=false --style=css
cd my-angular-scheduler-app
~~~

启动一次应用，以验证项目是否正常工作：

- npm：`npm start`
- yarn：`yarn start`
- 或 CLI：`ng serve`

应用应可通过 `http://localhost:4200` 访问。

![Scheduler 与 Angular](/img/scheduler_angular_front.png)

## 创建 Scheduler {#creating-scheduler}

接下来需要获取 DHTMLX Scheduler 的代码。首先，请在命令行中按 **Ctrl+C** 停止应用。
然后继续安装 Scheduler 包。

## 第 1 步：安装包 {#step-1-package-installation}

专业版库可通过我们的私有仓库使用 **npm/yarn** 安装，请按照
[此说明](guides/installation.md#npm---evaluation-and-pro-versions) 获取访问权限。

获得 Scheduler 评估版后，可使用以下命令进行安装：

- npm 方式：

~~~
npm install @dhx/trial-scheduler
~~~

- yarn 方式：

~~~
yarn add @dhx/trial-scheduler
~~~

此外，由于库的 zip 包结构为 **npm** 模块，你也可以 [从本地文件夹安装](guides/installation.md#installing-the-package-from-a-local-folder)。

## 第 2 步：创建组件 {#step-2-component-creation}

现在我们需要创建一个组件，用于将 Scheduler 添加到应用中。请在 ***src/app/*** 目录下创建 ***scheduler*** 文件夹，
在其中添加新文件，并分别命名为 ***scheduler.component.ts***、***scheduler.component.css*** 和 ***scheduler.component.html***。

在 ***scheduler*** 文件夹中新建的 ***scheduler.component.html*** 文件将包含 Scheduler 的模板。请在其中添加以下
代码：


~~~html title="scheduler/scheduler.component.html"
<div #scheduler_here style="width: 100%; height:100vh"></div>
~~~

我们将在单独的文件 ***scheduler.component.css*** 中声明 Scheduler 样式。默认样式可以如下所示：


~~~css title="scheduler/scheduler.component.css"
@import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
:host {
   display: block;
   position: relative;
   height: 100%;
   width: 100%;
}
~~~

要使 Scheduler 容器占满 body 的整个空间，请将以下样式添加到位于 ***src*** 文件夹中的 ***styles.css*** 文件：


~~~css title="src/styles.css"
html,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

### 导入源文件 {#importing-source-files}

打开 ***scheduler.component.ts*** 和 ***scheduler.component.css*** 文件，并导入 Scheduler 源文件。请注意：

- 如果你是从本地文件夹安装的 Scheduler 包，导入路径将如下所示：


~~~js title="scheduler.component.ts"
import { Scheduler, SchedulerStatic } from 'dhtmlx-scheduler';
~~~


~~~js title="scheduler.component.css"
@import "@dhtmlx-scheduler/codebase/dhtmlxscheduler.css";
~~~

- 如果你选择安装试用版，导入路径应如下所示：


~~~js title="scheduler.component.ts"
import { Scheduler, SchedulerStatic } from '@dhx/trial-scheduler';
~~~

~~~js title="scheduler.component.css"
@import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
~~~

本教程将使用 Scheduler 的**试用**版。

### 设置容器并添加 Scheduler {#setting-the-container-and-adding-scheduler}

要在页面中显示 Scheduler，我们需要设置用于渲染组件的容器。请使用以下代码：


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

在上述代码中，我们使用了 Angular 的 **ngOnInit()** 方法，并同时指定了 **ngOnDestroy()** 方法，
其中包含 [**scheduler.destructor()**](api/method/destructor.md) 调用，用于在组件不再需要时将其清理。

## 第 3 步：将 Scheduler 添加到应用 {#step-3-adding-scheduler-into-the-app}

现在将该组件添加到应用中。打开 ***src/app/app.ts***，并插入以下代码，用 Scheduler 组件替换默认内容：


~~~js  title="src/app/app.ts"
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<scheduler></scheduler>`,
})
export class App {}
~~~

之后，使用以下命令启动应用：

```bash
ng serve
```

此时应能在页面上看到一个空的 Scheduler。 

![将 Scheduler 添加到应用](/img/scheduler_angular_init.png)

## 第 4 步：提供数据 {#step-4-providing-data}

使用一个小型数据集创建 `src/app/demo-data.ts`：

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
现在在 `Scheduler` 组件中导入并解析数据：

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

现在重新打开应用页面，应能看到带有事件的 Scheduler。

![Scheduler 与 Angular 事件](/img/scheduler_angular_events.png)

## 第 5 步：保存数据 {#step-5-saving-data}

要捕获在 Scheduler 中所做的更改，可以使用 [dataProcessor](https://docs.dhtmlx.com/dataprocessor__index.html)
处理程序，它可以与服务端后端进行“通信”。该处理程序可以声明为函数或路由对象。
dhtmlxScheduler 接受处理程序返回的 Promise 响应，因此 Scheduler 能够正确处理操作的完成。 

你可以通过 **createDataProcessor()** API 方法创建 **DataProcessor**，并按如下方式捕获更改：

~~~
scheduler.createDataProcessor(function(entity, action, data, id) {​
    scheduler.message(`${​entity} ${​action}`);
});
~~~

如果你的服务在创建新记录后更改了事件 id（通常会如此），请确保你的 Promise 返回一个包含
**(id: databaseId)** 或 **(tid: databaseId)** 的对象，以便 Scheduler 能将新的数据库 id 应用到记录上。
进一步了解 [服务端的更多信息](guides/server-integration.md)。

至此，Angular Scheduler 已经准备就绪，欢迎你 [在 GitHub 上查看完整演示](https://github.com/DHTMLX/angular-scheduler-demo)。

## XSS、CSRF 与 SQL 注入攻击 {#xss-csrf-and-sql-injection-attacks}

请注意，Scheduler 无法提供防范各种威胁（例如 SQL 注入、
XSS 和 CSRF 攻击）的手段。保障应用安全的责任在于实现后端的开发者。

请阅读 [应用安全](guides/app-security.md) 一文，了解该组件最容易受攻击的环节，以及可以采取哪些措施来提高应用的安全性。
