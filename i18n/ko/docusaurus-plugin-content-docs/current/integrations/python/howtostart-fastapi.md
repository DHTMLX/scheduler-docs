---
title: "FastAPI를 사용한 dhtmlxScheduler"
sidebar_label: "FastAPI"
---

# FastAPI를 사용한 dhtmlxScheduler

현재 튜토리얼은 Python/FastAPI 백엔드와 React 프런트엔드로 Scheduler를 만드는 것을 목표로 합니다.
다른 기술을 사용하는 경우, 아래의 통합 옵션 목록을 확인하세요:

- [Node.js를 사용한 dhtmlxScheduler](integrations/node/howtostart-nodejs.md)
- [ASP.NET Core를 사용한 dhtmlxScheduler](integrations/dotnet/howtostart-dotnet-core.md)
- [ASP.NET MVC를 사용한 dhtmlxScheduler](integrations/dotnet/howtostart-dotnet.md)
- [PHP를 사용한 dhtmlxScheduler](integrations/php/howtostart-plain-php.md)
- [PHP:Slim을 사용한 dhtmlxScheduler](integrations/php/howtostart-php-slim4.md)
- [PHP:Laravel을 사용한 dhtmlxScheduler](integrations/php/howtostart-php-laravel.md)
- [Salesforce LWC를 사용한 dhtmlxScheduler](integrations/salesforce/howtostart-salesforce.md)
- [Ruby on Rails를 사용한 dhtmlxScheduler](integrations/other/howtostart-ruby.md)
- [dhtmlxConnector를 사용한 dhtmlxScheduler](integrations/other/howtostart-connector.md)

