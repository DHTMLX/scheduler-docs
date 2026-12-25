---
title: "多用户"
sidebar_label: "多用户"
---

# 多用户

本指南介绍一种处理由不同用户或资源拥有的事件的现代方法。核心思路是在每个事件中存储 owner 字段，在服务器端强制执行权限，并在客户端体现归属关系。

## 数据模型 {#data-model}

为事件数据添加 owner 字段，例如 `ownerId`。它可以表示用户、团队或任何用于访问控制的资源。

## 客户端设置 {#client-side-setup}

使用单一数据端点和 DataProcessor，并在创建事件时分配归属。这样可以确保新记录的归属保持一致。

~~~js
const CURRENT_USER_ID = 1;

scheduler.init("scheduler_here", new Date(), "month");
scheduler.load("/api/events");

const dp = scheduler.createDataProcessor({
    url: "/api/events",
    mode: "REST"
});

scheduler.attachEvent("onEventCreated", function(id){
    const ev = scheduler.getEvent(id);
    ev.ownerId = CURRENT_USER_ID;
});
~~~

有关 DataProcessor 的详细设置，请参阅 [服务器端集成](guides/server-integration.md) 和 [createDataProcessor](api/method/createdataprocessor.md)。

## 按归属设置样式 {#styling-by-owner}

要在视觉上区分归属，请使用 [event_class](api/template/event_class.md) 模板并定义 CSS 类，具体方法见 [自定义事件的颜色](guides/custom-events-color.md)。

~~~js
scheduler.templates.event_class = function(start, end, ev){
    if (ev.ownerId === CURRENT_USER_ID) return "event_owner_current";
    return "event_owner_other";
};
~~~

~~~css
.event_owner_current {
    --dhx-scheduler-event-background: #3f7cff;
    --dhx-scheduler-event-color: #ffffff;
}

.event_owner_other {
    --dhx-scheduler-event-background: #e6e9f2;
    --dhx-scheduler-event-color: #1b1f2a;
}
~~~

## 只读权限强制执行 {#read-only-enforcement}

服务器必须通过为当前用户过滤数据，并拒绝对非其拥有事件的更新，来强制执行权限。在客户端，您还可以阻止对非自有事件的编辑，例如设置 `event.readonly = true` 并启用 [readonly](guides/readonly.md) 扩展，或使用事件处理程序在用户尝试编辑非自有事件时返回 `false`。

有关创建时的归属分配，请参阅 [onEventCreated](api/event/oneventcreated.md)。
