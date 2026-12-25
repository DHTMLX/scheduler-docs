---
sidebar_label: "checkCollision"
title: "checkCollision method"
description: "prüft, ob das angegebene Ereignis zu einer Zeit stattfindet, die bereits von einem oder mehreren anderen Ereignissen belegt ist"
---

# checkCollision

### Description

@short: Prüft, ob das angegebene Ereignis zu einer Zeit stattfindet, die bereits von einem oder mehreren anderen Ereignissen belegt ist

@signature: checkCollision: (event: any) =\> boolean

### Parameters

- `event` - (required) *object* - das Ereignisobjekt

### Returns
- ` result` - (boolean) - gibt <i>false</i> zurück, wenn die Zeit des Ereignisses bereits belegt ist, ansonsten <i>true</i>.

### Example

~~~jsx
const event = {
   text : "New Event",
   start_date : new Date(2027, 02, 20, 10, 00),
   end_date : new Date(2027, 02, 20, 14, 00)
};

const isOccupied = scheduler.checkCollision(event); // gibt 'true' oder 'false' zurück
~~~

### Details

:::note
 Diese Methode erfordert, dass das [collision](guides/extensions-list.md#collision) Plugin aktiviert ist. 
:::

Beachten Sie, dass diese Methode das Ereignis [onEventCollision](api/event/oneventcollision.md) auslöst.

### Related API
- [onEventCollision](api/event/oneventcollision.md)

### Related Guides
- [Verhindern von doppelten Ereignissen in einem Zeitfenster](guides/collisions.md)
