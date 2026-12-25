---
sidebar_label: "renderEvent"
title: "renderEvent method"
description: "erstellt den HTML-Inhalt für eine benutzerdefinierte Ereignisbox"
---

# renderEvent

### Description

@short: Erstellt den HTML-Inhalt für eine benutzerdefinierte Event-Box

@signature: renderEvent: (container: HTMLElement, event: any) =\> boolean

### Parameters

- `container` - (required) *HTMLElement* - das Container-Element für das Ereignis
- `event` - (required) *object* - das Ereignisobjekt

### Returns
- ` display` - (boolean) - <ul><li><b>true</b> - der Scheduler verwendet ein benutzerdefiniertes Formular</li><li><b>false</b> - der Scheduler verwendet das Standardformular</li></ul>

### Example

~~~jsx
scheduler.renderEvent = function(container, ev) {
    const container_width = container.style.width;
    const html = "<div class='dhx_event_move my_event_move' style='width:" +
    + container_width + "'></div>";
    ...
    container.innerHTML = html;
    return true; 
}
~~~

### Related samples
- [Custom event box](https://docs.dhtmlx.com/scheduler/samples/02_customization/27_custom_event_box.html)

### Details

Beachten Sie, dass diese Methode nur für Ansichten mit einer vertikalen Skala gilt, wie z.B. die Tages- oder Wochenansicht.

### Related Guides
- [Benutzerdefinierte Ereignis-Box](guides/custom-events-display.md)
