---
sidebar_label: "xml_date"
title: "xml_date config"
description: "definiert die Datumsformate, die zum Parsen von Daten aus einem Datensatz und zum Senden von Daten an einen Server verwendet werden"
---

# xml_date
:::warning
Die Eigenschaft ist veraltet
:::
### Description

@short: Definiert die Datumsformate, die zum Parsen von Daten aus einem Datensatz und zum Senden von Daten an einen Server verwendet werden

@signature: xml_date: string

### Example

~~~jsx
gantt.config.xml_date="%Y-%m-%d %H:%i";
...
gantt.init("gantt_here");
gantt.load("../data/tasks.json");
~~~

**Default value:** %m/%d/%Y %H:%i

### Details
Die Eigenschaft xml_date ist veraltet. Verwenden Sie stattdessen `date_format`:


### Related Guides
- [Datumsformat-Spezifikation](guides/settings-format.md)

### Change log
- veraltet seit v6.2, entfernt seit v7.0
