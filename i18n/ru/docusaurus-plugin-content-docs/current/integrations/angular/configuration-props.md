---
title: Использование свойств DHTMLX Scheduler в Angular Scheduler
sidebar_label: Конфигурация
description: "Полный справочник по входным параметрам и выходным данным Angular Scheduler, контрактам callback-функций и вспомогательным функциям Angular для шаблонов и кастомизации."
---

# Использование свойств DHTMLX Scheduler в Angular Scheduler

На этой странице описывается публичный интерфейс обертки `@dhtmlx/trial-angular-scheduler` и `@dhx/angular-scheduler`.

## Доступные входные параметры {#available-inputs}

<table>
  <thead>
    <tr>
      <th>Параметр</th>
      <th>Тип</th>
      <th>Описание</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>`events`</td>
      <td>`Array<Event \| SerializedEvent>`</td>
      <td>Коллекция событий, отображаемая в Scheduler.</td>
    </tr>
    <tr>
      <td>`date`</td>
      <td>`Date \| string`</td>
      <td>Активная дата, используемая для отрисовки выбранного представления.</td>
    </tr>
    <tr>
      <td>`view`</td>
      <td>`string`</td>
      <td>Активное представление Scheduler. По умолчанию `"week"`.</td>
    </tr>
    <tr>
      <td>`markers`</td>
      <td>`Marker[]`</td>
      <td>Временные маркеры и заблокированные временные интервалы.</td>
    </tr>
    <tr>
      <td>`plugins`</td>
      <td>`SchedulerPlugins`</td>
      <td>Карта активации плагинов, например `{ recurring: true, timeline: true }`.</td>
    </tr>
    <tr>
      <td>`data`</td>
      <td>`AngularSchedulerDataConfig \| null`</td>
      <td>Callback-функции транспорта: `load`, `save`, `batchSave`.</td>
    </tr>
    <tr>
      <td>`locale`</td>
      <td>`string \| Record<string, any>`</td>
      <td>Название локали или объект локали. По умолчанию `"en"`.</td>
    </tr>
    <tr>
      <td>`theme`</td>
      <td>`string`</td>
      <td>Название скина Scheduler. По умолчанию `"terrace"`.</td>
    </tr>
    <tr>
      <td>`templates`</td>
      <td>`AngularSchedulerTemplates`</td>
      <td>Объединяется с `scheduler.templates`; функции шаблонов могут возвращать дескрипторы шаблонов Angular.</td>
    </tr>
    <tr>
      <td>`config`</td>
      <td>`SchedulerConfig`</td>
      <td>Объединяется с `scheduler.config`.</td>
    </tr>
    <tr>
      <td>`xy`</td>
      <td>`SchedulerXY`</td>
      <td>Объединяется с параметрами размеров `scheduler.xy`.</td>
    </tr>
    <tr>
      <td>`filter`</td>
      <td>`EventFilter`</td>
      <td>Предикат, используемый для фильтрации отображаемых событий.</td>
    </tr>
    <tr>
      <td>`modals`</td>
      <td>`SchedulerModals \| null`</td>
      <td>Переопределяет встроенные диалоги подтверждения.</td>
    </tr>
    <tr>
      <td>`eventBoxRenderer`</td>
      <td>`EventBoxRenderer \| null`</td>
      <td>Пользовательский рендерер для элементов блоков событий.</td>
    </tr>
    <tr>
      <td>`views`</td>
      <td>`SchedulerViewsProp`</td>
      <td>Регистрирует конфигурации представлений Timeline, Units или Grid.</td>
    </tr>
    <tr>
      <td>`customLightbox`</td>
      <td>`CustomLightboxConfig \| Type<any> \| null`</td>
      <td>Заменяет встроенный lightbox компонентом Angular.</td>
    </tr>
    <tr>
      <td>`on<EventName>`</td>
      <td>`SchedulerCallback`</td>
      <td>Входной параметр для обработчиков событий Scheduler, например `[onViewChange]` или `[onBeforeLightbox]`.</td>
    </tr>
  </tbody>
</table>


## Выходные данные и доступ к экземпляру {#output-and-instance-access}

### `(ready)` {#ready}

Обертка генерирует `ready` один раз после инициализации и первоначальной синхронизации.

Структура данных события:

~~~ts
{ instance: SchedulerStatic }
~~~

~~~html
<dhx-scheduler [events]="events" (ready)="onReady($event)"></dhx-scheduler>
~~~

