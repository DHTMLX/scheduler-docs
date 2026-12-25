---
sidebar_label: "lightbox_recurring"
title: "lightbox_recurring config"
description: "반복 이벤트를 편집할 때 라이트박스의 동작 방식을 제어합니다."
---

# lightbox_recurring

### Description

@short: 반복 이벤트를 편집할 때 라이트박스의 동작 방식을 제어합니다.

@signature: lightbox_recurring: string

### Parameters

- `ask | instance | series` - (required) *string* <br> <b>ask:</b> 라이트박스를 열기 전에 메시지 박스가 표시되어 사용자에게 특정 인스턴스를 편집할지 전체 반복 이벤트를 편집할지 묻습니다. <br> <b>instance:</b> 라이트박스가 바로 이벤트의 특정 인스턴스 편집용으로 열립니다. <br> <b>series:</b> 라이트박스가 바로 전체 반복 이벤트 편집용으로 열립니다.

### Example

~~~jsx
scheduler.config.lightbox_recurring = 'series';
...
scheduler.init('scheduler_here',new Date(2027,05,11),"week");
~~~

**Default value:** 'ask'

### Details

:::note
 이 속성은 [recurring](guides/extensions-list.md#recurring) 확장이 활성화되어 있어야 합니다. 
:::

이 매개변수는 버전 3.5부터 제공됩니다.
