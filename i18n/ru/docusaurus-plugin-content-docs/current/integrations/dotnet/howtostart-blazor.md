---
title: "dhtmlxScheduler с Blazor"
sidebar_label: "Blazor"
---

# dhtmlxScheduler с Blazor

Это руководство пошагово показывает, как разместить Scheduler внутри Blazor Web App. Blazor формирует хост-страницу, [взаимодействие с JavaScript](https://learn.microsoft.com/en-us/aspnet/core/blazor/javascript-interoperability/) инициализирует виджет Scheduler, а контроллер ASP.NET Core Web API обрабатывает запросы CRUD.

Приложение создано с помощью .NET 10 SDK и Visual Studio Code с расширением [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit). Подойдёт и Visual Studio 2022. Чтобы пример оставался сосредоточенным на интеграции Scheduler, демо хранит события в списке в памяти, а не в базе данных; пример с постоянным хранилищем см. в [руководстве по интеграции ASP.NET Core](integrations/dotnet/howtostart-dotnet-core.md#step-3-creating-models-and-database).

:::note
Полный исходный код [доступен на GitHub](https://github.com/DHTMLX/scheduler-howto-blazor).
:::

## Шаг 1. Создание проекта {#step-1-creating-a-project}

Создайте новое Blazor Web App из командной строки:

~~~bash
dotnet new blazor -o BlazorApp
cd BlazorApp
~~~

Откройте получившуюся папку в VS Code (`code .`) или в Visual Studio 2022. Шаблон по умолчанию содержит `Components/App.razor`, `Components/Pages/Home.razor`, `Program.cs` и папку `wwwroot/` — все точки входа, которые понадобятся нам.

## Шаг 2. Добавление Scheduler на страницу {#step-2-adding-scheduler-to-the-page}

Scheduler поставляется как библиотека JavaScript. Поместите его файлы вместе с нашим скриптом инициализации в **wwwroot/lib/scheduler/**, чтобы структура `wwwroot` выглядела так:

~~~text
wwwroot/
  lib/
    bootstrap/
    scheduler/
      dhtmlxscheduler.js
      dhtmlxscheduler.css
      scheduler.js
~~~

Обратите внимание: в этом демо файлы scheduler [добавляются из локальной копии проекта](guides/installation.md#adding-pro-edition-into-project). Если вы предпочитаете версию с [CDN](guides/installation.md#cdn), замените теги `<link>` и `<script>` ниже на URL из CDN.

Создайте `scheduler.js` с минимальной функцией инициализации:

~~~js title="wwwroot/lib/scheduler/scheduler.js"
function initScheduler() {
    scheduler.init("scheduler_here", new Date(), "week");
}
~~~

Откройте **Components/App.razor** и подключите CSS Scheduler в `<head>`, а два скрипта добавьте в конец `<body>`:

~~~html title="Components/App.razor"
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <base href="/" />
    <ResourcePreloader />
    <link rel="stylesheet" href="@Assets["lib/bootstrap/dist/css/bootstrap.min.css"]" />
    <link rel="stylesheet" href="@Assets["app.css"]" />
    <link rel="stylesheet" href="@Assets["BlazorApp.styles.css"]" />
    <link rel="stylesheet" href="@Assets["lib/scheduler/dhtmlxscheduler.css"]" /> /*!*/
    <ImportMap />
    <link rel="icon" type="image/png" href="favicon.png" />
    <HeadOutlet />
</head>
<body>
    <Routes />
    <ReconnectModal />
    <script src="@Assets["_framework/blazor.web.js"]"></script>
    <script src="@Assets["lib/scheduler/dhtmlxscheduler.js"]"></script> /*!*/
    <script src="@Assets["lib/scheduler/scheduler.js"]"></script> /*!*/
</body>
</html>
~~~

Теперь разместите Scheduler на главной странице. Замените содержимое **Components/Pages/Home.razor** на:

~~~razor title="Components/Pages/Home.razor"
@page "/"
@inject IJSRuntime JSRuntime
@rendermode InteractiveServer

<h3>Scheduler</h3>

<div id="scheduler_here" style="width: 100%; height: 600px; border: 1px solid #ccc;"></div>

@code {
    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if (firstRender)
        {
            await JSRuntime.InvokeVoidAsync("initScheduler");
        }
    }
}
~~~

Страница выводит пустой `<div>` и после первого прохода отрисовки вызывает JavaScript через `IJSRuntime`, чтобы подключить к нему Scheduler. Запустите приложение (`dotnet run`) — на главной странице должен появиться пустой Scheduler.

Следующие шаги покажут, как создать бэкенд API и подключить к нему Scheduler.

## Шаг 3. Создание моделей {#step-3-creating-models}

Начнём с модели данных. Нужен класс для событий планировщика. dhtmlxScheduler использует [нестандартные имена свойств модели](guides/data-formats.md#json) с точки зрения мира .NET. Здесь применяется тот же шаблон DTO, что описан в [руководстве по ASP.NET Core](integrations/dotnet/howtostart-dotnet-core.md#define-dtos-and-mapping); адаптированная для Blazor версия приведена ниже.

Создайте папку **Models** в корне проекта. Сначала доменная модель:

~~~csharp title="Models/SchedulerEvent.cs"
namespace BlazorApp.Models;

public class SchedulerEvent
{
    public int Id { get; set; }
    public string? Text { get; set; }
    public DateTime StartDate { get; set; }
    public DateTime EndDate { get; set; }
}
~~~

Обратите внимание: события Scheduler могут иметь любые дополнительные свойства, которые можно использовать в календаре. Здесь показаны только базовые.

DTO использует имена в snake_case, которые ожидает Scheduler, и преобразует даты в строки ISO `yyyy-MM-ddTHH:mm:ss` и обратно:

~~~csharp title="Models/WebAPIEvent.cs"
namespace BlazorApp.Models;

public class WebAPIEvent
{
    public int id { get; set; }
    public string? text { get; set; }
    public string? start_date { get; set; }
    public string? end_date { get; set; }

    // SchedulerEvent -> WebAPIEvent
    public static explicit operator WebAPIEvent(SchedulerEvent ev)
    {
        return new WebAPIEvent
        {
            id = ev.Id,
            text = ev.Text,
            start_date = ev.StartDate.ToString("yyyy-MM-ddTHH:mm:ss"),
            end_date = ev.EndDate.ToString("yyyy-MM-ddTHH:mm:ss")
        };
    }

    // WebAPIEvent -> SchedulerEvent
    public static explicit operator SchedulerEvent(WebAPIEvent ev)
    {
        return new SchedulerEvent
        {
            Id = ev.id,
            Text = ev.text,
            StartDate = ev.start_date != null ? DateTime.Parse(ev.start_date) : DateTime.UtcNow,
            EndDate = ev.end_date != null ? DateTime.Parse(ev.end_date) : DateTime.UtcNow
        };
    }
}
~~~

## Шаг 4. Реализация Web API {#step-4-implementing-web-api}

Теперь пора реализовать REST API. Создайте папку **Controllers** и добавьте контроллер для наших событий:

~~~csharp title="Controllers/SchedulerController.cs"
using BlazorApp.Models;
using Microsoft.AspNetCore.Mvc;

namespace BlazorApp.Controllers;

[ApiController]
[Route("api/scheduler")]
public class SchedulerController : ControllerBase
{
    private static List<SchedulerEvent> _events = new()
    {
        new SchedulerEvent
        {
            Id = 1,
            Text = "Test event 1",
            StartDate = DateTime.Now.Date.AddHours(6),
            EndDate = DateTime.Now.Date.AddHours(8)
        },
        new SchedulerEvent
        {
            Id = 2,
            Text = "Test event 2",
            StartDate = DateTime.Now.Date.AddHours(9),
            EndDate = DateTime.Now.Date.AddHours(11)
        }
    };

    private static int _nextId = 3;

    [HttpGet]
    public IActionResult Get() => Ok(_events.Select(e => (WebAPIEvent)e));

    [HttpPost]
    public IActionResult Post([FromBody] WebAPIEvent dto)
    {
        if (!ModelState.IsValid) return BadRequest();
        var evt = (SchedulerEvent)dto;
        evt.Id = _nextId++;
        _events.Add(evt);
        return Ok(new { tid = evt.Id, action = "inserted" });
    }

    [HttpPut("{id:int}")]
    public IActionResult Put(int id, [FromBody] WebAPIEvent dto)
    {
        if (!ModelState.IsValid) return BadRequest();
        var index = _events.FindIndex(e => e.Id == id);
        if (index == -1) return NotFound();
        var evt = (SchedulerEvent)dto;
        evt.Id = id;
        _events[index] = evt;
        return Ok(new { action = "updated" });
    }

    [HttpDelete("{id:int}")]
    public IActionResult Delete(int id)
    {
        var removed = _events.RemoveAll(e => e.Id == id) > 0;
        return removed ? Ok(new { action = "deleted" }) : NotFound();
    }
}
~~~

:::note
Эта реализация использует статический `List<SchedulerEvent>` для простоты: данные не сохраняются между перезапусками приложения и не разделяются между пользователями. Подходит для пробы CRUD; для продакшена замените список на [контекст Entity Framework Core](integrations/dotnet/howtostart-dotnet-core.md#step-3-creating-models-and-database).
:::

Далее обновите **Program.cs**, чтобы зарегистрировать контроллер:

~~~csharp title="Program.cs"
using BlazorApp.Components;

var builder = WebApplication.CreateBuilder(args);

// Blazor services
builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents();
builder.Services.AddServerSideBlazor()
    .AddCircuitOptions(options =>
    {
        options.DetailedErrors = true;
    });

// Web API controllers
builder.Services.AddControllers(); /*!*/

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error", createScopeForErrors: true);
    app.UseHsts();
}
app.UseStatusCodePagesWithReExecute("/not-found", createScopeForStatusCodePages: true);
app.UseHttpsRedirection();
app.UseAntiforgery();

app.MapStaticAssets();
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();

// Map API endpoints
app.MapControllers(); /*!*/

app.Run();
~~~

Последняя часть — загрузить события из API и подключить [обработчик данных](guides/server-integration.md#technique), чтобы изменения передавались обратно в контроллер. Обновите `scheduler.js`:

~~~js title="wwwroot/lib/scheduler/scheduler.js"
function initScheduler() {
    // The C# DTO emits ISO yyyy-MM-ddTHH:mm:ss; the default date_format config can't
    // express the "T" delimiter, so override the format_date / parse_date templates.
    scheduler.templates.format_date = function (date) { /*!*/
        return date.toISOString(); /*!*/
    }; /*!*/
    scheduler.templates.parse_date = function (datestr) { /*!*/
        return new Date(datestr); /*!*/
    }; /*!*/

    scheduler.init("scheduler_here", new Date(), "week");

    // load data from backend
    scheduler.load("/api/scheduler"); /*!*/
    // connect backend to scheduler
    const dp = scheduler.createDataProcessor({ /*!*/
        url: "/api/scheduler", /*!*/
        mode: "REST-JSON" /*!*/
    }); /*!*/
}
~~~

Строка конфигурации `date_format` по умолчанию не может выразить разделитель ISO `T`, поэтому демо переопределяет шаблоны [format_date](api/template/format_date.md) и [parse_date](api/template/parse_date.md). `toISOString()` всегда выдаёт UTC с завершающим `Z`, а `new Date(datestr)` разбирает и строки UTC, которые формирует клиент, и строки местного времени, которые выдаёт сервер.

Всё готово. Можно запустить приложение и увидеть полноценный Scheduler.

## См. также {#see-also}

Контроллер Web API в этом руководстве — базовый скелет CRUD поверх хранилища в памяти. Темы ниже относятся в равной мере и к хосту Blazor, но здесь не дублируются — следуйте руководству по интеграции ASP.NET Core:

- [Динамическая загрузка](integrations/dotnet/howtostart-dotnet-core.md#dynamic-loading) — загрузка только событий в видимом диапазоне дат
- [Повторяющиеся события](integrations/dotnet/howtostart-dotnet-core.md#recurring-events) — модель, DTO и обработка POST/PUT/DELETE
- [Middleware обработки ошибок](integrations/dotnet/howtostart-dotnet-core.md#error-handling)
- [Безопасность приложения / защита от XSS](integrations/dotnet/howtostart-dotnet-core.md#application-security)
- [Устранение неполадок интеграции с бэкендом](guides/troubleshooting.md)

Для постоянного бэкенда (Entity Framework Core + SQL Server) [руководство по ASP.NET Core](integrations/dotnet/howtostart-dotnet-core.md) описывает полную настройку.

## Что дальше {#whats-next}

Теперь у вас есть полностью работающий Scheduler. Полный код можно посмотреть на [GitHub](https://github.com/DHTMLX/scheduler-howto-blazor), клонировать или скачать и использовать в своих проектах.

Также можно изучить [руководства по многим функциям Scheduler](/guides/) или [руководства по интеграции Scheduler с другими бэкенд-фреймворками](integrations/howtostart-guides.md).
