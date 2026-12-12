---
sidebar_label: date
title: "date config"
description: "날짜를 포맷하고 조작하기 위한 메서드들의 모음입니다."
---

# date

### 설명 {#description}

@short: 날짜 형식 지정 메서드 모음

@signature: date: SchedulerDateHelpers


### 세부 정보 {#details}

`date` 객체는 다음 메서드를 제공합니다:

- `add()` - 날짜에 지정된 시간 간격을 더하거나 뺍니다
    - `date` - (<i>Date</i>) 시간을 더하거나 뺄 날짜 객체
    - `number` - (<i>number</i>) 추가할 단위 수입니다. 이 값이 양수이면 날짜에 시간이 더해지고, 음수이면 시간이 빠집니다
    - `unit` - (<i>'minute', 'hour', 'day', 'week', 'month', 'year'</i>) 시간 단위

~~~js
// 지정된 날짜에 1년 추가: 2027년 6월 29일 -> 2028년 6월 29일
const newDate = scheduler.date.add(new Date(2027, 5, 29), 1, 'year');
~~~

- `convert_to_utc()` - 로컬 시간을 UTC로 변환합니다
    - `date` - (<i>Date</i>) 변환할 날짜 객체
  
~~~js
// 2027년 6월 29일 14:00 (현지 시간) -> 2027년 6월 29일 12:00 (UTC)
const time = scheduler.date.convert_to_utc(new Date(2027, 5, 29, 14, 0));
~~~

- `copy()` - Date 객체의 복사본을 만듭니다
    - `date` - (<i>Date</i>) 복사할 날짜 객체
  
~~~js
const copy = scheduler.date.copy(new Date(2027, 5, 29)); // -> 2027년 6월 29일
~~~
  
- `date_part()` - 제공된 날짜의 시간 부분을 00:00:00으로 재설정합니다
    - `date` - (<i>Date</i>) 형식을 지정할 날짜 객체
  
~~~js
// 2027년 6월 29일 14:30:10 -> 2027년 6월 29일 00:00:00
const date = scheduler.date.date_part(new Date(2027, 5, 29, 14, 30, 10));
~~~
  
- `date_to_str()` - 지정된 형식의 문자열로 Date 객체를 변환하는 함수를 반환합니다
매개변수: `format` - (<i>string</i>) 날짜 형식 ([날짜 형식 지정](guides/settings-format.md) 참조)
`utc` - (<i>boolean</i>) 로컬 시간을 UTC로 변환할지 여부를 지정합니다
  
~~~js
const formatFunc = scheduler.date.date_to_str("%d/%m/%Y");
const date = formatFunc(new Date(2027, 5, 29)); // -> "29/06/2027"
~~~
  
- `day_start()` - 제공된 날짜의 시간 부분을 00:00:00으로 재설정합니다. `date_part()` 메서드의 별칭입니다. Day 뷰에서 표시 날짜를 설정하는 데 사용되며, 기본 동작을 제공하도록 재정의할 수 있습니다
매개변수: `date` - (<i>Date</i>) 형식을 지정할 날짜 객체

~~~js
// 2027년 6월 29일 14:30:10 -> 2027년 6월 29일 00:00:00
const date = scheduler.date.day_start(new Date(2027, 5, 29, 14, 30, 10));
~~~

> **참고**: 메서드에 전달된 날짜는 실제로 변경됩니다. 입력 날짜를 `new Date()`로 감싸면 원래 날짜가 변경되지 않도록 할 수 있습니다. 예를 들면 다음과 같습니다:

~~~js
const originalDate = new Date(2027, 5, 29, 14, 30, 10);
const dayStartDate = scheduler.date.day_start(new Date(originalDate));
~~~

- `getISOWeek()` - 날짜의 주 번호를 반환합니다
    - `date` - (<i>Date</i>) 형식을 지정할 날짜 객체

~~~js
const week = scheduler.date.getISOWeek(new Date(2027, 5, 29)); // -> 26
~~~

- `getUTCISOWeek()` - 날짜의 주 번호를 반환하지만, 먼저 로컬 시간을 UTC로 변환합니다
    - `date` - (<i>Date</i>) 형식을 지정할 날짜 객체

~~~js
const week = scheduler.date.getUTCISOWeek(new Date(2027, 5, 29)); // -> 26
~~~

- `month_start()` - 지정된 날짜가 속한 달의 첫째 날을 나타내는 Date 객체를 반환하고 시간 부분을 0으로 지웁니다
    - `date` - (<i>Date</i>) 형식을 지정할 날짜 객체
  
~~~js
// 2027년 6월 29일 14:30 -> 2027년 6월 1일 00:00
const firstDay = scheduler.date.month_start(new Date(2027, 5, 29, 14, 30));
~~~

<span id="strtodate"></span>
- `str_to_date()` - 지정된 형식의 문자열을 Date 객체로 변환하는 함수를 반환합니다
매개변수: `format` - (<i>string</i>) 날짜 형식 ([날짜 형식 지정](guides/settings-format.md) 참조)
`utc` - (<i>boolean</i>) 로컬 시간을 UTC로 변환할지 여부를 지정합니다
`parseExact` - (<i>boolean</i>) Scheduler가 날짜 형식을 자동으로 식별할지(*false*, 기본값) 아니면 사용자가 전달한 형식을 사용할지(*true*) 정의합니다
~~~js
const formatFunc = scheduler.date.str_to_date("%d/%m/%Y");
const date = formatFunc("29/06/2027"); // -> 2027년 6월 29일 00:00:00
~~~

- `time_part()` - Date 객체의 시간을 자정(00:00:00)부터 센 초 단위 숫자로 반환합니다
    - `date` - (<i>Date</i>) 형식을 지정할 날짜 객체
~~~js
const time = scheduler.date.time_part(new Date(2027, 5, 29, 14, 30, 10));
// 시간 -> 52210
~~~

- `to_fixed()` - 10보다 작은 숫자에 앞자리 0을 붙이고 결과를 문자열로 반환합니다. 10 이상의 숫자에는 영향을 주지 않습니다
    - `num` - (<i>number</i>) 형식을 지정할 숫자

~~~js
const num1 = scheduler.date.to_fixed(2); // -> "02"
const num2 = scheduler.date.to_fixed(10); // -> 10
~~~
  
- `week_start()` - 지정된 날짜가 속한 주의 첫째 날을 나타내는 Date 객체를 반환하고 시간 부분을 0으로 지웁니다
    - `date` - (<i>Date</i>) 형식을 지정할 날짜 객체

~~~js
// 2027년 6월 29일 14:30 -> 2027년 6월 28일 00:00
const weekStart = scheduler.date.week_start(new Date(2027, 5, 29, 14, 30));
~~~
  
- `year_start()` - 지정된 날짜가 속한 해의 첫째 날을 나타내는 Date 객체를 반환하고 시간 부분을 0으로 지웁니다
    - `date` - (<i>Date</i>) 형식을 지정할 날짜 객체
  
~~~js
// 2027년 6월 29일 14:30 -> 2027년 1월 1일 00:00
const yearStart = scheduler.date.year_start(new Date(2027, 5, 29, 14, 30));
~~~
