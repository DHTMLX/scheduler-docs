---
title: "dhtmlxScheduler с PHP:Laravel"
sidebar_label: "dhtmlxScheduler с PHP:Laravel"
---

# dhtmlxScheduler с PHP:Laravel (v11+)

В этом руководстве описывается интеграция dhtmlxScheduler в приложение на [Laravel](https://laravel.com/).

Также доступны руководства по серверной интеграции с использованием других платформ:

- [dhtmlxScheduler с ASP.NET Core](integrations/dotnet/howtostart-dotnet-core.md)
- [dhtmlxScheduler с ASP.NET MVC](integrations/dotnet/howtostart-dotnet.md)
- [dhtmlxScheduler с Node.js](integrations/node/howtostart-nodejs.md)
- [dhtmlxScheduler с FastAPI](integrations/python/howtostart-fastapi.md)
- [dhtmlxScheduler с PHP](integrations/php/howtostart-plain-php.md)
- [dhtmlxScheduler с PHP:Slim](integrations/php/howtostart-php-slim4.md)
- [dhtmlxScheduler с SalesForce LWC](integrations/salesforce/howtostart-salesforce.md)
- [dhtmlxScheduler с Ruby on Rails](integrations/other/howtostart-ruby.md)
- [dhtmlxScheduler с dhtmlxConnector](integrations/other/howtostart-connector.md)

Вы можете ознакомиться с [полной демонстрацией на GitHub](https://github.com/DHTMLX/scheduler-howto-laravel) или следовать пошаговым инструкциям ниже.

:::note
Полный исходный код размещён на [GitHub](https://github.com/DHTMLX/scheduler-howto-laravel).
:::

## Шаг 1. Инициализация проекта

### Создание проекта

Начните с создания нового приложения Laravel с помощью [Composer](https://getcomposer.org/):

~~~php
composer create-project laravel/laravel scheduler-howto-laravel
~~~

Этот процесс займет некоторое время для загрузки и настройки всех необходимых файлов. После завершения вы можете проверить установку, выполнив:

~~~php
cd scheduler-howto-laravel
php artisan serve
~~~

На этом этапе вы должны увидеть стандартную приветственную страницу Laravel:

![howtostart_laravel_blank_page](/img/howtostart_laravel_blank_page.png)

## Шаг 2. Добавление Scheduler на страницу

### Добавление представления

Далее добавьте новую страницу с dhtmlxScheduler в приложение. Создайте новый файл представления с именем *scheduler.blade.php* в директории *resources/views*:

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

Это создаёт базовую HTML-структуру, подключает ресурсы dhtmlxScheduler с [CDN](guides/cdn-links-list.md) и инициализирует scheduler с помощью метода [init](api/method/init.md).

Обратите внимание, что и body, и контейнер scheduler имеют высоту 100%. Поскольку scheduler подстраивается под размер контейнера, необходимо явно задать эти размеры.

### Изменение маршрута по умолчанию

Чтобы сделать новую страницу доступной, обновите маршрут по умолчанию, чтобы при открытии приложения отображался scheduler.

Измените файл *routes/web.php* следующим образом:

~~~php title="routes/web.php"
<?php

use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('scheduler');
});
~~~

Перезапустите приложение и убедитесь, что страница scheduler загружается:

![howtostart_laravel_empty_scheduler](/img/howtostart_laravel_empty_scheduler.png)

## Шаг 3. Подготовка базы данных

В данный момент scheduler пуст. Далее подключим его к базе данных и заполним данными.

### Создание базы данных

Убедитесь, что вы настроили подключение к базе данных в файле *.env*, например:

~~~php title=".env"
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=scheduler-test
DB_USERNAME=root
DB_PASSWORD=
~~~

После этого создайте [классы моделей](https://laravel.com/docs/11.x/eloquent#defining-models) и [миграции](https://laravel.com/docs/11.x/migrations#generating-migrations) с помощью Artisan:

~~~php
php artisan make:model Event --migration
~~~

Эта команда создаст файлы миграций в папке `database/migrations`. Определите [схему базы данных](https://laravel.com/docs/11.x/migrations#migration-structure) в этих файлах. Ознакомьтесь с [ожидаемой структурой таблицы для Scheduler](guides/loading-data.md#database-structure).

Пример кода миграции для таблицы Events:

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

Выполните миграцию для создания таблицы:

~~~php
php artisan migrate
~~~

Далее создайте тестовые данные с помощью класса [seeder](https://laravel.com/docs/11.x/seeding):

~~~php
php artisan make:seeder EventsTableSeeder
~~~

Добавьте тестовые события в **EventsTableSeeder**:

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

Далее вызовите этот seeder из **DatabaseSeeder.php**:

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

Наконец, заполните базу данных:

~~~php
php artisan db:seed
~~~

### Определение классов моделей

Данные обрабатываются через [Eloquent model](https://laravel.com/docs/11.x/eloquent). Ранее созданная модель Event готова к использованию и не требует дополнительных изменений для работы с scheduler.

## Шаг 4. Загрузка данных

Когда база данных подготовлена и модели определены, следующим шагом будет загрузка данных в scheduler. Поскольку клиент ожидает даты в определённом [формате](guides/data-formats.md#json), создайте метод контроллера, который будет возвращать JSON в нужной структуре.

Создайте контроллер командой:

~~~php
php artisan make:controller EventController
~~~

Откройте **app/Http/Controllers/EventController.php** и добавьте метод `index`:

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

Зарегистрируйте маршрут, чтобы клиент мог обращаться к этому методу. Добавьте в [файл маршрутов api.php](https://laravel.com/docs/8.x/routing#basic-routing):

~~~php title="routes/api.php"
<?php

use App\Http\Controllers\EventController;
use Illuminate\Support\Facades\Route;

Route::middleware('api')->group(function () {
    Route::get('/events', [EventController::class, 'index']);
});
~~~

### Добавление провайдера маршрутов

Чтобы избежать ошибки CSRF token mismatch, создайте следующий провайдер маршрутов:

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
                ->prefix('api') // This adds /api prefix
                ->group(base_path('routes/api.php'));

            Route::middleware('web')
                ->group(base_path('routes/web.php'));
        });
    }
}
~~~

и добавьте его в список провайдеров в папке bootstrap:

~~~php title="bootstrap/providers.php"
<?php

return [
    App\Providers\AppServiceProvider::class,
    App\Providers\RouteServiceProvider::class, // our new route provider
];
~~~

И наконец, вызовите это действие из представления:

~~~js title="resources/views/scheduler.blade.php"
scheduler.config.date_format = "%Y-%m-%d %H:%i:%s";
scheduler.init("scheduler_here", new Date(2026, 0, 6), "week");

scheduler.load("/api/events", "json");
~~~

[scheduler.load](api/method/load.md) отправляет AJAX-запрос по указанному URL и ожидает ответ в формате JSON, как показано выше.

Указание значения [date_format](api/config/date_format.md) сообщает scheduler, в каком формате ожидать даты и позволяет правильно их парсить на клиенте.

Теперь scheduler должен отображать события, загруженные из базы данных:

![Загруженные события](/img/howtostart_laravel_loaded_events.png)

### Динамическая загрузка

В текущей реализации scheduler загружает все записи из таблицы events при запуске. Это может хорошо работать, если объём данных останется небольшим. Однако когда scheduler используется для планирования или бронирования и устаревшие записи не удаляются и не переносятся в другую таблицу, объём данных быстро растёт. Через пару месяцев активного использования приложение может запрашивать несколько мегабайт событий при каждой загрузке страницы.

Этого можно легко избежать с помощью динамической загрузки. Scheduler добавит отображаемые даты в параметры запроса, и вы сможете возвращать только записи, которые нужно показать. При каждом переходе пользователя к новому диапазону дат scheduler будет запрашивать новую порцию данных.

Чтобы включить динамическую загрузку, обновите `resources/views/scheduler.blade.php` так:

~~~js title="resources/views/scheduler.blade.php"
scheduler.config.date_format = "%Y-%m-%d %H:%i:%s";

scheduler.setLoadMode("day"); /*!*/

scheduler.init("scheduler_here", new Date(2026, 0, 6), "week");
scheduler.load("/api/events", "json");
~~~

Измените контроллер для фильтрации событий по запрошенному диапазону дат:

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

## Шаг 5. Сохранение изменений

На данный момент scheduler может только читать данные с backend. Следующий шаг - реализовать сохранение изменений обратно в базу данных.

Клиент работает в REST-режиме, отправляя запросы POST, PUT и DELETE для операций с событиями. [Подробнее о форматах запросов и маршрутов](guides/server-integration.md#request-parameters).

Теперь необходимо создать контроллер для обработки этих действий, определить маршруты и включить сохранение данных на клиенте.

### Добавление контроллеров

Начнем с настройки контроллеров. Для каждой модели мы создадим RESTful [resource controller](https://laravel.com/docs/12.x/controllers#resource-controllers), который будет включать методы для добавления, удаления и обновления модели.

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

А вот соответствующие [маршруты](https://laravel.com/docs/12.x/controllers#resource-controllers):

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

Несколько моментов по этому коду:

- Когда добавляется новая задача, сервер возвращает её id в свойстве **tid** объекта ответа.
- Параметр **progress** имеет значение по умолчанию. Многие параметры запроса являются необязательными, поэтому если клиентская задача их не содержит, они не будут отправлены на сервер.
- JSON-ответ может содержать дополнительные свойства, которые можно получить из [обработчика на клиенте](guides/server-integration.md#errorhandling).


### Включение сохранения данных на клиенте

Далее мы [настроим клиентскую часть](guides/server-integration.md#technique) для работы с только что созданным API:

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

Теперь у вас есть полностью интерактивный Scheduler, в котором можно просматривать, добавлять, изменять и удалять события.

![CRUD operations](/img/howtostart_laravel_crud.png)

Для получения дополнительных возможностей dhtmlxScheduler ознакомьтесь с [нашими руководствами](/guides/).

## Повторяющиеся события

Для поддержки повторяющихся событий (например, ежедневных) потребуется добавить расширение в **scheduler.blade.php**, обновить модель и внести изменения в контроллер Events.

Начните с включения расширения recurring в **scheduler.blade.php**:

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

Далее обновите модель.

Если начинаете с нуля, вот полная схема:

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

А обновить миграцию можно следующей командой:

~~~php
php artisan migrate:refresh
~~~

Для загрузки данных изменений не требуется, но действия записи нужно обновить, поскольку редактирование серий повторяющихся событий
[требует некоторых особенностей](guides/recurring-events.md#editingdeleting-a-certain-occurrence-in-the-series).

Сама серия повторяющихся событий хранится как одна запись, а удалённые экземпляры внутри серии - как отдельные записи, связанные с серией и помеченные как 'deleted'. Из-за текущей реализации,
когда сервер получает такой элемент, он должен вернуть статус "deleted". Такие записи можно определить по значению `$event->deleted`, равному true:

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

Изменённые экземпляры серии также сохраняются как отдельные записи. Они связаны с повторяющейся серией и меткой времени исходного экземпляра, который был изменён, поэтому scheduler не отображает экземпляр, созданный правилом повторения. Кроме того, здесь нужно обработать ещё один особый случай: при изменении повторяющейся серии необходимо удалить все изменённые экземпляры этой серии:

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

    // If rrule is set and recurring_event_id is null, delete modified occurrences
    if ($event->rrule && $event->recurring_event_id === null) {
        Event::where('recurring_event_id', $id)->delete();
    }

    return response()->json([
        "action" => "updated"
    ]);
}
~~~

И наконец, действие `DELETE`. Здесь нужно проверить два особых случая:

- если удаляемое событие является изменённым экземпляром повторяющейся серии. Вместо удаления обновите запись, пометив её как `deleted`;
- если пользователь удаляет всю повторяющуюся серию, также нужно удалить все изменённые экземпляры этой серии.

~~~php
public function destroy($id){
    $event = Event::find($id);

    // delete the modified instance of the recurring series
    if ($event->recurring_event_id) {
        // Deleting a modified occurrence from a recurring series
        // Instead of deleting, update the record to mark deleted (soft delete)
        Event::where('id', $id)->update(['deleted' => 1]);
    } else {
        if ($event->rrule) {
            // If deleting a recurring series, delete all modified occurrences
            Event::where('recurring_event_id', $id)->delete();
        }
        $event->delete();
    }

    return response()->json([
        "action"=> "deleted"
    ]);
}
~~~

## Безопасность приложения

Scheduler сам по себе не обеспечивает защиту от угроз, таких как SQL-инъекции, XSS или CSRF-атаки. Защита приложения - ответственность бэкенд-разработчиков. Подробнее смотрите [в соответствующей статье](guides/app-security.md).

## Решение проблем

Если вы выполнили все шаги по интеграции Scheduler с PHP, но события не отображаются, обратитесь к статье [Устранение проблем с интеграцией Backend](guides/troubleshooting.md). В ней описаны способы выявления причин проблем.


## Что дальше

Теперь у вас есть полностью рабочий Scheduler. Полный код доступен на [GitHub](https://github.com/DHTMLX/scheduler-howto-laravel), откуда вы можете клонировать или скачать его для своих проектов.

Также изучите [руководства по дополнительным возможностям Scheduler](/guides/) или уроки по [интеграции Scheduler с другими backend-фреймворками](integrations/howtostart-guides.md).
