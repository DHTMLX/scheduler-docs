---
title: "React Scheduler Lovable 入门演练"
sidebar_label: "Lovable 入门演练"
description: "使用固定的提示词序列和 Supabase 后端，在 Lovable 中复现 DHTMLX React Scheduler 资源预订演示"
---

# React Scheduler Lovable 入门演练

本指南介绍如何在你自己的 Lovable 工作区中复现 [React Scheduler Lovable Starter](https://github.com/DHTMLX/react-scheduler-lovable-starter)——一个带有 Supabase 后端的资源预订应用。已发布的仓库及其 [`docs/`](https://github.com/DHTMLX/react-scheduler-lovable-starter/tree/main/docs) 文件夹是权威来源；本页是入口，说明各部分如何协同工作。

## 完成后你将获得什么 {#what-you-get-at-the-end}

一个可运行的应用，具备以下功能：

- 带路由的应用外壳（Dashboard、Calendar、Resources、Reports、Settings）
- 用于资源预订的 Scheduler Timeline 工作区
- 从 Supabase 加载的、按地点限定的资源和预订
- 持久化的预订 CRUD
- 支持重复预订，包括系列行、例外行和已删除发生项的墓碑记录
- 状态、资源和类型筛选器
- 针对创建、更新和删除操作的撤销/重做
- 按资源高亮显示的业务时间
- 同一资源上重叠预订的冲突阻止
- 超出工作时间的警告
- 仅用于演示的角色模型（viewer / scheduler / admin）
- Supabase 架构、演示策略和种子数据

该入门项目面向 Lovable 技术栈：React 19 + TypeScript + Vite + TanStack Start + TanStack Router + Tailwind + shadcn/ui，并在此基础上添加 TanStack Query、Zustand、Supabase 和 DHTMLX React Scheduler。

## 前提条件 {#prerequisites}

- 一个 Lovable 账户
- 一个 Supabase 项目（免费套餐即可）
- 可选：如果你计划在本地运行结果，需要 Node.js 19+ 和 npm

## 使用此方案的两种方式 {#two-ways-to-use-the-recipe}

[`docs/`](https://github.com/DHTMLX/react-scheduler-lovable-starter/tree/main/docs) 文件夹面向两类读者：

1. **从头复现构建。** 按顺序将提示词发送给 Lovable。你将得到相同的应用外壳、Scheduler Timeline 配置、Supabase 架构和预订工作流。如果你希望学习这一模式，推荐采用此路径。
2. **将已发布的仓库用作起始模板。** 克隆 GitHub 仓库，将其指向你自己的 Supabase 项目，并完全跳过 Lovable 提示词。如果你只想快速获得一个可运行的入门项目，这种方式更快。

## 在 Lovable 中复现构建 {#reproducing-the-build-in-lovable}

完整的提示词序列位于 <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/00-build-plan.md">docs/00-build-plan.md</a>。大致流程如下：

1. 运行提示词 <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/01-create-app-shell.md">01-create-app-shell.md</a>，以搭建路由、导航、占位页面和项目架构文件。
2. 将 <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/00-knowledge.md">00-knowledge.md</a> 的内容粘贴到你的 Lovable 项目知识库中。这会锁定 React Scheduler 包名、CSS 导入、显式容器高度、日期处理规则、重复事件规则、Timeline 设置以及 Supabase 映射边界。
3. 在步骤 03 之前确定你的后端。入门项目使用 Supabase。如果你想要不依赖后端的变体，可以跳过 Supabase 步骤，仅保留模拟数据。
4. 按顺序从 `02` 运行其余提示词直至 `11`。每个提示词涵盖一个功能领域：Scheduler 核心、Supabase 读取路径、CRUD、权限、浏览器验证、Scheduler 体验、冲突检查、最终验证、事件样式以及次要应用页面。

一次典型运行会在 11 个提示词规模的步骤中生成一个可运行的应用。确切的提示词及其范围都纳入了仓库的版本控制。

## 可能需要的手动修复 {#manual-fixes-you-may-need}

生成的代码很少一次就完美，尤其是在 Scheduler 持久化和 Timeline 行为方面。仓库在 <a href="https://github.com/DHTMLX/react-scheduler-lovable-starter/blob/main/docs/00-manual-edits.md">docs/00-manual-edits.md</a> 中记录了原始构建过程中应用的每一处手动编辑。请将该文件既视为已知问题列表，也视为一个示例：当生成的输出偏离期望模式时，如何保留你自己的 Lovable 构建日志。

目前记录的修复涵盖：CRUD 边界处的 Scheduler 日期规范化、撤销/重做 ID 协调、Timeline 存储同步，以及重复事件持久化。

## Supabase 设置 {#supabase-setup}

仓库中的 [`db/`](https://github.com/DHTMLX/react-scheduler-lovable-starter/tree/main/db) 文件夹包含架构和确定性种子数据，以有序 SQL 文件的形式提供。请在 Supabase SQL 编辑器中按顺序执行这些文件，然后从项目设置中填写 Vite 和服务器端的环境变量。

本地开发时，将 `.env.example` 复制为 `.env`，并设置：

- `VITE_APP_SUPABASE_URL`
- `VITE_APP_SUPABASE_PUBLISHABLE_KEY`
- `APP_SUPABASE_URL`
- `APP_SUPABASE_SERVICE_ROLE_KEY`

浏览器客户端读取 `VITE_APP_*` 值。服务器客户端使用 service role key 执行服务器端的创建、更新和删除操作。

该架构支持多个地点、按地点限定的资源、演示用户和 Scheduler 事件。`events` 表将普通预订、重复系列行、修改过的发生项以及已删除发生项的墓碑记录存储在同一张表中。

## 投入生产 {#going-to-production}

入门项目使用公开的试用包 `@dhtmlx/trial-react-scheduler`。当原型获准用于生产时，请按照官方 [DHTMLX React Scheduler 安装指南](https://docs.dhtmlx.com/scheduler/integrations/react/installation/)切换到商业版 React Scheduler 包。

入门项目中的权限仅用于演示。在向最终用户开放应用之前，请将演示身份流程替换为真正的身份验证。

## 接下来阅读什么 {#what-to-read-next}

- [DHTMLX MCP 服务器](/integrations/ai-tools/mcp-server/)——将 MCP 连接到 Lovable，以获取准确的 API 参考
- [安装 React Scheduler](/integrations/react/installation/)——私有注册表设置以及从试用版切换到商业版包
- [React Scheduler 概览](/integrations/react/overview/)——底层组件参考
