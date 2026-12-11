---
title: "主题 CSS 变量"
sidebar_label: "主题 CSS 变量"
---

# 主题 CSS 变量

本页列出了 Scheduler 的主要主题 CSS 变量，在自定义皮肤时可能会用到。
默认值定义在 `scheduler/sources/css/src/themes/variables.less` 中；其他主题文件会覆盖此列表中的部分变量。
有关在应用或自定义皮肤中覆盖这些变量的示例，请参阅 [皮肤自定义](guides/custom-skins.md)。

:::tip
请先从基础排版、颜色、容器、弹出层、边框、圆角、间距和事件变量开始。标注为“默认为”或“派生自”的变量默认继承其他 CSS 变量；只有当 Scheduler 的某一部分需要有意与主题其余部分不同时，才直接覆盖它们。
:::

## 主题标识 {#theme-identity}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-theme` | 存储 Scheduler 当前主题的名称，Scheduler 借助它来识别基于 CSS 变量的皮肤。 |

## 排版 {#typography}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-font-family` | 设置 Scheduler 容器及继承 UI 元素的主字体系列。 |
| `--dhx-scheduler-font-size` | 设置 Scheduler 文本及派生排版标记所使用的基础字体大小。 |
| `--dhx-scheduler-heading-font-size` | 设置突出标题（如当前日期标签和弹出层标题）的字体大小；默认派生自 `--dhx-scheduler-font-size`。 |
| `--dhx-scheduler-heading-font-weight` | 设置 Scheduler 标题和分区标签的字体粗细。 |
| `--dhx-scheduler-important-font-size` | 设置强调文本（如工具栏和 Quick Info 日期标签）的字体大小；默认为 `--dhx-scheduler-font-size`。 |
| `--dhx-scheduler-important-line-height` | 设置强调文本块的行高。 |
| `--dhx-scheduler-important-font-weight` | 设置强调文本和导航标签的字体粗细。 |
| `--dhx-scheduler-regular-font-size` | 设置弹出层、工具提示和一般内容的常规正文字体大小；默认为 `--dhx-scheduler-font-size`。 |
| `--dhx-scheduler-regular-font-weight` | 设置 Scheduler 内容的常规正文字体粗细。 |
| `--dhx-scheduler-regular-line-height` | 设置常规正文文本的行高。 |
| `--dhx-scheduler-caption-font-size` | 设置刻度、月视图事件和事件标题所使用的紧凑说明文字字体大小；默认派生自 `--dhx-scheduler-font-size`。 |
| `--dhx-scheduler-caption-font-weight` | 设置刻度和月视图事件所使用的紧凑说明文字字体粗细。 |
| `--dhx-scheduler-caption-line-height` | 设置紧凑说明文字的行高。 |

