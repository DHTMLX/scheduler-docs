---
sidebar_label: "recurring_workdays"
title: "recurring_workdays config"
description: "指定当用户在 lightbox 中选择 'Every workday' 选项时将影响重复事件的工作日。"
---

# recurring_workdays

### Description

@short: 指定当用户在 lightbox 中选择 "Every workday" 选项时将影响重复事件的工作日。

@signature: recurring_workdays: any[]

### Example

~~~jsx
// 设置工作日为周二到周五
scheduler.config.recurring_workdays = [2, 3, 4, 5];
~~~

**Default value:** [1, 2, 3, 4, 5]

### Details

:::note
 该设置需要启用 [recurring](guides/extensions-list.md#recurring) 扩展。 
:::

![recurringworkdays_config](/img/recurringworkdays_config.png)
