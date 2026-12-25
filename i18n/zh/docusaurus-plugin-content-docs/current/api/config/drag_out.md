---
sidebar_label: "drag_out"
title: "drag_out config"
description: "防止事件从此scheduler拖动到其他scheduler"
---

# drag_out

### Description

@short: 防止事件从此scheduler拖动到其他scheduler

@signature: drag_out: boolean

### Example

~~~jsx
scheduler.config.drag_out = false; // 禁用从此scheduler向其他scheduler拖动事件
scheduler.init('scheduler_here', new Date(2027,05,30), "week");
scheduler.load("./data/units.xml");

scheduler2 = Scheduler.getSchedulerInstance();
scheduler2.init('scheduler_here_2', new Date(2027,05,30), "week");
~~~

**Default value:** true

### Details

:::note

此功能仅在Scheduler PRO（自2021年10月6日起为商业版）、Enterprise和Ultimate许可中可用。
 
:::

:::note
 此功能需要启用[outerdrag](guides/extensions-list.md#outerdrag) 插件。 
:::

### Related API
- [drag_in](api/config/drag_in.md)

### Related Guides
- [拖放操作](guides/drag-between.md)
- [在页面上创建多个 Scheduler](guides/multiple-per-page.md)
