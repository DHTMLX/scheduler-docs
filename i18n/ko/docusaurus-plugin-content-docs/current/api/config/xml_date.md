---
sidebar_label: "xml_date"
title: "xml_date config"
description: "데이터 세트에서 데이터를 해석하고 서버로 데이터를 보낼 때 사용하는 날짜 형식을 정의합니다"
---

# xml_date
:::warning 
이 속성은 더 이상 지원되지 않습니다.
:::
### Description

@short: 데이터 세트에서 데이터를 해석하고 서버로 데이터를 보낼 때 사용하는 날짜 형식을 정의합니다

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

xml_date 속성은 더 이상 사용되지 않습니다. 대신 `date_format`을 사용하세요:

### Related Guides
- ["날짜 형식 지정"](guides/settings-format.md)

### Change log
- v6.2부터 deprecated, v7.0부터 제거됨