~~~ts
onReady(event: { instance: SchedulerStatic }): void {
  event.instance.setCurrentView(new Date(), "week");
}
~~~

### `instance` через `@ViewChild` {#instance-via-viewchild}

Используйте `@ViewChild(DhxSchedulerComponent)`, когда нужен прямой императивный доступ.

~~~ts
@ViewChild(DhxSchedulerComponent) schedulerComponent?: DhxSchedulerComponent;

showToday(): void {
  this.schedulerComponent?.instance?.setCurrentView(new Date(), "week");
}
~~~

## Коллекции данных и синхронизация {#data-collections-and-synchronization}

Используйте `events`, когда источником истины является состояние Angular или хранилище RxJS.

~~~html
<dhx-scheduler [events]="events" [date]="date" [view]="view"></dhx-scheduler>
~~~

Краткое описание поведения синхронизации:

- обновления событий выполняются на основе разницы (diff) для обычных изменений,
- обертка может сбросить данные и выполнить повторный разбор, если разница небезопасна или неэффективна,
- удаления, созданные локально в Scheduler, согласовываются со следующим управляемым входным параметром `events`.

Сравнение моделей данных см. в разделе [Привязка данных и основы управления состоянием](integrations/angular/state/state-management-basics.md).

## Конфигурация, шаблоны, плагины, тема, локаль {#config-templates-plugins-theme-locale}

Используйте эти входные параметры для декларативной настройки Scheduler вместо императивных вызовов `instance`.

~~~ts
config = {
  first_hour: 7,
  last_hour: 21,
  time_step: 30,
};

templates = {
  event_class: (_start: Date, _end: Date, event: any) =>
    event.classname ? `event-${event.classname}` : "",
};

plugins = {
  recurring: true,
  timeline: true,
};
~~~

~~~html
<dhx-scheduler
  [config]="config"
  [templates]="templates"
  [plugins]="plugins"
  [locale]="locale"
  [theme]="theme">
</dhx-scheduler>
~~~


## Входные параметры обработчиков событий {#event-handler-inputs}

Передавайте обработчики событий Scheduler как входные параметры `on<EventName>`.

~~~ts
onViewChange = (mode: string, date: Date) => {
  console.log("view changed", mode, date);
};

onBeforeLightbox = (eventId: string | number) => {
  console.log("opening editor", eventId);
  return true;
};
~~~

~~~html
<dhx-scheduler
  [events]="events"
  [onViewChange]="onViewChange"
  [onBeforeLightbox]="onBeforeLightbox">
</dhx-scheduler>
~~~

Обертка предоставляет типизированные входные параметры для распространенных событий Scheduler и применяет их через нижележащий API `attachEvent`.

## Транспорт данных: `load`, `save`, `batchSave` {#data-transport-load-save-batchsave}

Структура входного параметра `data`:

~~~ts
interface AngularSchedulerDataConfig {
  load?: string | ((scheduler: SchedulerStatic) => Event[] | SerializedEvent[] | { data?: Event[] | SerializedEvent[] } | Promise<Event[] | SerializedEvent[] | { data?: Event[] | SerializedEvent[] }>);
  save?: string | RouterFunction;
  batchSave?: (changes: BatchChanges) => void;
}
~~~

### `load` {#load}

- строка URL: обертка вызывает метод Scheduler `scheduler.load(url)`
- функция: обертка вызывает её с экземпляром scheduler и разбирает возвращенный синхронный или асинхронный набор данных.

~~~ts
dataConfig = {
  load: async () => {
    const response = await fetch("/api/scheduler");
    return response.json();
  },
};
~~~

`load` предназначен для первоначальной загрузки. Используйте его, когда Scheduler работает с данными, которые меняются во время выполнения, или когда нужно, чтобы обертка разобрала первоначальный удаленный набор данных.

### `save` {#save}

Callback или транспорт для каждого изменения, подключенный через обработку данных Scheduler (подключается через `scheduler.createDataProcessor(save)`).

~~~ts
dataConfig = {
  save: (entity, action, data, id) => {
    console.log(entity, action, data, id);
  },
};
~~~

Для CRUD-операций с событиями Scheduler `entity` — это `"event"`, а `action` обычно — `"create"`, `"update"` или `"delete"`.

### `batchSave` {#batchsave}

Сгруппированный callback для нескольких изменений в течение короткого промежутка времени.

~~~ts
import type { BatchChanges } from "@dhx/angular-scheduler";

