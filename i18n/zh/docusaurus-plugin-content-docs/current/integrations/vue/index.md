---
title: "Vue Scheduler"
sidebar_label: Vue Scheduler
description: "使用官方封装在 Vue 中安装、配置和使用 DHTMLX Scheduler。"
image: /img/frameworks/vue.png
---

Vue Scheduler 是 DHTMLX Scheduler 的官方 Vue 封装。它面向 Vue 3，在保留对 Scheduler API 完整访问能力的同时，提供了更适合 Vue 的 props、事件和组合式函数。

## 封装提供的功能 {#what-you-get-with-the-wrapper}

- 通过 props 进行声明式设置（`events`、`date`、`view`、`config`、`templates`、`plugins`、`theme`、`locale`、`markers`、`views`、`xy` 和 `filter`。）
- 事件数据同步
- 通过 `on<EventName>` props 进行 Scheduler 事件绑定
- 通过 `@ready` 提供的 Vue 生命周期入口
- 通过组件 ref 访问底层的 `instance`
- 用于常见封装工作流的类型化辅助工厂和组合式函数

~~~vue
<script setup lang="ts">
import VueScheduler from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";
</script>

<template>
  <div :style="{ height: '600px' }">
    <VueScheduler :events="events" />
  </div>
</template>
~~~

如果您想先了解架构和功能概览，请阅读 [Vue Scheduler 概览](integrations/vue/overview.md)。

## 推荐学习路径 {#recommended-learning-path}

如果您是封装的新用户，请按以下顺序学习：

1. [安装](integrations/vue/installation.md)：选择安装渠道并了解导入方式
2. [快速入门](integrations/vue/quick-start.md)：渲染您的第一个 Scheduler
3. [配置参考](integrations/vue/configuration-props.md)：查看 prop 和回调的详细信息
4. [Vue Scheduler 中的数据绑定与状态管理](integrations/vue/state/state-management-basics.md)：选择数据归属模型
5. [在 Vue Scheduler 中使用 Pinia](integrations/vue/state/pinia.md)：了解基于 store 的实现方式
6. [Vue Scheduler 自定义](integrations/vue/customization-patterns.md)：了解模板、lightbox、配置和主题

## 封装与底层 JS 集成的对比 {#wrapper-vs-low-level-js-integration}

根据您希望自行管理多少生命周期和同步逻辑来选择集成方式。

- 使用**官方封装**（`@dhtmlx/trial-vue-scheduler` 或 `@dhx/vue-scheduler`），获得 Vue props/事件、封装管理的同步以及类型化的辅助 API。
- 仅当您希望直接控制实例生命周期并手动编排 API 调用时，才使用**底层 JS 集成**。

如需底层方式，请参阅 [dhtmlxScheduler 与 Vue.js 集成指南（底层集成）](integrations/vue/js-scheduler-vue.md)。

## 数据与状态管理入口 {#data-and-state-management-entry-point}

如果您已确定需要与 store 或后端同步，请从状态管理章节开始：

- [数据与状态管理](integrations/vue/state.md)
- [Vue Scheduler 中的数据绑定与状态管理](integrations/vue/state/state-management-basics.md)
- [在 Vue Scheduler 中使用 Pinia](integrations/vue/state/pinia.md)

## 示例与评估资源 {#examples-and-evaluation-resources}

浏览公开的 Vue Scheduler 示例，获取封装的可运行演示：

- [在线演示](https://dhtmlx.github.io/vue-scheduler-examples/)：在浏览器中运行的全部封装功能
- [GitHub 仓库](https://github.com/DHTMLX/vue-scheduler-examples)：概览中引用的所有示例的源代码

最小化的入门项目（每个项目只包含一项封装功能）：

- [vue-scheduler-quick-start](https://github.com/DHTMLX/vue-scheduler-quick-start)：最简单的设置，与 [快速入门](integrations/vue/quick-start.md) 一致
- [vue-scheduler-pinia-starter](https://github.com/DHTMLX/vue-scheduler-pinia-starter)：使用 Pinia store，并包含 `batchSave` 与 store 级撤销/重做，与 [Pinia 教程](integrations/vue/state/pinia.md) 一致

如果您正在评估 Vue Scheduler，评估页面可在评估期内提供技术支持。请参阅 [安装](integrations/vue/installation.md)。