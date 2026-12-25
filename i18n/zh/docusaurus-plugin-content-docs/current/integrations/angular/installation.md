---
title: 安装 Angular Scheduler
sidebar_label: 安装
description: "如何通过 npm 或 yarn 安装 Angular Scheduler 的评估版或专业版。"
---

# 安装 Angular Scheduler

Angular Scheduler 提供两种发行版：

1. **评估版**：可在 npm 上公开获取，带有试用水印，并可选择搭配免费评估期，在评估期内可获得技术支持。
2. **专业版（商业版）**：可从 DHTMLX 私有 npm 仓库获取，适用于生产环境。

两个包提供相同的包装器 API。

## 安装评估包（公共 npm） {#install-the-evaluation-package-public-npm}

评估版可在 npm 上通过 [@dhtmlx/trial-angular-scheduler](https://www.npmjs.com/package/@dhtmlx/trial-angular-scheduler) 获取：

~~~bash
npm install @dhtmlx/trial-angular-scheduler
~~~

或使用 Yarn：

~~~bash
yarn add @dhtmlx/trial-angular-scheduler
~~~

此版本功能完整，但会显示一条提示，说明库正在评估模式下运行。

## 安装专业包（私有 npm） {#install-the-professional-package-private-npm}

专业版用于生产应用，包含商业许可以及完整的技术支持。

获得商业许可后，你可以在 [客户专区](https://dhtmlx.com/clients/) 中生成私有 npm 凭据。

生成登录名和密码后，配置 npm：

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
npm login --registry=https://npm.dhtmlx.com --scope=@dhx --auth-type=legacy
~~~

然后安装专业包：

~~~bash
npm install @dhx/angular-scheduler
~~~

或使用 Yarn：

~~~bash
yarn add @dhx/angular-scheduler
~~~

## Angular 项目要求 {#angular-project-requirements}

包装器的对等依赖目前要求如下：

- `@angular/common >= 19.0.0`
- `@angular/core >= 19.0.0`
- `rxjs >= 6.0.0`


## 导入对照表 {#import-matrix}

请使用与你所安装包渠道相匹配的导入方式。

| 包 | 组件导入 | CSS 导入 |
| --- | --- | --- |
| `@dhtmlx/trial-angular-scheduler` | `import { DhxSchedulerComponent } from "@dhtmlx/trial-angular-scheduler";` | `@import "@dhtmlx/trial-angular-scheduler/dist/angular-scheduler.css";` |
| `@dhx/angular-scheduler` | `import { DhxSchedulerComponent } from "@dhx/angular-scheduler";` | `@import "@dhx/angular-scheduler/dist/angular-scheduler.css";` |

将 CSS 导入添加到全局 Angular 样式中（例如 `src/styles.css`）。

对于 Angular 应用，这是推荐的默认做法，因为 Scheduler 样式是库级别的全局样式，不需要 Angular 组件作用域。

## 全局导入与组件样式导入 {#global-vs-component-css-import}

- **全局导入**：在 `src/styles.css` 中导入上表中的包装器 CSS 路径（或将其注册到 `angular.json` `styles` 中）。无需特殊的组件封装设置。
- **组件样式表导入**：你可以在组件的 `styleUrl` 中导入相同的 CSS，但 Angular 默认的 `ViewEncapsulation.Emulated` 可能会限定选择器的作用范围，导致 Scheduler 内部 `.dhx-*` 样式或覆盖无法按预期生效。

如果你在组件样式表中导入 Scheduler CSS，或在该样式表中为 Scheduler 内部类（例如 `.dhx-scheduler-root`）定义覆盖样式，请设置：

~~~ts
import { Component, ViewEncapsulation } from '@angular/core';

@Component({
  // ...
  encapsulation: ViewEncapsulation.None,
})
export class SchedulerPageComponent {}
~~~

组件导入方式主要适用于自包含的演示或示例。对于生产应用，建议使用全局导入。

## 从试用包迁移到专业包 {#moving-from-the-trial-package-to-the-professional-one}

大多数项目先使用试用包，待原型获得批准并取得商业许可后再切换。两个包共享相同的 API，因此迁移主要是机械性的操作：更换包名、更换 CSS 导入并重新安装。

按上文配置好私有仓库后，请更新代码中的每一处导入：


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

在项目中搜索 `@dhtmlx/trial-angular-scheduler` 的所有剩余引用，包括 CSS 导入路径，因为该路径最容易被遗漏。在 `package.json` 中替换依赖，然后 `npm install` 并运行应用。如果水印已消失且界面其他部分的行为保持一致，则说明迁移完成。

## 在 CI 或共享构建环境中使用仓库 {#using-the-registry-from-ci-or-shared-build-environments}

`npm login` 在开发者本机上运行良好，但 CI 运行器和其他共享构建环境通常无法进行交互式登录。对于这些环境，请在已登录的机器上生成非交互式访问令牌：


~~~bash
npm token create --registry=https://npm.dhtmlx.com
~~~

npm 会提示输入密码。请使用登录私有仓库时所用的密码，即客户专区中的密码。

令牌只会在终端输出中显示一次，请在关闭会话前复制，因为之后无法再次获取。然后通过构建可以读取的 `.npmrc` 文件暴露该令牌：


~~~ini
@dhx:registry=https://npm.dhtmlx.com
//npm.dhtmlx.com/:_authToken=${DHTMLX_NPM_TOKEN}
~~~

在 CI 平台（GitHub Actions、GitLab 等）中将 `DHTMLX_NPM_TOKEN` 设置为密钥，以确保令牌永远不会被提交。Docker 构建也可以采用同样的方式：在构建时注入令牌，而不是将其写入镜像。

如果 `npm install` 在 CI 上对 `npm.dhtmlx.com` 请求返回 401 或 403，说明密钥缺失或已过期，或者 `.npmrc` 文件不在 npm 预期的位置（项目根目录是最安全的位置）。


## 接下来阅读 {#what-to-read-next}

- [Angular Scheduler 快速入门](integrations/angular/quick-start.md)
- [Angular Scheduler 概览](integrations/angular/overview.md)
- [配置参考](integrations/angular/configuration-props.md)
