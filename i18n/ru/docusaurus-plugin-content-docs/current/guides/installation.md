---
title: "Способы установки Scheduler"
sidebar_label: "Способы установки Scheduler"
---

# Способы установки Scheduler

Вы можете использовать менеджер пакетов [npm](https://www.npmjs.com/) для установки пакета dhtmlxScheduler в ваш проект.

Также можно подключить необходимые JS и CSS файлы с CDN.

:::tip Используете фреймворк?
Если вы разрабатываете приложение на React, Angular или Vue, используйте специальный пакет-обёртку и его руководство по установке вместо основной библиотеки:

- [Установка React Scheduler](integrations/react/installation.md)
- [Установка Angular Scheduler](integrations/angular/installation.md)
- [Установка Vue Scheduler](integrations/vue/installation.md)

Остальная часть этого руководства описывает основную JavaScript-библиотеку.
:::

## npm - Оценочная и PRO версии {#npm---evaluation-and-pro-versions}

Оценочная и Professional сборки публикуются в приватном npm-реестре DHTMLX под областью `@dhx`. Сначала укажите реестр для области `@dhx`:

~~~bash
npm config set @dhx:registry=https://npm.dhtmlx.com
~~~

**Оценочная Professional версия**

Оценочная сборка полностью функциональна, но отображает водяной знак, указывающий на то, что она работает в режиме оценки. Установите её с помощью npm:

~~~bash
npm install @dhx/trial-scheduler
~~~

Вы также можете [начать официальную оценку](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml) на сайте. Официальная пробная версия предоставляет бесплатную техническую поддержку на 30-дневный период оценки и включает загружаемые офлайн-примеры.

**Professional версия**

Сборка Professional предназначена для промышленной эксплуатации и требует действующей коммерческой лицензии. После получения лицензии сгенерируйте свои учётные данные npm в [Client's Area](https://dhtmlx.com/clients/) и войдите в реестр:

~~~bash
npm login --registry=https://npm.dhtmlx.com --scope=@dhx
~~~

Затем установите пакет:

~~~bash
npm install @dhx/scheduler
~~~

После окончания подписки вы по-прежнему можете установить те версии пакета, к которым имели доступ во время её действия. Чтобы получать новые версии, продлите подписку. См. [Использование пакетов после окончания подписки](guides/using-packages-after-subscription-expires.md).

## Переход с пробной версии на коммерческую

Большинство проектов начинают с оценочного пакета и переходят на коммерческий после получения лицензии. Оба пакета имеют одинаковый API, поэтому переход в основном механический:

1. [Настройте приватный реестр и выполните вход](#npm---evaluation-and-pro-versions) с вашими коммерческими учётными данными.
2. В `package.json` замените зависимость `@dhx/trial-scheduler` на `@dhx/scheduler` (укажите нужную версию).
3. Замените все упоминания `@dhx/trial-scheduler` в коде на `@dhx/scheduler`, включая импорт стилей, если CSS у вас подключается отдельно.
4. Выполните `npm install` и пересоберите проект.

Проверьте проект на наличие оставшихся упоминаний `@dhx/trial-scheduler`: импорт CSS легче всего упустить. Чтобы убедиться, что файлы пробной версии не остались, см. [Удаление пробной версии](#uninstall-trial-version). Когда водяной знак исчезнет и интерфейс будет работать так же, переход завершён.

## npm - стандартная бесплатная версия {#npmstandardfreeversion}

Стандартную версию Scheduler можно установить с [npmjs.com](https://www.npmjs.com/package/dhtmlx-scheduler) с помощью следующей команды:

~~~html
npm install dhtmlx-scheduler
~~~

:::note
На [npmjs.com](https://www.npmjs.com/package/dhtmlx-scheduler) доступна только стандартная версия Scheduler
:::

## CDN {#cdn}

Подключение JS и CSS файлов с CDN предполагает прямую ссылку на файлы **dhtmlxscheduler.js** и **dhtmlxscheduler.css**:

~~~html
<link rel="stylesheet" href="https://cdn.dhtmlx.com/scheduler/edge/dhtmlxscheduler.css" 
    type="text/css"> 
<script src="https://cdn.dhtmlx.com/scheduler/edge/dhtmlxscheduler.js" 
    type="text/javascript"></script>  
~~~

Полный список CDN-ссылок для различных версий dhtmlxScheduler приведён в [отдельной статье](guides/cdn-links-list.md).

## Загрузка пакета

### Стандартная редакция

[Скачайте пакет бесплатной стандартной редакции dhtmlxScheduler](https://dhtmlx.com/docs/products/dhtmlxScheduler/download.shtml).

### PRO версия

Если у вас есть PRO версия компонента, перейдите в [Client's Area](https://dhtmlx.com/clients/) и скачайте PRO пакет оттуда.

Независимо от версии распакуйте скачанный пакет в папку вашего проекта. Затем подключите файлы **dhtmlxscheduler.js** и **dhtmlxscheduler.css** на страницу. Убедитесь, что вы задали правильные относительные пути к этим файлам:

~~~html
<script type="text/javascript" src="codebase/dhtmlxscheduler.js"></script>
<link rel="stylesheet" href="codebase/dhtmlxscheduler.css">
~~~

## Добавление PRO Edition в проект {#adding-pro-edition-into-project}

### **Установка Pro версии**

:::note
Перед установкой Pro версии Scheduler вам следует [удалить пакет пробной версии](#uninstall-trial-version) (если вы его устанавливали)
:::

Все публичные источники (CDN и npm) содержат стандартную редакцию компонента, распространяемую по лицензии GPL. Сборки Professional и Evaluation устанавливаются из [приватного npm-реестра](#npm---evaluation-and-pro-versions), описанного выше. Если это невозможно, есть два других способа добавить Pro версию:
 
- добавить Pro версию вручную в ваш проект
- установить Pro версию через npm из локальной директории

### Установка пакета из локальной папки {#installing-the-package-from-a-local-folder}

При использовании **npm** пакет Pro может быть установлен из локальной папки с помощью команд [`npm install ./local_path`](https://docs.npmjs.com/cli/install/) или [`npm link`](https://docs.npmjs.com/cli/link/).
Вот пошаговая инструкция для обоих методов:

#### npm install

1. Скопируйте пакет Scheduler в локальную директорию
2. Перейдите в директорию вашего проекта
3. Выполните команду `npm install ../scheduler-local-package-path`

#### npm link

1. Скопируйте пакет Scheduler в локальную директорию
2. Выполните команду `npm link` внутри папки с пакетом
3. Перейдите в директорию вашего проекта
4. Выполните команду `npm link dhtmlx-scheduler`

Для подробного сравнения стандартной и PRO версий dhtmlxScheduler обратитесь к соответствующей статье [Standard vs PRO Library Versions](guides/editions-comparison.md).

### **Удаление пробной версии** {#uninstall-trial-version}

Правильный способ установить Pro версию — сначала удалить пакет пробной версии:

~~~js
npm uninstall @dhx/trial-scheduler
~~~

Затем тщательно проверьте, что в ваших приложениях нет файла *dhtmlxscheduler.js*.

**Для Linux и MacOS** можно использовать следующие команды в терминале:

~~~js
grep -rin "dhtmlxScheduler v"
grep -rin evaluation
~~~

**Для Windows** можно использовать следующие команды в командной строке:

~~~js
findstr /mis "dhtmlxScheduler v" path_to_your_app\*
findstr /mis "evaluation" path_to_your_app\*
~~~

После этого вы можете установить Pro версию Scheduler, как описано выше.
