---
title: "在 FastAPI 中使用 dhtmlxScheduler"
sidebar_label: "FastAPI"
---

# 在 FastAPI 中使用 dhtmlxScheduler

本教程旨在使用 Python/FastAPI 后端和 React 前端创建 Scheduler。
如果你使用其他技术，请查看下方可用的集成方案列表：

- [在 Node.js 中使用 dhtmlxScheduler](integrations/node/howtostart-nodejs.md)
- [在 ASP.NET Core 中使用 dhtmlxScheduler](integrations/dotnet/howtostart-dotnet-core.md)
- [在 ASP.NET MVC 中使用 dhtmlxScheduler](integrations/dotnet/howtostart-dotnet.md)
- [在 PHP 中使用 dhtmlxScheduler](integrations/php/howtostart-plain-php.md)
- [在 PHP:Slim 中使用 dhtmlxScheduler](integrations/php/howtostart-php-slim4.md)
- [在 PHP:Laravel 中使用 dhtmlxScheduler](integrations/php/howtostart-php-laravel.md)
- [在 SalesForce LWC 中使用 dhtmlxScheduler](integrations/salesforce/howtostart-salesforce.md)
- [在 Ruby on Rails 中使用 dhtmlxScheduler](integrations/other/howtostart-ruby.md)
- [在 dhtmlxConnector 中使用 dhtmlxScheduler](integrations/other/howtostart-connector.md)

