---
title: "Переменные CSS темы"
sidebar_label: "Переменные CSS темы"
---

# Переменные CSS темы

На этой странице перечислены основные CSS-переменные темы Scheduler, которые могут пригодиться при настройке скинов.
Значения по умолчанию заданы в `scheduler/sources/css/src/themes/variables.less`; другие файлы тем переопределяют часть этого списка.
Примеры переопределения этих переменных в приложении или в собственном скине см. в [Настройка скинов](guides/custom-skins.md).

:::tip
Начните с базовых переменных типографики, цвета, контейнера, попапов, границ, радиусов, отступов и событий. Переменные, описанные как «по умолчанию равно» или «вычисляется из», наследуют значение другой CSS-переменной; переопределяйте их напрямую, только если эта часть Scheduler должна намеренно отличаться от остальной темы.
:::

## Идентификация темы {#theme-identity}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-theme` | Хранит имя активной темы Scheduler, по которому Scheduler определяет скины на основе CSS-переменных. |

## Типографика {#typography}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-font-family` | Задаёт основное семейство шрифтов для контейнера Scheduler и унаследованных элементов интерфейса. |
| `--dhx-scheduler-font-size` | Задаёт базовый размер шрифта, используемый текстом Scheduler и производными токенами типографики. |
| `--dhx-scheduler-heading-font-size` | Задаёт размер шрифта для заметных заголовков, таких как метка текущей даты и заголовки попапов; вычисляется из `--dhx-scheduler-font-size` по умолчанию. |
| `--dhx-scheduler-heading-font-weight` | Задаёт толщину шрифта для заголовков Scheduler и подписей разделов. |
| `--dhx-scheduler-important-font-size` | Задаёт размер шрифта для выделенного текста, например меток дат в панели инструментов и Quick Info; по умолчанию равно `--dhx-scheduler-font-size`. |
| `--dhx-scheduler-important-line-height` | Задаёт высоту строки для выделенных текстовых блоков. |
| `--dhx-scheduler-important-font-weight` | Задаёт толщину шрифта для выделенного текста и подписей навигации. |
| `--dhx-scheduler-regular-font-size` | Задаёт обычный размер текста для попапов, tooltip и общего содержимого; по умолчанию равно `--dhx-scheduler-font-size`. |
| `--dhx-scheduler-regular-font-weight` | Задаёт обычную толщину основного текста Scheduler. |
| `--dhx-scheduler-regular-line-height` | Задаёт обычную высоту строки основного текста. |
| `--dhx-scheduler-caption-font-size` | Задаёт размер компактного текста подписей, используемого шкалами, событиями месяца и заголовками событий; вычисляется из `--dhx-scheduler-font-size` по умолчанию. |
| `--dhx-scheduler-caption-font-weight` | Задаёт толщину компактного текста подписей, используемого шкалами и событиями месяца. |
| `--dhx-scheduler-caption-line-height` | Задаёт высоту строки компактного текста подписей. |

