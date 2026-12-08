---
title: "Загрузка данных"
sidebar_label: "Загрузка данных"
---

# Загрузка данных

dhtmlxScheduler может загружать данные в нескольких форматах. Большинство приложений используют **JSON**. **iCalendar (.ics)** и **XML** также поддерживаются для совместимости или сценариев импорта.

### Связанные руководства

- [Обзор форматов данных](guides/data-formats.md)

## Загрузка данных из встроенного набора данных

Чтобы загрузить данные из встроенного набора данных, используйте метод [`parse()`](api/method/parse.md):

~~~js
scheduler.init("scheduler_here", new Date(2027, 4, 1), "month");
...
scheduler.parse([
    { id: "1", text: "Meeting", start_date: "2027-05-11 14:00", end_date: "2027-05-11 17:00" },
    { id: "2", text: "Conference", start_date: "2027-05-15 12:00", end_date: "2027-05-18 19:00" },
    { id: "3", text: "Interview", start_date: "2027-05-24 09:00", end_date: "2027-05-24 10:00" }
]);
~~~

### Связанные примеры

- [Отображение событий каскадом](https://docs.dhtmlx.com/scheduler/samples/02_customization/24_cascade_event_display.html)

### Связанный API

- [`parse()`](api/method/parse.md)

### Связанные руководства

- [Форматы данных](guides/data-formats.md)

## Загрузка данных из файла

Чтобы загрузить данные из файла, используйте метод [`load()`](api/method/load.md):

~~~js
scheduler.init("scheduler_here", new Date(2027, 4, 1), "month");
...
scheduler.load("data.json"); // loading data from a file
~~~

### Связанные примеры

- [Базовая инициализация](https://docs.dhtmlx.com/scheduler/samples/01_initialization_loading/01_basic_init.html)

### Связанный API

- [`load()`](api/method/load.md)

### Связанные руководства

- [Форматы данных](guides/data-formats.md)

## Загрузка данных с бэкенда

Загружайте данные с вашего бэкенда, expose REST‑конечную точку, возвращающую события Scheduler в формате JSON.

- Реализация на стороне сервера зависит от вашего стека технологий. Например, в Node.js можно добавить маршрут, который возвращает данные о событиях:

~~~js
app.get("/data", async (request, response) => {
    const events = await db.event.find().toArray();
    response.json(events);
});
~~~

- Со стороны клиента вызовите [`load()`](api/method/load.md) по URL данных:

~~~js
scheduler.init("scheduler_here", new Date(2027, 4, 1), "month");
scheduler.load("/data");
~~~

:::note
Для сохранения изменений обратно на сервер используйте [`createDataProcessor()`](api/method/createdataprocessor.md). См. [Серверная интеграция](guides/server-integration.md).
:::

### Связанный API

- [`createDataProcessor()`](api/method/createdataprocessor.md)

### Связанные руководства

- [Серверная интеграция](guides/server-integration.md)

## Загрузка данных из нескольких источников {#loading-data-from-multiple-sources}

Чтобы загрузить данные из нескольких источников, запросите необходимые конечные точки и объедините результаты перед вызовом [`parse()`](api/method/parse.md):

~~~js
Promise.all([
    fetch("/api/events").then((response) => response.json()),
    fetch("/api/holidays").then((response) => response.json())
]).then(([events, holidays]) => {
    scheduler.parse([...events, ...holidays]);
});
~~~

### Связанный API

- [`parse()`](api/method/parse.md)

### Связанные руководства

- [Форматы данных](guides/data-formats.md)

## Свойства данных {#data-properties}

### Обязательные свойства

Чтобы каждое событие можно было корректно разобрать, оно должно содержать следующие свойства:

- **id** - (*string|number*) уникальный идентификатор события
- **start_date** - (*date|string*) начальная дата события
- **end_date** - (*date|string*) конечная дата события
- **text** - (*string*) заголовок/описание события

Формат даты по умолчанию для данных в формате JSON и XML — **'%Y-%m-%d %H:%i'** (см. [спецификацию формата даты](guides/settings-format.md))

Чтобы изменить его, используйте конфигурационный параметр [`date_format`](api/config/date_format.md).

~~~js
scheduler.config.date_format = "%Y-%m-%d %H:%i";
...
scheduler.init("scheduler_here", new Date(2027, 4, 18), "week");
~~~

### Пользовательские свойства

Вы не ограничены обязательными свойствами, перечисленными выше, и можете добавлять любые пользовательские свойства к элементам данных.
Дополнительные свойства данных будут сохраняться как строки и загружаться на клиентскую сторону, где вы сможете использовать их по мере необходимости.

См. примеры данных с пользовательскими свойствами [здесь](guides/data-formats.md)

### Связанный API

- [`date_format`](api/config/date_format.md)

### Связанные руководства

- [Объект события](guides/event-object-operations.md)

## Структура базы данных {#database-structure}

При настройке базы данных ожидаемая структура таблиц для событий Scheduler следующая:

- **таблица events** — хранит события Scheduler
- **id** - (*string/int/guid*) уникальный идентификатор события. Первичный ключ, автоинкремент.
- **start_date** - (*DateTime*) начальная дата события, не может быть NULL.
- **end_date** - (*DateTime*) конечная дата события, не может быть NULL.
- **text** - (*string*) заголовок/описание события.

Если у вас есть повторяющиеся события, добавьте следующие поля:

- **rrule** - (*string*) правило повторения в формате RFC-5545
- **duration** - (*number*) продолжительность каждого появления в секундах
- **recurring_event_id** - (*string/int/guid*) идентификатор родительской серии для изменённых/удалённых повторов
- **original_start** - (*DateTime*) исходная дата начала редактируемого/удалённого случая
- **deleted** - (*boolean*) помечает удалённые случаи

Вы можете определить любые дополнительные столбцы, они могут быть загружены на клиент и доступны для клиентского API.

### Связанные руководства

- [Повторяющиеся события](guides/recurring-events.md)

## Динамическая загрузка {#dynamic-loading}

По умолчанию dhtmlxScheduler загружает все данные сразу. Это может стать проблемой, когда вы используете большие наборы событий.
В таких случаях можно использовать режим динамической загрузки и подгружать данные частями, необходимыми для заполнения текущей видимой области Scheduler.

### Техника

Чтобы включить динамическую загрузку, вызовите метод [`setLoadMode()`](api/method/setloadmode.md):

~~~js
scheduler.setLoadMode("month");
scheduler.load("/api/events");
~~~

В качестве параметра метод принимает режим загрузки, который определяет размер загружаемых данных: *day, week, month или year.*

Например, если задать режим 'week', планировщик будет запрашивать данные только за текущую неделю и подгружать оставшиеся по требованию.

#### Как работают режимы загрузки

Предопределённые режимы загрузки задают интервал загрузки данных в пределах установленного периода. Например, вы открываете Week View в scheduler для следующих дат: с 2027-02-02 по 2027-02-09.
В зависимости от выбранного режима динамическая загрузка будет происходить следующим образом:

- для режима "day"

~~~js
scheduler.setLoadMode("day");
~~~

Планировщик будет запрашивать данные по дням, например: с 2027-02-02 по 2027-02-09.

- для режима "month"

~~~js
scheduler.setLoadMode("month");
~~~

Планировщик будет запрашивать данные по целым месяцам, например: с 2027-02-01 по 2027-03-01.

- для режима "year"

~~~js
scheduler.setLoadMode("year");
~~~

Планировщик будет запрашивать данные по целым годам, например: с 2027-01-01 по 2028-01-01.

В любом случае запрашиваемый интервал не будет меньше отрисованного.

Интервал загрузки определяет:

- частоту вызовов динамической загрузки

Чем больше интервал загрузки, тем реже будут вызываться вызовы динамической загрузки. Планировщик хранит в памяти уже загружённую часть данных и не будет повторно запрашивать её.

- длительность обработки отдельного запроса

Чем больше интервал загрузки, тем дольше обрабатывается запрос, поскольку загружается больше данных за один раз.

#### Запрос

Сгенерированные запросы выглядят так:

~~~js
/api/events?from=DATEHERE&to=DATEHERE
~~~

*где DATEHERE — корректное значение даты в формате, определённом опцией [`load_date`](api/config/load_date.md)*

### Связанный API

- [`setLoadMode()`](api/method/setloadmode.md)
- [`load_date`](api/config/load_date.md)

### Индикация загрузки

Когда размер данных велик, полезно отображать индикатор загрузки. Он будет показывать пользователю, что приложение действительно что-то делает.

Чтобы включить индикатор загрузки для scheduler, установите свойство [`show_loading`](api/config/show_loading.md) в *true*.

~~~js
scheduler.config.show_loading = true;
...
scheduler.init("scheduler_here", new Date(2027, 4, 10), "month");
~~~

:::note
Чтобы изменить изображение спиннера загрузки, замените 'imgs/loading.gif' на ваше собственное изображение.
:::

## Загрузка данных с Timeline и Units секций с сервера {#collections}

При загрузке данных в Timeline и Units виды вам нужно задать массив секций, которые будут загружаться в представления.

Чтобы загрузить данные, содержащие секции Timeline и Units, из бэкенда, нужно реализовать более расширенную конфигурацию:

- во время инициализации вида Timeline вместо массива sections используйте метод [`serverList()`](api/method/serverlist.md) и передайте имя коллекции в качестве аргумента:

~~~js
scheduler.createTimelineView({
    ....
    y_unit: scheduler.serverList("sections"),
    ...
});
~~~

- чтобы загрузить данные в scheduler, используйте метод [`load()`](api/method/load.md):

~~~js
scheduler.load("data.json");
~~~

Если вы получаете данные вручную (например, чтобы добавить заголовки), вы можете передать тот же payload в [`parse()`](api/method/parse.md):

~~~js
fetch("/api/timeline")
    .then((response) => response.json())
    .then((payload) => scheduler.parse(payload, "json"));
~~~ 

- во время реализации ответа данных scheduler на бэкенде используйте следующий формат:

~~~js title="data.json"
{
    "data":[
        {
            "id":"1",
            "start_date":"2027-03-02 00:00:00",
            "end_date":"2027-03-04 00:00:00",
            "text":"dblclick me!",
            "type":"1"
        },
        {
            "id":"2",
            "start_date":"2027-03-09 00:00:00",
            "end_date":"2027-03-11 00:00:00",
            "text":"and me!",
            "type":"2"
        },
        {
            "id":"3",
            "start_date":"2027-03-16 00:00:00",
            "end_date":"2027-03-18 00:00:00",
            "text":"and me too!",
            "type":"3"
        },
        {
            "id":"4",
            "start_date":"2027-03-02 08:00:00",
            "end_date":"2027-03-02 14:10:00",
            "text":"Type 2 event",
            "type":"2"
        }
    ],
    "collections": {
        "sections":[
            {"value":"1","label":"Simple"},
            {"value":"2","label":"Complex"},
            {"value":"3","label":"Unknown"}
        ]
    }
}
~~~  

В приведённом выше примере массив "data" содержит календарные события, а хэш "collections" содержит коллекции, на которые можно ссылаться через метод [`serverList()`](api/method/serverlist.md).

### Связанный API

- [`serverList()`](api/method/serverlist.md)

### Связанные руководства

- [Timeline view](views/timeline.md)
- [Units view](views/units.md)