---
title: "Theme-CSS-Variablen"
sidebar_label: "Theme-CSS-Variablen"
---

# Theme-CSS-Variablen

Diese Seite listet die wichtigsten CSS-Variablen für das Scheduler-Theme auf, die beim Anpassen von Skins nützlich sein können.
Die Standardwerte sind in `scheduler/sources/css/src/themes/variables.less` definiert. Andere Theme-Dateien überschreiben einen Teil dieser Liste.
Beispiele für das Überschreiben dieser Variablen in einer Anwendung oder einem eigenen Skin finden Sie unter [Anpassen von Skins](guides/custom-skins.md).

:::tip
Beginnen Sie mit den grundlegenden Variablen für Typografie, Farben, Container, Popups, Rahmen, Radius, Abstände und Ereignisse. Variablen, die als „Standardwert“ oder „Abgeleitet von“ beschrieben sind, erben standardmäßig von einer anderen CSS-Variablen. Überschreiben Sie sie direkt nur dann, wenn dieser Teil des Schedulers bewusst vom Rest des Themes abweichen soll.
:::

## Theme-Identität {#theme-identity}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-theme` | Legt den Namen des aktiven Scheduler-Themes fest, anhand dessen der Scheduler CSS-Variablen-basierte Skins erkennt. |

## Typografie {#typography}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-font-family` | Legt die Hauptschriftfamilie für den Scheduler-Container und die geerbten UI-Elemente fest. |
| `--dhx-scheduler-font-size` | Legt die Basisschriftgröße fest, die für den Scheduler-Text und die abgeleiteten Typografie-Token verwendet wird. |
| `--dhx-scheduler-heading-font-size` | Legt die Schriftgröße für hervorgehobene Überschriften fest, etwa das aktuelle Datumslabel und Popup-Titel. Abgeleitet standardmäßig von `--dhx-scheduler-font-size`. |
| `--dhx-scheduler-heading-font-weight` | Legt die Schriftstärke für Scheduler-Überschriften und Abschnittsbeschriftungen fest. |
| `--dhx-scheduler-important-font-size` | Legt die Schriftgröße für hervorgehobenen Text fest, etwa Datumsbeschriftungen in der Symbolleiste und in Quick Info. Standardwert: `--dhx-scheduler-font-size`. |
| `--dhx-scheduler-important-line-height` | Legt die Zeilenhöhe für hervorgehobene Textblöcke fest. |
| `--dhx-scheduler-important-font-weight` | Legt die Schriftstärke für hervorgehobenen Text und Navigationsbeschriftungen fest. |
| `--dhx-scheduler-regular-font-size` | Legt die reguläre Textgröße für Popups, Tooltips und allgemeine Inhalte fest. Standardwert: `--dhx-scheduler-font-size`. |
| `--dhx-scheduler-regular-font-weight` | Legt die reguläre Textstärke für Scheduler-Inhalte fest. |
| `--dhx-scheduler-regular-line-height` | Legt die reguläre Zeilenhöhe des Textes fest. |
| `--dhx-scheduler-caption-font-size` | Legt die Größe des kompakten Beschriftungstexts fest, der in Skalen, Monatsereignissen und Ereignistiteln verwendet wird. Abgeleitet standardmäßig von `--dhx-scheduler-font-size`. |
| `--dhx-scheduler-caption-font-weight` | Legt die Schriftstärke des kompakten Beschriftungstexts fest, der in Skalen und Monatsereignissen verwendet wird. |
| `--dhx-scheduler-caption-line-height` | Legt die Zeilenhöhe des kompakten Beschriftungstexts fest. |