## 基础颜色 {#base-colors}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-base-colors-primary` | 设置活动控件、日期选择器高亮和默认操作样式的主强调色。 |
| `--dhx-scheduler-base-colors-primary-hover` | 设置主要控件和日期选择器悬停状态的悬停颜色。 |
| `--dhx-scheduler-base-colors-primary-active` | 设置主要控件的激活或按下颜色。 |
| `--dhx-scheduler-base-colors-primary-lighter` | 设置轮廓按钮悬停状态和细微高亮所使用的浅强调色填充。 |
| `--dhx-scheduler-base-colors-warning` | 设置警告消息所使用的警告颜色。 |
| `--dhx-scheduler-base-colors-error` | 设置删除按钮、错误消息及相关状态所使用的危险色。 |
| `--dhx-scheduler-base-colors-error-hover` | 设置危险控件的悬停颜色。 |
| `--dhx-scheduler-base-colors-error-active` | 设置危险控件的激活或按下颜色。 |
| `--dhx-scheduler-base-colors-error-lighter` | 设置危险轮廓悬停状态所使用的浅危险色填充。 |
| `--dhx-scheduler-base-colors-error-text` | 设置带有错误色背景的控件的文本颜色。 |
| `--dhx-scheduler-base-colors-success` | 定义主题调色板中的语义成功色令牌。 |
| `--dhx-scheduler-base-colors-white` | 设置控件和选中日期选择器单元格所使用的白色令牌。 |
| `--dhx-scheduler-base-colors-select` | 设置当前日期、选中行和交替网格行的选中或高亮背景色。 |
| `--dhx-scheduler-base-colors-hover-color` | 定义主题调色板中共享的悬停背景令牌。 |
| `--dhx-scheduler-base-colors-border` | 设置网格线、刻度和表单控件的基础边框颜色。 |
| `--dhx-scheduler-base-colors-icons` | 设置默认图标颜色。 |
| `--dhx-scheduler-base-colors-icons-hover` | 设置悬停图标按钮的图标颜色。 |
| `--dhx-scheduler-base-colors-icons-active` | 设置激活图标按钮的图标颜色。 |
| `--dhx-scheduler-base-colors-disabled` | 设置控件和被阻止时间区域的禁用背景色。 |
| `--dhx-scheduler-base-colors-readonly` | 设置灯箱中只读值的文本颜色；默认为 `--dhx-scheduler-base-colors-icons`。 |
| `--dhx-scheduler-base-colors-text-light` | 设置导航、刻度和排序指示器所使用的次要文本颜色。 |
| `--dhx-scheduler-base-colors-text-base` | 设置 Scheduler 容器及派生元素所使用的主文本颜色令牌。 |
| `--dhx-scheduler-base-colors-background` | 设置 Scheduler 容器所使用的主背景色令牌。 |

## 容器与弹出层表面 {#container-and-popup-surfaces}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-container-background` | 设置 Scheduler 容器的背景；默认为 `--dhx-scheduler-base-colors-background`。 |
| `--dhx-scheduler-container-color` | 设置 Scheduler 容器的文本颜色；默认为 `--dhx-scheduler-base-colors-text-base`。 |
| `--dhx-scheduler-popup-background` | 设置弹出层、工具提示、Quick Info、日期选择器及灯箱派生表面的背景；默认为 `--dhx-scheduler-container-background`。 |
| `--dhx-scheduler-popup-color` | 设置弹出层、工具提示、Quick Info、日期选择器及灯箱派生表面的文本颜色；默认为 `--dhx-scheduler-container-color`。 |
| `--dhx-scheduler-popup-border` | 设置弹出式表面的边框。 |
| `--dhx-scheduler-popup-border-radius` | 设置弹出式表面的边框圆角；默认为 `--dhx-scheduler-border-radius`。 |

## 布局、边框与阴影 {#layout-borders-and-shadows}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-base-module` | 设置紧凑尺寸（如事件内边距和调整大小手柄）所使用的基础尺寸单位。 |
| `--dhx-scheduler-base-padding` | 设置 Scheduler 控件、刻度、月视图单元格和表单所使用的基础间距单位。 |
| `--dhx-scheduler-border-radius` | 设置 Scheduler 控件、事件、标签页及带框 UI 元素的通用边框圆角；默认为 `--dhx-scheduler-base-module`。 |
| `--dhx-scheduler-box-shadow-s` | 设置 Quick Info、日期选择器和选中事件菜单所使用的小阴影。 |
| `--dhx-scheduler-box-shadow-m` | 设置工具提示、迷你日历、全局提示和信息消息所使用的中等阴影。 |
| `--dhx-scheduler-box-shadow-l` | 设置模态框所使用的大阴影。 |
| `--dhx-scheduler-toolbar-height` | 设置 Scheduler 导航栏的最小高度。 |
| `--dhx-scheduler-navline-font-color` | 设置导航栏的文本颜色；默认为 `--dhx-scheduler-base-colors-text-light`。 |
| `--dhx-scheduler-default-border` | 设置数据区域、刻度单元格、月视图单元格和列表行所使用的默认边框；默认派生自 `--dhx-scheduler-base-colors-border`。 |
| `--dhx-scheduler-header-border` | 设置标题和刻度区域所使用的边框；默认为 `--dhx-scheduler-default-border`。 |
| `--dhx-scheduler-halfhour-border` | 设置整点行之间内部时间槽的边框样式；默认派生自 `--dhx-scheduler-base-colors-border`。 |

