---
title: "dhtmlxScheduler mit PHP:Laravel"
sidebar_label: "dhtmlxScheduler mit PHP:Laravel"
---

# dhtmlxScheduler mit PHP:Laravel (v11+)

Diese Anleitung beschreibt die Integration von dhtmlxScheduler in eine [Laravel](https://laravel.com/) Anwendung.

Es gibt auch Anleitungen zur Server-seitigen Integration mit anderen Plattformen:

- [dhtmlxScheduler mit ASP.NET Core](/integrations/dotnet/howtostart-dotnet-core.md)
- [dhtmlxScheduler mit ASP.NET MVC](/integrations/dotnet/howtostart-dotnet.md)
- [dhtmlxScheduler mit Node.js](/integrations/node/howtostart-nodejs.md)
- [dhtmlxScheduler mit FastAPI](/integrations/python/howtostart-fastapi.md)
- [dhtmlxScheduler mit PHP](/integrations/php/howtostart-plain-php.md)
- [dhtmlxScheduler mit PHP:Slim](/integrations/php/howtostart-php-slim4.md)
- [dhtmlxScheduler mit SalesForce LWC](/integrations/salesforce/howtostart-salesforce.md)
- [dhtmlxScheduler mit Ruby on Rails](/integrations/other/howtostart-ruby.md)
- [dhtmlxScheduler mit dhtmlxConnector](/integrations/other/howtostart-connector.md)

Den [kompletten Beispielcode findest du auf GitHub](https://github.com/DHTMLX/scheduler-howto-laravel) oder folge den untenstehenden Schritt-für-Schritt-Anweisungen.

:::note
Der vollständige Quellcode ist [auf GitHub verfügbar](https://github.com/DHTMLX/scheduler-howto-laravel).
:::

## Schritt 1. Initialisierung eines Projekts

### Projekt erstellen

Beginne mit dem Erstellen einer neuen Laravel-Anwendung mit [Composer](https://getcomposer.org/):

~~~php
composer create-project laravel/laravel scheduler-howto-laravel
~~~

Dieser Vorgang dauert einen Moment, um alle notwendigen Dateien herunterzuladen und einzurichten. Nach Abschluss kannst du die Einrichtung mit folgendem Befehl überprüfen:

~~~php
cd scheduler-howto-laravel
php artisan serve
~~~

Nun solltest du die Standard-Willkommensseite von Laravel sehen:

![howtostart_laravel_blank_page](/img/howtostart_laravel_blank_page.png)

## Schritt 2. Scheduler zur Seite hinzufügen

### Eine View hinzufügen

Als Nächstes fügst du eine neue Seite hinzu, die dhtmlxScheduler enthält. Erstelle eine neue View-Datei mit dem Namen *scheduler.blade.php* im Verzeichnis *resources/views*:

~~~html title="resources/views/scheduler.blade.php"
<!DOCTYPE html>
<head>
   <meta http-equiv="Content-type" content="text/html; charset=utf-8">

   <script src="https://cdn.dhtmlx.com/scheduler/edge/dhtmlxscheduler.js"></script>
   <link href="https://cdn.dhtmlx.com/scheduler/edge/dhtmlxscheduler.css"
         rel="stylesheet">

   <style type="text/css">
       html, body{
           height:100%;
           padding:0px;
           margin:0px;
           overflow: hidden;
       }

   </style>
</head>
<body>
<div id="scheduler_here" class="dhx_cal_container" style='width:100%; height:100%;'>
   <div class="dhx_cal_navline">
       <div class="dhx_cal_prev_button">&nbsp;</div>
       <div class="dhx_cal_next_button">&nbsp;</div>
       <div class="dhx_cal_today_button"></div>
       <div class="dhx_cal_date"></div>
       <div class="dhx_cal_tab" name="day_tab"></div>
       <div class="dhx_cal_tab" name="week_tab"></div>
       <div class="dhx_cal_tab" name="month_tab"></div>
   </div>
   <div class="dhx_cal_header"></div>
   <div class="dhx_cal_data"></div>
</div>
<script type="text/javascript">
    scheduler.init("scheduler_here", new Date(2026, 0, 6), "week");
</script>
</body>
~~~

Dies erstellt eine grundlegende HTML-Struktur, bindet die dhtmlxScheduler-Ressourcen vom [CDN](/guides/cdn-links-list.md) ein und initialisiert den Scheduler mit der [init](api/method/init.md) Methode.

Beachte, dass sowohl für den Body als auch für den Scheduler-Container eine Höhe von 100% festgelegt ist. Da der Scheduler sich an die Größe seines Containers anpasst, ist diese Angabe notwendig.

### Die Standardroute ändern

Damit die neue Seite erreichbar ist, passe die Standardroute an, damit der Scheduler beim Aufruf der App angezeigt wird.

Bearbeite *routes/web.php*, um die Root-Route zu ändern:

~~~php title="routes/web.php"
<?php

use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('scheduler');
});
~~~

Starte die App neu und prüfe, ob die Scheduler-Seite geladen wird:

![howtostart_laravel_empty_scheduler](/img/howtostart_laravel_empty_scheduler.png)

## Schritt 3. Eine Datenbank vorbereiten

Der Scheduler ist derzeit leer. Im nächsten Schritt erfolgt die Anbindung an eine Datenbank und das Befüllen mit Daten.

### Eine Datenbank erstellen

Stelle sicher, dass du die Datenbankverbindung in der *.env*-Datei konfigurierst, zum Beispiel:

~~~php title=".env"
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=scheduler-test
DB_USERNAME=root
DB_PASSWORD=
~~~

Erstelle anschließend die [Model-Klassen](https://laravel.com/docs/11.x/eloquent#defining-models) und [Migrationen](https://laravel.com/docs/11.x/migrations#generating-migrations) mit Artisan:

~~~php
php artisan make:model Event --migration
~~~

Dieser Befehl erzeugt Migrationsdateien im Ordner `database/migrations`. Definiere darin das Datenbankschema entsprechend der [erwarteten Tabellenstruktur für Scheduler](/guides/loading-data.md#database-structure).

Hier ist der Migrationscode für die Events-Tabelle:

~~~php title="database/migrations/_create_events_table.php"
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateEventsTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('events', function (Blueprint $table) {
            $table->increments('id');
            $table->string('text');
            $table->dateTime('start_date');
            $table->dateTime('end_date');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('events');
    }
}
~~~

Führe die Migration aus, um die Tabelle zu erstellen:

~~~php
php artisan migrate
~~~

Erzeuge als Nächstes Beispieldaten mit einer [Seeder](https://laravel.com/docs/11.x/seeding)-Klasse:

~~~php
php artisan make:seeder EventsTableSeeder
~~~

Füge Beispiel-Events in **EventsTableSeeder** hinzu:

~~~php title="database/seeds/EventsTableSeeder.php"
<?php
namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;

class EventsTableSeeder extends Seeder
{
   public function run()
   {
       DB::table('events')->insert([
           ['id'=>1, 'text'=>'Event #1', 'start_date'=>'2026-01-05 08:00:00',
                'end_date'=>'2026-01-05 12:00:00'],
           ['id'=>2, 'text'=>'Event #2', 'start_date'=>'2026-01-06 15:00:00',
                'end_date'=>'2026-01-06 16:30:00'],
           ['id'=>3, 'text'=>'Event #3', 'start_date'=>'2026-01-04 00:00:00',
                'end_date'=>'2026-01-20 00:00:00'],
           ['id'=>4, 'text'=>'Event #4', 'start_date'=>'2026-01-07 08:00:00',
                'end_date'=>'2026-01-07 12:00:00'],
           ['id'=>5, 'text'=>'Event #5', 'start_date'=>'2026-01-07 08:00:00',
                'end_date'=>'2026-01-07 12:00:00'],
           ['id'=>6, 'text'=>'Event #6', 'start_date'=>'2026-01-09 12:00:00',
                'end_date'=>'2026-01-09 18:00:00']
       ]);
   }
}
~~~

Rufe diesen Seeder in **DatabaseSeeder.php** auf:

~~~php title="database/seeds/DatabaseSeeder.php"
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run()
    {
        $this->call(EventsTableSeeder::class);
    }
}
~~~

Fülle die Datenbank schließlich mit:

~~~php
php artisan db:seed
~~~

### Model-Klassen definieren

Die Daten werden über [Eloquent Model](https://laravel.com/docs/11.x/eloquent)-Klassen verarbeitet. Das zuvor erstellte Event-Modell ist bereits einsatzbereit und benötigt keine Anpassungen für die Zusammenarbeit mit dem Scheduler.

## Schritt 4. Daten laden

Nachdem die Datenbank eingerichtet und die Models definiert sind, ist der nächste Schritt, die Daten in den Scheduler zu laden. Da der Client die Daten in einem bestimmten [Format](/guides/data-formats.md#json) erwartet, erstelle eine Controller-Action, die JSON im erforderlichen Format ausgibt.

Führe diesen Befehl aus, um den Controller zu erstellen:

~~~php
php artisan make:controller EventController
~~~

Öffne **app/Http/Controllers/EventController.php** und ergänze die `index`-Methode:

~~~php title="app/Http/Controllers/EventController.php"
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Event;

class EventController extends Controller
{
    public function index(){
        $events = new Event();

        return response()->json([
            "data" => $events->all()
        ]);
    }
}
~~~

Registriere eine Route, damit der Client auf diese Action zugreifen kann. Füge dies zur [api.php Routen-Datei](https://laravel.com/docs/8.x/routing#basic-routing) hinzu:

~~~php title="routes/api.php"
<?php

use App\Http\Controllers\EventController;
use Illuminate\Support\Facades\Route;

Route::middleware('api')->group(function () {
    Route::get('/events', [EventController::class, 'index']);
});
~~~

### Route-Provider hinzufügen

Um CSRF-Token-Konflikte zu vermeiden, erstellen wir den folgenden Route-Provider:

~~~php title="app/Providers/RouteServiceProvider.php"
<?php

namespace App\Providers;

use Illuminate\Foundation\Support\Providers\RouteServiceProvider as ServiceProvider;
use Illuminate\Support\Facades\Route;

class RouteServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        $this->routes(function () {
            Route::middleware('api')
                ->prefix('api') // Fügt das Präfix /api hinzu
                ->group(base_path('routes/api.php'));

            Route::middleware('web')
                ->group(base_path('routes/web.php'));
        });
    }
}
~~~

und füge ihn dem Providers-Speicher im bootstrap-Ordner hinzu:

~~~php title="bootstrap/providers.php"
<?php

return [
    App\Providers\AppServiceProvider::class,
    App\Providers\RouteServiceProvider::class, // unser neuer Route-Provider
];
~~~

Aktualisiere abschließend die Scheduler-View, um die Daten von diesem Endpunkt zu laden:

~~~js title="resources/views/scheduler.blade.php"
scheduler.config.date_format = "%Y-%m-%d %H:%i:%s";
scheduler.init("scheduler_here", new Date(2026, 0, 6), "week");

scheduler.load("/api/events", "json");
~~~

Die [scheduler.load](api/method/load.md)-Methode sendet eine AJAX-Anfrage an die angegebene URL und erwartet eine JSON-Antwort im oben gezeigten Format.

Durch die Angabe des [date_format](api/config/date_format.md)-Werts weiß der Scheduler, welches Datumsformat erwartet wird, und kann die Daten korrekt interpretieren.

Nun sollte der Scheduler die aus der Datenbank geladenen Events anzeigen:

![Geladene Events](/img/howtostart_laravel_loaded_events.png)

### Dynamisches Laden

Derzeit werden alle Events beim Start des Schedulers auf einmal geladen. Das ist unproblematisch bei kleinen Datenmengen. Für Anwendungen wie Buchungssysteme oder Planungswerkzeuge, bei denen die Datenmenge im Laufe der Zeit wächst, kann das Laden aller Datensätze auf einmal jedoch ineffizient und langsam werden. Wenn der Scheduler für eine Planungs- oder Buchungsanwendung genutzt wird und veraltete Datensätze nicht gelöscht oder in eine andere Tabelle verschoben werden, wächst die Datenmenge schnell an. Nach einigen Monaten aktiver Nutzung kann die Anwendung bei jedem Laden der Seite mehrere MB an Events anfordern.

Dynamisches Laden löst dieses Problem, indem jeweils nur die Events angefordert werden, die im aktuellen Datumsbereich sichtbar sind. Beim Navigieren zu anderen Daten ruft der Scheduler nur die relevanten Daten ab. Bei jedem Wechsel in einen neuen Datenbereich fordert der Scheduler einen neuen Teil der Daten an.

Um dynamisches Laden zu aktivieren, ergänze `resources/views/scheduler.blade.php` um folgende Zeile:

~~~js title="resources/views/scheduler.blade.php"
scheduler.config.date_format = "%Y-%m-%d %H:%i:%s";

scheduler.setLoadMode("day"); /*!*/

scheduler.init("scheduler_here", new Date(2026, 0, 6), "week");
scheduler.load("/api/events", "json");
~~~

Passe den Controller an, um Events anhand des angeforderten Datumsbereichs zu filtern:

~~~php title="app/Http/Controllers/EventController.php"
class EventController extends Controller
{
    public function index(Request $request){
        $events = new Event();

        $from = $request->from;
        $to = $request->to;

        return response()->json([
            "data" => $events->
                where("start_date", "<", $to)->
                where("end_date", ">=", $from)->get()
        ]);
    }
}
~~~

## Schritt 5. Änderungen speichern

Bisher kann der Scheduler Daten vom Backend lesen. Im nächsten Schritt wird das Speichern von Änderungen in der Datenbank ermöglicht.

Der Client arbeitet im REST-Modus und sendet POST-, PUT- und DELETE-Anfragen für Event-Operationen. [Weitere Informationen zu Request- und Routenformaten findest du hier](/guides/server-integration.md#request-parameters).

Nun musst du einen Controller erstellen, der diese Aktionen verarbeitet, entsprechende Routen definieren und das Speichern von Daten auf Client-Seite aktivieren.

### Controller hinzufügen

Beginnen wir mit dem Anlegen der Controller. Für jedes Model wird ein RESTful [Resource Controller](https://laravel.com/docs/12.x/controllers#resource-controllers) erstellt, der Methoden zum Hinzufügen, Löschen und Aktualisieren des Modells enthält.

~~~php title="app/Http/Controllers/EventController.php"
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Event;

class EventController extends Controller
{
    public function index(Request $request){
        $events = new Event();

        $from = $request->from;
        $to = $request->to;

        return response()->json([
            "data" => $events->
                where("start_date", "<", $to)->
                where("end_date", ">=", $from)->get()
        ]);
    }

    public function store(Request $request){

        $event = new Event();

        $event->text = strip_tags($request->text);
        $event->start_date = $request->start_date;
        $event->end_date = $request->end_date;
        $event->save();

        return response()->json([
            "action"=> "inserted",
            "tid" => $event->id
        ]);
    }

    public function update($id, Request $request){
        $event = Event::find($id);

        $event->text = strip_tags($request->text);
        $event->start_date = $request->start_date;
        $event->end_date = $request->end_date;
        $event->save();

        return response()->json([
            "action"=> "updated"
        ]);
    }

    public function destroy($id){
        $event = Event::find($id);
        $event->delete();

        return response()->json([
            "action"=> "deleted"
        ]);
    }
}
~~~

Und die [Routen](https://laravel.com/docs/12.x/controllers#resource-controllers) dafür:

~~~php title="routes/api.php"
<?php

use App\Http\Controllers\EventController;
use Illuminate\Support\Facades\Route;

Route::middleware('api')->group(function () {
    Route::get('/events', [EventController::class, 'index']);
    Route::post('/events', [EventController::class, 'store']);
    Route::put('/events/{id}', [EventController::class, 'update']);
    Route::delete('/events/{id}', [EventController::class, 'destroy']);
});
~~~

Einige Hinweise zu diesem Code:

- Wenn eine neue Aufgabe hinzugefügt wird, antwortet der Server mit deren ID in der **tid**-Eigenschaft des Antwortobjekts.
- Der **progress**-Parameter hat einen Standardwert. Viele Anfrageparameter sind optional, sodass sie nicht an den Server gesendet werden, wenn sie auf der Client-Seite nicht gesetzt wurden.
- Die JSON-Antwort kann zusätzliche Eigenschaften enthalten, auf die alle im [Client-Handler](/guides/server-integration.md#errorhandling) zugegriffen werden kann.


### Speichern von Daten auf der Client-Seite aktivieren

Als Nächstes [richten wir die Client-Seite](/guides/server-integration.md#technique) ein, damit sie mit der gerade erstellten API funktioniert:

~~~js title="resources/views/scheduler.blade.php"
scheduler.config.date_format = "%Y-%m-%d %H:%i:%s";
scheduler.setLoadMode("day");
scheduler.init("scheduler_here", new Date(2026, 0, 6), "week");
scheduler.load("/api/events", "json");
const dp = scheduler.createDataProcessor({
    url: "/api/events",
    mode: "REST"
});
~~~

Damit erhalten Sie einen voll interaktiven Scheduler, in dem Sie Events anzeigen, hinzufügen, aktualisieren und löschen können.

![CRUD operations](/img/howtostart_laravel_crud.png)

Weitere Funktionen finden Sie in [unseren Guides](/guides/).

## Wiederkehrende Events

Um wiederkehrende Events (wie tägliche Wiederholungen) zu unterstützen, müssen Sie eine Erweiterung zu **scheduler.blade.php** hinzufügen, das Model anpassen und den Events-Controller aktualisieren.

Beginnen Sie damit, die Recurring-Erweiterung in **scheduler.blade.php** zu aktivieren:

~~~html title="resources/views/scheduler.blade.php"
<!DOCTYPE html>
...
<body>
    ...
    <script type="text/javascript">
        scheduler.plugins({
            recurring: true /*!*/
        });
        ...
    </script>
</body>
~~~

Anschließend aktualisieren Sie das Model.

Wenn Sie bei Null beginnen, hier das komplette Schema:

~~~php title="database/migrations/yourMigration.php"
...
Schema::create('events', function (Blueprint $table) {
    $table->increments('id');
    $table->string('text');
    $table->dateTime('start_date');
    $table->dateTime('end_date');

    $table->integer('duration')->nullable();
    $table->string('rrule')->nullable();
    $table->string('recurring_event_id')->nullable();
    $table->string('original_start')->nullable();
    $table->boolean('deleted')->nullable();

    $table->timestamps();
});
...
~~~

Und Sie können eine Migration mit folgendem Befehl aktualisieren:

~~~php
php artisan migrate:refresh
~~~

Das Laden der Daten erfordert keine Änderungen, aber die Schreibaktionen müssen aktualisiert werden, da das Bearbeiten von Serien
[besondere Schritte erfordert](/guides/recurring-events.md#editingdeleting-a-certain-occurrence-in-the-series).

Die wiederkehrende Serie selbst wird als einzelner Datensatz gespeichert, und die gelöschten Instanzen der Serie werden als einzelne Datensätze gespeichert, die mit der als 'deleted' markierten Serie verknüpft sind. Aufgrund der aktuellen Implementierung sollte der Server bei einem solchen hinzugefügten Element mit dem Status "deleted" antworten. Solche Datensätze lassen sich am Wert `$event->deleted` true erkennen:

~~~php title="app/Http/Controllers/EventController.php"
public function store(Request $request){

    $event = new Event();

    $event->text = strip_tags($request->text);
    $event->start_date = $request->start_date;
    $event->end_date = $request->end_date;

    $event->duration = $request->duration;
    $event->rrule = $request->rrule;
    $event->recurring_event_id = $request->recurring_event_id;
    $event->original_start = $request->original_start;
    $event->deleted = $request->deleted;

    $event->save();

    $status = "inserted";
    if($event->deleted){
        $status = "deleted";
    }

    return response()->json([
        "action"=> $status,
        "tid" => $event->id
    ]);
}
~~~

Modifizierte Vorkommen der Serie werden ebenfalls als einzelne Instanzen gespeichert. Sie sind mit der wiederkehrenden Serie und einem Zeitstempel des ursprünglichen, geänderten Vorkommens verknüpft, sodass der Scheduler kein durch die Wiederholungsregel erzeugtes Vorkommen rendert. Außerdem müssen Sie einen weiteren Sonderfall behandeln: Wenn eine wiederkehrende Serie geändert wird, müssen Sie alle modifizierten Vorkommen dieser Serie löschen:

~~~php
public function update($id, Request $request){
    $event = Event::find($id);

    $event->text = strip_tags($request->text);
    $event->start_date = $request->start_date;
    $event->end_date = $request->end_date;

    $event->duration = $request->duration;
    $event->rrule = $request->rrule;
    $event->recurring_event_id = $request->recurring_event_id;
    $event->original_start = $request->original_start;
    $event->deleted = $request->deleted;

    $event->save();

    // Wenn rrule gesetzt und recurring_event_id null ist, modifizierte Vorkommen löschen
    if ($event->rrule && $event->recurring_event_id === null) {
        Event::where('recurring_event_id', $id)->delete();
    }

    return response()->json([
        "action" => "updated"
    ]);
}
~~~

Und schließlich die Aktion `DELETE`. Hier müssen zwei Sonderfälle geprüft werden:

- wenn das zu löschende Event ein modifiziertes Vorkommen einer wiederkehrenden Serie ist. Statt es zu löschen, wird der Datensatz aktualisiert und als `deleted` markiert
- wenn ein Benutzer eine komplette wiederkehrende Serie löscht, müssen auch alle modifizierten Vorkommen dieser Serie gelöscht werden.

~~~php
public function destroy($id){
    $event = Event::find($id);

    // Die modifizierte Instanz der wiederkehrenden Serie löschen
    if ($event->recurring_event_id) {
        // Ein modifiziertes Vorkommen aus einer wiederkehrenden Serie löschen
        // Statt zu löschen, den Datensatz als deleted markieren (Soft Delete)
        Event::where('id', $id)->update(['deleted' => 1]);
    } else {
        if ($event->rrule) {
            // Beim Löschen einer wiederkehrenden Serie alle modifizierten Vorkommen löschen
            Event::where('recurring_event_id', $id)->delete();
        }
        $event->delete();
    }

    return response()->json([
        "action"=> "deleted"
    ]);
}
~~~

## Anwendungssicherheit

Scheduler selbst bietet keinen eingebauten Schutz gegen Bedrohungen wie SQL-Injections, XSS oder CSRF-Angriffe. Die Sicherheit Ihrer Anwendung liegt in der Verantwortung der Backend-Entwickler. Weitere Details finden Sie im [entsprechenden Artikel](/guides/app-security.md).

## Fehlerbehebung

Wenn Sie die Schritte zur Integration des Schedulers mit PHP befolgt haben, aber keine Events angezeigt werden, lesen Sie den Artikel [Fehlerbehebung bei Backend-Integrationsproblemen](/guides/troubleshooting.md). Dort finden Sie Hinweise zur Identifikation und Behebung häufiger Probleme.


## Wie geht es weiter?

An diesem Punkt haben Sie einen voll funktionsfähigen Scheduler. Der vollständige Code ist auf [GitHub](https://github.com/DHTMLX/scheduler-howto-laravel) verfügbar, wo Sie ihn für Ihre Projekte klonen oder herunterladen können.

Zusätzlich können Sie [Guides zu den vielen Funktionen des Schedulers](/guides/) oder Tutorials zur [Integration des Schedulers mit anderen Backend-Frameworks](integrations/howtostart-guides.md) erkunden.
