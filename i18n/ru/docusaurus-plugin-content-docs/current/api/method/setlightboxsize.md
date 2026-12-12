---
sidebar_label: setLightboxSize
title: "setLightboxSize метод"
description: "заставляет lightbox изменить размер"
---

# setLightboxSize

### Description

@short: Заставляет lightbox изменить размер

@signature: setLightboxSize: () =\> void

### Example

~~~jsx
const control = scheduler.formSection("description");
control.header.style.display = "none";

scheduler.setLightboxSize();
~~~

### Details

Метод можно использовать для обновления размера lightbox после скрытия/показа некоторой секции.