## 事件 {#events}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-event-text-primary` | 设置显示在默认事件背景上的事件文本的默认文本颜色令牌。 |
| `--dhx-scheduler-event-blue` | 设置预定义的蓝色事件背景渐变。 |
| `--dhx-scheduler-event-green` | 设置预定义的绿色事件背景渐变。 |
| `--dhx-scheduler-event-violet` | 设置预定义的紫色事件背景渐变。 |
| `--dhx-scheduler-event-yellow` | 设置预定义的黄色事件背景渐变。 |
| `--dhx-scheduler-event-background` | 设置日、周、时间线、议程、年和地图视图中渲染事件的默认背景；默认为 `--dhx-scheduler-event-blue`。 |
| `--dhx-scheduler-event-border` | 设置渲染事件框和条的边框。 |
| `--dhx-scheduler-event-color` | 设置渲染事件框和条的默认文本颜色；默认为 `--dhx-scheduler-event-text-primary`。 |
| `--dhx-scheduler-event-marker-color` | 设置紧凑日历单元格中小事件标记的颜色；默认为 `--dhx-scheduler-event-background`。 |
| `--dhx-scheduler-event-title-font-size` | 设置事件标题/头部行的字体大小；默认为 `--dhx-scheduler-caption-font-size`。 |
| `--dhx-scheduler-event-title-line-height` | 设置事件标题/头部行的行高；默认为 `--dhx-scheduler-caption-line-height`。 |
| `--dhx-scheduler-event-text-font-size` | 设置事件正文文本的字体大小；默认为 `--dhx-scheduler-regular-font-size`。 |
| `--dhx-scheduler-event-text-line-height` | 设置事件正文文本的行高；默认为 `--dhx-scheduler-regular-line-height`。 |
| `--dhx-scheduler-event-text-font-weight` | 设置事件正文文本的字体粗细；默认为 `--dhx-scheduler-regular-font-weight`。 |
| `--dhx-scheduler-event-bar-font-size` | 设置事件条和小事件所使用的紧凑字体大小；默认为 `--dhx-scheduler-caption-font-size`。 |
| `--dhx-scheduler-event-bar-line-height` | 设置事件条和小事件所使用的紧凑行高；默认为 `--dhx-scheduler-caption-line-height`。 |
| `--dhx-scheduler-event-menu-background` | 设置选中事件操作菜单的背景；默认为 `--dhx-scheduler-popup-background`。 |
| `--dhx-scheduler-event-menu-color` | 设置选中事件操作菜单的文本和图标颜色；默认为 `--dhx-scheduler-base-colors-primary`。 |

:::note
每个事件的 `color` 和 `textColor` 值通过内联 CSS 变量覆盖 `--dhx-scheduler-event-background` 和 `--dhx-scheduler-event-color`。
:::

