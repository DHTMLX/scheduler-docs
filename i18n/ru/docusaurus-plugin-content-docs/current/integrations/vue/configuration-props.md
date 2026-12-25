---
title: Использование свойств DHTMLX Scheduler в VueScheduler
sidebar_label: Конфигурация
description: "Справочник по пропсам VueScheduler, контрактам данных и жизненного цикла, а также экспортируемым помощникам и композаблам Vue."
---

# Использование свойств DHTMLX Scheduler в VueScheduler

На этой странице описан публичный интерфейс обёртки Vue для `@dhtmlx/trial-vue-scheduler` и `@dhx/vue-scheduler`.

Используйте её как справочник после [Обзора Vue Scheduler](integrations/vue/overview.md) или [Быстрого старта с Vue Scheduler](integrations/vue/quick-start.md).

## Доступные пропсы {#available-props}

<table>
  <thead>
    <tr>
      <th>Проп</th>
      <th>Тип</th>
      <th>Описание</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>`events`</td>
      <td>`Array<Event | SerializedEvent>`</td>
      <td>Коллекция событий, отображаемая в планировщике.</td>
    </tr>
    <tr>
      <td>`view`</td>
      <td>`"day" \| "week" \| "month" \| "year" \| ...`</td>
      <td>Активное представление планировщика.</td>
    </tr>
    <tr>
      <td>`date`</td>
      <td>`Date | string`</td>
      <td>Активная дата, используемая для отрисовки выбранного представления.</td>
    </tr>
    <tr>
      <td>`markers`</td>
      <td>`Marker[]`</td>
      <td>Маркеры времени (например, блоки нерабочего времени).</td>
    </tr>
    <tr>
      <td>`plugins`</td>
      <td>`SchedulerPlugins`</td>
      <td>Включает плагины планировщика, например `recurring`, `collision`, `timeline`, `units`, `tooltip`, `quick_info` и др. Передаётся как `{ recurring: true, collision: true }`.</td>
    </tr>
    <tr>
      <td>`data`</td>
      <td>`VueSchedulerDataConfig | null`</td>
      <td>Обратные вызовы и URL для загрузки данных и обработки изменений.</td>
    </tr>
    <tr>
      <td>`locale`</td>
      <td>`string | Record&lt;string, any&gt;`</td>
      <td>Название локали или объект локали. По умолчанию `"en"`.</td>
    </tr>
    <tr>
      <td>`theme`</td>
      <td>`string`</td>
      <td>Название скина. Активный скин: `"terrace"` (по умолчанию)</td>
    </tr>
    <tr>
      <td>`templates`</td>
      <td>`Record<string, Function>`</td>
      <td>Объединяется с <code>scheduler.templates</code>.</td>
    </tr>
    <tr>
      <td>`config`</td>
      <td>`SchedulerConfig`</td>
      <td>Объединяется с <code>scheduler.config</code>.</td>
    </tr>
    <tr>
      <td>`xy`</td>
      <td>`SchedulerXY`</td>
      <td>Настройки размеров UI (например, скрытие встроенной навигации с помощью `nav_height: 0`).</td>
    </tr>
    <tr>
      <td>`filter`</td>
      <td>`(event: Event) => boolean`</td>
      <td>Фильтрует события, отображаемые в планировщике.</td>
    </tr>
    <tr>
      <td>`modals`</td>
      <td>`SchedulerModals | null`</td>
      <td>Переопределяет встроенные диалоги подтверждения удаления.</td>
    </tr>
    <tr>
      <td>`eventBoxRenderer`</td>
      <td>`EventBoxRenderer | null`</td>
      <td>Пользовательский рендерер для элемента блока события.</td>
    </tr>
    <tr>
      <td>`views`</td>
      <td>`SchedulerViewsProp`</td>
      <td>Регистрирует конфигурации для доступных представлений. Используйте формы `TimelineViewConfig`, `UnitsViewConfig` или `GridViewConfig`.</td>
    </tr>
    <tr>
      <td>`customLightbox`</td>
      <td>`Component | null`</td>
      <td>Пользовательский компонент редактора событий Vue.</td>
    </tr>
    <tr>
      <td>`templateWrapper`</td>
      <td>`(node: VNode) => VNode`</td>
      <td>Оборачивает Vue-элементы шаблонов в провайдеры уровня приложения (например, ThemeProvider), чтобы избежать мерцания при серверном рендеринге.</td>
    </tr>
    <tr>
      <td>Слушатели `on<EventName>`</td>
      <td>`(...args) => any`</td>
      <td>Пропсы Vue-слушателей, которые сопоставляются с событиями Scheduler, например `:onBeforeLightbox` или `:onViewChange`.</td>
    </tr>
  </tbody>
</table>

## Коллекции данных и синхронизация {#data-collections-and-synchronization}

Используйте пропсы `events`, когда состояние Vue является источником истины:

~~~vue
<VueScheduler
  :events="events"
/>
~~~

Краткое описание поведения синхронизации:

- обновления events обычно выполняются на основе разницы данных (diff)
- обёртка может переключаться на сброс и повторный разбор при больших изменениях

