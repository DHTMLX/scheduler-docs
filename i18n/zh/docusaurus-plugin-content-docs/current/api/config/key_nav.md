---
sidebar_label: "key_nav"
title: "key_nav config"
description: "在调度器中启用键盘导航"
---

# key_nav

### Description

@short: 在调度器中启用键盘导航

@signature: key_nav: boolean

### Example

~~~jsx
scheduler.config.key_nav = true;
~~~

**Default value:** true

### Related samples
- [Keyboard Navigation and WAI-ARIA - Flat Skin](https://docs.dhtmlx.com/scheduler/samples/13_accessibility/01_regular_skin_all_views.html)

### Details

:::note
 此功能需要启用 [key_nav](guides/extensions-list.md#keyboard-navigation) 扩展。 
:::

### Related API
- [key_nav_step](api/config/key_nav_step.md)
- [focus](api/method/focus.md)
- [addShortcut](api/method/addshortcut.md)
- [getShortcutHandler](api/method/getshortcuthandler.md)
- [removeShortcut](api/method/removeshortcut.md)

### Related Guides
- [全部扩展列表](guides/extensions-list.md#keyboard-navigation)
- [键盘导航](guides/keyboard-navigation.md)
