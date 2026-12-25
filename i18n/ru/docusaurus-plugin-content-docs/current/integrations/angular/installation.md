---
title: Установка Angular Scheduler
sidebar_label: Установка
description: "Как установить ознакомительную или профессиональную версию Angular Scheduler через npm или yarn."
---

# Установка Angular Scheduler

Angular Scheduler доступен в двух вариантах поставки:

1. **Ознакомительная версия** публично доступна в npm, содержит водяной знак пробной версии и может быть дополнена бесплатным периодом оценки с доступом к технической поддержке.
2. **Профессиональная (коммерческая) версия** доступна из закрытого npm-репозитория DHTMLX и предназначена для использования в продуктивной среде.

Оба пакета содержат один и тот же API обертки.

## Установка ознакомительного пакета (публичный npm) {#install-the-evaluation-package-public-npm}

Ознакомительная сборка доступна в npm как [@dhtmlx/trial-angular-scheduler](https://www.npmjs.com/package/@dhtmlx/trial-angular-scheduler):

~~~bash
npm install @dhtmlx/trial-angular-scheduler
~~~

или с помощью Yarn:

~~~bash
yarn add @dhtmlx/trial-angular-scheduler
~~~

Эта сборка полностью работоспособна, но показывает сообщение о том, что библиотека работает в режиме оценки.

## Установка профессионального пакета (закрытый npm) {#install-the-professional-package-private-npm}

Профессиональная версия используется в продуктивных приложениях и включает коммерческую лицензию и полный доступ к технической поддержке.

После получения коммерческой лицензии вы можете создать учетные данные закрытого npm в [личном кабинете клиента](https://dhtmlx.com/clients/).

После создания логина и пароля настройте npm:

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
npm login --registry=https://npm.dhtmlx.com --scope=@dhx --auth-type=legacy
~~~

Затем установите профессиональный пакет:

~~~bash
npm install @dhx/angular-scheduler
~~~

или с помощью Yarn:

~~~bash
yarn add @dhx/angular-scheduler
~~~

## Требования к проекту Angular {#angular-project-requirements}

Для peer-зависимостей обертки сейчас требуется:

- `@angular/common >= 19.0.0`
- `@angular/core >= 19.0.0`
- `rxjs >= 6.0.0`


## Матрица импортов {#import-matrix}

Используйте импорты, соответствующие установленному каналу пакета.

| Пакет | Импорт компонента | Импорт CSS |
| --- | --- | --- |
| `@dhtmlx/trial-angular-scheduler` | `import { DhxSchedulerComponent } from "@dhtmlx/trial-angular-scheduler";` | `@import "@dhtmlx/trial-angular-scheduler/dist/angular-scheduler.css";` |
| `@dhx/angular-scheduler` | `import { DhxSchedulerComponent } from "@dhx/angular-scheduler";` | `@import "@dhx/angular-scheduler/dist/angular-scheduler.css";` |

Добавьте импорт CSS в глобальные стили Angular (например, `src/styles.css`).

Это рекомендуемый вариант по умолчанию для приложений Angular, поскольку стили Scheduler являются общими для всей библиотеки и не требуют области видимости компонента Angular.

## Глобальный и компонентный импорт CSS {#global-vs-component-css-import}

- **Глобальный импорт:** импортируйте путь к CSS обертки из матрицы выше в `src/styles.css` (или зарегистрируйте его в `angular.json` `styles`). Специальные настройки инкапсуляции компонента не требуются.
- **Импорт таблицы стилей компонента:** можно импортировать тот же CSS в компонент `styleUrl`, но тогда стандартная инкапсуляция `ViewEncapsulation.Emulated` Angular может ограничить область действия селекторов, и внутренние стили и переопределения `.dhx-*` Scheduler могут не применяться должным образом.

Если вы импортируете CSS Scheduler в таблицу стилей компонента или определяете переопределения для внутренних классов Scheduler (например, `.dhx-scheduler-root`) в этой таблице стилей, задайте:

~~~ts
import { Component, ViewEncapsulation } from '@angular/core';

@Component({
  // ...
  encapsulation: ViewEncapsulation.None,
})
export class SchedulerPageComponent {}
~~~

Шаблон импорта на уровне компонента в основном используйте для автономных демо и примеров. Для продуктивных приложений предпочтительнее глобальный импорт.

## Переход с пробного пакета на профессиональный {#moving-from-the-trial-package-to-the-professional-one}

Большинство проектов начинают с пробного пакета и переходят на профессиональный позже, когда прототип одобрен и получена коммерческая лицензия. Оба пакета используют один и тот же API, поэтому переход в основном механический: замените имя пакета, замените импорт CSS и переустановите зависимости.

После настройки закрытого реестра, как показано выше, обновите все импорты в коде:


~~~ts
// before
import { DhxSchedulerComponent } from "@dhtmlx/trial-angular-scheduler";
~~~

~~~css
@import "@dhtmlx/trial-angular-scheduler/dist/angular-scheduler.css";
~~~

~~~ts
// after
import { DhxSchedulerComponent } from "@dhx/angular-scheduler";
~~~

~~~css
@import "@dhx/angular-scheduler/dist/angular-scheduler.css";
~~~

Выполните поиск по проекту на предмет оставшихся упоминаний `@dhtmlx/trial-angular-scheduler`, включая путь импорта CSS — его легче всего пропустить. Замените зависимость в `package.json`, затем `npm install` и запустите приложение. Если водяной знак исчез и остальной интерфейс работает так же, переход завершен.

## Использование реестра из CI или общих сред сборки {#using-the-registry-from-ci-or-shared-build-environments}

`npm login` отлично работает на машине разработчика, но раннеры CI и другие общие среды сборки обычно не могут выполнить интерактивный вход. Для них создайте токен доступа без интерактивного входа на машине, где вы уже вошли в систему:


~~~bash
npm token create --registry=https://npm.dhtmlx.com
~~~

npm запросит пароль. Используйте тот же пароль, который использовался для входа в закрытый репозиторий, то есть пароль из личного кабинета клиента.

Токен выводится в терминале один раз — скопируйте его до закрытия сеанса, так как позже его нельзя будет получить. Затем передайте его через файл `.npmrc`, который может прочитать сборка:


~~~ini
@dhx:registry=https://npm.dhtmlx.com
//npm.dhtmlx.com/:_authToken=${DHTMLX_NPM_TOKEN}
~~~

Задайте `DHTMLX_NPM_TOKEN` как секрет в провайдере CI (GitHub Actions, GitLab и т. д.), чтобы токен никогда не попал в коммит. Тот же шаблон работает для сборок Docker — передавайте токен во время сборки, а не встраивайте его в образ.

Если `npm install` завершается ошибкой 401 или 403 в CI при обращении к `npm.dhtmlx.com`, значит, секрет отсутствует или истек, либо файл `.npmrc` находится не там, где ожидает npm (безопаснее всего расположить его в корне проекта).


## Что читать дальше {#what-to-read-next}

- [Быстрый старт с Angular Scheduler](integrations/angular/quick-start.md)
- [Обзор Angular Scheduler](integrations/angular/overview.md)
- [Справочник по конфигурации](integrations/angular/configuration-props.md)
