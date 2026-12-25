---
title: Привязка данных и управление состоянием в Vue Scheduler
sidebar_label: Основы
description: "Выбор модели владения данными для Vue Scheduler, подключение обратных вызовов сохранения и предотвращение проблем с синхронизацией состояния."
---

# Привязка данных и управление состоянием в Vue Scheduler

Это руководство поможет вам определить, где ваше приложение владеет данными Scheduler, и как поддерживать синхронизацию правок событий. Выберите одну модель владения на странице и придерживайтесь её.

Vue Scheduler поддерживает две распространённые модели:

1. **Состояние или хранилище Vue как источник истины** (лучший вариант по умолчанию для большинства приложений)
2. **Scheduler как источник истины** (упор на производительность для страниц, насыщенных диаграммами)

## Ментальная модель {#mental-model}

Обёртка синхронизирует пропсы с работающим экземпляром Scheduler. Если пользователи редактируют события, вы решаете, будет ли:

- обратный вызов обёртки обновлять состояние Vue (модель с владением Vue), или
- планировщик или бэкенд обрабатывать изменения напрямую (модель с владением Scheduler)

Основная ловушка — смешанное владение. Если и Vue, и экземпляр Scheduler выступают в роли источника истины, вероятны перезаписи устаревшими данными.

## Состояние или хранилище Vue как источник истины {#vue-state-or-store-as-source-of-truth}

В этой модели:

- состояние Vue (или, например, Pinia) владеет `events`
- обёртка получает массивы через пропсы
- правки Scheduler перехватываются через `data.save` или `data.batchSave`
- обработчики обратных вызовов обновляют состояние
- обновлённое состояние передаётся обратно в обёртку

### Лучше всего подходит для {#best-for}

- страниц с окружающим UI Vue, который должен отражать состояние планировщика
- приложений, которые уже используют Pinia или централизованный слой состояния
- команд, которым нужен предсказуемый однонаправленный поток данных

### Компромиссы {#tradeoffs}

- больше обновлений состояния приложения при тяжёлых операциях
- больше работы по синхронизации, когда много правок происходит в одном действии планировщика

### Чего следует избегать {#avoid-these-patterns}

- мутации данных через `instance` при продолжающейся передаче устаревших массивов из состояния Vue
- игнорирование обратных вызовов обёртки в расчёте на то, что правки планировщика автоматически сохранятся в состоянии Vue

### Пример: поток с владением Vue (хранилищем) {#example-storevue-owned-flow}

~~~vue
<script setup lang="ts">
import { ref } from "vue";
import VueScheduler, {
  type VueSchedulerDataConfig
} from "@dhtmlx/trial-vue-scheduler";

const events = ref<SerializedEvent[]>([]);

const data: VueSchedulerDataConfig = {
  save: (entity, action, item, id) => {
    if (entity === "event") {
      if (action === "create") events.value = [...events.value, item as Event];
      if (action === "update") events.value = events.value.map(t => String(t.id) === String(id) ? item as Event : t);
      if (action === "delete") events.value = events.value.filter(t => String(t.id) !== String(id));
    }
  }
};
</script>

<template>
  <VueScheduler :events="events" :data="data" />
</template>
~~~

Для операций с множеством изменений перейдите на `data.batchSave` и применяйте изменения пакетами.

## Scheduler как источник истины {#scheduler-as-source-of-truth}

В этой модели планировщик и бэкенд владеют большинством операций жизненного цикла данных. Vue почти не отражает данные в реальном времени.

### Лучше всего подходит для {#best-for-1}

- очень больших наборов данных
- потоков массовых обновлений
- страниц, ориентированных на планировщик, где внешнему UI не нужно сразу получать каждое изменение

### Компромиссы {#tradeoffs-1}

- меньшая видимость состояния планировщика в состоянии или хранилище Vue
- требуется больше дисциплины, если вы время от времени передаёте снимки пропсов обратно в обёртку

### Чего следует избегать {#avoid-these-patterns-1}

- частичного отражения во Vue без стратегии согласования
- повторной передачи устаревших снимков с сервера после того, как пользователи отредактировали планировщик

### Пример: транспорт с владением Scheduler {#example-scheduler-owned-transport}

~~~vue
<script setup lang="ts">
import VueScheduler from "@dhtmlx/trial-vue-scheduler";

const data = {
  load: "/api/scheduler/load",
  save: async (entity: string, action: string, payload: any, id: string | number) => {
    const response = await fetch(`/api/scheduler/${entity}`, {
      method: action === "delete" ? "DELETE" : "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ action, payload, id })
    });

    // Create handlers should return the persistent ID when backend remaps it.
    return await response.json();
  }
};
</script>

<template>
  <VueScheduler :data="data" />
</template>
~~~

## Контракты обратных вызовов {#callback-contracts}

Этот раздел описывает формы обратных вызовов обёртки, которые вы используете в обеих моделях владения.

### `data.save` {#datasave}

`save` передаётся в `scheduler.createDataProcessor(save)` и получает одно изменение за раз.

Типичная форма функции:

~~~ts
(entity: string, action: string, data: any, id: string | number) => any
~~~

Используйте это, когда изменения в основном единичные и легко обрабатываются по одному.

### `data.batchSave` {#databatchsave}

`batchSave` получает изменения, сгруппированные в `events`:

~~~ts
interface BatchChanges {
  events?: DataCallbackChange[];
}
~~~

Кратко:

- ближайшая пакетная отправка (flush batching)
- `create` + `update` можно объединить в один `create` с последней полезной нагрузкой
- `create` + `delete` можно удалить из пакета
- внутреннее `!nativeeditor_status` удаляется из полезных нагрузок

Используйте это, когда одно действие пользователя может породить множество обновлений.

## Переназначение ID и ответственность бэкенда {#id-remapping-and-backend-responsibility}

Действия создания часто начинаются с временных клиентских ID.

- В режиме `save` ответы бэкенда должны возвращать постоянные ID, чтобы Scheduler мог переназначить записи.
- В режиме `batchSave` нет пути возврата для каждого элемента. Если ID назначает сервер, переназначение нужно обрабатывать явно в вашем процессе сохранения.

Обязанности бэкенда одинаковы в обоих режимах:

- проверять входящие полезные нагрузки
- обеспечивать соблюдение прав доступа
- сохранять авторитетные ID
- возвращать структуры данных, которые ожидает выбранный режим транспорта

## Что читать дальше {#what-to-read-next}

- [Использование Vue Scheduler с Pinia](integrations/vue/state/pinia.md)
- [Справочник по конфигурации](integrations/vue/configuration-props.md)
- [Шаблоны кастомизации](integrations/vue/customization-patterns.md)