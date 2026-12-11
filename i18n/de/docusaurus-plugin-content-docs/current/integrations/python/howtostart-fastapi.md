---
title: "dhtmlxScheduler mit FastAPI"
sidebar_label: "FastAPI"
---

# dhtmlxScheduler mit FastAPI

Dieses Tutorial beschreibt, wie Sie Scheduler mit einem Python/FastAPI-Backend und einem React-Frontend erstellen.
Wenn Sie eine andere Technologie verwenden, finden Sie unten eine Liste der verfügbaren Integrationsvarianten:

- [dhtmlxScheduler mit Node.js](integrations/node/howtostart-nodejs.md)
- [dhtmlxScheduler mit ASP.NET Core](integrations/dotnet/howtostart-dotnet-core.md)
- [dhtmlxScheduler mit ASP.NET MVC](integrations/dotnet/howtostart-dotnet.md)
- [dhtmlxScheduler mit PHP](integrations/php/howtostart-plain-php.md)
- [dhtmlxScheduler mit PHP:Slim](integrations/php/howtostart-php-slim4.md)
- [dhtmlxScheduler mit PHP:Laravel](integrations/php/howtostart-php-laravel.md)
- [dhtmlxScheduler mit SalesForce LWC](integrations/salesforce/howtostart-salesforce.md)
- [dhtmlxScheduler mit Ruby on Rails](integrations/other/howtostart-ruby.md)
- [dhtmlxScheduler mit dhtmlxConnector](integrations/other/howtostart-connector.md)

Die Implementierung basiert auf einer REST-API, die [FastAPI](https://fastapi.tiangolo.com/) bereitstellt, mit [SQLAlchemy](https://www.sqlalchemy.org/) als ORM und SQLite als Datenspeicher. Das Frontend ist eine Vite-, React- und TypeScript-App, die den [DHTMLX React Scheduler](integrations/react/installation.md)-Wrapper verwendet.

:::note
Den vollständigen Quellcode finden Sie [auf GitHub](https://github.com/DHTMLX/react-scheduler-fastapi-demo).
:::

## Voraussetzungen {#requirements}

- Python 3.10 oder neuer
- Node.js 18 oder neuer
- npm oder yarn

Das Tutorial setzt voraus, dass das Projekt in zwei Ordner aufgeteilt ist:

~~~
project/
├── backend/    # FastAPI app
└── frontend/   # Vite + React app
~~~

## Schritt 1: Initialisieren des Backends {#step-1-initializing-the-backend}

Erstellen Sie einen Ordner `backend`, richten Sie eine virtuelle Umgebung ein und installieren Sie die Python-Abhängigkeiten:

~~~
$ mkdir backend
$ cd backend
$ python -m venv venv
# macOS / Linux:
$ source venv/bin/activate
# Windows (PowerShell):
$ venv\Scripts\Activate.ps1
$ pip install fastapi "uvicorn[standard]" "sqlalchemy>=2" "pydantic>=2"
~~~

Für eine reproduzierbare Installation speichern Sie diese Abhängigkeiten in einer `backend/requirements.txt`:

~~~ title="backend/requirements.txt"
fastapi>=0.110,<1.0
uvicorn[standard]>=0.27,<1.0
sqlalchemy>=2.0,<3.0
pydantic>=2.5,<3.0
~~~

Erstellen Sie anschließend das Anwendungspaket:

~~~
$ mkdir app
$ touch app/__init__.py app/main.py app/models.py app/schemas.py app/database.py
~~~

## Schritt 2: Datenbankmodell {#step-2-database-model}

Definieren Sie eine einzige Tabelle `Event`, die sowohl einzelne als auch wiederkehrende Ereignisse enthält. Die Felder für Wiederholungen (`rrule`, `duration`, `recurring_event_id`, `original_start`, `deleted`) folgen dem [Serverprotokoll für wiederkehrende Ereignisse des Schedulers](guides/recurring-events.md):

~~~python title="backend/app/models.py"
from sqlalchemy import Column, Integer, String, DateTime, Boolean
from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    pass


class Event(Base):
    __tablename__ = "events"
    id = Column(Integer, primary_key=True, index=True)
    text = Column(String, nullable=False)
    start_date = Column(DateTime, nullable=False)
    end_date = Column(DateTime, nullable=False)
    rrule = Column(String)
    duration = Column(Integer)
    recurring_event_id = Column(Integer)
    original_start = Column(DateTime)
    deleted = Column(Boolean, default=False)
~~~

## Schritt 3: Pydantic-Schemas {#step-3-pydantic-schemas}

Pydantic-v2-Modelle validieren eingehendes JSON und serialisieren Antworten. `EventBase` enthält das gemeinsame Feldset. `EventCreate` und `EventUpdate` dienen für Request-Bodies. `EventResponse` ist die Form der Antwort:

~~~python title="backend/app/schemas.py"
from pydantic import BaseModel, ConfigDict
from typing import Optional
from datetime import datetime


class EventBase(BaseModel):
    text: str
    start_date: datetime
    end_date: datetime
    rrule: Optional[str] = None
    duration: Optional[int] = None
    recurring_event_id: Optional[int] = None
    original_start: Optional[datetime] = None
    deleted: Optional[bool] = False


class EventCreate(EventBase):
    pass


class EventUpdate(EventBase):
    pass


class Event(EventBase):
    id: Optional[int] = None

    model_config = ConfigDict(from_attributes=True)


class EventResponse(Event):
    id: int
~~~

## Schritt 4: Datenbankeinrichtung {#step-4-database-setup}

Konfigurieren Sie die Engine, die Session-Factory und eine `get_db`-Abhängigkeit, die pro Anfrage eine eigene Session liefert. SQLite ist eine Standardoption ohne Einrichtungsaufwand. Sobald Sie darüber hinauswachsen, wechseln Sie die URL zu PostgreSQL oder MySQL:

~~~python title="backend/app/database.py"
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from .models import Base

SQLALCHEMY_DATABASE_URL = "sqlite:///./events.db"

engine = create_engine(
    SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False}
)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)


