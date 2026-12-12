---
sidebar_label: "getLabel"
title: "getLabel method"
description: "ruft das Label eines Select-Steuerelements in der Lightbox ab"
---

# getLabel

### Description

@short: Ruft das Label eines Select-Steuerelements in der Lightbox ab

@signature: getLabel: (property: string, key: string|number) =\> string

### Parameters

- `property` - (required) *string* - der Name der mit dem Steuerelement verknüpften Daten-Eigenschaft
- `key` - (required) *string | number* - die ID der Option. Dieser Wert wird mit der Daten-Eigenschaft des Ereignisses abgeglichen, <br> um die Select-Option einem Ereignis zuzuordnen

### Returns
- ` label` - (string) - das Label eines Select-Steuerelements in der Lightbox

### Example

~~~jsx
scheduler.config.lightbox.sections=[
    {name:"custom", type:"select", map_to:"unit_id", options:[
        {key:1, label:"James Smith"}, 
        {key:2, label:"John Williams"}]},
        // weitere Optionen
];

const holder2 = scheduler.getLabel("unit_id", 2);// ->"John Williams"
~~~

### Related samples
- [Multiselect control in the lightbox](https://docs.dhtmlx.com/scheduler/samples/03_extensions/21_multiselect_options.html)

### Details

:::note

Diese Methode funktioniert ausschließlich mit Select-Steuerelementen in der Lightbox, um das Label einer bestimmten Option abzurufen.
 
:::

<br>

Zum Beispiel kann diese Methode verwendet werden, um die Vorlage für die Anzeige des Ereignistextes zu ändern:

~~~js
scheduler.templates.event_text = function(start, end, event){
    return event.text + " ("+scheduler.getLabel("unit_id",event.unit_id) +")";
};

scheduler.init('scheduler_here',new Date(2027,5,30),"unit");
scheduler.parse([
 {start_date:"06/30/2027 09:00",end_date:"06/30/2027 12:00",text:"TaskA",unit_id:1},
 {start_date:"06/30/2027 12:00",end_date:"06/30/2027 20:00",text:"TaskB",unit_id:2},
 {start_date:"06/30/2027 08:00",end_date:"06/30/2027 12:00",text:"TaskC",unit_id:2}
],"json");

~~~

![getlabel_method_copy](/img/getlabel_method_copy.png)