## Grundfarben {#base-colors}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-base-colors-primary` | Legt die Hauptakzentfarbe für aktive Steuerelemente, Hervorhebungen im Datepicker und die Standardgestaltung von Aktionen fest. |
| `--dhx-scheduler-base-colors-primary-hover` | Legt die Hover-Farbe für primäre Steuerelemente und Hover-Zustände im Datepicker fest. |
| `--dhx-scheduler-base-colors-primary-active` | Legt die Farbe für den aktiven oder gedrückten Zustand primärer Steuerelemente fest. |
| `--dhx-scheduler-base-colors-primary-lighter` | Legt die helle Akzentfläche fest, die für Hover-Zustände von Umrissschaltflächen und dezente Hervorhebungen verwendet wird. |
| `--dhx-scheduler-base-colors-warning` | Legt die Warnfarbe für Warnmeldungen fest. |
| `--dhx-scheduler-base-colors-error` | Legt die Gefahrenfarbe fest, die für Löschschaltflächen, Fehlermeldungen und verwandte Zustände verwendet wird. |
| `--dhx-scheduler-base-colors-error-hover` | Legt die Hover-Farbe für Gefahren-Steuerelemente fest. |
| `--dhx-scheduler-base-colors-error-active` | Legt die Farbe für den aktiven oder gedrückten Zustand von Gefahren-Steuerelementen fest. |
| `--dhx-scheduler-base-colors-error-lighter` | Legt die helle Gefahrenfläche fest, die für Hover-Zustände bei Gefahren-Umrissen verwendet wird. |
| `--dhx-scheduler-base-colors-error-text` | Legt die Textfarbe für Steuerelemente mit fehlerfarbigem Hintergrund fest. |
| `--dhx-scheduler-base-colors-success` | Definiert das semantische Erfolgsfarb-Token in der Theme-Palette. |
| `--dhx-scheduler-base-colors-white` | Legt das Weiß-Token fest, das von Steuerelementen und ausgewählten Datepicker-Zellen verwendet wird. |
| `--dhx-scheduler-base-colors-select` | Legt die Hintergrundfarbe für ausgewählte oder hervorgehobene Elemente fest, etwa aktuelle Datumswerte, ausgewählte Zeilen und abwechselnde Gitterzeilen. |
| `--dhx-scheduler-base-colors-hover-color` | Definiert ein gemeinsames Hover-Hintergrund-Token in der Theme-Palette. |
| `--dhx-scheduler-base-colors-border` | Legt die Grundrahmenfarbe für Gitterlinien, Skalen und Formularsteuerelemente fest. |
| `--dhx-scheduler-base-colors-icons` | Legt die Standard-Symbolfarbe fest. |
| `--dhx-scheduler-base-colors-icons-hover` | Legt die Symbolfarbe für Symbolschaltflächen im Hover-Zustand fest. |
| `--dhx-scheduler-base-colors-icons-active` | Legt die Symbolfarbe für aktive Symbolschaltflächen fest. |
| `--dhx-scheduler-base-colors-disabled` | Legt die Hintergrundfarbe im deaktivierten Zustand für Steuerelemente und gesperrte Zeitbereiche fest. |
| `--dhx-scheduler-base-colors-readonly` | Legt die Textfarbe für schreibgeschützte Werte in der Lightbox fest. Standardwert: `--dhx-scheduler-base-colors-icons`. |
| `--dhx-scheduler-base-colors-text-light` | Legt die sekundäre Textfarbe fest, die für Navigation, Skalen und Sortierindikatoren verwendet wird. |
| `--dhx-scheduler-base-colors-text-base` | Legt das Haupttextfarb-Token fest, das vom Scheduler-Container und abgeleiteten Elementen verwendet wird. |
| `--dhx-scheduler-base-colors-background` | Legt das Haupthintergrundfarb-Token fest, das vom Scheduler-Container verwendet wird. |

## Container- und Popup-Flächen {#container-and-popup-surfaces}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-container-background` | Legt den Hintergrund des Scheduler-Containers fest. Standardwert: `--dhx-scheduler-base-colors-background`. |
| `--dhx-scheduler-container-color` | Legt die Textfarbe des Scheduler-Containers fest. Standardwert: `--dhx-scheduler-base-colors-text-base`. |
| `--dhx-scheduler-popup-background` | Legt den Hintergrund für Popups, Tooltips, Quick Info, Datepicker und lightbox-abgeleitete Flächen fest. Standardwert: `--dhx-scheduler-container-background`. |
| `--dhx-scheduler-popup-color` | Legt die Textfarbe für Popups, Tooltips, Quick Info, Datepicker und lightbox-abgeleitete Flächen fest. Standardwert: `--dhx-scheduler-container-color`. |
| `--dhx-scheduler-popup-border` | Legt den Rahmen für Flächen im Popup-Stil fest. |
| `--dhx-scheduler-popup-border-radius` | Legt den Eckenradius für Flächen im Popup-Stil fest. Standardwert: `--dhx-scheduler-border-radius`. |