def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
~~~

## Schritt 5: FastAPI-App und CRUD-Endpunkte {#step-5-fastapi-app-and-crud-endpoints}

Der `lifespan`-Kontextmanager führt `Base.metadata.create_all(...)` einmal beim Start aus, sodass die SQLite-Datei beim ersten Start des Servers automatisch erstellt wird. CORS ist nur für den Vite-Dev-Server geöffnet.

Die Endpunkte entsprechen direkt dem DataProcessor-Protokoll von Scheduler. Die Antwortstrukturen (`{"action": "inserted", "tid": id}` usw.) entsprechen dem, was der Client erwartet:

~~~python title="backend/app/main.py"
from fastapi import FastAPI, HTTPException, Depends
from fastapi.middleware.cors import CORSMiddleware
from sqlalchemy.orm import Session
from typing import List
from contextlib import asynccontextmanager

from .database import get_db
from .models import Event as EventModel
from .schemas import EventCreate, EventUpdate, EventResponse


@asynccontextmanager
async def lifespan(app: FastAPI):
    from .database import engine
    from .models import Base
    Base.metadata.create_all(bind=engine)
    yield


app = FastAPI(title="DHX Scheduler API", lifespan=lifespan)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


@app.get("/api/events", response_model=List[EventResponse])
async def load_events(db: Session = Depends(get_db)):
    return db.query(EventModel).all()


@app.post("/api/events")
async def create_event(event: EventCreate, db: Session = Depends(get_db)):
    db_event = EventModel(**event.model_dump(exclude={"id"}))
    db.add(db_event)
    db.commit()
    db.refresh(db_event)
    return {"action": "inserted", "tid": db_event.id}


@app.put("/api/events/{event_id}")
async def update_event(event_id: int, event: EventUpdate, db: Session = Depends(get_db)):
    db_event = db.query(EventModel).filter(EventModel.id == event_id).first()
    if db_event is None:
        raise HTTPException(status_code=404, detail="Event not found")

    for field, value in event.model_dump(exclude_unset=True).items():
        setattr(db_event, field, value)

    db.commit()
    return {"action": "updated"}


@app.delete("/api/events/{event_id}")
async def delete_event(event_id: int, db: Session = Depends(get_db)):
    db_event = db.query(EventModel).filter(EventModel.id == event_id).first()
    if db_event is None:
        raise HTTPException(status_code=404, detail="Event not found")

    db.delete(db_event)
    db.commit()
    return {"action": "deleted"}
~~~

Die Endpunkte im Überblick:

| HTTP-Methode | Endpunkt                 | Zweck                | Antwort                              |
| ----------- | ------------------------ | ---------------------- | ------------------------------------- |
| `GET`       | `/api/events`            | Alle Ereignisse laden        | `List[EventResponse]`                 |
| `POST`      | `/api/events`            | Neues Ereignis erstellen     | `{"action": "inserted", "tid": id}`   |
| `PUT`       | `/api/events/{event_id}` | Ereignis aktualisieren        | `{"action": "updated"}`               |
| `DELETE`    | `/api/events/{event_id}` | Ereignis löschen        | `{"action": "deleted"}`               |

## Schritt 6: Starten des Backends {#step-6-running-the-backend}

Aktivieren Sie die virtuelle Umgebung und führen Sie dann aus:

~~~
$ python -m uvicorn app.main:app --reload --port 8000
~~~

Die API lauscht auf `http://localhost:8000`. Die interaktive OpenAPI-Oberfläche erreichen Sie unter `http://localhost:8000/docs`. Sie eignet sich gut, um die Endpunkte auszuprobieren, bevor das Frontend existiert.

## Schritt 7: Initialisieren des Frontends {#step-7-initializing-the-frontend}

Erstellen Sie ein Vite-React-TypeScript-Projekt neben dem Backend-Ordner:

~~~
$ npx create-vite@latest frontend --template react-ts
$ cd frontend
$ npm install
~~~

Installieren Sie den React Scheduler. Dieses Tutorial verwendet das Evaluierungspaket. Eine vollständige Anleitung einschließlich des Professional-Pakets finden Sie im [Installationsleitfaden](integrations/react/installation.md):

~~~
$ npm install @dhtmlx/trial-react-scheduler
~~~

Konfigurieren Sie den Vite-Dev-Server so, dass `/api` an FastAPI weitergeleitet wird. Damit bleiben Anfragen während der Entwicklung same-origin:

~~~ts title="frontend/vite.config.ts"
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  server: {
    proxy: {
      "/api": "http://localhost:8000",
    },
  },
});
~~~

## Schritt 8: Scheduler-Komponente {#step-8-scheduler-component}

Erstellen Sie eine `Scheduler`-Komponente, die die Prop `data` des Wrappers auf den weitergeleiteten `/api/events`-Endpunkt setzt. Dieselbe URL wird sowohl zum Laden (`GET`) als auch zum Speichern (`POST`/`PUT`/`DELETE` über DataProcessor) verwendet. Der Wrapper übernimmt die Auswahl des HTTP-Verbs:

~~~tsx title="frontend/src/components/Scheduler.tsx"
import { useMemo } from "react";
import ReactScheduler from "@dhtmlx/trial-react-scheduler";
import "@dhtmlx/trial-react-scheduler/dist/react-scheduler.css";

function Scheduler() {
  const config = useMemo(() => ({
    first_hour: 6,
    last_hour: 22,
  }), []);

  return (
    <div style={{ height: "100vh" }}>
      <ReactScheduler
        data={{
          load: "/api/events",
          save: "/api/events",
        }}
        view="week"
        date={new Date()}
        config={config}
      />
    </div>
  );
}

export default Scheduler;
~~~

Binden Sie sie in `App.tsx` ein:

~~~tsx title="frontend/src/App.tsx"
import Scheduler from "./components/Scheduler";
import "./App.css";

function App() {
  return <Scheduler />;
}

export default App;
~~~

Damit der Scheduler-Container den gesamten Viewport ausfüllt, ersetzen Sie das `App.css` des Vite-Grundgerüsts durch:

~~~css title="frontend/src/App.css"
#root,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

## Schritt 9: Ausführen der Demo {#step-9-running-the-demo}

Starten Sie das Backend in einem Terminal (aus `backend/`, mit aktivierter virtueller Umgebung):

~~~
$ python -m uvicorn app.main:app --reload --port 8000
~~~

Starten Sie im zweiten Terminal das Frontend (aus `frontend/`):

~~~
$ npm run dev
~~~

Öffnen Sie die ausgegebene URL, standardmäßig `http://localhost:5173`. Erstellen, verschieben, in der Größe ändern und löschen Sie Ereignisse. Laden Sie die Seite neu, um zu prüfen, dass die Änderungen über SQLite gespeichert werden.

## Schritt 10: Wiederkehrende Ereignisse (optional) {#step-10-recurring-events-optional}