## 灯箱与表单控件 {#lightbox-and-form-controls}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-control-height` | 设置按钮、输入框和下拉选择控件的默认高度。 |
| `--dhx-scheduler-checkbox-height` | 设置灯箱中复选框样式输入框的高度。 |
| `--dhx-scheduler-lightbox_font-family` | 设置灯箱内部使用的字体系列；默认为 `--dhx-scheduler-font-family`。 |
| `--dhx-scheduler-lightbox-font-size` | 设置灯箱内部使用的默认字体大小；默认为 `--dhx-scheduler-important-font-size`。 |
| `--dhx-scheduler-lightbox-font-weight` | 设置灯箱内部使用的默认字体粗细；默认为 `--dhx-scheduler-important-font-weight`。 |
| `--dhx-scheduler-lightbox-background` | 设置灯箱背景颜色；默认为 `--dhx-scheduler-popup-background`。 |
| `--dhx-scheduler-lightbox-border` | 设置灯箱的外边框；默认为 `--dhx-scheduler-popup-border`。 |
| `--dhx-scheduler-lightbox-control-border` | 设置灯箱输入框、下拉框和文本域的边框；默认为 `--dhx-scheduler-default-border`。 |
| `--dhx-scheduler-lightbox-color` | 设置灯箱文本颜色；默认为 `--dhx-scheduler-popup-color`。 |
| `--dhx-scheduler-lightbox-title-background` | 设置灯箱标题栏背景；默认为 `--dhx-scheduler-base-colors-select`。 |
| `--dhx-scheduler-lightbox-title-color` | 设置灯箱标题栏文本颜色；默认为 `--dhx-scheduler-lightbox-color`。 |
| `--dhx-scheduler-lightbox-title-font-size` | 设置灯箱标题字体大小；默认为 `--dhx-scheduler-heading-font-size`。 |
| `--dhx-scheduler-lightbox-max-width` | 设置灯箱的默认最大宽度。 |
| `--dhx-scheduler-lightbox-wide-max-width` | 设置宽版灯箱布局的最大宽度。 |
| `--dhx-scheduler-lightbox-width` | 设置默认和宽版灯箱布局所使用的当前灯箱宽度令牌；默认为 `--dhx-scheduler-lightbox-max-width`。 |

## 刻度与日历视图 {#scales-and-calendar-views}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-scale-color` | 设置日、周、月和时间线刻度标签的文本颜色；默认为 `--dhx-scheduler-container-color`。 |
| `--dhx-scheduler-timescale-background` | 设置时间刻度容器和月视图单元格的背景；默认为 `--dhx-scheduler-container-background`。 |
| `--dhx-scheduler-timescale-today-background` | 设置时间刻度、月视图单元格和日期选择器单元格中当前日所使用的背景；默认为 `--dhx-scheduler-base-colors-select`。 |
| `--dhx-scheduler-hours-font-size` | 设置日视图和周视图中小时标签的字体大小；默认为 `--dhx-scheduler-caption-font-size`。 |
| `--dhx-scheduler-hours-font-weight` | 设置日视图和周视图中小时标签的字体粗细；默认为 `--dhx-scheduler-caption-font-weight`。 |
| `--dhx-scheduler-inactive-month-color` | 设置当前月份以外日期的颜色；默认为 `--dhx-scheduler-base-colors-icons`。 |
| `--dhx-scheduler-month-header-color` | 设置月视图单元格标题的文本颜色；默认为 `--dhx-scheduler-container-color`。 |
| `--dhx-scheduler-month-day-header-padding` | 设置月视图单元格日期标题的内边距；默认派生自 `--dhx-scheduler-base-padding`。 |
| `--dhx-scheduler-month-event-marker-size` | 设置月视图、Quick Info 和日期选择器界面中紧凑事件标记的尺寸；默认派生自 `--dhx-scheduler-base-module`。 |
| `--dhx-scheduler-list-line-height` | 设置旧版议程视图和网格行的行高与行间距。 |

