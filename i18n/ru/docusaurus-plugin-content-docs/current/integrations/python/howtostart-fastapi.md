---
title: "dhtmlxScheduler с FastAPI"
sidebar_label: "FastAPI"
---

# dhtmlxScheduler с FastAPI

Это руководство посвящено созданию Scheduler с бэкендом на Python/FastAPI и фронтендом на React.
Если вы используете другую технологию, ознакомьтесь со списком доступных вариантов интеграции ниже:

- [dhtmlxScheduler с Node.js](integrations/node/howtostart-nodejs.md)
- [dhtmlxScheduler с ASP.NET Core](integrations/dotnet/howtostart-dotnet-core.md)
- [dhtmlxScheduler с ASP.NET MVC](integrations/dotnet/howtostart-dotnet.md)
- [dhtmlxScheduler с PHP](integrations/php/howtostart-plain-php.md)
- [dhtmlxScheduler с PHP:Slim](integrations/php/howtostart-php-slim4.md)
- [dhtmlxScheduler с PHP:Laravel](integrations/php/howtostart-php-laravel.md)
- [dhtmlxScheduler с SalesForce LWC](integrations/salesforce/howtostart-salesforce.md)
- [dhtmlxScheduler с Ruby on Rails](integrations/other/howtostart-ruby.md)
- [dhtmlxScheduler с dhtmlxConnector](integrations/other/howtostart-connector.md)

