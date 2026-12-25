---
title: "dhtmlxScheduler와 PHP:Laravel 연동하기"
sidebar_label: "dhtmlxScheduler와 PHP:Laravel 연동하기"
---

# dhtmlxScheduler와 PHP:Laravel (v11+)

이 가이드는 dhtmlxScheduler를 [Laravel](https://laravel.com/) 애플리케이션에 통합하는 방법을 안내합니다.

다른 플랫폼에서 서버 사이드 연동을 위한 가이드도 제공됩니다:

- ["dhtmlxScheduler와 ASP.NET Core"](integrations/dotnet/howtostart-dotnet-core.md)
- ["dhtmlxScheduler와 ASP.NET MVC"](integrations/dotnet/howtostart-dotnet.md)
- ["dhtmlxScheduler와 Node.js"](integrations/node/howtostart-nodejs.md)
- ["dhtmlxScheduler와 FastAPI"](integrations/python/howtostart-fastapi.md)
- ["dhtmlxScheduler와 PHP"](integrations/php/howtostart-plain-php.md)
- ["dhtmlxScheduler와 PHP:Slim"](integrations/php/howtostart-php-slim4.md)
- ["dhtmlxScheduler와 SalesForce LWC 통합하기"](integrations/salesforce/howtostart-salesforce.md)
- ["dhtmlxScheduler와 Ruby on Rails 연동하기"](integrations/other/howtostart-ruby.md)
- ["dhtmlxScheduler와 dhtmlxConnector 연동하기"](integrations/other/howtostart-connector.md)

[GitHub에서 전체 데모를 확인](https://github.com/DHTMLX/scheduler-howto-laravel)하거나, 아래 단계별 설명을 따라해 보세요.

:::note
전체 소스 코드는 [GitHub에 호스팅되어 있습니다](https://github.com/DHTMLX/scheduler-howto-laravel).
:::

## 1단계. 프로젝트 초기화

### 프로젝트 생성

먼저, [Composer](https://getcomposer.org/)를 사용하여 새로운 Laravel 애플리케이션을 생성합니다:

~~~php
composer create-project laravel/laravel scheduler-howto-laravel
~~~

이 과정은 필요한 파일을 다운로드하고 설정하는 데 약간의 시간이 소요됩니다. 완료 후 아래 명령어로 정상적으로 설치되었는지 확인할 수 있습니다:

~~~php
cd scheduler-howto-laravel
php artisan serve
~~~

정상적으로 실행되면 기본 Laravel 환영 페이지가 나타납니다:

![howtostart_laravel_blank_page](/img/howtostart_laravel_blank_page.png)

## 2단계. 페이지에 Scheduler 추가

### View 추가

이제 애플리케이션에 dhtmlxScheduler가 포함된 새 페이지를 추가합니다. *resources/views* 디렉토리에 *scheduler.blade.php*라는 새 뷰 파일을 생성하세요:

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

이 코드는 기본 HTML 구조를 설정하고, [CDN](guides/cdn-links-list.md)에서 dhtmlxScheduler 리소스를 불러오며, [init](api/method/init.md) 메서드를 사용해 스케줄러를 초기화합니다.

body와 스케줄러 컨테이너 모두 100% 높이로 설정된 점에 유의하세요. 스케줄러는 컨테이너 크기에 맞춰 동작하므로, 이러한 크기 지정이 필요합니다.

### 기본 라우트 변경

새 페이지에 접근할 수 있도록 기본 라우트를 수정하여 앱 접속 시 스케줄러가 나타나도록 합니다.

*routes/web.php* 파일을 열어 루트 라우트를 다음과 같이 변경하세요:

~~~php title="routes/web.php"
<?php

use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('scheduler');
});
~~~

앱을 재시작한 후 스케줄러 페이지가 정상적으로 표시되는지 확인하세요:

![howtostart_laravel_empty_scheduler](/img/howtostart_laravel_empty_scheduler.png)

## 3단계. 데이터베이스 준비

현재 스케줄러는 비어 있습니다. 이제 데이터베이스와 연결하고 데이터를 채워보겠습니다.

### 데이터베이스 생성

먼저 *.env* 파일에서 데이터베이스 연결 정보를 설정하세요. 예시:

~~~php title=".env"
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=scheduler-test
DB_USERNAME=root
DB_PASSWORD=
~~~

이후 [모델 클래스](https://laravel.com/docs/11.x/eloquent#defining-models)와 [마이그레이션](https://laravel.com/docs/11.x/migrations#generating-migrations)을 Artisan으로 생성합니다:

~~~php
php artisan make:model Event --migration
~~~

이 명령으로 `database/migrations` 폴더에 마이그레이션 파일이 생성됩니다. 그 다음 [데이터베이스 스키마](https://laravel.com/docs/11.x/migrations#migration-structure)를 정의하고, [Scheduler에서 요구하는 테이블 구조](guides/loading-data.md#database-structure)를 참고하세요.

아래는 Events 테이블 마이그레이션 코드입니다:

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

마이그레이션을 실행하여 테이블을 생성합니다:

~~~php
php artisan migrate
~~~

다음으로, [seeder](https://laravel.com/docs/11.x/seeding) 클래스를 생성해 샘플 데이터를 추가합니다:

~~~php
php artisan make:seeder EventsTableSeeder
~~~

**EventsTableSeeder**에 샘플 이벤트를 추가하세요:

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

그 다음 **DatabaseSeeder.php**에서 이 seeder를 호출합니다:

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

마지막으로 아래 명령어로 데이터베이스에 샘플 데이터를 추가하세요:

~~~php
php artisan db:seed
~~~

### 모델 클래스 정의

데이터 처리는 [Eloquent model](https://laravel.com/docs/11.x/eloquent) 클래스를 통해 이루어집니다. 앞서 생성한 Event 모델은 추가 설정 없이 바로 스케줄러에서 사용할 수 있습니다.

## 4단계. 데이터 불러오기

데이터베이스와 모델이 준비되었으니, 이제 스케줄러에 데이터를 로드해봅니다. 클라이언트는 특정 [포맷](guides/data-formats.md#json)의 날짜 데이터를 기대하므로, 이에 맞는 JSON 구조를 반환하는 컨트롤러 액션을 생성해야 합니다.

컨트롤러를 생성하려면 아래 명령어를 실행하세요:

~~~php
php artisan make:controller EventController
~~~

**app/Http/Controllers/EventController.php** 파일을 열고 `index` 메서드를 추가합니다:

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

클라이언트가 이 액션에 접근할 수 있도록 라우트를 등록합니다. [api.php 라우트 파일](https://laravel.com/docs/8.x/routing#basic-routing)에 아래 코드를 추가하세요:

~~~php title="routes/api.php"
<?php

use App\Http\Controllers\EventController;
use Illuminate\Support\Facades\Route;

Route::middleware('api')->group(function () {
    Route::get('/events', [EventController::class, 'index']);
});
~~~

### 라우트 프로바이더 추가

CSRF 토큰 불일치를 방지하기 위해 다음과 같은 라우트 프로바이더를 생성합니다:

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
                ->prefix('api') // /api 접두사 추가
                ->group(base_path('routes/api.php'));

            Route::middleware('web')
                ->group(base_path('routes/web.php'));
        });
    }
}
~~~

그리고 bootstrap 폴더의 providers 저장소에 이 프로바이더를 추가합니다:

~~~php title="bootstrap/providers.php"
<?php

return [
    App\Providers\AppServiceProvider::class,
    App\Providers\RouteServiceProvider::class, // 새로운 라우트 프로바이더
];
~~~

마지막으로, 스케줄러 뷰에서 이 엔드포인트로 데이터를 불러오도록 수정합니다:

~~~js title="resources/views/scheduler.blade.php"
scheduler.config.date_format = "%Y-%m-%d %H:%i:%s";
scheduler.init("scheduler_here", new Date(2026, 0, 6), "week");

scheduler.load("/api/events", "json");
~~~

[scheduler.load](api/method/load.md) 메서드는 지정된 URL로 AJAX 요청을 보내고, 위와 같이 포맷된 JSON 응답을 기대합니다.

[date_format](api/config/date_format.md) 값을 지정하면 스케줄러가 어떤 날짜 포맷을 사용할지 알 수 있어, 클라이언트에서 올바른 파싱이 가능합니다.

이제 스케줄러에 데이터베이스에서 불러온 이벤트가 표시됩니다:

![Loaded events](/img/howtostart_laravel_loaded_events.png)

### 동적 로딩

현재는 스케줄러 시작 시 모든 이벤트를 한 번에 불러옵니다. 데이터 양이 적을 때는 괜찮지만, 예약이나 일정 관리 등 시간이 지날수록 데이터가 많아지는 경우에는 비효율적일 수 있습니다.

동적 로딩을 사용하면, 현재 표시 중인 날짜 범위의 이벤트만 불러오도록 할 수 있습니다. 사용자가 날짜를 이동할 때마다 해당 구간의 데이터만 가져오게 됩니다.

동적 로딩을 활성화하려면 `resources/views/scheduler.blade.php`에 아래 라인을 추가하세요:

~~~js title="resources/views/scheduler.blade.php"
scheduler.config.date_format = "%Y-%m-%d %H:%i:%s";

scheduler.setLoadMode("day"); /*!*/

scheduler.init("scheduler_here", new Date(2026, 0, 6), "week");
scheduler.load("/api/events", "json");
~~~

컨트롤러도 요청받은 날짜 범위에 따라 이벤트를 필터링하도록 수정합니다:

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

## 5단계. 변경 사항 저장하기

지금까지 스케줄러는 백엔드에서 데이터를 읽어올 수 있습니다. 다음 단계는 변경 사항을 데이터베이스에 저장하는 기능을 추가하는 것입니다.

클라이언트는 REST 모드로 동작하며, 이벤트 추가/수정/삭제 시 POST, PUT, DELETE 요청을 보냅니다. [요청 및 라우트 포맷 자세히 보기](guides/server-integration.md#request-parameters)

이제 이러한 액션을 처리할 컨트롤러를 만들고, 라우트를 정의하며, 클라이언트에서 데이터 저장을 활성화해야 합니다.

### 컨트롤러 추가

먼저 컨트롤러를 설정합니다. 각 모델마다 [resource controller](https://laravel.com/docs/12.x/controllers#resource-controllers)를 생성하여, 모델 추가/삭제/수정 메서드를 포함시킵니다.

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

그리고 관련 [라우트](https://laravel.com/docs/12.x/controllers#resource-controllers)는 다음과 같습니다:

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

이 코드에 대한 몇 가지 설명:

- 새로운 작업이 추가되면, 서버는 응답 객체의 **tid** 속성에 해당 id를 포함하여 응답합니다.
- **progress** 파라미터는 기본값을 가집니다. 많은 요청 파라미터가 선택 사항이기 때문에, 클라이언트 측 작업에서 포함하지 않으면 서버로 전송되지 않습니다.
- JSON 응답에는 추가 속성이 포함될 수 있으며, 이 모든 속성은 [클라이언트 측 핸들러](guides/server-integration.md#error-handling)에서 접근할 수 있습니다.


### 클라이언트 측 데이터 저장 활성화

다음 단계로, 우리가 방금 만든 API와 연동하도록 [클라이언트 측을 설정](guides/server-integration.md#technique)합니다:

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

이렇게 하면 이벤트를 조회, 추가, 수정, 삭제할 수 있는 완전한 인터랙티브 스케줄러가 완성됩니다.

![CRUD operations](/img/howtostart_laravel_crud.png)

더 많은 기능은 [가이드 문서](/guides/)를 참고하세요.

## 반복 이벤트

반복 이벤트(예: 매일 반복)를 지원하려면 **scheduler.blade.php**에 확장 기능을 추가하고, 모델을 업데이트하며 Events 컨트롤러도 수정해야 합니다.

먼저 **scheduler.blade.php**에서 반복 확장 기능을 활성화합니다:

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

다음으로 모델을 업데이트합니다.

처음부터 시작한다면 전체 스키마는 다음과 같습니다:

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

마이그레이션을 업데이트하려면 다음 명령어를 사용하세요:

~~~php
php artisan migrate:refresh
~~~

데이터 로딩 부분은 변경할 필요가 없지만, 쓰기 작업에서는 반복 시리즈 편집이
[특정 단계가 필요하기 때문에](guides/recurring-events.md#editingdeleting-a-certain-occurrence-in-the-series) 일부 수정을 해야 합니다.

반복 시리즈 자체는 하나의 레코드로 저장되며, 시리즈 내에서 삭제된 인스턴스는 'deleted'로 표시된, 시리즈와 연결된 개별 레코드로 저장됩니다. 현재 구현 방식상, 서버가 이러한 항목을 추가할 때 "deleted" 상태로 응답해야 합니다. 이러한 레코드는 `$event->deleted` 값이 true인지 확인하여 감지할 수 있습니다:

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

수정된 반복 인스턴스 역시 반복 시리즈와 연결된 개별 레코드로 저장되며, 타임스탬프로 원래 인스턴스가 렌더링되지 않도록 합니다. 추가로, 반복 시리즈가 수정되면 해당 시리즈의 모든 수정된 인스턴스를 삭제해야 하는 특수한 경우도 처리해야 합니다:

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

    // rrule이 설정되어 있고 recurring_event_id가 null이면 수정된 인스턴스를 삭제
    if ($event->rrule && $event->recurring_event_id === null) {
        Event::where('recurring_event_id', $id)->delete();
    }

    return response()->json([
        "action" => "updated"
    ]);
}
~~~

마지막으로 `DELETE` 액션입니다. 여기서는 두 가지 특수한 경우를 확인해야 합니다:

- 삭제하려는 이벤트가 반복 시리즈의 수정된 인스턴스인 경우, 삭제하는 대신 `deleted`로 표시하도록 레코드를 업데이트합니다.
- 사용자가 반복 시리즈 전체를 삭제하는 경우, 해당 시리즈의 모든 수정된 인스턴스도 함께 삭제해야 합니다.

~~~php
public function destroy($id){
    $event = Event::find($id);

    // 반복 시리즈의 수정된 인스턴스 삭제
    if ($event->recurring_event_id) {
        // 반복 시리즈의 수정된 인스턴스 삭제 시
        // 삭제하는 대신 deleted를 true로 표시(소프트 삭제)
        Event::where('id', $id)->update(['deleted' => 1]);
    } else {
        if ($event->rrule) {
            // 반복 시리즈를 삭제하는 경우 수정된 인스턴스를 모두 삭제
            Event::where('recurring_event_id', $id)->delete();
        }
        $event->delete();
    }

    return response()->json([
        "action"=> "deleted"
    ]);
}
~~~

## 애플리케이션 보안

Scheduler 자체에는 SQL 인젝션, XSS, CSRF 공격 등과 같은 위협에 대한 내장 보호 기능이 없습니다. 애플리케이션의 보안을 유지하는 것은 백엔드 개발자의 책임입니다. 자세한 내용은 [관련 문서](guides/app-security.md)를 참고하세요.

## 문제 해결

Scheduler와 PHP를 연동하는 단계를 모두 따라 했음에도 이벤트가 표시되지 않는다면, ["백엔드 통합 문제 해결"](guides/troubleshooting.md) 문서를 참고하세요. 일반적인 문제의 원인과 해결 방법을 안내합니다.


## 다음 단계

이제 완전히 동작하는 Scheduler를 갖추게 되었습니다. 전체 코드는 [GitHub](https://github.com/DHTMLX/scheduler-howto-laravel)에서 확인할 수 있으며, 프로젝트에 복제하거나 다운로드하여 사용할 수 있습니다.

또한 [Scheduler의 다양한 기능 가이드](/guides/)나 [다른 백엔드 프레임워크와의 연동 튜토리얼](integrations/howtostart-guides.md)도 참고해보세요.