## Базовые цвета {#base-colors}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-base-colors-primary` | Задаёт основной акцентный цвет для активных элементов управления, подсветки в datepicker и стилизации действий по умолчанию. |
| `--dhx-scheduler-base-colors-primary-hover` | Задаёт цвет при наведении для основных элементов управления и состояний наведения в datepicker. |
| `--dhx-scheduler-base-colors-primary-active` | Задаёт активный или нажатый цвет основных элементов управления. |
| `--dhx-scheduler-base-colors-primary-lighter` | Задаёт светлую акцентную заливку, используемую в состояниях наведения кнопок с контуром и в тонких подсветках. |
| `--dhx-scheduler-base-colors-warning` | Задаёт цвет предупреждений, используемый в сообщениях-предупреждениях. |
| `--dhx-scheduler-base-colors-error` | Задаёт цвет опасности, используемый кнопками удаления, сообщениями об ошибках и связанными состояниями. |
| `--dhx-scheduler-base-colors-error-hover` | Задаёт цвет при наведении для опасных элементов управления. |
| `--dhx-scheduler-base-colors-error-active` | Задаёт активный или нажатый цвет опасных элементов управления. |
| `--dhx-scheduler-base-colors-error-lighter` | Задаёт светлую заливку опасности, используемую в состояниях наведения для кнопок с контуром опасности. |
| `--dhx-scheduler-base-colors-error-text` | Задаёт цвет текста для элементов управления с фоном цвета ошибки. |
| `--dhx-scheduler-base-colors-success` | Определяет семантический токен цвета успеха в палитре темы. |
| `--dhx-scheduler-base-colors-white` | Задаёт белый токен цвета, используемый элементами управления и выбранными ячейками datepicker. |
| `--dhx-scheduler-base-colors-select` | Задаёт цвет фона выбранных или выделенных элементов: текущих дат, выбранных строк и чередующихся строк сетки. |
| `--dhx-scheduler-base-colors-hover-color` | Определяет общий токен цвета фона при наведении в палитре темы. |
| `--dhx-scheduler-base-colors-border` | Задаёт базовый цвет границ для линий сетки, шкал и полей форм. |
| `--dhx-scheduler-base-colors-icons` | Задаёт цвет иконок по умолчанию. |
| `--dhx-scheduler-base-colors-icons-hover` | Задаёт цвет иконок для кнопок-иконок при наведении. |
| `--dhx-scheduler-base-colors-icons-active` | Задаёт цвет иконок для активных кнопок-иконок. |
| `--dhx-scheduler-base-colors-disabled` | Задаёт цвет фона отключённых элементов управления и заблокированных областей времени. |
| `--dhx-scheduler-base-colors-readonly` | Задаёт цвет текста для значений только для чтения в lightbox; по умолчанию равно `--dhx-scheduler-base-colors-icons`. |
| `--dhx-scheduler-base-colors-text-light` | Задаёт вторичный цвет текста, используемый навигацией, шкалами и индикаторами сортировки. |
| `--dhx-scheduler-base-colors-text-base` | Задаёт основной токен цвета текста, используемый контейнером Scheduler и производными элементами. |
| `--dhx-scheduler-base-colors-background` | Задаёт основной токен цвета фона, используемый контейнером Scheduler. |

## Поверхности контейнера и попапов {#container-and-popup-surfaces}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-container-background` | Задаёт фон контейнера Scheduler; по умолчанию равно `--dhx-scheduler-base-colors-background`. |
| `--dhx-scheduler-container-color` | Задаёт цвет текста контейнера Scheduler; по умолчанию равно `--dhx-scheduler-base-colors-text-base`. |
| `--dhx-scheduler-popup-background` | Задаёт фон попапов, tooltip, Quick Info, datepicker и поверхностей, производных от lightbox; по умолчанию равно `--dhx-scheduler-container-background`. |
| `--dhx-scheduler-popup-color` | Задаёт цвет текста попапов, tooltip, Quick Info, datepicker и поверхностей, производных от lightbox; по умолчанию равно `--dhx-scheduler-container-color`. |
| `--dhx-scheduler-popup-border` | Задаёт границу для поверхностей в стиле попапов. |
| `--dhx-scheduler-popup-border-radius` | Задаёт радиус скругления для поверхностей в стиле попапов; по умолчанию равно `--dhx-scheduler-border-radius`. |

## Макет, границы и тени {#layout-borders-and-shadows}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-base-module` | Задаёт базовую единицу размера, используемую для компактных размеров, таких как внутренние отступы событий и маркеры изменения размера. |
| `--dhx-scheduler-base-padding` | Задаёт базовую единицу отступов, используемую в элементах управления, шкалах, ячейках месяца и формах Scheduler. |
| `--dhx-scheduler-border-radius` | Задаёт общий радиус скругления для элементов управления, событий, вкладок и элементов в рамке; по умолчанию равно `--dhx-scheduler-base-module`. |
| `--dhx-scheduler-box-shadow-s` | Задаёт малую тень, используемую Quick Info, datepicker и меню выбранных событий. |
| `--dhx-scheduler-box-shadow-m` | Задаёт среднюю тень, используемую tooltip, мини-календарями, глобальными подсказками и информационными сообщениями. |
| `--dhx-scheduler-box-shadow-l` | Задаёт большую тень, используемую модальными окнами. |
| `--dhx-scheduler-toolbar-height` | Задаёт минимальную высоту строки навигации Scheduler. |
| `--dhx-scheduler-navline-font-color` | Задаёт цвет текста строки навигации; по умолчанию равно `--dhx-scheduler-base-colors-text-light`. |
| `--dhx-scheduler-default-border` | Задаёт границу по умолчанию для областей данных, ячеек шкал, ячеек месяца и строк списка; вычисляется из `--dhx-scheduler-base-colors-border` по умолчанию. |
| `--dhx-scheduler-header-border` | Задаёт границу, используемую областями заголовков и шкал; по умолчанию равно `--dhx-scheduler-default-border`. |
| `--dhx-scheduler-halfhour-border` | Задаёт стиль границы для внутренних временных слотов между строками полных часов; вычисляется из `--dhx-scheduler-base-colors-border` по умолчанию. |

