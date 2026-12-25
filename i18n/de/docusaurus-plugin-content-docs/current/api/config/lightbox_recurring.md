---
sidebar_label: "lightbox_recurring"
title: "lightbox_recurring config"
description: "steuert das Verhalten der Lightbox beim Bearbeiten eines wiederkehrenden Ereignisses"
---

# lightbox_recurring

### Description

@short: Steuert das Verhalten der Lightbox beim Bearbeiten eines wiederkehrenden Ereignisses

@signature: lightbox_recurring: string
### Parameters

- `ask | instance | series` - (required) *string* <br> <b>ask:</b> Bevor die Lightbox geöffnet wird, zeigt eine Message-Box an und fragt den Benutzer, ob er ein bestimmtes Vorkommen oder das gesamte wiederkehrende Ereignis bearbeiten möchte. <br> <b>instance:</b> Die Lightbox wird direkt zum Bearbeiten eines bestimmten Vorkommens des Ereignisses geöffnet. <br> <b>series:</b> Die Lightbox wird direkt zum Bearbeiten des gesamten wiederkehrenden Ereignisses geöffnet.


### Example

~~~jsx
scheduler.config.lightbox_recurring = 'series';
...
scheduler.init('scheduler_here',new Date(2027,05,11),"week");
~~~

**Default value:** 'ask'

### Details

:::note
 Diese Eigenschaft erfordert die Aktivierung der [recurring](guides/extensions-list.md#recurring) Erweiterung. 
:::

Dieser Parameter ist seit Version 3.5 verfügbar.
