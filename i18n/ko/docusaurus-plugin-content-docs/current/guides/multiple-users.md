---
title: "여러 사용자"
sidebar_label: "여러 사용자"
---

# 여러 사용자

이 가이드에서는 서로 다른 사용자 또는 리소스가 소유한 이벤트를 처리하는 최신 방법을 보여 줍니다. 핵심 아이디어는 각 이벤트에 owner 필드를 저장하고, 서버에서 권한을 적용하며, 클라이언트에서 소유권을 반영하는 것입니다.

## 데이터 모델 {#data-model}

이벤트 데이터에 owner 필드를 추가합니다(예: `ownerId`). 이 필드는 사용자, 팀 또는 액세스 제어에 사용하는 다른 리소스를 나타낼 수 있습니다.

## 클라이언트 측 설정 {#client-side-setup}

단일 데이터 엔드포인트와 DataProcessor를 사용하고, 이벤트가 생성될 때 소유권을 할당합니다. 이렇게 하면 새 레코드의 소유권이 일관되게 유지됩니다.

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

DataProcessor를 자세히 설정하려면 [Server-Side Integration](guides/server-integration.md) 및 [createDataProcessor](api/method/createdataprocessor.md)를 참조하세요.

## 소유자별 스타일 지정 {#styling-by-owner}

소유권을 시각적으로 구분하려면 [event_class](api/template/event_class.md) 템플릿을 사용하고, [사용자 정의 이벤트의 색상](guides/custom-events-color.md)에서 설명하는 대로 CSS 클래스를 정의합니다.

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

## 읽기 전용 적용 {#read-only-enforcement}

서버는 현재 사용자를 기준으로 데이터를 필터링하고, 소유하지 않은 이벤트에 대한 업데이트를 거부하여 권한을 적용해야 합니다. 클라이언트에서도 소유하지 않은 이벤트에 대한 편집을 차단할 수 있습니다. 예를 들어 `event.readonly = true`를 설정하고 [readonly](guides/readonly.md) 확장 기능을 활성화하거나, 사용자가 소유하지 않은 이벤트를 편집하려고 할 때 `false`를 반환하는 이벤트 핸들러를 사용할 수 있습니다.

생성 시 소유권 할당에 대해서는 [onEventCreated](api/event/oneventcreated.md)를 참조하세요.