Wiederkehrende Ereignisse („täglich wiederholen“, „wöchentlich wiederholen bis…“) sind ein optionales [Scheduler-Plugin](guides/recurring-events.md). Das Modell aus Schritt 2 enthält bereits die Spalten für Wiederholungen. Die Aktivierung besteht deshalb im Wesentlichen aus einem Schalter im Frontend und drei zusätzlichen Fällen in den CRUD-Handlern.

### Plugin im Frontend aktivieren {#enable-the-plugin-on-the-frontend}

~~~tsx title="frontend/src/components/Scheduler.tsx"
const plugins = useMemo(() => ({
  recurring: true,
}), []);

// ...
<ReactScheduler
  plugins={plugins}
  // ...other props
/>
~~~

### Anpassen von `create_event` {#adjust-create_event}

Das Löschen eines einzelnen Vorkommens einer Wiederholungsserie ist keine `DELETE`. Der Client ruft `POST` mit `deleted: true` auf, um eine „Schatten“-Ausnahmezeile einzufügen. Stellen Sie dies als `deleted`-Aktion dar, damit DataProcessor korrekt abgleicht:

~~~python title="backend/app/main.py"
@app.post("/api/events")
async def create_event(event: EventCreate, db: Session = Depends(get_db)):
    db_event = EventModel(**event.model_dump(exclude={"id"}))
    db.add(db_event)
    db.commit()
    db.refresh(db_event)

    action = "deleted" if event.deleted else "inserted"
    return {"action": action, "tid": db_event.id}
~~~

### Anpassen von `update_event` {#adjust-update_event}

Wenn die übergeordnete Serie bearbeitet wird (sie hat ein `rrule` und kein `recurring_event_id`), verwerfen Sie alle geänderten Vorkommenszeilen, die auf die alte Serie zeigten. Sie sind im Verhältnis zum neuen Zeitplan veraltet:

~~~python title="backend/app/main.py"
@app.put("/api/events/{event_id}")
async def update_event(event_id: int, event: EventUpdate, db: Session = Depends(get_db)):
    db_event = db.query(EventModel).filter(EventModel.id == event_id).first()
    if not db_event:
        raise HTTPException(status_code=404, detail="Event not found")

    if event.rrule and not event.recurring_event_id:
        db.query(EventModel).filter(EventModel.recurring_event_id == event_id).delete()

    for field, value in event.model_dump(exclude_unset=True).items():
        setattr(db_event, field, value)

    db.commit()
    return {"action": "updated"}
~~~

### Anpassen von `delete_event` {#adjust-delete_event}

Zwei Sonderfälle:

- Das Löschen eines *geänderten* Vorkommens (es hat ein `recurring_event_id`) soll die Zeile nicht entfernen. Setzen Sie stattdessen dessen `deleted`-Flag, damit der Scheduler es überspringt.
- Das Löschen einer *ganzen Serie* soll außerdem alle geänderten Vorkommen entfernen, die an diese Serie angehängt sind.

~~~python title="backend/app/main.py"
@app.delete("/api/events/{event_id}")
async def delete_event(event_id: int, db: Session = Depends(get_db)):
    db_event = db.query(EventModel).filter(EventModel.id == event_id).first()
    if not db_event:
        raise HTTPException(status_code=404, detail="Event not found")

    if db_event.recurring_event_id:
        db_event.deleted = True
    else:
        if db_event.rrule:
            db.query(EventModel).filter(EventModel.recurring_event_id == event_id).delete()
        db.delete(db_event)

    db.commit()
    return {"action": "deleted"}
~~~

## Fehlerbehebung {#trouble-shooting}

Wenn der Scheduler gerendert wird, Ereignisse aber nicht erscheinen, gehen Sie den Leitfaden [Fehlerbehebung bei Problemen der Backend-Integration](guides/troubleshooting.md) durch. Die meisten Probleme liegen an abweichenden URLs oder Proxy-Einstellungen oder an der Struktur der Antwort.

## Nächste Schritte {#whats-next}

Sie haben jetzt einen funktionierenden DHTMLX React Scheduler, der mit einem FastAPI-Backend kommuniziert. Den vollständigen Code finden Sie [auf GitHub](https://github.com/DHTMLX/react-scheduler-fastapi-demo).

Außerdem können Sie die [Funktionsleitfäden für Scheduler](/guides/) erkunden oder Tutorials zu [anderen Backend-Frameworks](integrations/howtostart-guides.md) durcharbeiten.