Выбор модели и стратегии обратных вызовов см. в разделе [Привязка данных и основы управления состоянием](integrations/vue/state/state-management-basics.md).

## Конфигурация, шаблоны, плагины, тема, локаль {#config-templates-plugins-theme-locale}

Используйте эти пропсы для настройки планировщика без императивных вызовов API.

~~~vue
<script setup lang="ts">
const config: SchedulerConfig = {
  first_hour: 6,
  last_hour: 22
};

const templates = {
  event_text: (_start: Date, _end: Date, event: Event) => `#${event.id}: ${event.text}`
};
</script>

<template>
  <VueScheduler
    :config="config"
    :templates="templates"
    theme="terrace"
    locale="en"
  />
</template>
~~~

## События, жизненный цикл и доступ к экземпляру {#events-lifecycle-and-instance-access}

### `on<EventName>` {#on}

Используйте Vue-слушатели `on<EventName>` для событий планировщика:

~~~vue
<script>
...
function beforeLightbox(eventId: string | number) {
  // your custom code here
  const event = schedulerRef.value?.instance?.getEvent(eventId);
  if (event?.$new) {
    return handleEventCreated(event);
  }
  return handleEditEvent(eventId);
}
...
</script>


<VueScheduler
  :events="events"
  :onBeforeLightbox="beforeLightbox"
  @ready="handleReady"
/>
~~~

### `@ready` {#ready}

`ready(instance)` срабатывает один раз после инициализации и первой синхронизации:

~~~vue
<VueScheduler :events="events" @ready="onReady" />
~~~

### `instance` через ref компонента {#instance-via-component-ref}

~~~ts
import { ref } from "vue";
import type { VueSchedulerRef } from "@dhtmlx/trial-vue-scheduler";

const schedulerRef = ref<VueSchedulerRef | null>(null);

function showAlert() {
  schedulerRef.value?.instance?.alert({
    title:"Alert",
    type:"alert-error",
    text:"You can't do this"
  });
}
~~~

Используйте это для сложных операций, которые неудобно выполнять через пропсы.

## Транспорт данных: `load`, `save`, `batchSave` {#data-transport-load-save-batchsave}

Структура пропса `data`:

~~~ts
interface VueSchedulerDataConfig {
  load?: string | ((scheduler: SchedulerStatic) => DataSet | Promise<DataSet>);
  save?: string | RouterFunction;
  batchSave?: (changes: BatchChanges) => void;
}
~~~

### `load` {#load}

- URL-строка -> `scheduler.load(url)`
- Функция -> возвращает синхронный или асинхронный набор данных

### `save` {#save}

Обратный вызов для каждого изменения или транспорт через маршрутизатор через dataProcessor.

### `batchSave` {#batchsave}

Групповой обратный вызов для большого количества обновлений:

~~~ts
const data = {
  batchSave: changes => {
    if (changes.events?.length) {
      console.log("events changes", changes.events);
    }
  }
};
~~~

Используйте `batchSave`, когда одно действие планировщика может вызвать много обновлений.

## Точки кастомизации {#customization-hooks}

### `customLightbox` {#customlightbox}

Замените встроенную форму редактирования события компонентом Vue.

### `modals` {#modals}

Переопределите подтверждения удаления и вызовите `callback()` для подтверждения удаления.

~~~ts
const modals = {
  onBeforeEventDelete: ({ event, callback }) => {
    if (window.confirm(`Delete event ${event.text}?`)) callback();
  }
};
~~~

Практические примеры см. в разделе [Шаблоны кастомизации](integrations/vue/customization-patterns.md).

## Фильтрация событий {#filtering-events}

Эти пропсы часто используются вместе в расширенных таймлайн-представлениях:

~~~vue
<script setup lang="ts">
  ...
  const query = ref("");
  const eventFilter = computed(() => {
    const value = query.value.trim().toLowerCase();
    return (event: any) => {
      if (!value) {
        return true;
      }
      return String(event.text || "").toLowerCase().includes(value);
    };
  });
</script>

<template>
  <VueScheduler
    ...
    :filter="eventFilter"
    ...
  />
</template>
~~~

## Экспортируемые помощники и композаблы {#exported-helpers-and-composables}

Пакет экспортирует компонент по умолчанию `VueScheduler` и именованные экспорты.

Из `@dhtmlx/trial-vue-scheduler` или `@dhx/vue-scheduler`:

### Экспорт типов {#type-exports}

Импортируйте все типы из самого пакета обёртки (`@dhx/vue-scheduler` или `@dhtmlx/trial-vue-scheduler`). Обёртка включает базовый движок Scheduler и реэкспортирует его типы вместе с типами, специфичными для Vue, — отдельный пакет `@dhx/scheduler` устанавливать и импортировать не нужно.

**Типы, предоставляемые обёрткой**

