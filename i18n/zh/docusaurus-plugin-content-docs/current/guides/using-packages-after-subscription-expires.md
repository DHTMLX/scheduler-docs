---
title: "订阅到期后使用软件包"
sidebar_label: "订阅到期后使用软件包"
description: "订阅到期后，您对付费 DHTMLX @dhx Scheduler npm 软件包的访问会怎样，以及如何备份这些软件包。"
---

# 订阅到期后使用软件包

付费 Scheduler 软件包（商业 JavaScript 库 `@dhx/scheduler` 和 React 封装 `@dhx/react-scheduler`）托管在私有仓库 `https://npm.dhtmlx.com` 上。订阅到期后，您在该仓库中的账户仍保持有效：您仍可登录，并安装订阅有效期间可访问的软件包版本。若要获取新版本，请续订订阅。

您许可证下有权使用的版本仍归您使用。本地备份是可选的，它使您无需访问 `npm.dhtmlx.com` 即可安装这些版本，例如在离线构建环境中，或从您自己的仓库安装。

:::note
这仅适用于付费的 `@dhx` 软件包。公共的 `dhtmlx-scheduler`（标准版）和 `@dhtmlx/trial-*`（评估版）软件包位于公共 npm 仓库中，不受影响。
:::

## 备份您的软件包

### 1. 将软件包安装到临时项目中

~~~bash
mkdir dhtmlx-backup
cd dhtmlx-backup
npm init -y
npm install <your-dhtmlx-packages>   # 例如 npm install @dhx/scheduler @dhx/react-scheduler
~~~

### 2. 打包每个库

已安装的库位于 `node_modules/@dhx` 中。对于要保留的每个软件包，运行 `npm pack`：

~~~bash
cd node_modules/@dhx/<package-name>
npm pack
~~~

这会在当前目录生成一个 `.tgz` 文件（例如 `dhx-scheduler-9.0.10.tgz`）。将生成的 `.tgz` 文件复制到安全位置，例如项目中的 `./lib/` 文件夹。

## 使用备份的软件包

在项目的 `package.json` 中引用本地 `.tgz` 文件，而不是注册表：

~~~json
"dependencies": {
  "@dhx/scheduler": "file:./lib/dhx-scheduler-9.0.10.tgz"
}
~~~

然后照常运行 `npm install`。npm 会从本地文件解析依赖，因此无需访问注册表。

## 发布到您自己的私有仓库

如果您维护自己的 npm 仓库，可以将备份的软件包重新发布到该仓库，而不是引用本地文件。将软件包解压到新文件夹中（或从 `node_modules/@dhx/<package-name>` 复制），打开其 `package.json`，并将 `publishConfig` 指向您的仓库：

~~~json
"publishConfig": {
  "registry": "https://your.registry.example.com"
}
~~~

然后发布：

~~~bash
npm publish
~~~

## 如果您无法访问软件包

如果您无法登录 `npm.dhtmlx.com` 或安装您有权使用的版本，请发送邮件至 [info@dhtmlx.com](mailto:info@dhtmlx.com)，我们会向您发送您有权使用的最新版本。
