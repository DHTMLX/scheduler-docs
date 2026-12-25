---
title: "Vue Scheduler"
sidebar_label: Vue Scheduler
description: "Установка, настройка и использование DHTMLX Scheduler в Vue с официальной обёрткой."
image: /img/frameworks/vue.png
---

Vue Scheduler — официальная обёртка Vue для DHTMLX Scheduler. Она рассчитана на Vue 3 и сохраняет полный доступ к API Scheduler, добавляя удобные для Vue пропсы, события и композаблы.

## Что вы получаете с обёрткой {#what-you-get-with-the-wrapper}

- Декларативная настройка через пропсы (`events`, `date`, `view`, `config`, `templates`, `plugins`, `theme`, `locale`, `markers`, `views`, `xy` и `filter`.)
- Синхронизация данных для событий
- Подключение событий Scheduler через пропсы `on<EventName>`
- Точка входа в жизненный цикл Vue через `@ready`
- Доступ к базовому `instance` через ref компонента
- Типизированные помощники-фабрики и композаблы для типовых сценариев обёртки

~~~vue
<script setup lang="ts">
import VueScheduler from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";
</script>

<template>
  <div :style="{ height: '600px' }">
    <VueScheduler :events="events" />
  </div>
</template>
~~~

Если сначала хотите ознакомиться с архитектурой и картой возможностей, прочитайте [Обзор Vue Scheduler](integrations/vue/overview.md).

## Рекомендуемый путь обучения {#recommended-learning-path}

Если вы впервые работаете с обёрткой, используйте такой порядок:

1. [Установка](integrations/vue/installation.md) — выбор канала пакетов и импорты
2. [Быстрый старт](integrations/vue/quick-start.md) — отрисовка первого Scheduler
3. [Справочник по конфигурации](integrations/vue/configuration-props.md) — подробности о пропсах и обратных вызовах
4. [Привязка данных и основы управления состоянием](integrations/vue/state/state-management-basics.md) — выбор модели владения данными
5. [Руководство по интеграции с Pinia](integrations/vue/state/pinia.md) — реализация на основе хранилища
6. [Шаблоны кастомизации](integrations/vue/customization-patterns.md) — шаблоны, лайтбокс, конфигурация и темы

## Обёртка или низкоуровневая интеграция JS {#wrapper-vs-low-level-js-integration}

Выбирайте путь интеграции в зависимости от того, сколько логики жизненного цикла и синхронизации вы хотите контролировать сами.

- Используйте **официальную обёртку** (`@dhtmlx/trial-vue-scheduler` или `@dhx/vue-scheduler`) для пропсов и событий Vue, синхронизации, управляемой обёрткой, и типизированных API-помощников.
- Используйте **низкоуровневую интеграцию JS** только тогда, когда хотите напрямую управлять жизненным циклом экземпляра и вручную организовывать вызовы API.

Для низкоуровневого пути используйте [dhtmlxScheduler с Vue.js (низкоуровневая интеграция)](integrations/vue/js-scheduler-vue.md).

## Точка входа в данные и управление состоянием {#data-and-state-management-entry-point}

Начните с раздела о состоянии, если уже знаете, что вам нужна синхронизация с хранилищем или бэкендом:

- [Данные и управление состоянием](integrations/vue/state.md)
- [Привязка данных и основы управления состоянием](integrations/vue/state/state-management-basics.md)
- [Использование Vue Scheduler с Pinia](integrations/vue/state/pinia.md)

## Примеры и ресурсы для оценки {#examples-and-evaluation-resources}

Просмотрите публичные примеры Vue Scheduler с работающими демо обёртки:

- [Живое демо](https://dhtmlx.github.io/vue-scheduler-examples/) — все возможности обёртки в браузере
- [Репозиторий на GitHub](https://github.com/DHTMLX/vue-scheduler-examples) — исходный код каждого примера из обзора

Минимальные стартовые проекты (по одной возможности обёртки в каждом):

- [vue-scheduler-quick-start](https://github.com/DHTMLX/vue-scheduler-quick-start) — максимально простая настройка, соответствует [Быстрому старту](integrations/vue/quick-start.md)
- [vue-scheduler-pinia-starter](https://github.com/DHTMLX/vue-scheduler-pinia-starter) — хранилище Pinia с `batchSave` и undo/redo на уровне хранилища, соответствует [руководству по Pinia](integrations/vue/state/pinia.md)

Если вы оцениваете Vue Scheduler, страница оценки предоставляет доступ к технической поддержке в период оценки. См. [Установка](integrations/vue/installation.md).