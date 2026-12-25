---
sidebar_label: "year_tooltip"
title: "year_tooltip template"
description: "определяет tooltip, который отображается над ячейкой дня с запланированным событием(ями)"
---

# year_tooltip

### Description

@short: Определяет tooltip, который отображается над ячейкой дня с запланированным событием(ями)

@signature: year_tooltip: (start: Date, end: Date, event: any) =\> string

### Returns
- ` text` - (string) - html-содержимое для отображения в tooltip планировщика

### Example

~~~jsx
scheduler.templates.year_tooltip = function(start,end,ev){
    return ev.text;
};
~~~

**Доступные представления:** [Year view](views/year.md)

### Details

:::note
 Этот шаблон работает только если плагин [year_view](guides/extensions-list.md#year) включен. 
:::

### Related Guides
- [Шаблоны годового вида](views/year-view-templates.md)