## События {#events}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-event-text-primary` | Задаёт цвет текста по умолчанию для текста события, размещённого поверх фона события по умолчанию. |
| `--dhx-scheduler-event-blue` | Задаёт предопределённый синий градиент фона события. |
| `--dhx-scheduler-event-green` | Задаёт предопределённый зелёный градиент фона события. |
| `--dhx-scheduler-event-violet` | Задаёт предопределённый фиолетовый градиент фона события. |
| `--dhx-scheduler-event-yellow` | Задаёт предопределённый жёлтый градиент фона события. |
| `--dhx-scheduler-event-background` | Задаёт фон по умолчанию для отрисованных событий в представлениях day, week, timeline, agenda, year и map; по умолчанию равно `--dhx-scheduler-event-blue`. |
| `--dhx-scheduler-event-border` | Задаёт границу для отрисованных блоков и полос событий. |
| `--dhx-scheduler-event-color` | Задаёт цвет текста по умолчанию для отрисованных блоков и полос событий; по умолчанию равно `--dhx-scheduler-event-text-primary`. |
| `--dhx-scheduler-event-marker-color` | Задаёт цвет небольших маркеров событий в компактных ячейках календаря; по умолчанию равно `--dhx-scheduler-event-background`. |
| `--dhx-scheduler-event-title-font-size` | Задаёт размер шрифта для строки заголовка события; по умолчанию равно `--dhx-scheduler-caption-font-size`. |
| `--dhx-scheduler-event-title-line-height` | Задаёт высоту строки для строки заголовка события; по умолчанию равно `--dhx-scheduler-caption-line-height`. |
| `--dhx-scheduler-event-text-font-size` | Задаёт размер шрифта для текста тела события; по умолчанию равно `--dhx-scheduler-regular-font-size`. |
| `--dhx-scheduler-event-text-line-height` | Задаёт высоту строки для текста тела события; по умолчанию равно `--dhx-scheduler-regular-line-height`. |
| `--dhx-scheduler-event-text-font-weight` | Задаёт толщину шрифта для текста тела события; по умолчанию равно `--dhx-scheduler-regular-font-weight`. |
| `--dhx-scheduler-event-bar-font-size` | Задаёт компактный размер шрифта, используемый полосами событий и мелкими событиями; по умолчанию равно `--dhx-scheduler-caption-font-size`. |
| `--dhx-scheduler-event-bar-line-height` | Задаёт компактную высоту строки, используемую полосами событий и мелкими событиями; по умолчанию равно `--dhx-scheduler-caption-line-height`. |
| `--dhx-scheduler-event-menu-background` | Задаёт фон меню действий выбранного события; по умолчанию равно `--dhx-scheduler-popup-background`. |
| `--dhx-scheduler-event-menu-color` | Задаёт цвет текста и иконок меню действий выбранного события; по умолчанию равно `--dhx-scheduler-base-colors-primary`. |

:::note
Значения `color` и `textColor` для отдельного события переопределяют `--dhx-scheduler-event-background` и `--dhx-scheduler-event-color` через встроенные CSS-переменные.
:::