이 구현은 [FastAPI](https://fastapi.tiangolo.com/)가 제공하는 REST API를 중심으로 구성되며, ORM으로 [SQLAlchemy](https://www.sqlalchemy.org/)를, 데이터 저장소로 SQLite를 사용합니다. 프런트엔드는 [DHTMLX React Scheduler](integrations/react/installation.md) 래퍼를 사용하는 Vite + React + TypeScript 앱입니다.

:::note
전체 소스 코드는 [GitHub에서 확인할 수 있습니다](https://github.com/DHTMLX/react-scheduler-fastapi-demo).
:::

## 요구 사항 {#requirements}

- Python 3.10 이상
- Node.js 18 이상
- npm 또는 yarn

이 튜토리얼은 프로젝트가 두 개의 폴더로 나뉘어 있다고 가정합니다:

~~~
project/
├── backend/    # FastAPI app
└── frontend/   # Vite + React app
~~~

## 1단계. 백엔드 초기화 {#step-1-initializing-the-backend}

`backend` 폴더를 만들고, 가상 환경을 설정한 다음 Python 종속성을 설치하세요:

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

재현 가능한 설치를 위해 해당 종속성을 `backend/requirements.txt`에 기록하세요:

~~~ title="backend/requirements.txt"
fastapi>=0.110,<1.0
uvicorn[standard]>=0.27,<1.0
sqlalchemy>=2.0,<3.0
pydantic>=2.5,<3.0
~~~

그런 다음 애플리케이션 패키지를 만드세요:

~~~
$ mkdir app
$ touch app/__init__.py app/main.py app/models.py app/schemas.py app/database.py
~~~

## 2단계. 데이터베이스 모델 {#step-2-database-model}

단독 이벤트와 반복 이벤트를 모두 저장하는 단일 `Event` 테이블을 정의하세요. 반복 필드(`rrule`, `duration`, `recurring_event_id`, `original_start`, `deleted`)는 [scheduler 반복 이벤트 서버 프로토콜](guides/recurring-events.md)을 따릅니다:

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

## 3단계. Pydantic 스키마 {#step-3-pydantic-schemas}

Pydantic v2 모델은 들어오는 JSON을 검증하고 응답을 직렬화합니다. `EventBase`는 공통 필드 집합을 담고, `EventCreate`와 `EventUpdate`는 요청 본문에 사용되며, `EventResponse`는 응답 형태입니다:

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

## 4단계. 데이터베이스 설정 {#step-4-database-setup}

엔진, 세션 팩토리, 요청마다 범위가 지정된 세션을 제공하는 `get_db` 종속성을 구성하세요. SQLite는 별도 설정이 필요 없는 기본값입니다. 규모가 커지면 URL을 PostgreSQL 또는 MySQL로 바꾸세요:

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

## 5단계. FastAPI 앱 및 CRUD 엔드포인트 {#step-5-fastapi-app-and-crud-endpoints}

`lifespan` 컨텍스트 매니저는 시작 시 `Base.metadata.create_all(...)`를 한 번 실행하므로, 서버를 처음 시작할 때 SQLite 파일이 자동으로 생성됩니다. CORS는 Vite 개발 서버에만 열려 있습니다.

엔드포인트는 Scheduler의 DataProcessor 프로토콜에 직접 대응합니다. 응답 형태(`{"action": "inserted", "tid": id}` 등)는 클라이언트가 기대하는 형식입니다:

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

엔드포인트 요약:

| HTTP 메서드 | 엔드포인트                 | 용도                | 응답                              |
| ----------- | ------------------------ | ---------------------- | ------------------------------------- |
| `GET`       | `/api/events`            | 모든 이벤트 로드        | `List[EventResponse]`                 |
| `POST`      | `/api/events`            | 새 이벤트 생성     | `{"action": "inserted", "tid": id}`   |
| `PUT`       | `/api/events/{event_id}` | 이벤트 업데이트        | `{"action": "updated"}`               |
| `DELETE`    | `/api/events/{event_id}` | 이벤트 삭제        | `{"action": "deleted"}`               |

## 6단계. 백엔드 실행 {#step-6-running-the-backend}

가상 환경을 활성화한 상태에서:

~~~
$ python -m uvicorn app.main:app --reload --port 8000
~~~

API는 `http://localhost:8000`에서 수신합니다. 대화형 OpenAPI UI는 `http://localhost:8000/docs`에 있으며, 프런트엔드가 준비되기 전에 엔드포인트를 확인하는 데 유용합니다.

## 7단계. 프런트엔드 초기화 {#step-7-initializing-the-frontend}

백엔드 폴더와 나란히 Vite + React + TypeScript 프로젝트를 생성하세요:

~~~
$ npx create-vite@latest frontend --template react-ts
$ cd frontend
$ npm install
~~~

React Scheduler를 설치하세요. 이 튜토리얼은 평가판 패키지를 사용합니다. Professional 패키지를 포함한 전체 과정은 [설치 가이드](integrations/react/installation.md)를 참조하세요:

~~~
$ npm install @dhtmlx/trial-react-scheduler
~~~

개발 중에도 요청이 동일 출처를 유지하도록 Vite 개발 서버가 `/api`를 FastAPI로 프록시하도록 구성하세요:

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

## 8단계. Scheduler 컴포넌트 {#step-8-scheduler-component}

래퍼의 `data` prop이 프록시된 `/api/events` 엔드포인트를 가리키는 `Scheduler` 컴포넌트를 만드세요. 같은 URL이 로드(`GET`)와 저장(DataProcessor를 통한 `POST`/`PUT`/`DELETE`) 모두에 사용됩니다. HTTP 메서드 선택은 래퍼가 처리합니다:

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

`App.tsx`에 연결하세요:

~~~tsx title="frontend/src/App.tsx"
import Scheduler from "./components/Scheduler";
import "./App.css";

function App() {
  return <Scheduler />;
}

export default App;
~~~

Scheduler 컨테이너가 뷰포트를 채우도록, Vite 기본 `App.css`를 다음으로 바꾸세요:

~~~css title="frontend/src/App.css"
#root,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

## 9단계. 데모 실행 {#step-9-running-the-demo}

한 터미널에서 백엔드를 실행하세요(`backend/`에서, 가상 환경을 활성화한 상태로):

~~~
$ python -m uvicorn app.main:app --reload --port 8000
~~~

다른 터미널에서 프런트엔드를 실행하세요(`frontend/`에서):

~~~
$ npm run dev
~~~

출력된 URL을 여세요. 기본값은 `http://localhost:5173`입니다. 이벤트를 생성, 드래그, 크기 조정, 삭제해 보고, 페이지를 새로 고쳐 SQLite를 거쳐 저장되는지 확인하세요.

## 10단계. 반복 이벤트(선택 사항) {#step-10-recurring-events-optional}

반복 이벤트("매일 반복", "매주 반복 종료일까지…")는 선택적으로 사용하는 [scheduler 플러그인](guides/recurring-events.md)입니다. 2단계의 모델에는 이미 반복 열이 포함되어 있으므로, 이를 활성화하려면 주로 프런트엔드 토글을 설정하고 CRUD 핸들러에 세 가지 추가 경우를 더하면 됩니다.

### 프런트엔드에서 플러그인 활성화 {#enable-the-plugin-on-the-frontend}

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

### `create_event` 조정 {#adjust-create_event}

반복 시리즈의 단일 발생을 삭제하는 것은 `DELETE`가 아닙니다. 클라이언트는 `POST`를 `deleted: true`와 함께 호출하여 "섀도" 예외 행을 삽입합니다. DataProcessor가 올바르게 조정하도록 이를 `deleted` 작업으로 표시하세요:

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

### `update_event` 조정 {#adjust-update_event}

상위 시리즈가 편집되면(`rrule`가 있고 `recurring_event_id`가 없는 경우), 이전 시리즈를 가리키던 수정된 발생 행을 모두 삭제하세요. 새 일정과 비교하면 이 행들은 오래된 데이터입니다:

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

### `delete_event` 조정 {#adjust-delete_event}

여기에는 두 가지 특수한 경우가 있습니다:

- *수정된* 발생(`recurring_event_id`가 있음)을 삭제해도 행을 제거하면 안 됩니다. 대신 `deleted` 플래그를 전환하여 Scheduler가 이를 건너뛰도록 하세요.
- *전체 시리즈*를 삭제할 때는 해당 시리즈에 연결된 수정된 발생도 함께 삭제해야 합니다.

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

## 문제 해결 {#trouble-shooting}

Scheduler가 렌더링되지만 이벤트가 나타나지 않으면 [백엔드 통합 문제 해결](guides/troubleshooting.md) 가이드를 따라 확인하세요. 대부분의 문제는 URL/프록시 불일치나 응답 형태 문제에서 비롯됩니다.

## 다음 단계 {#whats-next}

이제 FastAPI 백엔드와 통신하는 작동하는 DHTMLX React Scheduler가 준비되었습니다. 전체 코드는 [GitHub](https://github.com/DHTMLX/react-scheduler-fastapi-demo)에서 확인할 수 있습니다.

[Scheduler 기능 가이드](/guides/)를 살펴보거나 [다른 백엔드 프레임워크](integrations/howtostart-guides.md)에 대한 튜토리얼을 확인할 수도 있습니다.
