---
title: "Несколько пользователей"
sidebar_label: "Несколько пользователей"
---

# Несколько пользователей

В этом руководстве показан современный способ работы с событиями, принадлежащими разным пользователям или ресурсам. Основная идея: хранить поле owner в каждом событии, обеспечивать соблюдение прав доступа на сервере и отображать владельца на клиенте.

## Модель данных {#data-model}

Добавьте поле owner в данные события, например `ownerId`. Оно может представлять пользователя, команду или любой ресурс, который вы используете для контроля доступа.

## Настройка на стороне клиента {#client-side-setup}

Используйте один адрес данных и DataProcessor, а затем назначайте владельца при создании события. Так владение остаётся согласованным для новых записей.

~~~js
const CURRENT_USER_ID = 1;

scheduler.init("scheduler_here", new Date(), "month");
scheduler.load("/api/events");

const dp = scheduler.createDataProcessor({
    url: "/api/events",
    mode: "REST"
});

scheduler.attachEvent("onEventCreated", function(id){
    const ev = scheduler.getEvent(id);
    ev.ownerId = CURRENT_USER_ID;
});
~~~

Подробную настройку DataProcessor см. в разделах [Интеграция с серверной стороной](guides/server-integration.md) и [createDataProcessor](api/method/createdataprocessor.md).

## Оформление по владельцу {#styling-by-owner}

Чтобы визуально различать владельцев, используйте шаблон [event_class](api/template/event_class.md) и определите CSS-классы, как описано в разделе [Цвет пользовательского события](guides/custom-events-color.md).

~~~js
scheduler.templates.event_class = function(start, end, ev){
    if (ev.ownerId === CURRENT_USER_ID) return "event_owner_current";
    return "event_owner_other";
};
~~~

~~~css
.event_owner_current {
    --dhx-scheduler-event-background: #3f7cff;
    --dhx-scheduler-event-color: #ffffff;
}

.event_owner_other {
    --dhx-scheduler-event-background: #e6e9f2;
    --dhx-scheduler-event-color: #1b1f2a;
}
~~~

## Обеспечение режима «только для чтения» {#read-only-enforcement}

Сервер должен соблюдать права доступа: фильтровать данные для текущего пользователя и отклонять обновления событий, которыми он не владеет. На клиенте также можно блокировать редактирование чужих событий, например установив `event.readonly = true` и включив расширение [readonly](guides/readonly.md), или используя обработчики событий, которые возвращают `false`, когда пользователь пытается изменить чужое событие.

Назначение владельца при создании описано в разделе [onEventCreated](api/event/oneventcreated.md).