## 时间线、网格与议程 {#timeline-grid-and-agenda}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-agenda-date-column-width` | 设置旧版议程视图中日期列的宽度。 |
| `--dhx-scheduler-agenda-date-width` | 设置新版议程视图中日期标题列的宽度。 |
| `--dhx-scheduler-agenda-event-date-width` | 设置新版议程视图中事件时间列的最小宽度。 |
| `--dhx-scheduler-grid-event-background` | 设置网格视图事件行的背景。 |
| `--dhx-scheduler-grid-event-text` | 设置网格视图事件行的文本颜色。 |
| `--dhx-scheduler-timeline-folder-background` | 设置时间线和树形时间线视图中文件夹行及文件夹单元格的背景；默认为 `--dhx-scheduler-base-colors-disabled`。 |
| `--dhx-scheduler-timeline-folder-color` | 设置时间线文件夹标签的文本颜色；默认为 `--dhx-scheduler-base-colors-primary`。 |
| `--dhx-scheduler-treetimeline-level-padding` | 设置树形时间线标签中每个嵌套层级的缩进步长。 |
| `--dhx-scheduler-week-agenda-scale-height` | 设置周议程视图中日期标题的高度。 |
| `--dhx-scheduler-week-agenda-scale-font-size` | 设置周议程视图中日期标题的字体大小；默认为 `--dhx-scheduler-important-font-size`。 |
| `--dhx-scheduler-week-agenda-scale-font-weight` | 设置周议程视图中日期标题的字体粗细；默认为 `--dhx-scheduler-heading-font-weight`。 |

## 标记与阻止时间 {#markers-and-blocked-time}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-blocked-time-background` | 设置被阻止或标记的时间段的背景；默认为 `--dhx-scheduler-base-colors-disabled`。 |
| `--dhx-scheduler-today-marker-color` | 设置当前时间标记线的颜色；默认为 `--dhx-scheduler-base-colors-error`。 |

## 模态框与消息 {#modal-boxes-and-messages}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-info-background` | 设置 Scheduler 信息消息的背景；默认为 `--dhx-scheduler-popup-background`。 |
| `--dhx-scheduler-info-color` | 设置 Scheduler 信息消息的文本颜色；默认为 `--dhx-scheduler-popup-color`。 |
| `--dhx-scheduler-info-border` | 设置 Scheduler 信息消息的边框；默认为 `--dhx-scheduler-popup-border`。 |
| `--dhx-scheduler-info-shadow` | 设置 Scheduler 信息消息的阴影；默认为 `--dhx-scheduler-box-shadow-m`。 |
| `--dhx-scheduler-modal-background` | 设置 Scheduler 模态框的背景；默认为 `--dhx-scheduler-popup-background`。 |
| `--dhx-scheduler-modal-border` | 设置 Scheduler 模态框的边框；默认为 `--dhx-scheduler-popup-border`。 |
| `--dhx-scheduler-modal-padding` | 设置 Scheduler 模态框内容和控件的内边距。 |
| `--dhx-scheduler-modal-width` | 设置 Scheduler 模态框的宽度。 |
| `--dhx-scheduler-modal-border-radius` | 设置 Scheduler 模态框的边框圆角；默认为 `--dhx-scheduler-popup-border-radius`。 |
| `--dhx-scheduler-undo-delete-background` | 设置撤销删除信息消息的背景；默认为 `--dhx-scheduler-base-colors-text-base`。 |
| `--dhx-scheduler-undo-delete-color` | 设置撤销删除信息消息的文本颜色；默认为 `--dhx-scheduler-event-color`。 |

## Scheduler 几何桥接 {#scheduler-geometry-bridge}

| 变量 | 描述 |
| --- | --- |
| `--dhx-scheduler-xy-scale_width` | 设置 `scheduler.xy.scale_width` 的 CSS 驱动值。 |
| `--dhx-scheduler-xy-bar_height` | 设置 `scheduler.xy.bar_height` 的 CSS 驱动值。 |
| `--dhx-scheduler-xy-month_head_height` | 设置 `scheduler.xy.month_head_height` 的 CSS 驱动值。 |
| `--dhx-scheduler-xy-scale_height` | 设置 `scheduler.xy.scale_height` 的 CSS 驱动值。 |
| `--dhx-scheduler-xy-scroll_width` | 设置 `scheduler.xy.scroll_width` 的 CSS 驱动值。 |
| `--dhx-scheduler-config-form_wide` | 允许主题通过 CSS 启用宽版灯箱表单设置。 |

:::note
Scheduler 从计算样式中读取几何桥接变量，并将数值应用到对应的 `scheduler.xy` 设置中。
:::