## Lightbox и элементы управления формы {#lightbox-and-form-controls}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-control-height` | Задаёт высоту кнопок, полей ввода и элементов выбора по умолчанию. |
| `--dhx-scheduler-checkbox-height` | Задаёт высоту элементов в стиле флажков в lightbox. |
| `--dhx-scheduler-lightbox_font-family` | Задаёт семейство шрифтов, используемое внутри lightbox; по умолчанию равно `--dhx-scheduler-font-family`. |
| `--dhx-scheduler-lightbox-font-size` | Задаёт размер шрифта по умолчанию, используемый внутри lightbox; по умолчанию равно `--dhx-scheduler-important-font-size`. |
| `--dhx-scheduler-lightbox-font-weight` | Задаёт толщину шрифта по умолчанию, используемую внутри lightbox; по умолчанию равно `--dhx-scheduler-important-font-weight`. |
| `--dhx-scheduler-lightbox-background` | Задаёт цвет фона lightbox; по умолчанию равно `--dhx-scheduler-popup-background`. |
| `--dhx-scheduler-lightbox-border` | Задаёт внешнюю границу lightbox; по умолчанию равно `--dhx-scheduler-popup-border`. |
| `--dhx-scheduler-lightbox-control-border` | Задаёт границу для полей ввода, списков выбора и текстовых областей lightbox; по умолчанию равно `--dhx-scheduler-default-border`. |
| `--dhx-scheduler-lightbox-color` | Задаёт цвет текста lightbox; по умолчанию равно `--dhx-scheduler-popup-color`. |
| `--dhx-scheduler-lightbox-title-background` | Задаёт фон строки заголовка lightbox; по умолчанию равно `--dhx-scheduler-base-colors-select`. |
| `--dhx-scheduler-lightbox-title-color` | Задаёт цвет текста строки заголовка lightbox; по умолчанию равно `--dhx-scheduler-lightbox-color`. |
| `--dhx-scheduler-lightbox-title-font-size` | Задаёт размер шрифта заголовка lightbox; по умолчанию равно `--dhx-scheduler-heading-font-size`. |
| `--dhx-scheduler-lightbox-max-width` | Задаёт максимальную ширину lightbox по умолчанию. |
| `--dhx-scheduler-lightbox-wide-max-width` | Задаёт максимальную ширину широкой компоновки lightbox. |
| `--dhx-scheduler-lightbox-width` | Задаёт активный токен ширины lightbox, используемый компоновками lightbox по умолчанию и широкой; по умолчанию равно `--dhx-scheduler-lightbox-max-width`. |

## Шкалы и календарные представления {#scales-and-calendar-views}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-scale-color` | Задаёт цвет текста подписей шкал для day, week, month и timeline; по умолчанию равно `--dhx-scheduler-container-color`. |
| `--dhx-scheduler-timescale-background` | Задаёт фон держателей шкал времени и ячеек месяца; по умолчанию равно `--dhx-scheduler-container-background`. |
| `--dhx-scheduler-timescale-today-background` | Задаёт фон текущего дня в шкалах времени, ячейках месяца и ячейках datepicker; по умолчанию равно `--dhx-scheduler-base-colors-select`. |
| `--dhx-scheduler-hours-font-size` | Задаёт размер шрифта подписей часов в представлениях day и week; по умолчанию равно `--dhx-scheduler-caption-font-size`. |
| `--dhx-scheduler-hours-font-weight` | Задаёт толщину шрифта подписей часов в представлениях day и week; по умолчанию равно `--dhx-scheduler-caption-font-weight`. |
| `--dhx-scheduler-inactive-month-color` | Задаёт цвет дат вне активного месяца; по умолчанию равно `--dhx-scheduler-base-colors-icons`. |
| `--dhx-scheduler-month-header-color` | Задаёт цвет текста заголовков ячеек месяца; по умолчанию равно `--dhx-scheduler-container-color`. |
| `--dhx-scheduler-month-day-header-padding` | Задаёт внутренний отступ заголовков дней в ячейках месяца; вычисляется из `--dhx-scheduler-base-padding` по умолчанию. |
| `--dhx-scheduler-month-event-marker-size` | Задаёт размер компактных маркеров событий в интерфейсе месяца, Quick Info и datepicker; вычисляется из `--dhx-scheduler-base-module` по умолчанию. |
| `--dhx-scheduler-list-line-height` | Задаёт высоту строки и высоту линии для строк устаревшего agenda и grid. |