## Layout, Rahmen und Schatten {#layout-borders-and-shadows}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-base-module` | Legt die Basiseinheit für Größen fest, die für kompakte Abmessungen wie Ereignis-Innenabstände und Griffe zur Größenänderung verwendet wird. |
| `--dhx-scheduler-base-padding` | Legt die Basiseinheit für Abstände fest, die in Scheduler-Steuerelementen, Skalen, Monatszellen und Formularen verwendet wird. |
| `--dhx-scheduler-border-radius` | Legt den gemeinsamen Eckenradius für Scheduler-Steuerelemente, Ereignisse, Tabs und umrahmte UI-Elemente fest. Standardwert: `--dhx-scheduler-base-module`. |
| `--dhx-scheduler-box-shadow-s` | Legt den kleinen Schatten fest, der für Quick Info, Datepicker und Menüs ausgewählter Ereignisse verwendet wird. |
| `--dhx-scheduler-box-shadow-m` | Legt den mittleren Schatten fest, der für Tooltips, Mini-Kalender, globale Hinweise und Infomeldungen verwendet wird. |
| `--dhx-scheduler-box-shadow-l` | Legt den großen Schatten fest, der für modale Fenster verwendet wird. |
| `--dhx-scheduler-toolbar-height` | Legt die minimale Höhe der Navigationszeile des Schedulers fest. |
| `--dhx-scheduler-navline-font-color` | Legt die Textfarbe der Navigationszeile fest. Standardwert: `--dhx-scheduler-base-colors-text-light`. |
| `--dhx-scheduler-default-border` | Legt den Standardrahmen für Datenbereiche, Skalenzellen, Monatszellen und Listenzeilen fest. Abgeleitet standardmäßig von `--dhx-scheduler-base-colors-border`. |
| `--dhx-scheduler-header-border` | Legt den Rahmen für Kopf- und Skalenbereiche fest. Standardwert: `--dhx-scheduler-default-border`. |
| `--dhx-scheduler-halfhour-border` | Legt den Rahmenstil für innere Zeitslots zwischen vollen Stundenzeilen fest. Abgeleitet standardmäßig von `--dhx-scheduler-base-colors-border`. |

## Ereignisse {#events}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-event-text-primary` | Legt das Standard-Textfarb-Token für Ereignistext fest, der auf dem standardmäßigen Ereignishintergrund liegt. |
| `--dhx-scheduler-event-blue` | Legt den vordefinierten blauen Hintergrundverlauf für Ereignisse fest. |
| `--dhx-scheduler-event-green` | Legt den vordefinierten grünen Hintergrundverlauf für Ereignisse fest. |
| `--dhx-scheduler-event-violet` | Legt den vordefinierten violetten Hintergrundverlauf für Ereignisse fest. |
| `--dhx-scheduler-event-yellow` | Legt den vordefinierten gelben Hintergrundverlauf für Ereignisse fest. |
| `--dhx-scheduler-event-background` | Legt den Standardhintergrund für gerenderte Ereignisse in Tages-, Wochen-, Timeline-, Agenda-, Jahres- und Map-Ansichten fest. Standardwert: `--dhx-scheduler-event-blue`. |
| `--dhx-scheduler-event-border` | Legt den Rahmen für gerenderte Ereigniskästen und -balken fest. |
| `--dhx-scheduler-event-color` | Legt die Standard-Textfarbe für gerenderte Ereigniskästen und -balken fest. Standardwert: `--dhx-scheduler-event-text-primary`. |
| `--dhx-scheduler-event-marker-color` | Legt die Farbe kleiner Ereignismarkierungen in kompakten Kalenderzellen fest. Standardwert: `--dhx-scheduler-event-background`. |
| `--dhx-scheduler-event-title-font-size` | Legt die Schriftgröße der Titel- bzw. Kopfzeile eines Ereignisses fest. Standardwert: `--dhx-scheduler-caption-font-size`. |
| `--dhx-scheduler-event-title-line-height` | Legt die Zeilenhöhe der Titel- bzw. Kopfzeile eines Ereignisses fest. Standardwert: `--dhx-scheduler-caption-line-height`. |
| `--dhx-scheduler-event-text-font-size` | Legt die Schriftgröße des Ereignis-Textkörpers fest. Standardwert: `--dhx-scheduler-regular-font-size`. |
| `--dhx-scheduler-event-text-line-height` | Legt die Zeilenhöhe des Ereignis-Textkörpers fest. Standardwert: `--dhx-scheduler-regular-line-height`. |
| `--dhx-scheduler-event-text-font-weight` | Legt die Schriftstärke des Ereignis-Textkörpers fest. Standardwert: `--dhx-scheduler-regular-font-weight`. |
| `--dhx-scheduler-event-bar-font-size` | Legt die kompakte Schriftgröße fest, die für Ereignisbalken und kleine Ereignisse verwendet wird. Standardwert: `--dhx-scheduler-caption-font-size`. |
| `--dhx-scheduler-event-bar-line-height` | Legt die kompakte Zeilenhöhe fest, die für Ereignisbalken und kleine Ereignisse verwendet wird. Standardwert: `--dhx-scheduler-caption-line-height`. |
| `--dhx-scheduler-event-menu-background` | Legt den Hintergrund des Aktionsmenüs für das ausgewählte Ereignis fest. Standardwert: `--dhx-scheduler-popup-background`. |
| `--dhx-scheduler-event-menu-color` | Legt die Text- und Symbolfarbe des Aktionsmenüs für das ausgewählte Ereignis fest. Standardwert: `--dhx-scheduler-base-colors-primary`. |

