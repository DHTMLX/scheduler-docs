---
title: "dhtmlxScheduler mit Blazor"
sidebar_label: "Blazor"
---

# dhtmlxScheduler mit Blazor

Dieses Tutorial zeigt Schritt für Schritt, wie Sie Scheduler in einer Blazor-Web-App einbinden. Blazor rendert die Host-Seite, [JavaScript-Interop](https://learn.microsoft.com/en-us/aspnet/core/blazor/javascript-interoperability/) initialisiert das Scheduler-Widget, und ein ASP.NET-Core-Web-API-Controller bearbeitet die CRUD-Anfragen.

Die Anwendung wird mit dem .NET 10 SDK und Visual Studio Code mit dem [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) erstellt. Visual Studio 2022 funktioniert ebenso. Damit sich das Beispiel auf die Scheduler-Integration konzentriert, speichert die Demo Ereignisse in einer In-Memory-Liste statt in einer Datenbank. Ein Beispiel mit dauerhafter Speicherung finden Sie im [ASP.NET-Core-Integrationsleitfaden](integrations/dotnet/howtostart-dotnet-core.md#step-3-creating-models-and-database).

:::note
Den vollständigen Quellcode finden Sie [auf GitHub](https://github.com/DHTMLX/scheduler-howto-blazor).
:::

## Schritt 1: Erstellen eines Projekts {#step-1-creating-a-project}

Erstellen Sie über die Kommandozeile eine neue Blazor-Web-App:

~~~bash
dotnet new blazor -o BlazorApp
cd BlazorApp
~~~

Öffnen Sie den entstandenen Ordner in VS Code (`code .`) oder in Visual Studio 2022. Die Standardvorlage stellt `Components/App.razor`, `Components/Pages/Home.razor`, `Program.cs` und einen Ordner `wwwroot/` bereit. Das sind alle Einstiegspunkte, die wir benötigen.

## Schritt 2: Hinzufügen von Scheduler zur Seite {#step-2-adding-scheduler-to-the-page}

Scheduler wird als JavaScript-Bibliothek bereitgestellt. Legen Sie ihre Dateien zusammen mit unserem eigenen Initialisierungsskript unter **wwwroot/lib/scheduler/** ab, sodass die Ordnerstruktur `wwwroot` so aussieht:

~~~text
wwwroot/
  lib/
    bootstrap/
    scheduler/
      dhtmlxscheduler.js
      dhtmlxscheduler.css
      scheduler.js
~~~

Beachten Sie, dass die Scheduler-Dateien in dieser Demo [aus der lokalen Projektkopie eingebunden](guides/installation.md#adding-pro-edition-into-project) werden. Wenn Sie die [CDN](guides/installation.md#cdn)-Version bevorzugen, ersetzen Sie die Tags `<link>` und `<script>` unten durch CDN-URLs.

Erstellen Sie `scheduler.js` mit einer minimalen Initialisierungsfunktion:

~~~js title="wwwroot/lib/scheduler/scheduler.js"
function initScheduler() {
    scheduler.init("scheduler_here", new Date(), "week");
}
~~~

Öffnen Sie **Components/App.razor** und referenzieren Sie das Scheduler-CSS in `<head>` sowie die beiden Skripte am Ende von `<body>`:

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

Binden Sie Scheduler nun auf der Startseite ein. Ersetzen Sie den Inhalt von **Components/Pages/Home.razor** durch:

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

Die Seite rendert ein leeres `<div>` und ruft nach dem ersten Renderdurchlauf über `IJSRuntime` JavaScript auf, um Scheduler daran anzuhängen. Starten Sie die Anwendung jetzt (`dotnet run`). Auf der Startseite sollte nun ein leerer Scheduler erscheinen.

In den nächsten Schritten zeigen wir Ihnen, wie Sie eine Backend-API erstellen und Scheduler damit verbinden.

## Schritt 3: Erstellen von Modellen {#step-3-creating-models}

Beginnen wir mit einem Datenmodell. Sie benötigen eine Klasse für Scheduler-Ereignisse. dhtmlxScheduler verwendet [aus Sicht der .NET-Welt ungewöhnliche Namen für Modelleigenschaften](guides/data-formats.md#json). Dabei kommt dasselbe DTO-Muster zum Einsatz, das im [ASP.NET-Core-Tutorial](integrations/dotnet/howtostart-dotnet-core.md#define-dtos-and-mapping) erklärt wird. Die an Blazor angepasste Version folgt unten.

Erstellen Sie im Projektstammverzeichnis einen Ordner **Models**. Legen Sie zuerst das Domänenmodell an:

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

Beachten Sie, dass Scheduler-Ereignisse beliebige zusätzliche Eigenschaften haben können, die im Kalender genutzt werden können. Hier zeigen wir nur die Grundlagen.

Das DTO verwendet die snake_case-Namen, die Scheduler auf der Leitung erwartet, und wandelt Datumswerte in ISO `yyyy-MM-ddTHH:mm:ss`-Strings um und zurück:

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

## Schritt 4: Implementieren der Web API {#step-4-implementing-web-api}

Nun folgt die eigentliche REST-API-Implementierung. Erstellen Sie den Ordner **Controllers** und legen Sie einen Controller für unsere Ereignisse an:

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
Diese Implementierung verwendet der Einfachheit halber eine statische `List<SchedulerEvent>`. Die Daten bleiben nach einem Neustart der App oder bei mehreren Benutzern nicht erhalten. Das ist gut geeignet, um CRUD auszuprobieren. Für den Produktivbetrieb ersetzen Sie die Liste durch einen [Entity-Framework-Core-Kontext](integrations/dotnet/howtostart-dotnet-core.md#step-3-creating-models-and-database).
:::

Aktualisieren Sie als Nächstes **Program.cs**, um den Controller zu registrieren:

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

Der letzte Teil besteht darin, Ereignisse aus der API zu laden und einen [Data Processor](guides/server-integration.md#technique) anzubinden, damit Änderungen an den Controller zurückgeleitet werden. Aktualisieren Sie `scheduler.js`:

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

Die Standard-Konfigurationszeichenkette `date_format` kann das ISO-`T`-Trennzeichen nicht abbilden. Daher überschreibt die Demo stattdessen die Templates [format_date](api/template/format_date.md) und [parse_date](api/template/parse_date.md). `toISOString()` gibt immer UTC mit einem abschließenden `Z` aus, und `new Date(datestr)` parst sowohl die UTC-Strings, die der Client erzeugt, als auch die lokalen Zeitstrings, die der Server ausgibt.

Alles ist bereit. Sie können die Anwendung nun starten und den vollständig funktionsfähigen Scheduler sehen.

## Siehe auch {#see-also}

Der Web-API-Controller in diesem Tutorial ist ein einfaches CRUD-Grundgerüst auf Basis von In-Memory-Speicher. Die folgenden Themen gelten gleichermaßen für einen Blazor-Host, werden hier aber nicht wiederholt. Folgen Sie dazu dem ASP.NET-Core-Integrationsleitfaden:

- [Dynamisches Laden](integrations/dotnet/howtostart-dotnet-core.md#dynamic-loading): nur Ereignisse im sichtbaren Datumsbereich laden
- [Wiederkehrende Ereignisse](integrations/dotnet/howtostart-dotnet-core.md#recurring-events): Modell, DTO und Behandlung von POST/PUT/DELETE
- [Middleware für die Fehlerbehandlung](integrations/dotnet/howtostart-dotnet-core.md#error-handling)
- [Anwendungssicherheit / XSS-Schutz](integrations/dotnet/howtostart-dotnet-core.md#application-security)
- [Fehlerbehebung bei der Backend-Integration](guides/troubleshooting.md)

Für ein dauerhaftes Backend (Entity Framework Core + SQL Server) behandelt das [ASP.NET-Core-Tutorial](integrations/dotnet/howtostart-dotnet-core.md) die vollständige Einrichtung.

## Nächste Schritte {#whats-next}

Sie haben jetzt einen voll funktionsfähigen Scheduler. Den vollständigen Code finden Sie [auf GitHub](https://github.com/DHTMLX/scheduler-howto-blazor). Sie können ihn klonen oder herunterladen und für Ihre Projekte verwenden.

Außerdem können Sie sich die [Leitfäden zu den zahlreichen Funktionen von Scheduler](/guides/) ansehen oder die Tutorials zur [Integration von Scheduler mit anderen Backend-Frameworks](integrations/howtostart-guides.md) durcharbeiten.