dataConfig = {
  batchSave: (changes: BatchChanges) => {
    if (changes.events?.length) {
      console.log("event changes", changes.events);
    }
  },
};
~~~

Краткое описание поведения очереди:

- группировка в пределах короткого окна задержки (debounce),
- объединение `create` и `update` в одну `create` с последними данными,
- удаление пар `create` и `delete`,
- удаление внутреннего `!nativeeditor_status` из полезной нагрузки.

## Пользовательский lightbox {#custom-lightbox}

Используйте `customLightbox`, чтобы заменить встроенный lightbox событий компонентом Angular.

~~~ts
import { CustomLightboxComponent } from "./custom-lightbox.component";

customLightbox = CustomLightboxComponent;
~~~

~~~html
<dhx-scheduler [events]="events" [customLightbox]="customLightbox"></dhx-scheduler>
~~~

Пользовательский компонент получает от обертки следующие входные параметры:

- `data`
- `onSave(updatedEvent)`
- `onCancel()`
- `onDelete()`
- `schedulerInstance`

Также можно передать объект конфигурации:

~~~ts
customLightbox = {
  component: CustomLightboxComponent,
  inputs: {
    mode: "compact",
  },
};
~~~

## Шаблоны и компоненты Angular {#templates-and-angular-components}

Функции шаблонов могут возвращать обычные строки/HTML (стандартное поведение Scheduler) или дескрипторы компонентов Angular, созданные с помощью `templateComponent(...)`.

~~~ts
import { templateComponent } from "@dhtmlx/trial-angular-scheduler";
import { EventTextTemplateComponent } from "./event-text-template.component";

templates = {
  event_text: (_start: Date, _end: Date, event: any) =>
    templateComponent(EventTextTemplateComponent, { event }),
};
~~~

Используйте это для поверхностей Scheduler, поддерживающих шаблоны, таких как текст события, классы событий, шкалы и заголовки.

## Маркеры, фильтры, представления, модальные окна и отрисовка блоков событий {#markers-filters-views-modals-and-event-box-rendering}

Эти входные параметры обычно используются для кастомизации Scheduler.

~~~html
<dhx-scheduler
  [events]="events"
  [markers]="markers"
  [filter]="eventFilter"
  [views]="views"
  [modals]="modals"
  [eventBoxRenderer]="eventBoxRenderer">
</dhx-scheduler>
~~~

Примечания:

- `filter` принимает функцию `(event: Event) => boolean` или `null`.
- `views` регистрирует конфигурации Timeline, Units или Grid.
- `markers` синхронизируются с помеченными временными интервалами Scheduler.
- `modals` может переопределять подтверждения удаления и повторения.
- `eventBoxRenderer` может возвращать строку, `HTMLElement` или дескриптор шаблона Angular.

## Экспортируемые типы и вспомогательные функции {#exported-types-and-helpers}

Полезные публичные экспорты из пакета обертки:

- `DhxSchedulerComponent`
- `DhxSchedulerModule`
- `templateComponent(...)`
- `isAngularTemplateRenderable(...)`
- `AngularSchedulerDataConfig`
- `AngularSchedulerEventHandlers`
- `BatchChanges`, `DataCallbackChange`
- `Event`, `SerializedEvent`
- `SchedulerConfig`, `SchedulerXY`, `SchedulerPlugins`
- `SchedulerViewsProp`, `TimelineViewConfig`, `UnitsViewConfig`, `GridViewConfig`
- `EventFilter`, `EventBoxRenderer`
- `CustomLightboxConfig`, `CustomLightboxProps`
- `SchedulerModals`
- `Marker`
- `SchedulerStatic`

### `Event` против `SerializedEvent` {#event-vs-serializedevent}

- **`Event`**: используйте, когда состояние приложения хранит объекты `Date`.
- **`SerializedEvent`**: используйте, когда состояние приложения повторяет структуру данных API со строковыми датами.

Выбирайте одно представление данных на экран, чтобы diff, снимки и данные бэкенда оставались предсказуемыми.

## Продолжить с {#continue-with}

- [Обзор Angular Scheduler](integrations/angular/overview.md)
- [Привязка данных и основы управления состоянием](integrations/angular/state/state-management-basics.md)
- [Руководство по управлению состоянием RxJS](integrations/angular/state/rxjs.md)
- [dhtmlxScheduler с Angular](integrations/angular/js-scheduler-angular.md)
