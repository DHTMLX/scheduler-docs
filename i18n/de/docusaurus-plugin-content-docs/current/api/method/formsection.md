---
sidebar_label: "formSection"
title: "formSection method"
description: "bietet Zugriff auf die Objekte der Lightbox-Abschnitte"
---

# formSection

### Description

@short: Bietet Zugriff auf die Objekte der Lightbox-Abschnitte

@signature: formSection: (name: string) =\> any

### Parameters

- `name` - (required) *string* - der Name eines Lightbox-Abschnitts

### Returns
- ` config` - (object) - das Abschnittsobjekt (siehe die Objektmitglieder unten)

### Example

~~~jsx
const time = scheduler.formSection('time');
const descr = scheduler.formSection('description');

//liest den Wert aus
const value = time.getValue();
const value1 = descr.getValue();

//weist den Wert zu
descr.setValue('abc'); //für Sections mit einem einzelnen Control
time.setValue(null,{start_date:new Date(2026,03,10),end_date:new Date(2027,03,10)}); 
//für Sections mit mehreren Controls: der erste Parameter ist 'null', der zweite ist ein Datenobjekt
~~~

### Related samples
- [Linking select controls in the lightbox](https://docs.dhtmlx.com/scheduler/samples/02_customization/26_linked_selects_in_lightbox.html)

### Details

Das Abschnittsobjekt enthält die folgenden Mitglieder:

## Properties

- **section** - (*object*) das Konfigurationsobjekt des Abschnitts
  - **id** -  (*string*) die ID des Abschnitts
  - **name** - (*string*) der Name des Abschnitts. Der Scheduler verwendet diesen Namen, um das Label aus der **locale.labels**-Sammlung zu laden. Zum Beispiel wird für den Abschnitt 'time' 
  das Label aus **scheduler.locale.labels.section_time** bezogen
  - **height** - (*number*) die Höhe des Abschnitts
  - **map_to** - (*string*) der Name der Eigenschaft, die dem Editor zugeordnet ist
- **control** - (*HTML collection*) eine Sammlung von Steuerelementen, die im Abschnitt verwendet werden  
## Methods

- **getValue()** - gibt ein Objekt zurück, das die Daten des Abschnitts enthält
- **setValue()** - weist dem Abschnitt Wert(e) zu. Die Methode akzeptiert einen Wert (oder ein Objekt mit mehreren Werten, falls der Abschnitt mehrere Steuerelemente hat), der gesetzt werden soll
