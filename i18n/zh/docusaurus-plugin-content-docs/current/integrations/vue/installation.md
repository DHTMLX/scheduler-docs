---
title: 安装 Vue Scheduler
sidebar_label: 安装
description: "如何通过 npm 或 yarn 安装 Vue Scheduler 的评估版或专业版。"
---

# 安装 Vue Scheduler

Vue Scheduler 提供两种发行版：

1. **评估版**可在 npm 上公开获取，带有试用水印，并可选择搭配免费的评估期，评估期内可获得技术支持。
2. **专业版（商业版）**可从 DHTMLX 私有 npm 仓库获取，适用于生产环境。

两个包包含相同的 API。

## 前提条件 {#prerequisites}

- Vue 3 项目（或计划添加 Vue 3 的项目）
- 已安装 Node.js
- 可用的 npm 或 Yarn
- DHTMLX 私有 npm 访问权限（仅专业版包需要）

## 安装评估包（公共 npm） {#install-the-evaluation-package-public-npm}

评估版构建可在 npm 上获取，包名为 [@dhtmlx/trial-vue-scheduler](https://www.npmjs.com/package/@dhtmlx/trial-vue-scheduler)：

~~~bash
npm install @dhtmlx/trial-vue-scheduler
~~~

或使用 Yarn:

~~~bash
yarn add @dhtmlx/trial-vue-scheduler
~~~

此构建功能完整，但会显示一条提示，说明库正运行在评估模式下。

### 可选：开启完整评估期（推荐） {#optional-start-a-full-evaluation-period-recommended}

虽然评估包无限制地安装，您也可以通过网站开启正式评估：[https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml)。

开启正式评估后，您可以在试用期内获得免费技术支持。

**下载离线示例（zip）**

评估表单还提供可下载的 ZIP 文件，其中包含可离线使用的示例。

您还可以在官方 GitHub 上查看 [GitHub 上的 Vue Scheduler 演示](https://github.com/DHTMLX/?q=vue-scheduler&type=all&language=&sort=)，探索更多示例和演示项目。

## 安装专业版包（私有 npm） {#install-the-professional-package-private-npm}

专业版用于生产应用，包含商业授权以及完整的技术支持。

获得商业许可后，请在 [客户专区](https://dhtmlx.com/clients/) 中生成私有 npm 凭据。

配置 npm:

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
npm login --registry=https://npm.dhtmlx.com --scope=@dhx --auth-type=legacy
~~~

然后安装专业版包：

~~~bash
npm install @dhx/vue-scheduler
~~~

或使用 Yarn:

~~~bash
yarn add @dhx/vue-scheduler
~~~

## 使用匹配的导入 {#use-the-matching-imports}

请使用与您所安装的包相匹配的导入方式。

| 包 | 组件导入 | CSS 导入 |
| --- | --- | --- |
| `@dhtmlx/trial-vue-scheduler` | `import { VueScheduler } from "@dhtmlx/trial-vue-scheduler";` | `import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";` |
| `@dhx/vue-scheduler` | `import { VueScheduler } from "@dhx/vue-scheduler";` | `import "@dhx/vue-scheduler/dist/vue-scheduler.css";` |

## 检查版本要求 {#check-version-requirements}

封装的对等依赖：

- `vue >= 3.2.25`

## 从试用包迁移到商业版 {#moving-from-the-trial-package-to-the-commercial-one}

大多数项目先使用试用包，待原型获批且商业许可到位后再切换。两个包共享相同的 API，因此迁移基本上是机械性的：替换包名、替换 CSS 导入，然后重新安装。

按上文所示配置好私有仓库后，请更新代码中的每一处导入：

~~~ts
// before
import { VueScheduler } from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

// after
import { VueScheduler } from "@dhx/vue-scheduler";
import "@dhx/vue-scheduler/dist/vue-scheduler.css";
~~~

在项目中搜索其余所有对 `@dhtmlx/trial-vue-scheduler` 的引用（包括 CSS 导入路径）。在 `package.json` 中替换依赖，然后重新安装并运行应用。

### 在 CI 或共享构建环境中使用仓库 {#using-the-registry-from-ci-or-shared-build-environments}

`npm login` 在开发者机器上运行良好，但 CI 运行器和其他共享构建环境通常无法进行交互式登录。对于这些环境，请在已登录的机器上生成非交互式访问令牌：

~~~bash
npm token create --registry=https://npm.dhtmlx.com
~~~

npm 将提示输入密码。请使用登录私有仓库时所用的同一密码，即客户区中的密码。

令牌只会在终端输出中显示一次，请在关闭会话之前复制，因为之后无法再次获取。然后通过 `.npmrc` 文件暴露该令牌，供构建过程读取：


~~~ini
@dhx:registry=https://npm.dhtmlx.com
//npm.dhtmlx.com/:_authToken=${DHTMLX_NPM_TOKEN}
~~~

在 CI 提供商（GitHub Actions、GitLab 等）中将 `DHTMLX_NPM_TOKEN` 设为机密，确保令牌永远不会被提交。同样的做法也适用于 Docker 构建：在构建时注入令牌，而不是将其嵌入镜像中。

如果 `npm install` 在 CI 上针对 `npm.dhtmlx.com` 返回 401 或 403，则说明机密缺失、已过期，或 `.npmrc` 文件不在 npm 预期的位置（项目根目录是最安全的位置）。

## 接下来阅读 {#what-to-read-next}

- [Vue Scheduler 快速入门](integrations/vue/quick-start.md)
- [Vue Scheduler 概览](integrations/vue/overview.md)
- [配置参考](integrations/vue/configuration-props.md)
