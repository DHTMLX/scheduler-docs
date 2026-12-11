---
title: "dhtmlxScheduler 与 Vue.js 集成指南"
sidebar_label: "底层集成"
description: "在不使用官方 Vue 封装的情况下，在 Vue 应用中使用 JS DHTMLX Scheduler 的分步指南。"
---

# dhtmlxScheduler 与 Vue.js 集成指南

:::note
本教程介绍如何在 Vue 应用中直接使用 JS DHTMLX Scheduler 包，而不使用官方封装。

如果您需要 Vue props/事件、由封装管理的同步以及封装提供的组合式函数，请改用 [Vue Scheduler](integrations/vue.md)。
:::

本页面介绍底层集成方式：您需要自行初始化并管理 Scheduler 实例。

## 前提条件

- 已安装 Node.js
- 具备 Vue 3 的基础知识（组件、refs、生命周期钩子）
- 一个 Vue 3 项目（本教程介绍如何使用 Vite 创建）

## 创建 Vue 项目

使用 Vite 创建 Vue 3 应用：

~~~bash
npm create vue@latest scheduler-vue-app
cd scheduler-vue-app
~~~

安装依赖并启动一次开发服务器，以确认项目可以正常运行：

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

现在，您的 Vue 项目应运行在 **http://localhost:5173** 上。

![Scheduler Vue.js 应用运行效果](/img/scheduler_vue_app_run.png)

## 创建 Scheduler

接下来获取 DHTMLX Scheduler 代码。首先，在命令行中按 **Ctrl+C** 停止应用。然后继续安装 Scheduler 包。


## 第一步：安装包

该库的 PRO 版本可通过 **npm/yarn** 从我们的私有仓库安装，请按照
[此说明](guides/installation.md#npm---evaluation-and-pro-versions) 获取访问权限。

获得 Scheduler 的 Evaluation 版本后，可使用以下命令安装：

- 使用 npm:

~~~
npm install @dhx/trial-scheduler
~~~

- 使用 yarn:

~~~
yarn add @dhx/trial-scheduler
~~~

另外，由于库的 zip 包结构为 **npm** 模块，您也可以
[从本地文件夹安装](guides/installation.md#installing-the-package-from-a-local-folder)。

## 第二步：创建组件

现在创建一个 Vue 组件，将 Scheduler 添加到应用中。在 ***src/components/*** 目录下新建一个文件，并将其命名为 ***Scheduler.vue***。

### 导入源文件

打开新建的 ***Scheduler.vue*** 文件，并导入 Scheduler 源文件。请注意：

- 如果您是从本地文件夹安装的 Scheduler 包，导入路径应如下所示：


~~~js title="Scheduler.vue"
import { Scheduler } from "dhtmlx-scheduler";
…
<style>
  @import "@dhtmlx-scheduler/codebase/dhtmlxscheduler.css";
</style>
~~~

- 如果您选择安装 trial 版本，导入路径应如下所示：

~~~js title="Scheduler.vue"
import { Scheduler } from "@dhx/trial-scheduler";
…
<style>
  @import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";
</style>
~~~

本教程将使用 Scheduler 的 **trial** 版本。

### 设置容器并添加 Scheduler

要在页面上显示 Scheduler，需要设置用于渲染组件的容器。请参考以下代码：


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

如果希望 Scheduler 容器占满整个 body 区域，请移除 ***src/assets*** 文件夹中 ***main.css*** 文件的默认样式，并添加以下样式：


~~~css  title="src/assets/main.css"
#app {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

## 第三步：将 Scheduler 添加到应用

现在将组件添加到应用中。打开 ***src/App.vue***，用 Scheduler 组件替换默认内容，插入以下代码：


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

之后启动应用，页面上应显示一个空的 Scheduler:

![Scheduler Vue 初始化](/img/scheduler_init.png)

## 第四步：提供数据

要在 Scheduler 中显示数据，需要提供数据集。在 ***src/*** 目录中创建 ***data.js*** 文件，并在其中添加一些数据：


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

需要在 ***App.vue*** 中向 Scheduler 组件[传递 props（即我们的数据）](https://vuejs.org/guide/components/props.html):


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

然后，在 Scheduler 组件中，于 **scheduler.parse()** 方法里使用 props:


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

现在重新打开应用页面，您应该能看到带有事件的 Scheduler:

![Scheduler Vue 事件](/img/scheduler_events.png)

## 第五步：保存数据

要捕获 Scheduler 中所做的更改，可以使用 [dataProcessor](https://docs.dhtmlx.com/dataprocessor__index.html) 处理器，它用于与服务器端后端“通信”。该处理器可以声明为函数，也可以声明为路由对象。dhtmlxScheduler 接受处理器返回的 Promise 响应，因此 Scheduler 能够正确处理操作的完成。

您可以通过 **createDataProcessor()** API 方法创建 **DataProcessor**，并像这样捕获更改：

~~~
scheduler.createDataProcessor(function(entity, action, data, id) {​
    scheduler.message(`${​entity} ${​action}`);
});
~~~

如果您的服务在创建新记录后会更改事件 ID（通常情况如此），请确保 Promise 返回包含 **(id: databaseId)** 或 **(tid: databaseId)** 的对象，以便 Scheduler 将新的数据库 ID 应用到该记录上。有关服务器端的更多信息，请参阅[服务器端集成](guides/server-integration.md)。

至此，Vue Scheduler 已准备就绪。欢迎在 GitHub 上查看[完整演示](https://github.com/DHTMLX/vue-scheduler-demo)。


## XSS、CSRF 及 SQL 注入攻击

请注意，Scheduler 本身不提供对 SQL 注入、XSS 或 CSRF 攻击的防护。确保应用安全是开发者的责任，尤其是后端实现时。

请参考 [应用安全](guides/app-security.md) 文章，了解组件的潜在风险点及提升应用安全性的措施。