| Экспорт | Описание |
|--------|------------|
| `SerializedEvent` | Форма события для пользователя с датами `Date \| string`. Используется для состояния хранилища, начальных данных и полезных нагрузок `save`/`batchSave`. |
| `VueSchedulerRef` | Тип значения, доступного через ref компонента, — `{ instance: SchedulerStatic \| null }`. |
| `VueSchedulerDataConfig` | Форма пропса `data` (`load`, `save`, `batchSave`). |
| `BatchChanges` | Аргумент, передаваемый в `data.batchSave` — сгруппированные изменения `events`. |
| `DataCallbackChange` | Отдельная запись изменения внутри группы `BatchChanges` — `{ entity, action, data, id }`. |
| `Marker` | Форма элементов пропса `markers`. |
| `SchedulerModals` | Форма пропса `modals` — сигнатуры обратных вызовов `onBeforeEventDelete` и `onRecurrenceConfirm`. |
| `CustomLightboxProps` | Пропсы, получаемые вашим компонентом `customLightbox` (`data`, `onSave`, `onCancel`, `onDelete`, `schedulerInstance`). |
| `VueSchedulerEventHandlers` | Тип пропса `events` — известные события плюс пользовательские события с ключами-строками. |

**Часто используемые типы из движка Scheduler**

Обёртка реэкспортирует все типы из базового движка Scheduler. Ниже перечислены те, что чаще всего встречаются в коде обёртки: каждая строка сопоставляет базовый тип с местом его использования в API Vue.

| Экспорт | Где используется в коде обёртки |
|--------|------------|
| `Event` | Формы событий во время выполнения (включают свойства с префиксом `$`). Используются в обработчиках событий, шаблонных обратных вызовах и функциях фильтрации. |
| `SchedulerStatic` | Тип `schedulerRef.value?.instance` и аргумента `@ready`. |
| `SchedulerConfigOptions` | Форма объекта, передаваемого в пропс `config`. |
| `SchedulerPlugins` | Форма объекта, передаваемого в пропс `plugins`. |

Все остальные типы движка Scheduler также экспортируются из обёртки: если имя можно импортировать из `@dhx/scheduler` в автономной библиотеке, его можно импортировать из `@dhx/vue-scheduler` и здесь.

Используйте `SerializedEvent` для данных, которыми владеете вы (состояние Pinia, `ref<>`, ответы API, начальные литералы). Используйте `Event` для данных, которыми владеет Scheduler (в обработчиках событий, шаблонных обратных вызовах, функциях фильтрации), где объекты событий во время выполнения содержат внутренние свойства с префиксом `$`.

### Композаблы {#composables}

Обёртка предоставляет пять композаблов, которые оборачивают частые вызовы экземпляра в форме, безопасной для ref и жизненного цикла. Каждый принимает `Ref<VueSchedulerRef | null>`, чтобы дождаться готовности экземпляра.


#### `useSchedulerEvent(schedulerRef, eventName, handler)` {#useschedulereventschedulerref-eventname-handler}

Привязывает один слушатель события Scheduler с временем жизни, безопасным для жизненного цикла. Обработчик автоматически отвязывается при размонтировании компонента и привязывается снова, если изменятся `schedulerRef`, `eventName` или `handler`. Возвращает `{ detach }` для ручного управления.

~~~ts
import { useSchedulerEvent } from "@dhtmlx/trial-vue-scheduler";

const { detach } = useSchedulerEvent(schedulerRef, "onDblClick", id => {
  console.log("dbl-click", id);
});

// Optional: detach early
// detach();
~~~

Используйте это, когда одноразовые слушатели не укладываются в карту `events` (например, когда слушателям нужно обновляться или отписываться в зависимости от локального состояния).

#### `useSchedulerActions(schedulerRef)` {#usescheduleractionsschedulerref}

Возвращает безопасные для обёртки императивные действия:

| Метод | Сигнатура | Примечания |
|--------|-----------|-------|
| `render()` | `() => void` | Принудительно перерисовывает представление после массовых изменений. |
| `exportToPDF(config?: ExportConfig)` | `() => void` | Требует `plugins: { export_api: true }`. Параметры экспортёра передаются через `config`. |
| `exportToPNG(config?: ExportConfig)` | `() => void` | Требует `plugins: { export_api: true }`. Параметры экспортёра передаются через `config`. |
| `exportToExcel(config?)` | `(config?: object) => void` | Требует `plugins: { export_api: true }`. Параметры экспортёра передаются через `config`. |
| `exportToICal(config?: ExportConfig)` | `() => void` | Требует `plugins: { export_api: true }`. Параметры экспортёра передаются через `config`. |

~~~ts
import { ref } from "vue";
import { useSchedulerActions, type VueSchedulerRef } from "@dhtmlx/trial-vue-scheduler";

const schedulerRef = ref<VueSchedulerRef | null>(null);
const actions = useSchedulerActions(schedulerRef);

const exportPdf = () => actions.exportToPDF();
const exportExcel = () => actions.exportToExcel();
~~~

## Что читать дальше {#what-to-read-next}

- [Обзор Vue Scheduler](integrations/vue/overview.md)
- [Шаблоны кастомизации](integrations/vue/customization-patterns.md)
- [Привязка данных и основы управления состоянием](integrations/vue/state/state-management-basics.md)
- [Использование Vue Scheduler с Pinia](integrations/vue/state/pinia.md)