:::note
Ereignisspezifische `color`- und `textColor`-Werte überschreiben `--dhx-scheduler-event-background` und `--dhx-scheduler-event-color` über Inline-CSS-Variablen.
:::

## Lightbox und Formularsteuerelemente {#lightbox-and-form-controls}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-control-height` | Legt die Standardhöhe für Schaltflächen, Eingabefelder und Auswahlsteuerelemente fest. |
| `--dhx-scheduler-checkbox-height` | Legt die Höhe von Kontrollkästchen in der Lightbox fest. |
| `--dhx-scheduler-lightbox_font-family` | Legt die Schriftfamilie fest, die in der Lightbox verwendet wird. Standardwert: `--dhx-scheduler-font-family`. |
| `--dhx-scheduler-lightbox-font-size` | Legt die Standardschriftgröße fest, die in der Lightbox verwendet wird. Standardwert: `--dhx-scheduler-important-font-size`. |
| `--dhx-scheduler-lightbox-font-weight` | Legt die Standardschriftstärke fest, die in der Lightbox verwendet wird. Standardwert: `--dhx-scheduler-important-font-weight`. |
| `--dhx-scheduler-lightbox-background` | Legt die Hintergrundfarbe der Lightbox fest. Standardwert: `--dhx-scheduler-popup-background`. |
| `--dhx-scheduler-lightbox-border` | Legt den äußeren Rahmen der Lightbox fest. Standardwert: `--dhx-scheduler-popup-border`. |
| `--dhx-scheduler-lightbox-control-border` | Legt den Rahmen für Eingabefelder, Auswahlfelder und Textbereiche in der Lightbox fest. Standardwert: `--dhx-scheduler-default-border`. |
| `--dhx-scheduler-lightbox-color` | Legt die Textfarbe der Lightbox fest. Standardwert: `--dhx-scheduler-popup-color`. |
| `--dhx-scheduler-lightbox-title-background` | Legt die Hintergrundfarbe der Titelleiste der Lightbox fest. Standardwert: `--dhx-scheduler-base-colors-select`. |
| `--dhx-scheduler-lightbox-title-color` | Legt die Textfarbe der Titelleiste der Lightbox fest. Standardwert: `--dhx-scheduler-lightbox-color`. |
| `--dhx-scheduler-lightbox-title-font-size` | Legt die Schriftgröße des Lightbox-Titels fest. Standardwert: `--dhx-scheduler-heading-font-size`. |
| `--dhx-scheduler-lightbox-max-width` | Legt die Standard-Maximalbreite der Lightbox fest. |
| `--dhx-scheduler-lightbox-wide-max-width` | Legt die maximale Breite des breiten Lightbox-Layouts fest. |
| `--dhx-scheduler-lightbox-width` | Legt das aktive Breiten-Token der Lightbox fest, das vom Standard- und vom breiten Lightbox-Layout verwendet wird. Standardwert: `--dhx-scheduler-lightbox-max-width`. |

