---
title: "Blazor를 사용한 dhtmlxScheduler"
sidebar_label: "Blazor"
---

# Blazor를 사용한 dhtmlxScheduler

이 튜토리얼은 Blazor Web App 안에 Scheduler를 호스팅하는 방법을 단계별로 안내합니다. Blazor가 호스트 페이지를 렌더링하고, [JavaScript 상호 운용](https://learn.microsoft.com/en-us/aspnet/core/blazor/javascript-interoperability/)이 Scheduler 위젯을 초기화하며, ASP.NET Core Web API 컨트롤러가 CRUD 요청을 처리합니다.

이 애플리케이션은 .NET 10 SDK와 [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit)이 설치된 Visual Studio Code로 만들어졌습니다. Visual Studio 2022에서도 작동합니다. 예제를 Scheduler 통합에 집중시키기 위해 데모는 이벤트를 데이터베이스가 아닌 메모리 내 목록에 저장합니다. 영구 저장소 예제는 [ASP.NET Core 통합 가이드](integrations/dotnet/howtostart-dotnet-core.md#step-3-creating-models-and-database)를 참조하세요.

:::note
완전한 소스 코드는 [GitHub에서 확인할 수 있습니다](https://github.com/DHTMLX/scheduler-howto-blazor).
:::

## 1단계. 프로젝트 생성 {#step-1-creating-a-project}

명령줄에서 새 Blazor Web App을 만드세요:

~~~bash
dotnet new blazor -o BlazorApp
cd BlazorApp
~~~

결과 폴더를 VS Code(`code .`) 또는 Visual Studio 2022에서 여세요. 기본 템플릿에는 `Components/App.razor`, `Components/Pages/Home.razor`, `Program.cs` 및 `wwwroot/` 폴더가 있으며, 이 모두가 필요한 진입점입니다.

## 2단계. 페이지에 Scheduler 추가 {#step-2-adding-scheduler-to-the-page}

Scheduler는 JavaScript 라이브러리로 제공됩니다. 해당 파일을 자체 초기화 스크립트와 함께 **wwwroot/lib/scheduler/** 아래에 배치하여 `wwwroot` 폴더 구조가 다음과 같도록 하세요:

~~~text
wwwroot/
  lib/
    bootstrap/
    scheduler/
      dhtmlxscheduler.js
      dhtmlxscheduler.css
      scheduler.js
~~~

참고로 이 데모에서는 Scheduler 파일을 [프로젝트의 로컬 사본에서 추가](guides/installation.md#adding-pro-edition-into-project)합니다. [CDN](guides/installation.md#cdn) 버전을 사용하려면 아래의 `<link>` 및 `<script>` 태그를 CDN URL로 바꾸세요.

최소 초기화 함수를 사용하여 `scheduler.js`를 만드세요:

~~~js title="wwwroot/lib/scheduler/scheduler.js"
function initScheduler() {
    scheduler.init("scheduler_here", new Date(), "week");
}
~~~

**Components/App.razor**를 열고, `<head>`에 Scheduler CSS를, `<body>`의 끝에 두 스크립트를 참조하세요:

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

이제 홈 페이지에 Scheduler를 호스팅하세요. **Components/Pages/Home.razor**의 내용을 다음으로 바꾸세요:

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

페이지는 빈 `<div>`를 렌더링하며, 첫 렌더링 후 `IJSRuntime`를 통해 JavaScript를 호출하여 Scheduler를 연결합니다. 이제 애플리케이션을 실행하면(`dotnet run`) 홈 페이지에 빈 Scheduler가 표시됩니다.

다음 단계에서는 백엔드 API를 만들고 Scheduler를 연결하는 방법을 보여 줍니다.

## 3단계. 모델 만들기 {#step-3-creating-models}

먼저 데이터 모델부터 시작하겠습니다. Scheduler 이벤트용 클래스가 필요합니다. dhtmlxScheduler는 .NET 관점에서 [관례와 다른 모델 속성 이름](guides/data-formats.md#json)을 사용합니다. 이는 [ASP.NET Core 튜토리얼](integrations/dotnet/howtostart-dotnet-core.md#define-dtos-and-mapping)에서 설명한 것과 같은 DTO 패턴이며, Blazor에 맞게 조정된 버전은 아래와 같습니다.

프로젝트 루트에 **Models** 폴더를 만드세요. 먼저 도메인 모델입니다:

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

Scheduler 이벤트에는 캘린더에서 활용할 수 있는 다양한 추가 속성이 있을 수 있습니다. 여기서는 기본적인 내용만 보여 드립니다.

DTO는 Scheduler가 와이어에서 기대하는 snake_case 이름을 사용하며, 날짜를 ISO `yyyy-MM-ddTHH:mm:ss` 문자열로 변환하고 다시 되돌립니다:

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

## 4단계. Web API 구현 {#step-4-implementing-web-api}

이제 실제 REST API 구현을 시작할 차례입니다. **Controllers** 폴더를 만들고 이벤트용 컨트롤러를 추가하세요:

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
이 구현은 단순화를 위해 정적 `List<SchedulerEvent>`를 사용합니다. 데이터는 앱 재시작이나 여러 사용자 간에 유지되지 않습니다. CRUD를 시험해 보기에는 적합합니다. 프로덕션에서는 목록을 [Entity Framework Core 컨텍스트](integrations/dotnet/howtostart-dotnet-core.md#step-3-creating-models-and-database)로 바꾸세요.
:::

다음으로 **Program.cs**를 업데이트하여 컨트롤러를 등록하세요:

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

마지막 단계는 API에서 이벤트를 로드하고 [데이터 프로세서](guides/server-integration.md#technique)를 연결하여 변경 사항이 컨트롤러로 전달되도록 하는 것입니다. `scheduler.js`를 업데이트하세요:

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

기본 `date_format` 구성 문자열로는 ISO `T` 구분자를 표현할 수 없으므로, 데모에서는 [format_date](api/template/format_date.md)와 [parse_date](api/template/parse_date.md) 템플릿을 대신 재정의합니다. `toISOString()`는 항상 끝에 `Z`가 붙은 UTC를 출력하고, `new Date(datestr)`는 클라이언트가 만든 UTC 문자열과 서버가 출력한 로컬 시간 문자열을 모두 파싱합니다.

모든 준비가 끝났습니다. 애플리케이션을 실행하여 완전한 기능의 Scheduler를 확인하세요.

## 관련 항목 {#see-also}

이 튜토리얼의 Web API 컨트롤러는 인메모리 저장소 위에 구현된 기본 CRUD 골격입니다. 아래 주제들도 Blazor 호스트에 똑같이 적용되지만 여기에 반복하지 않았습니다. ASP.NET Core 통합 가이드를 따르세요:

- [동적 로딩](integrations/dotnet/howtostart-dotnet-core.md#dynamic-loading) - 보이는 날짜 범위의 이벤트만 가져오기
- [반복 이벤트](integrations/dotnet/howtostart-dotnet-core.md#recurring-events) - 모델, DTO, POST/PUT/DELETE 처리
- [오류 처리 미들웨어](integrations/dotnet/howtostart-dotnet-core.md#error-handling)
- [애플리케이션 보안 / XSS 보호](integrations/dotnet/howtostart-dotnet-core.md#application-security)
- [백엔드 통합 문제 해결](guides/troubleshooting.md)

영구 백엔드(Entity Framework Core + SQL Server)의 경우 [ASP.NET Core 튜토리얼](integrations/dotnet/howtostart-dotnet-core.md)에서 전체 설정을 다룹니다.

## 다음 단계 {#whats-next}

이제 완전히 작동하는 Scheduler가 준비되었습니다. 전체 코드는 [GitHub](https://github.com/DHTMLX/scheduler-howto-blazor)에서 확인하고, 복제하거나 다운로드하여 프로젝트에 사용할 수 있습니다.

[Scheduler의 여러 기능 가이드](/guides/)를 살펴보거나 [다른 백엔드 프레임워크와 Scheduler의 통합](integrations/howtostart-guides.md)에 대한 튜토리얼을 확인할 수도 있습니다.