## Timeline, сетка и agenda {#timeline-grid-and-agenda}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-agenda-date-column-width` | Задаёт ширину столбца даты в устаревшем представлении agenda. |
| `--dhx-scheduler-agenda-date-width` | Задаёт ширину столбца заголовка даты в новом представлении agenda. |
| `--dhx-scheduler-agenda-event-date-width` | Задаёт минимальную ширину столбца времени события в новом представлении agenda. |
| `--dhx-scheduler-grid-event-background` | Задаёт фон строк событий представления grid. |
| `--dhx-scheduler-grid-event-text` | Задаёт цвет текста строк событий представления grid. |
| `--dhx-scheduler-timeline-folder-background` | Задаёт фон строк папок и ячеек папок в представлениях timeline и tree timeline; по умолчанию равно `--dhx-scheduler-base-colors-disabled`. |
| `--dhx-scheduler-timeline-folder-color` | Задаёт цвет текста подписей папок timeline; по умолчанию равно `--dhx-scheduler-base-colors-primary`. |
| `--dhx-scheduler-treetimeline-level-padding` | Задаёт шаг отступа для каждого вложенного уровня в подписях tree timeline. |
| `--dhx-scheduler-week-agenda-scale-height` | Задаёт высоту заголовков дней в представлении week agenda. |
| `--dhx-scheduler-week-agenda-scale-font-size` | Задаёт размер шрифта заголовков дней в представлении week agenda; по умолчанию равно `--dhx-scheduler-important-font-size`. |
| `--dhx-scheduler-week-agenda-scale-font-weight` | Задаёт толщину шрифта заголовков дней в представлении week agenda; по умолчанию равно `--dhx-scheduler-heading-font-weight`. |

## Маркеры и заблокированное время {#markers-and-blocked-time}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-blocked-time-background` | Задаёт фон заблокированных или отмеченных промежутков времени; по умолчанию равно `--dhx-scheduler-base-colors-disabled`. |
| `--dhx-scheduler-today-marker-color` | Задаёт цвет линии маркера текущего времени; по умолчанию равно `--dhx-scheduler-base-colors-error`. |

## Модальные окна и сообщения {#modal-boxes-and-messages}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-info-background` | Задаёт фон информационных сообщений Scheduler; по умолчанию равно `--dhx-scheduler-popup-background`. |
| `--dhx-scheduler-info-color` | Задаёт цвет текста информационных сообщений Scheduler; по умолчанию равно `--dhx-scheduler-popup-color`. |
| `--dhx-scheduler-info-border` | Задаёт границу информационных сообщений Scheduler; по умолчанию равно `--dhx-scheduler-popup-border`. |
| `--dhx-scheduler-info-shadow` | Задаёт тень информационных сообщений Scheduler; по умолчанию равно `--dhx-scheduler-box-shadow-m`. |
| `--dhx-scheduler-modal-background` | Задаёт фон модальных окон Scheduler; по умолчанию равно `--dhx-scheduler-popup-background`. |
| `--dhx-scheduler-modal-border` | Задаёт границу модальных окон Scheduler; по умолчанию равно `--dhx-scheduler-popup-border`. |
| `--dhx-scheduler-modal-padding` | Задаёт внутренний отступ содержимого и элементов управления модальных окон Scheduler. |
| `--dhx-scheduler-modal-width` | Задаёт ширину модальных окон Scheduler. |
| `--dhx-scheduler-modal-border-radius` | Задаёт радиус скругления модальных окон Scheduler; по умолчанию равно `--dhx-scheduler-popup-border-radius`. |
| `--dhx-scheduler-undo-delete-background` | Задаёт фон информационного сообщения об отмене удаления; по умолчанию равно `--dhx-scheduler-base-colors-text-base`. |
| `--dhx-scheduler-undo-delete-color` | Задаёт цвет текста информационного сообщения об отмене удаления; по умолчанию равно `--dhx-scheduler-event-color`. |

## Геометрический мост Scheduler {#scheduler-geometry-bridge}

| Переменная | Описание |
| --- | --- |
| `--dhx-scheduler-xy-scale_width` | Задаёт значение `scheduler.xy.scale_width`, вычисляемое через CSS. |
| `--dhx-scheduler-xy-bar_height` | Задаёт значение `scheduler.xy.bar_height`, вычисляемое через CSS. |
| `--dhx-scheduler-xy-month_head_height` | Задаёт значение `scheduler.xy.month_head_height`, вычисляемое через CSS. |
| `--dhx-scheduler-xy-scale_height` | Задаёт значение `scheduler.xy.scale_height`, вычисляемое через CSS. |
| `--dhx-scheduler-xy-scroll_width` | Задаёт значение `scheduler.xy.scroll_width`, вычисляемое через CSS. |
| `--dhx-scheduler-config-form_wide` | Позволяет теме включить настройку широкой формы lightbox через CSS. |

:::note
Scheduler читает переменные геометрического моста из вычисленных стилей и применяет числовые значения к соответствующим настройкам `scheduler.xy`.
:::
