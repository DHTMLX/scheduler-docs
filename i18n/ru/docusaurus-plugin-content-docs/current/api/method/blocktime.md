---
sidebar_label: blockTime
title: "blockTime method"
description: "блокирует указанную дату и применяет к ней стиль по умолчанию 'dimmed'."
---

# blockTime
:::warning 
Метод устарел.
:::
### Description

@short: Блокирует указанную дату и применяет к ней стиль по умолчанию 'dimmed'.

@signature: blockTime: (date: Date|number, time_points: any[], items?: any) =\> void

### Parameters

- `date` - (required) *Date | number* - дата, которую следует заблокировать (если указан номер, параметр будет рассматриваться как номер дня недели <br> day: '0' — воскресенье, '6' — суббота )
- `time_points` - (required) *array* - массив <b>[start_minute,end_minute,..,start_minute_N,end_minute_N]</b>, <br> где каждая пара устанавливает определённый лимит диапазона. Массив может содержать любое число таких пар
- `items` - (optional) *object* - определяет конкретные элементы представления(й) для блокировки

### Example

~~~jsx
//блокирует события с 0 до 8 часов для каждой среды
//но только для элементов с id=1, id=4 во представлении Units
scheduler.blockTime(3, [0,8*60], { unit: [1,4] });
~~~

### Related samples
- [Blocking dates](https://docs.dhtmlx.com/scheduler/samples/03_extensions/25_advanced_limitation.html)

### Details

:::note
 Метод требует включенного плагина [limit](guides/extensions-list.md#limit). 
:::

Метод можно вызывать различными способами, как показано ниже:


~~~js
//блокирует весь день 3 мая 2027 года
scheduler.blockTime(new Date(2027,5,3), "fullday");

//блокирует события с 0 до 10 часов на 3 июня 2027 года
scheduler.blockTime(new Date(2027,6,3), [0,10*60]);

//блокирует события с 0 до 8 часов и с 18 до 24 часов для каждой субботы
scheduler.blockTime(6, [0,8*60,18*60,24*60]);

//блокирует все события для каждого воскресенья
scheduler.blockTime(0, "fullday");

//блокирует события с 0 до 8 часов для каждой среды
//НО только для элементов с id=1, id=4 во представлении Units
scheduler.blockTime(3, [0,8*60], { unit: [1,4] });

//делает то же, что и выше, но принимает параметры как конфигурационный объект
scheduler.blockTime({
    days: 3,
    zones: [0,8*60],
    sections: {
        unit: [1,4]
    }
});

~~~

<table class="list" cellspacing="0" cellpadding="5" border="0">
  <thead>
  <tr>
  <th>
  Свойство 
  </th>
  <th>
  Описание
  </th>
  </tr>
  </thead>
  <tbody>
  <tr>
  <td rowspan="2"><b id="start_date">start_date</b></td>
  <td> объект Date, задающий дату начала ограничения</td>
  </tr>
  <tr>
  <td colspan="2">
~~~js
//запрещает создание событий с 3 мая 2027 года до 'end_date' 
start_date:new Date(2027,4,3)
~~~
  </td>
  </tr>
  <tr>
  <td rowspan="2"><b id="end_date">end_date</b></td>
  <td> объект Date, задающий дату окончания ограничения</td>
  </tr>
  <tr>
  <td colspan="2" >
~~~js
//запрещает создание событий с 'start_date' до 3 сентября 2027 года
end_date:new Date(2027,8,3)
~~~
  </td>
  </tr>
  <tr>
  <td rowspan="2"><b id="days">days</b></td>
  <td> дни, которые должны быть ограничены</td>
  </tr>
  <tr>
  <td colspan="2" >
~~~js
days:[0, 2, 6] //ограничивает воскресенье, вторник и субботу
days:"fullweek" //ограничивает всю неделю
days:new Date(2027,6,1) //блокирует 1 июля 2027 года
~~~
  </td>
  </tr>
  <tr>
  <td rowspan="2"><b id="zones">zones</b></td>
  <td>период в минутах, который должен быть ограничен</td>
  </tr>
  <tr>
  <td colspan="2" >
~~~js
zones:[4*60,8*60,12*60,15*60] //2 блока ограничения: 04:00-08:00, 12:00-15:00
zones:"fullday" //ограничивает весь день
~~~
  </td>
  </tr>
  <tr>
  <td rowspan="2"><b id="css">css</b></td>
  <td>имя css-класса </td>
  </tr>
  <tr>
  <td colspan="2" >
~~~js
css:"gray" //рисует DIV и применяет к нему css-класс 'gray'
~~~
  </td>
  </tr>
  <tr>
  <td rowspan="2"><b id="invert_zones">invert_zones</b></td>
  <td>указывает, нужно ли инвертировать временные зоны (заданные свойством 'zones'), по умолчанию - false </td>
  </tr>
  <tr>
  <td colspan="2" >
~~~js
//результат: 2 блока ограничения: 00:00-08:00, 17:00-24:00
zones: [8*60, 17*60], invert_zones: true 
//результат: 2 блока ограничения: 00:00-08:00, 17:00-24:00
zones: [0, 8*60, 17*60, 24*60], invert_zones: false
~~~
  </td>
  </tr> 
  <tr>
  <td rowspan="2"><b id="sections">sections</b></td>
  <td>позволяет блокировать дату(ы) только для определённых элементов определённых представлений.<br> Указанная дата(ы) будет заблокирована только в соответствующих представлениях</td>
  </tr>
  <tr>
  <td colspan="2" >
~~~js
//блокирует даты только для элемента с id=5 в представлении Units 
//и элементов с id=2, id=3 в представлении Timeline 
sections: { unit: 5, timeline: [2,3]}
~~~
  </td>
  </tr> 
  </tbody>
</table>

### Related API
- [addMarkedTimespan](api/method/addmarkedtimespan.md)
- [deleteMarkedTimespan](api/method/deletemarkedtimespan.md)
- [unblockTime](api/method/unblocktime.md)

### Change log
- устарел с v5.1