Реализация построена вокруг REST API, которое предоставляет [FastAPI](https://fastapi.tiangolo.com/), с [SQLAlchemy](https://www.sqlalchemy.org/) в роли ORM и SQLite в роли хранилища данных. Фронтенд — приложение Vite + React + TypeScript, которое использует обёртку [DHTMLX React Scheduler](integrations/react/installation.md).

:::note
Полный исходный код [доступен на GitHub](https://github.com/DHTMLX/react-scheduler-fastapi-demo).
:::

## Требования {#requirements}

- Python 3.10 или новее
- Node.js 18 или новее
- npm или yarn

Руководство предполагает, что проект разделён на две папки:

~~~
project/
├── backend/    # FastAPI app
└── frontend/   # Vite + React app
~~~

## Шаг 1. Инициализация бэкенда {#step-1-initializing-the-backend}

Создайте папку `backend`, настройте виртуальное окружение и установите зависимости Python:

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

Для воспроизводимой установки поместите эти зависимости в `backend/requirements.txt`:

~~~ title="backend/requirements.txt"
fastapi>=0.110,<1.0
uvicorn[standard]>=0.27,<1.0
sqlalchemy>=2.0,<3.0
pydantic>=2.5,<3.0
~~~

Затем создайте пакет приложения:

~~~
$ mkdir app
$ touch app/__init__.py app/main.py app/models.py app/schemas.py app/database.py
~~~

## Шаг 2. Модель базы данных {#step-2-database-model}

Определите одну таблицу `Event`, которая хранит и обычные, и повторяющиеся события. Поля повторения (`rrule`, `duration`, `recurring_event_id`, `original_start`, `deleted`) соответствуют [протоколу серверной части повторяющихся событий scheduler](guides/recurring-events.md):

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

## Шаг 3. Схемы Pydantic {#step-3-pydantic-schemas}

Модели Pydantic v2 проверяют входящий JSON и сериализуют ответы. `EventBase` содержит общий набор полей; `EventCreate` и `EventUpdate` используются для тел запросов; `EventResponse` задаёт форму ответа:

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

## Шаг 4. Настройка базы данных {#step-4-database-setup}

Настройте движок, фабрику сессий и зависимость `get_db`, которая выдаёт сессию с областью действия на каждый запрос. SQLite не требует настройки и используется по умолчанию; когда вы перерастёте её, переключите URL на PostgreSQL или MySQL:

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

## Шаг 5. Приложение FastAPI и конечные точки CRUD {#step-5-fastapi-app-and-crud-endpoints}

Менеджер контекста `lifespan` один раз выполняет `Base.metadata.create_all(...)` при запуске, поэтому файл SQLite создаётся автоматически при первом запуске сервера. CORS открыт только для сервера разработки Vite.

Конечные точки напрямую соответствуют протоколу DataProcessor Scheduler: формы ответов (`{"action": "inserted", "tid": id}` и т. д.) именно такие, каких ожидает клиент:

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

Конечные точки кратко:

| HTTP-метод | Эндпоинт                 | Назначение                | Ответ                              |
| ----------- | ------------------------ | ---------------------- | ------------------------------------- |
| `GET`       | `/api/events`            | Загрузить все события        | `List[EventResponse]`                 |
| `POST`      | `/api/events`            | Создать новое событие     | `{"action": "inserted", "tid": id}`   |
| `PUT`       | `/api/events/{event_id}` | Обновить событие        | `{"action": "updated"}`               |
| `DELETE`    | `/api/events/{event_id}` | Удалить событие        | `{"action": "deleted"}`               |

## Шаг 6. Запуск бэкенда {#step-6-running-the-backend}

При активированном виртуальном окружении:

~~~
$ python -m uvicorn app.main:app --reload --port 8000
~~~

API слушает `http://localhost:8000`. Интерактивный интерфейс OpenAPI доступен по адресу `http://localhost:8000/docs` — удобно для проверки конечных точек до появления фронтенда.

## Шаг 7. Инициализация фронтенда {#step-7-initializing-the-frontend}

Создайте проект Vite + React + TypeScript рядом с папкой бэкенда:

~~~
$ npx create-vite@latest frontend --template react-ts
$ cd frontend
$ npm install
~~~

Установите React Scheduler. В этом руководстве используется пакет для оценки; полное руководство, включая профессиональный пакет, см. в [руководстве по установке](integrations/react/installation.md):

~~~
$ npm install @dhtmlx/trial-react-scheduler
~~~

Настройте прокси сервера разработки Vite, чтобы перенаправлять `/api` на FastAPI: тогда запросы остаются same-origin во время разработки:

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

## Шаг 8. Компонент Scheduler {#step-8-scheduler-component}

Создайте компонент `Scheduler`, который направляет prop `data` обёртки на проксируемую конечную точку `/api/events`. Один и тот же URL используется и для загрузки (`GET`), и для сохранения (`POST`/`PUT`/`DELETE` через DataProcessor): обёртка сама выбирает HTTP-метод:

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

Подключите его в `App.tsx`:

~~~tsx title="frontend/src/App.tsx"
import Scheduler from "./components/Scheduler";
import "./App.css";

function App() {
  return <Scheduler />;
}

export default App;
~~~

Чтобы контейнер Scheduler занимал весь видимый экран, замените `App.css` из шаблона Vite на:

~~~css title="frontend/src/App.css"
#root,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

## Шаг 9. Запуск демо {#step-9-running-the-demo}

В одном терминале запустите бэкенд (из `backend/`, с активированным виртуальным окружением):

~~~
$ python -m uvicorn app.main:app --reload --port 8000
~~~

В другом терминале — фронтенд (из `frontend/`):

~~~
$ npm run dev
~~~

Откройте выведенный URL, по умолчанию `http://localhost:5173`. Создавайте, перетаскивайте, изменяйте размер и удаляйте события; перезагрузите страницу, чтобы убедиться, что они сохраняются в SQLite.

## Шаг 10. Повторяющиеся события (необязательно) {#step-10-recurring-events-optional}

Повторяющиеся события («повторять ежедневно», «повторять еженедельно до…») — это необязательный [плагин scheduler](guides/recurring-events.md). Модель из шага 2 уже включает столбцы повторения, поэтому его включение — в основном переключатель на фронтенде и три дополнительных случая в обработчиках CRUD.

### Включение плагина на фронтенде {#enable-the-plugin-on-the-frontend}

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

### Настройка `create_event` {#adjust-create_event}

Удаление одного вхождения повторяющейся серии — это не `DELETE`: клиент вызывает `POST` с `deleted: true`, чтобы вставить «теневую» строку исключения. Передайте это как действие `deleted`, чтобы DataProcessor корректно согласовал данные:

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

### Настройка `update_event` {#adjust-update_event}

Когда редактируется родительская серия (у неё есть `rrule` и нет `recurring_event_id`), удалите все строки изменённых вхождений, которые ссылались на старую серию: они устарели относительно нового расписания:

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

### Настройка `delete_event` {#adjust-delete_event}

Здесь два особых случая:

- Удаление *изменённого* вхождения (у него есть `recurring_event_id`) не должно удалять строку: переверните его флаг `deleted`, чтобы scheduler его пропускал.
- Удаление *всей серии* должно также удалять все изменённые вхождения, привязанные к этой серии.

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

## Устранение неполадок {#trouble-shooting}

Если Scheduler отрисовывается, но события не появляются, пройдите руководство [по устранению неполадок интеграции с бэкендом](guides/troubleshooting.md): большинство проблем связано с несовпадением URL или прокси либо с формой ответа.

## Что дальше {#whats-next}

Теперь у вас работает DHTMLX React Scheduler, взаимодействующий с бэкендом FastAPI. Полный код доступен на [GitHub](https://github.com/DHTMLX/react-scheduler-fastapi-demo).

Также можно изучить [руководства по функциям scheduler](/guides/) или [руководства по другим бэкенд-фреймворкам](integrations/howtostart-guides.md).
