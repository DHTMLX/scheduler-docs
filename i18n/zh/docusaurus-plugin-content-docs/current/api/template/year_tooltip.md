---
sidebar_label: "year_tooltip"
title: "year_tooltip template"
description: "定义显示在有计划事件的日期单元格上的tooltip"
---

# year_tooltip

### Description

@short: 定义显示在有计划事件的日期单元格上的tooltip

@signature: year_tooltip: (start: Date, end: Date, event: any) =\> string

### Returns
- ` text` - (string) - 在scheduler tooltip中显示的HTML内容

### Example

~~~jsx
scheduler.templates.year_tooltip = function(start,end,ev){
    return ev.text;
};
~~~

**适用视图：** [年视图](views/year.md)

### Details

:::note
 该模板仅在启用了[year_view](guides/extensions-list.md#year)插件时有效。 
:::

### Related Guides
- [年视图模板](views/year-view-templates.md)
