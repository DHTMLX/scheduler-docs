---
title: "Интеграция с jQuery"
sidebar_label: "Интеграция с jQuery"
---

# Интеграция с jQuery

Начиная с версии 4.0, dhtmlxScheduler поддерживает интеграцию с jQuery.

Стандартный scheduler можно инициализировать с помощью jQuery следующим образом:

~~~js
$(function(){
    $(".myscheduler").dhx_scheduler({
        date:new Date(2027,4,25),
        mode:"month"
    });
        
    scheduler.load("data/events");
});
~~~

В этом примере:

- **".myscheduler"** - jQuery-совместимый CSS селектор для контейнера, в котором будет создан scheduler (в PRO-версии возможно инициализировать scheduler одновременно в нескольких контейнерах).
- Метод **dhx_scheduler()** создает экземпляр dhtmlxScheduler. В качестве параметра принимает объект конфигурации:
  - **date** - (*Date*) устанавливает начальную дату scheduler (по умолчанию - текущая дата)
  - **mode** - (*string*) определяет название начального представления (по умолчанию - "week")
  - другие параметры конфигурации (обычно задаются через scheduler.config.xxxxx) также могут быть переданы этим способом
:::note
Scheduler, инициализированный через вызов jQuery, поддерживает те же настройки конфигурации и API, что и стандартный scheduler.
:::


[JQuery integration](https://docs.dhtmlx.com/scheduler/samples/10_integration/06_jquery.html)
