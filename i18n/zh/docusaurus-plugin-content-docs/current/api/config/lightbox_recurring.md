---
sidebar_label: "lightbox_recurring"
title: "lightbox_recurring config"
description: "控制编辑重复事件时 lightbox 的行为方式"
---

# lightbox_recurring

### Description

@short: 控制编辑重复事件时 lightbox 的行为方式

@signature: lightbox_recurring: string

### Parameters

- `ask | instance | series` - (必填) *string* <br> <b>ask：</b> 在打开 lightbox 之前，消息框会提示用户选择编辑某个实例还是整个重复事件。 <br> <b>instance：</b> 直接打开 lightbox 以编辑某个事件实例。 <br> <b>series：</b> 直接打开 lightbox 以编辑整个重复事件。

### Example

~~~jsx
scheduler.config.lightbox_recurring = 'series';
...
scheduler.init('scheduler_here',new Date(2027,05,11),"week");
~~~

**Default value:** 'ask'

### Details

:::note
 该属性需要启用 [recurring](guides/extensions-list.md#recurring) 扩展。 
:::

此选项自版本 3.5 起可用。
