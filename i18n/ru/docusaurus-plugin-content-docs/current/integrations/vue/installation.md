---
title: Установка Vue Scheduler
sidebar_label: Установка
description: "Как установить оценочную или профессиональную версию Vue Scheduler через npm или yarn."
---

# Установка Vue Scheduler

Vue Scheduler доступен в двух дистрибутивах:

1. **Оценочная версия** публично доступна в npm, содержит водяной знак пробной версии и при желании может сочетаться с бесплатным периодом оценки, который открывает доступ к технической поддержке.
2. **Профессиональная (коммерческая) версия** доступна из приватного npm-репозитория DHTMLX и предназначена для использования в продакшене.

Оба пакета содержат один и тот же API.

## Предварительные требования {#prerequisites}

- Проект на Vue 3 (или проект, в который вы планируете добавить Vue 3)
- Установленный Node.js
- Доступный npm или Yarn
- Приватный доступ к npm DHTMLX (только для профессионального пакета)

## Установка оценочного пакета (публичный npm) {#install-the-evaluation-package-public-npm}

Оценочная сборка доступна в npm как [@dhtmlx/trial-vue-scheduler](https://www.npmjs.com/package/@dhtmlx/trial-vue-scheduler):

~~~bash
npm install @dhtmlx/trial-vue-scheduler
~~~

или с Yarn:

~~~bash
yarn add @dhtmlx/trial-vue-scheduler
~~~

Эта сборка полностью работоспособна, но показывает сообщение о том, что библиотека работает в режиме оценки.

### Необязательно: запуск полного периода оценки (рекомендуется) {#optional-start-a-full-evaluation-period-recommended}

Хотя пробный пакет устанавливается без ограничений, вы также можете начать официальную оценку на сайте по адресу
[https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml).

Оформление официальной оценки даёт бесплатную техническую поддержку на время пробного периода.

**Загрузка офлайн-примеров (zip)**

Форма оценки также включает ZIP-архив с готовыми офлайн-примерами.

Дополнительные примеры и демо-проекты можно посмотреть на официальном GitHub: [Демо Vue Scheduler на GitHub](https://github.com/DHTMLX/?q=vue-scheduler&type=all&language=&sort=).

## Установка профессионального пакета (приватный npm) {#install-the-professional-package-private-npm}

Профессиональная версия предназначена для продакшен-приложений и включает коммерческую лицензию и полный доступ к технической поддержке.

После получения коммерческой лицензии создайте приватные учётные данные npm в [Личном кабинете клиента](https://dhtmlx.com/clients/).

Настройте npm:

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
npm login --registry=https://npm.dhtmlx.com --scope=@dhx --auth-type=legacy
~~~

Затем установите профессиональный пакет:

~~~bash
npm install @dhx/vue-scheduler
~~~

или с Yarn:

~~~bash
yarn add @dhx/vue-scheduler
~~~

## Используйте соответствующие импорты {#use-the-matching-imports}

Используйте импорты, соответствующие установленному пакету.

| Пакет | Импорт компонента | Импорт CSS |
| --- | --- | --- |
| `@dhtmlx/trial-vue-scheduler` | `import { VueScheduler } from "@dhtmlx/trial-vue-scheduler";` | `import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";` |
| `@dhx/vue-scheduler` | `import { VueScheduler } from "@dhx/vue-scheduler";` | `import "@dhx/vue-scheduler/dist/vue-scheduler.css";` |

## Проверка требований к версиям {#check-version-requirements}

Пиринговая зависимость обёртки:

- `vue >= 3.2.25`

## Переход с пробного пакета на коммерческий {#moving-from-the-trial-package-to-the-commercial-one}

Большинство проектов начинают с пробного пакета и переходят на коммерческий позже, когда прототип одобрен и коммерческая лицензия оформлена. Оба пакета имеют один и тот же API, поэтому переход в основном механический: замените имя пакета, замените импорт CSS и переустановите зависимости.

После того как вы настроили приватный реестр, как показано выше, обновите каждый импорт в коде:

~~~ts
// before
import { VueScheduler } from "@dhtmlx/trial-vue-scheduler";
import "@dhtmlx/trial-vue-scheduler/dist/vue-scheduler.css";

// after
import { VueScheduler } from "@dhx/vue-scheduler";
import "@dhx/vue-scheduler/dist/vue-scheduler.css";
~~~

Найдите в проекте оставшиеся упоминания `@dhtmlx/trial-vue-scheduler`, включая путь импорта CSS. Замените зависимость в `package.json`, затем переустановите пакеты и запустите приложение.

### Использование реестра из CI или общих сборочных сред {#using-the-registry-from-ci-or-shared-build-environments}

`npm login` отлично работает на машине разработчика, но раннеры CI и другие общие сборочные среды обычно не могут выполнить интерактивный вход. Для них сгенерируйте неинтерактивный токен доступа на машине, где выполнен вход:

~~~bash
npm token create --registry=https://npm.dhtmlx.com
~~~

npm запросит пароль. Используйте тот же пароль, что и для входа в приватный репозиторий, — это пароль из Личного кабинета клиента.

Токен выводится в терминал один раз — скопируйте его до закрытия сессии, так как позже его нельзя будет получить. Затем передайте его через файл `.npmrc`, который может прочитать сборка:


~~~ini
@dhx:registry=https://npm.dhtmlx.com
//npm.dhtmlx.com/:_authToken=${DHTMLX_NPM_TOKEN}
~~~

Задайте `DHTMLX_NPM_TOKEN` как секрет в провайдере CI (GitHub Actions, GitLab и др.), чтобы токен никогда не попал в коммит. Тот же подход работает и для сборок Docker: передавайте токен во время сборки, а не встраивайте его в образ.

Если `npm install` завершается ошибкой 401 или 403 на `npm.dhtmlx.com` в CI, значит, секрет отсутствует или истёк, либо файл `.npmrc` не находится там, где его ожидает npm (безопаснее всего корень проекта).

## Что читать дальше {#what-to-read-next}

- [Быстрый старт с Vue Scheduler](integrations/vue/quick-start.md)
- [Обзор Vue Scheduler](integrations/vue/overview.md)
- [Справочник по конфигурации](integrations/vue/configuration-props.md)