## Skalen und Kalenderansichten {#scales-and-calendar-views}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-scale-color` | Legt die Textfarbe für Beschriftungen der Tages-, Wochen-, Monats- und Timeline-Skalen fest. Standardwert: `--dhx-scheduler-container-color`. |
| `--dhx-scheduler-timescale-background` | Legt den Hintergrund für Zeitskalen-Container und Monatszellen fest. Standardwert: `--dhx-scheduler-container-background`. |
| `--dhx-scheduler-timescale-today-background` | Legt den Hintergrund für den aktuellen Tag in Zeitskalen, Monatszellen und Datepicker-Zellen fest. Standardwert: `--dhx-scheduler-base-colors-select`. |
| `--dhx-scheduler-hours-font-size` | Legt die Schriftgröße der Stundenbeschriftungen in Tages- und Wochenansichten fest. Standardwert: `--dhx-scheduler-caption-font-size`. |
| `--dhx-scheduler-hours-font-weight` | Legt die Schriftstärke der Stundenbeschriftungen in Tages- und Wochenansichten fest. Standardwert: `--dhx-scheduler-caption-font-weight`. |
| `--dhx-scheduler-inactive-month-color` | Legt die Farbe für Datumswerte außerhalb des aktiven Monats fest. Standardwert: `--dhx-scheduler-base-colors-icons`. |
| `--dhx-scheduler-month-header-color` | Legt die Textfarbe für Kopfzeilen der Monatszellen fest. Standardwert: `--dhx-scheduler-container-color`. |
| `--dhx-scheduler-month-day-header-padding` | Legt das Padding der Tageskopfzeilen in Monatszellen fest. Abgeleitet standardmäßig von `--dhx-scheduler-base-padding`. |
| `--dhx-scheduler-month-event-marker-size` | Legt die Größe kompakter Ereignismarkierungen in Monats-, Quick-Info- und Datepicker-Oberflächen fest. Abgeleitet standardmäßig von `--dhx-scheduler-base-module`. |
| `--dhx-scheduler-list-line-height` | Legt die Zeilenhöhe und den Zeilenabstand für Zeilen der Legacy-Agenda und des Grids fest. |

## Timeline, Grid und Agenda {#timeline-grid-and-agenda}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-agenda-date-column-width` | Legt die Breite der Datumsspalte in der Legacy-Agenda fest. |
| `--dhx-scheduler-agenda-date-width` | Legt die Breite der Datumskopfspalte in der neueren Agenda fest. |
| `--dhx-scheduler-agenda-event-date-width` | Legt die minimale Breite der Uhrzeitspalte für Ereignisse in der neueren Agenda fest. |
| `--dhx-scheduler-grid-event-background` | Legt den Hintergrund für Ereigniszeilen der Grid-Ansicht fest. |
| `--dhx-scheduler-grid-event-text` | Legt die Textfarbe für Ereigniszeilen der Grid-Ansicht fest. |
| `--dhx-scheduler-timeline-folder-background` | Legt den Hintergrund für Ordnerzeilen und Ordnerzellen in Timeline- und Baum-Timeline-Ansichten fest. Standardwert: `--dhx-scheduler-base-colors-disabled`. |
| `--dhx-scheduler-timeline-folder-color` | Legt die Textfarbe für Ordnerbeschriftungen der Timeline fest. Standardwert: `--dhx-scheduler-base-colors-primary`. |
| `--dhx-scheduler-treetimeline-level-padding` | Legt die Einzugsschrittweite für jede verschachtelte Ebene in den Beschriftungen der Baum-Timeline fest. |
| `--dhx-scheduler-week-agenda-scale-height` | Legt die Höhe der Tageskopfzeilen in der Wochen-Agenda-Ansicht fest. |
| `--dhx-scheduler-week-agenda-scale-font-size` | Legt die Schriftgröße der Tageskopfzeilen in der Wochen-Agenda-Ansicht fest. Standardwert: `--dhx-scheduler-important-font-size`. |
| `--dhx-scheduler-week-agenda-scale-font-weight` | Legt die Schriftstärke der Tageskopfzeilen in der Wochen-Agenda-Ansicht fest. Standardwert: `--dhx-scheduler-heading-font-weight`. |

