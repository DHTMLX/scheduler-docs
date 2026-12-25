---
title: "在 Blazor 中使用 dhtmlxScheduler"
sidebar_label: "Blazor"
---

# 在 Blazor 中使用 dhtmlxScheduler

本教程将逐步指导你如何在 Blazor Web App 中承载 Scheduler。Blazor 渲染宿主页面，[JavaScript 互操作](https://learn.microsoft.com/en-us/aspnet/core/blazor/javascript-interoperability/) 初始化 Scheduler 组件，ASP.NET Core Web API 控制器则负责处理 CRUD 请求。

本应用使用 .NET 10 SDK 以及安装了 [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) 的 Visual Studio Code 构建。Visual Studio 2022 同样适用。为了让示例专注于 Scheduler 集成，演示将事件存储在内存列表中，而不是数据库中；如需持久化存储的示例，请参阅 [ASP.NET Core 集成指南](integrations/dotnet/howtostart-dotnet-core.md#step-3-creating-models-and-database)。

:::note
完整源代码 [可在 GitHub 上获取](https://github.com/DHTMLX/scheduler-howto-blazor)。
:::

## 第 1 步：创建项目 {#step-1-creating-a-project}

从命令行创建一个新的 Blazor Web App：

~~~bash
dotnet new blazor -o BlazorApp
cd BlazorApp
~~~

在 VS Code（`code .`）或 Visual Studio 2022 中打开生成的文件夹。默认模板提供了 `Components/App.razor`、`Components/Pages/Home.razor`、`Program.cs`，以及一个 `wwwroot/` 文件夹——这些正是我们需要的全部入口点。

## 第 2 步：将 Scheduler 添加到页面 {#step-2-adding-scheduler-to-the-page}

Scheduler 以 JavaScript 库的形式提供。请将其文件与我们自己的初始化脚本一起放在 **wwwroot/lib/scheduler/** 下，使 `wwwroot` 文件夹结构如下所示：

~~~text
wwwroot/
  lib/
    bootstrap/
    scheduler/
      dhtmlxscheduler.js
      dhtmlxscheduler.css
      scheduler.js
~~~

注意，在本演示中，scheduler 文件 [从项目的本地副本引入](guides/installation.md#adding-pro-edition-into-project)。如果你更喜欢 [CDN](guides/installation.md#cdn) 版本，请将下方的 `<link>` 和 `<script>` 标签替换为 CDN URL。

创建 `scheduler.js`，并编写一个最小的初始化函数：

~~~js title="wwwroot/lib/scheduler/scheduler.js"
function initScheduler() {
    scheduler.init("scheduler_here", new Date(), "week");
}
~~~

打开 **Components/App.razor**，在 `<head>` 中引用 Scheduler 的 CSS，并在 `<body>` 末尾引入两个脚本：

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

现在在主页上承载 Scheduler。将 **Components/Pages/Home.razor** 的内容替换为：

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

该页面渲染一个空的 `<div>`，并在首次渲染后通过 `IJSRuntime` 调用 JavaScript，将 Scheduler 挂载到该元素上。现在运行应用（`dotnet run`），你应该会在主页上看到一个空的 Scheduler。

接下来的步骤将向你展示如何创建后端 API，并将 Scheduler 连接到它。

## 第 3 步：创建模型 {#step-3-creating-models}

让我们从数据模型开始。你需要一个用于 scheduler 事件的类。从 .NET 的角度来看，dhtmlxScheduler 使用的是[非常规的模型属性名称](guides/data-formats.md#json)。这里采用了 [ASP.NET Core 教程](integrations/dotnet/howtostart-dotnet-core.md#define-dtos-and-mapping)中说明的相同 DTO 模式；下面是适配 Blazor 的版本。

在项目根目录中创建 **Models** 文件夹。首先是领域模型：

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

注意，scheduler 事件可以拥有各种附加属性，这些属性可以在日历中加以利用。这里我们只展示基本内容。

DTO 使用 Scheduler 在传输中期望的 snake_case 名称，并在日期与 ISO `yyyy-MM-ddTHH:mm:ss` 字符串之间进行转换：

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

## 第 4 步：实现 Web API {#step-4-implementing-web-api}

现在开始实现真正的 REST API。创建 **Controllers** 文件夹，并为我们的事件添加一个控制器：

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
为简单起见，此实现使用静态 `List<SchedulerEvent>`。数据不会在应用重启或多个用户之间持久化。这非常适合尝试 CRUD；在生产环境中，请将列表替换为 [Entity Framework Core 上下文](integrations/dotnet/howtostart-dotnet-core.md#step-3-creating-models-and-database)。
:::

接下来，更新 **Program.cs** 以注册该控制器：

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

最后一步是从 API 加载事件，并连接 [数据处理器](guides/server-integration.md#technique)，使更改回传到控制器。更新 `scheduler.js`：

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

默认的 `date_format` 配置字符串无法表达 ISO `T` 分隔符，因此本演示改为覆盖 [format_date](api/template/format_date.md) 和 [parse_date](api/template/parse_date.md) 模板。`toISOString()` 始终输出带有结尾 `Z` 的 UTC，而 `new Date(datestr)` 既能解析客户端生成的 UTC 字符串，也能解析服务器输出的本地时间字符串。

一切就绪。你现在可以运行应用，看到功能完备的 Scheduler。

## 另请参阅 {#see-also}

本教程中的 Web API 控制器是基于内存存储的基础 CRUD 框架。以下主题同样适用于 Blazor 宿主，但此处不再重复——请参阅 ASP.NET Core 集成指南：

- [动态加载](integrations/dotnet/howtostart-dotnet-core.md#dynamic-loading)——仅获取可见日期范围内的事件
- [重复事件](integrations/dotnet/howtostart-dotnet-core.md#recurring-events)——模型、DTO 以及 POST/PUT/DELETE 处理
- [错误处理中间件](integrations/dotnet/howtostart-dotnet-core.md#error-handling)
- [应用安全 / XSS 防护](integrations/dotnet/howtostart-dotnet-core.md#application-security)
- [后端集成故障排除](guides/troubleshooting.md)

对于持久化后端（Entity Framework Core + SQL Server），[ASP.NET Core 教程](integrations/dotnet/howtostart-dotnet-core.md)涵盖了完整的设置。

## 下一步 {#whats-next}

现在你已经拥有一个功能完备的 Scheduler。你可以在 [GitHub](https://github.com/DHTMLX/scheduler-howto-blazor) 上查看完整代码，克隆或下载后用于你的项目。

你还可以查看 [Scheduler 众多功能的指南](/guides/)，或 [将 Scheduler 与其他后端框架集成的教程](integrations/howtostart-guides.md)。