该实现围绕由 [FastAPI](https://fastapi.tiangolo.com/) 提供的 REST API 构建，使用 [SQLAlchemy](https://www.sqlalchemy.org/) 作为 ORM，SQLite 作为数据存储。前端是一个 Vite + React + TypeScript 应用，使用 [DHTMLX React Scheduler](integrations/react/installation.md) 包装器。

:::note
完整源代码 [可在 GitHub 上获取](https://github.com/DHTMLX/react-scheduler-fastapi-demo)。
:::

## 要求 {#requirements}

- Python 3.10 或更高版本
- Node.js 18 或更高版本
- npm 或 yarn

本教程假定项目分为两个文件夹：

~~~
project/
├── backend/    # FastAPI app
└── frontend/   # Vite + React app
~~~

## 第 1 步：初始化后端 {#step-1-initializing-the-backend}

创建 `backend` 文件夹，设置虚拟环境，并安装 Python 依赖：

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

为了实现可复现的安装，请将这些依赖保存到 `backend/requirements.txt` 中：

~~~ title="backend/requirements.txt"
fastapi>=0.110,<1.0
uvicorn[standard]>=0.27,<1.0
sqlalchemy>=2.0,<3.0
pydantic>=2.5,<3.0
~~~

然后创建应用包：

~~~
$ mkdir app
$ touch app/__init__.py app/main.py app/models.py app/schemas.py app/database.py
~~~

## 第 2 步：数据库模型 {#step-2-database-model}

定义一个单一的 `Event` 表，同时保存普通事件和重复事件。重复字段（`rrule`、`duration`、`recurring_event_id`、`original_start`、`deleted`）遵循 [scheduler 重复事件服务器协议](guides/recurring-events.md)：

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

## 第 3 步：Pydantic 模式 {#step-3-pydantic-schemas}

Pydantic v2 模型用于验证传入的 JSON 并序列化响应。`EventBase` 包含共享的字段集；`EventCreate` 和 `EventUpdate` 用于请求体；`EventResponse` 是响应结构：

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

## 第 4 步：数据库设置 {#step-4-database-setup}

配置引擎、会话工厂，以及一个为每个请求生成作用域会话的 `get_db` 依赖项。SQLite 无需任何设置即可直接使用——一旦规模超出需求，将 URL 切换为 PostgreSQL 或 MySQL 即可：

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

## 第 5 步：FastAPI 应用和 CRUD 端点 {#step-5-fastapi-app-and-crud-endpoints}

`lifespan` 上下文管理器会在启动时运行一次 `Base.metadata.create_all(...)`，因此你第一次启动服务器时 SQLite 文件会自动创建。CORS 仅对 Vite 开发服务器开放。

这些端点直接对应 Scheduler 的 DataProcessor 协议——响应结构（`{"action": "inserted", "tid": id}` 等）即客户端所期望的格式：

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

端点汇总如下：

| HTTP 方法 | 端点                 | 用途                | 响应                              |
| ----------- | ------------------------ | ---------------------- | ------------------------------------- |
| `GET`       | `/api/events`            | 加载所有事件        | `List[EventResponse]`                 |
| `POST`      | `/api/events`            | 创建新事件     | `{"action": "inserted", "tid": id}`   |
| `PUT`       | `/api/events/{event_id}` | 更新事件        | `{"action": "updated"}`               |
| `DELETE`    | `/api/events/{event_id}` | 删除事件        | `{"action": "deleted"}`               |

## 第 6 步：运行后端 {#step-6-running-the-backend}

在虚拟环境激活后：

~~~
$ python -m uvicorn app.main:app --reload --port 8000
~~~

API 监听 `http://localhost:8000`。交互式 OpenAPI UI 位于 `http://localhost:8000/docs`——在前端存在之前，用它来测试端点非常方便。

## 第 7 步：初始化前端 {#step-7-initializing-the-frontend}

在后端文件夹旁边搭建一个 Vite + React + TypeScript 项目：

~~~
$ npx create-vite@latest frontend --template react-ts
$ cd frontend
$ npm install
~~~

安装 React Scheduler。本教程使用评估包；如需包含专业版包的完整演练，请参阅 [安装指南](integrations/react/installation.md)：

~~~
$ npm install @dhtmlx/trial-react-scheduler
~~~

配置 Vite 开发服务器，将 `/api` 代理到 FastAPI，使开发期间的请求保持同源：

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

## 第 8 步：Scheduler 组件 {#step-8-scheduler-component}

创建一个 `Scheduler` 组件，将包装器的 `data` 属性指向经过代理的 `/api/events` 端点。加载（`GET`）和保存（`POST`/`PUT`/`DELETE`，通过 DataProcessor）都使用同一 URL——包装器会负责选择 HTTP 动词：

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

将其接入 `App.tsx`：

~~~tsx title="frontend/src/App.tsx"
import Scheduler from "./components/Scheduler";
import "./App.css";

function App() {
  return <Scheduler />;
}

export default App;
~~~

为使 Scheduler 容器填满视口，请将 Vite 脚手架中的 `App.css` 替换为：

~~~css title="frontend/src/App.css"
#root,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
~~~

## 第 9 步：运行演示 {#step-9-running-the-demo}

在一个终端中运行后端（在 `backend/` 中，且虚拟环境已激活）：

~~~
$ python -m uvicorn app.main:app --reload --port 8000
~~~

在另一个终端中运行前端（在 `frontend/` 中）：

~~~
$ npm run dev
~~~

打开输出的 URL——默认为 `http://localhost:5173`。创建、拖动、调整大小和删除事件；重新加载页面，以确认它们能够通过 SQLite 完成往返。

## 第 10 步：重复事件（可选） {#step-10-recurring-events-optional}

重复事件（“每天重复”“每周重复直至……”）是一个可选启用的 [scheduler 插件](guides/recurring-events.md)。第 2 步中的模型已经包含重复列，因此启用它主要是前端切换，再加上 CRUD 处理程序中的三个额外分支。

### 在前端启用插件 {#enable-the-plugin-on-the-frontend}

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

### 调整 `create_event` {#adjust-create_event}

删除重复系列中的单个发生项并不是 `DELETE`——客户端会调用 `POST`，并附带 `deleted: true` 以插入一个“影子”例外行。将其作为 `deleted` 操作呈现，以便 DataProcessor 正确协调：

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

### 调整 `update_event` {#adjust-update_event}

当父系列被编辑时（它具有 `rrule` 且没有 `recurring_event_id`），丢弃所有指向旧系列的已修改发生项行——相对于新日程，它们已经过时：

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

### 调整 `delete_event` {#adjust-delete_event}

这里有两种特殊情况：

- 删除*已修改*的发生项（它带有 `recurring_event_id`）时不应删除该行——应翻转其 `deleted` 标志，使 scheduler 跳过它。
- 删除*整个系列*时，也应清除附加在该系列上的所有已修改发生项。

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

## 故障排除 {#trouble-shooting}

如果 Scheduler 能渲染但事件未显示，请参阅 [后端集成问题排查](guides/troubleshooting.md)指南——大多数问题都源于 URL/代理不匹配或响应结构。

## 下一步 {#whats-next}

你现在已经拥有一个与 FastAPI 后端通信的可用 DHTMLX React Scheduler。完整代码位于 [GitHub](https://github.com/DHTMLX/react-scheduler-fastapi-demo) 上。

你还可以浏览 [scheduler 功能指南](/guides/)，或 [其他后端框架的教程](integrations/howtostart-guides.md)。