## Markierungen und gesperrte Zeit {#markers-and-blocked-time}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-blocked-time-background` | Legt den Hintergrund für gesperrte oder markierte Zeitspannen fest. Standardwert: `--dhx-scheduler-base-colors-disabled`. |
| `--dhx-scheduler-today-marker-color` | Legt die Farbe der Linie für die aktuelle Uhrzeit fest. Standardwert: `--dhx-scheduler-base-colors-error`. |

## Modale Fenster und Meldungen {#modal-boxes-and-messages}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-info-background` | Legt den Hintergrund für Infomeldungen des Schedulers fest. Standardwert: `--dhx-scheduler-popup-background`. |
| `--dhx-scheduler-info-color` | Legt die Textfarbe für Infomeldungen des Schedulers fest. Standardwert: `--dhx-scheduler-popup-color`. |
| `--dhx-scheduler-info-border` | Legt den Rahmen für Infomeldungen des Schedulers fest. Standardwert: `--dhx-scheduler-popup-border`. |
| `--dhx-scheduler-info-shadow` | Legt den Schatten für Infomeldungen des Schedulers fest. Standardwert: `--dhx-scheduler-box-shadow-m`. |
| `--dhx-scheduler-modal-background` | Legt den Hintergrund für modale Fenster des Schedulers fest. Standardwert: `--dhx-scheduler-popup-background`. |
| `--dhx-scheduler-modal-border` | Legt den Rahmen für modale Fenster des Schedulers fest. Standardwert: `--dhx-scheduler-popup-border`. |
| `--dhx-scheduler-modal-padding` | Legt das innere Padding für Inhalte und Steuerelemente modaler Fenster des Schedulers fest. |
| `--dhx-scheduler-modal-width` | Legt die Breite modaler Fenster des Schedulers fest. |
| `--dhx-scheduler-modal-border-radius` | Legt den Eckenradius für modale Fenster des Schedulers fest. Standardwert: `--dhx-scheduler-popup-border-radius`. |
| `--dhx-scheduler-undo-delete-background` | Legt den Hintergrund für die Infomeldung zum Rückgängigmachen des Löschens fest. Standardwert: `--dhx-scheduler-base-colors-text-base`. |
| `--dhx-scheduler-undo-delete-color` | Legt die Textfarbe für die Infomeldung zum Rückgängigmachen des Löschens fest. Standardwert: `--dhx-scheduler-event-color`. |

## Geometrie-Brücke des Schedulers {#scheduler-geometry-bridge}

| Variable | Beschreibung |
| --- | --- |
| `--dhx-scheduler-xy-scale_width` | Legt den CSS-gesteuerten Wert für `scheduler.xy.scale_width` fest. |
| `--dhx-scheduler-xy-bar_height` | Legt den CSS-gesteuerten Wert für `scheduler.xy.bar_height` fest. |
| `--dhx-scheduler-xy-month_head_height` | Legt den CSS-gesteuerten Wert für `scheduler.xy.month_head_height` fest. |
| `--dhx-scheduler-xy-scale_height` | Legt den CSS-gesteuerten Wert für `scheduler.xy.scale_height` fest. |
| `--dhx-scheduler-xy-scroll_width` | Legt den CSS-gesteuerten Wert für `scheduler.xy.scroll_width` fest. |
| `--dhx-scheduler-config-form_wide` | Ermöglicht einem Theme, die Einstellung für das breite Lightbox-Formular über CSS zu aktivieren. |

:::note
Der Scheduler liest die Variablen der Geometrie-Brücke aus den berechneten Stilen und wendet numerische Werte auf die passenden `scheduler.xy`-Einstellungen an.
:::
