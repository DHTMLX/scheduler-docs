---
sidebar_label: fix_tab_position
title: "конфигурация fix_tab_position"
description: "перемещает вкладки представлений с левой стороны на правую"
---

# fix_tab_position

### Description

@short: Перемещает вкладки представлений с левой стороны на правую

@signature: fix_tab_position: boolean

### Example

~~~jsx
scheduler.config.fix_tab_position = false;
...
scheduler.init('scheduler_here',new Date(2027,05,11),"week");
~~~

**Значение по умолчанию:** true

**Доступные представления:** [Day view](views/day.md), [Week view](views/week.md), [Units view](views/units.md)

### Related samples
- [Скин Terrace](https://docs.dhtmlx.com/scheduler/samples/07_skins/01_default.html)

### Details

Свойство доступно начиная с версии 3.5. 

По умолчанию планировщик со скином ['dhx_terrace'](guides/skins.md#terrace-skin) отображает вкладки представлений слева. Чтобы разместить вкладки справа, установите для параметра значение *false*.

### Related Guides
- [Scheduler Markup](guides/scheduler-markup.md#tabs-positioning)
