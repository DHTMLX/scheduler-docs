---
sidebar_label: "checkLimitViolation"
title: "checkLimitViolation method"
description: "prüft, ob das angegebene Ereignis in einer blockierten Zeitspanne stattfindet"
---

# checkLimitViolation

### Description

@short: Prüft, ob das angegebene Ereignis in einer blockierten Zeitspanne stattfindet

@signature: checkLimitViolation: (event: any) =\> boolean

### Parameters

- `event` - (required) *object* - das Ereignisobjekt

### Returns
- `isBlocked` - (boolean) - gibt <i>true</i> zurück, wenn das Ereignis in eine blockierte Zeitspanne fällt, andernfalls <i>false</i>.

### Example

~~~jsx
const event = {
   text : "New Event",
   start_date : new Date(2027, 02, 20, 10, 00),
   end_date : new Date(2027, 02, 20, 14, 00)
};

const isBlocked = scheduler.checkLimitViolation(event); //gibt 'true' oder 'false' zurück
~~~

### Details

:::note
 Die Methode erfordert, dass das [limit](guides/extensions-list.md#limit) Plugin aktiviert ist. 
:::

Beachten Sie, dass diese Methode das Ereignis [onLimitViolation](api/event/onlimitviolation.md) auslöst.

### Related API
- [onLimitViolation](api/event/onlimitviolation.md)
