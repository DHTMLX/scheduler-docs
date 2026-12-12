---
title: "Mehrere Benutzer"
sidebar_label: "Mehrere Benutzer"
---

# Mehrere Benutzer

Dieser Leitfaden zeigt eine moderne Methode, um Ereignisse zu verwalten, die unterschiedlichen Benutzern oder Ressourcen gehören. Die Grundidee besteht darin, in jedem Ereignis ein owner-Feld zu speichern, Berechtigungen auf dem Server durchzusetzen und die Zugehörigkeit auf dem Client darzustellen.

## Datenmodell {#data-model}

Fügen Sie den Ereignisdaten ein owner-Feld hinzu, zum Beispiel `ownerId`. Es kann einen Benutzer, ein Team oder eine andere Ressource darstellen, die Sie für die Zugriffskontrolle verwenden.

## Clientseitige Einrichtung {#client-side-setup}

Verwenden Sie einen einzigen Datenendpunkt und DataProcessor und weisen Sie die Zugehörigkeit zu, sobald ein Ereignis erstellt wird. So bleibt die Zugehörigkeit für neue Datensätze konsistent.

~~~js
const CURRENT_USER_ID = 1;

scheduler.init("scheduler_here", new Date(), "month");
scheduler.load("/api/events");

const dp = scheduler.createDataProcessor({
    url: "/api/events",
    mode: "REST"
});

scheduler.attachEvent("onEventCreated", function(id){
    const ev = scheduler.getEvent(id);
    ev.ownerId = CURRENT_USER_ID;
});
~~~

Eine ausführliche DataProcessor-Einrichtung finden Sie unter [Serverseitige Integration](guides/server-integration.md) und [createDataProcessor](api/method/createdataprocessor.md).

## Gestaltung nach Zugehörigkeit {#styling-by-owner}

Um die Zugehörigkeit visuell zu unterscheiden, verwenden Sie die Vorlage [event_class](api/template/event_class.md) und definieren Sie CSS-Klassen, wie unter [Farbe eines benutzerdefinierten Ereignisses](guides/custom-events-color.md) beschrieben.

~~~js
scheduler.templates.event_class = function(start, end, ev){
    if (ev.ownerId === CURRENT_USER_ID) return "event_owner_current";
    return "event_owner_other";
};
~~~

~~~css
.event_owner_current {
    --dhx-scheduler-event-background: #3f7cff;
    --dhx-scheduler-event-color: #ffffff;
}

.event_owner_other {
    --dhx-scheduler-event-background: #e6e9f2;
    --dhx-scheduler-event-color: #1b1f2a;
}
~~~

## Durchsetzung des Schreibschutzes {#read-only-enforcement}

Der Server muss Berechtigungen durchsetzen, indem er die Daten auf den aktuellen Benutzer filtert und Aktualisierungen von Ereignissen ablehnt, die diesem Benutzer nicht gehören. Auf dem Client können Sie Änderungen an Ereignissen, die dem Benutzer nicht gehören, ebenfalls blockieren, zum Beispiel indem Sie `event.readonly = true` setzen und die Erweiterung [readonly](guides/readonly.md) aktivieren, oder indem Sie Event-Handler verwenden, die `false` zurückgeben, wenn der Benutzer versucht, ein Ereignis zu bearbeiten, das ihm nicht gehört.

Informationen zur Zuweisung der Zugehörigkeit beim Erstellen finden Sie unter [onEventCreated](api/event/oneventcreated.md).
