---
title: "安装 Scheduler 的方法"
sidebar_label: "安装 Scheduler 的方法"
---

# 安装 Scheduler 的方法

您可以使用 [npm](https://www.npmjs.com/) 包管理器将 dhtmlxScheduler 包安装到您的项目中。

也可以通过 CDN 引入所需的 JS 和 CSS 文件。

:::tip 使用前端框架？
如果您使用 React、Angular 或 Vue 进行开发，请使用专用的封装包及其安装指南，而不是核心库：

- [React Scheduler 安装](integrations/react/installation.md)
- [Angular Scheduler 安装](integrations/angular/installation.md)
- [Vue Scheduler 安装](integrations/vue/installation.md)

本指南其余部分介绍核心 JavaScript 库。
:::

## npm - 评估版和专业版 {#npm---evaluation-and-pro-versions}

评估版和专业版构建发布在私有 DHTMLX npm 仓库的 `@dhx` 作用域下。请先将 `@dhx` 作用域指向该仓库：

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
~~~

**专业评估版**

评估构建功能完备，但会显示水印，表明其运行在评估模式下。使用 npm 安装：

~~~bash
npm install @dhx/trial-scheduler
~~~

您也可以在[官网开启正式评估](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml)。正式评估在 30 天评估期内提供免费技术支持，并包含可下载的离线示例。

**专业版**

专业版面向生产环境，需要有效的商业许可证。获得许可证后，请在 [Client's Area](https://dhtmlx.com/clients/) 中生成 npm 凭据，并登录仓库：

~~~bash
npm login --registry=https://npm.dhtmlx.com --scope=@dhx
~~~

然后安装该包：

~~~bash
npm install @dhx/scheduler
~~~

订阅到期后，您仍可安装订阅有效期内可用的包版本。如需获取新版本，请续订订阅。参见[订阅到期后使用软件包](guides/using-packages-after-subscription-expires.md)。

## 从试用包切换到商业版

大多数项目先使用评估包，待商业许可证生效后再切换。两个包共享相同的 API，因此切换主要是机械性操作：

1. [配置私有仓库并登录](#npm---evaluation-and-pro-versions)，使用您的商业凭据。
2. 在 `package.json` 中，将 `@dhx/trial-scheduler` 依赖替换为 `@dhx/scheduler`（保留所需版本）。
3. 将代码中所有 `@dhx/trial-scheduler` 引用更新为 `@dhx/scheduler`，包括单独导入样式表的情况（如果您的项目中单独导入了 CSS）。
4. 运行 `npm install` 并重新构建。

在项目中搜索残留的 `@dhx/trial-scheduler` 引用，其中 CSS 导入最容易被遗漏。若要验证评估版文件已全部移除，请参见[卸载试用版](#uninstall-trial-version)。水印消失且 UI 行为一致后，切换即完成。

## npm - 标准免费版 {#npmstandardfreeversion}

Scheduler 的标准版可以通过以下命令从 [npmjs.com](https://www.npmjs.com/package/dhtmlx-scheduler) 安装:

~~~html
npm install dhtmlx-scheduler
~~~

:::note
只有 Scheduler 的标准版可在 [npmjs.com](https://www.npmjs.com/package/dhtmlx-scheduler) 获取
:::

## CDN {#cdn}

通过 CDN 引入 JS 和 CSS 文件，只需直接链接到 **dhtmlxscheduler.js** 和 **dhtmlxscheduler.css** 文件:

~~~html
<link rel="stylesheet" href="https://cdn.dhtmlx.com/scheduler/edge/dhtmlxscheduler.css" 
    type="text/css"> 
<script src="https://cdn.dhtmlx.com/scheduler/edge/dhtmlxscheduler.js" 
    type="text/javascript"></script>  
~~~

不同 dhtmlxScheduler 版本的 CDN 链接完整列表可在[单独的文章](guides/cdn-links-list.md)中查看。

## 下载软件包

### 标准版

[下载 dhtmlxScheduler 免费标准版的软件包](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml)。

### PRO 版本

如果您拥有组件的 PRO 版本，请前往 [Client Area](https://dhtmlx.com/clients/) 并从那里下载 PRO 软件包。

无论是哪个版本，请将下载的软件包解压到项目的某个文件夹中。然后在页面中引入 **dhtmlxscheduler.js** 和 **dhtmlxscheduler.css** 文件。请确保这些文件的相对路径正确：

~~~html
<script type="text/javascript" src="codebase/dhtmlxscheduler.js"></script>
<link rel="stylesheet" href="codebase/dhtmlxscheduler.css">
~~~

## 将 PRO 版本添加到项目中 {#adding-pro-edition-into-project}

所有公共渠道（CDN 和 npm）提供的都是采用 GPL 许可证分发的标准版组件。专业版和评估版通过上述[私有 npm 仓库](#npm---evaluation-and-pro-versions)安装。如果无法使用该方式，您还可以通过以下两种方法将 Pro 版本添加到您的项目中:

- 手动将 Pro 版本添加到项目中
- 通过本地目录使用 npm 安装 Pro 版本

### **安装 Pro 版本**

:::note
安装 Pro 版本的 Scheduler 之前，您应先[卸载试用版软件包](#uninstall-trial-version)（如果已安装）
:::

### 从本地文件夹安装包 {#installing-the-package-from-a-local-folder}

使用 **npm** 时，可以通过 [`npm install ./local_path`](https://docs.npmjs.com/cli/install/) 或 [`npm link`](https://docs.npmjs.com/cli/link/) 命令从本地文件夹安装 Pro 包。
以下是两种方法的详细步骤:

#### npm install

1. 将 Scheduler 包复制到本地目录
2. 切换到您的项目目录
3. 运行 `npm install ../scheduler-local-package-path`

#### npm link

1. 将 Scheduler 包复制到本地目录
2. 在包文件夹内运行 `npm link`
3. 切换到您的项目目录
4. 运行 `npm link dhtmlx-scheduler`

如需详细比较 dhtmlxScheduler 的标准版与 PRO 版，请参阅相关文档 [Standard vs PRO Library Versions](guides/editions-comparison.md)。

### **卸载试用版** {#uninstall-trial-version}

正确的做法是先删除试用版软件包:

~~~js
npm uninstall @dhx/trial-scheduler
~~~

然后需要仔细检查您的应用各处是否仍存在 *dhtmlxscheduler.js* 文件。

**对于 Linux 和 macOS**，可以在终端中使用以下命令:

~~~js
grep -rin "dhtmlxScheduler v"
grep -rin evaluation
~~~

**对于 Windows**，可以在命令行中使用以下命令:

~~~js
findstr /mis "dhtmlxScheduler v" path_to_your_app\*
findstr /mis "evaluation" path_to_your_app\*
~~~

之后即可按上文所述安装 Pro 版本的 Scheduler。
