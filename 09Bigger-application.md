# 🗂️ FastAPI: Bigger Applications (Multiple Files)

> As your project grows, you cannot keep every endpoint in one `main.py`. FastAPI lets you split the application into **multiple files** using Python packages and **`APIRouter`**, then connect everything with `include_router()`.

---

## 📑 Table of Contents

1. [Why do we need bigger applications?](#1-why-do-we-need-bigger-applications)
2. [Example file structure](#2-example-file-structure)
3. [What is `__init__.py`?](#3-what-is-__init__py)
4. [What is `APIRouter`?](#4-what-is-apirouter)
5. [Why do we need it?](#5-why-do-we-need-it)
6. [Creating a router (`users.py`)](#6-creating-a-router-userspy)
7. [Connecting the router to `main.py`](#7-connecting-the-router-to-mainpy)
8. [Real Task Management project structure](#8-real-task-management-project-structure)
9. [`prefix`](#9-prefix)
10. [`tags`](#10-tags)
11. [`responses`](#11-responses)
12. [Extra: Running the app](#12-extra-running-the-app)
13. [Extra: Common mistakes](#13-extra-common-mistakes)
14. [Quick summary](#14-quick-summary)

---

## 1. Why do we need bigger applications?

When you start learning FastAPI, you might write everything in one file:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def home():
    return {"message": "Hello"}

@app.get("/users")
async def users():
    ...

@app.get("/tasks")
async def tasks():
    ...

@app.post("/tasks")
async def create_task():
    ...

@app.post("/login")
async def login():
    ...
```

This works. ✅

But imagine your real AI backend has:

- 100+ API endpoints
- Authentication
- Users
- Tasks
- Chat
- RAG
- Documents
- AI models
- Payments
- Database
- Admin

Putting everything into `main.py` would become **extremely difficult to maintain**.

So we **divide the application into multiple files**.

```mermaid
flowchart LR
    subgraph One["❌ One big main.py"]
        A["users + tasks + auth + chat + documents + ..."]
    end
    subgraph Many["✅ Multiple files"]
        B[main.py]
        C[users.py]
        D[tasks.py]
        E[auth.py]
        B --> C
        B --> D
        B --> E
    end
```

---

## 2. Example file structure

```
.
├── app
│   ├── __init__.py
│   ├── main.py
│   ├── dependencies.py
│   ├── routers
│   │   ├── __init__.py
│   │   ├── items.py
│   │   └── users.py
│   └── internal
│       ├── __init__.py
│       └── admin.py
```

Same structure with explanations:

```
.
├── app                  # "app" is a Python package
│   ├── __init__.py      # this file makes "app" a "Python package"
│   ├── main.py          # "main" module, e.g. import app.main
│   ├── dependencies.py  # "dependencies" module, e.g. import app.dependencies
│   ├── routers          # "routers" is a "Python subpackage"
│   │   ├── __init__.py  # makes "routers" a "Python subpackage"
│   │   ├── items.py     # "items" submodule, e.g. import app.routers.items
│   │   └── users.py     # "users" submodule, e.g. import app.routers.users
│   └── internal         # "internal" is a "Python subpackage"
│       ├── __init__.py  # makes "internal" a "Python subpackage"
│       └── admin.py     # "admin" submodule, e.g. import app.internal.admin
```

| Term | Meaning |
|------|---------|
| **Package** | A folder with an `__init__.py` file (`app`) |
| **Subpackage** | A package inside another package (`app/routers`) |
| **Module** | A single `.py` file (`main.py`) |
| **Submodule** | A `.py` file inside a package (`app/routers/users.py`) |

---

## 3. What is `__init__.py`?

`__init__.py` tells Python that the directory should be treated as a **Python package**.

Because of it, you can import:

```python
from app import main
```

```python
from app.routers import users
```

```mermaid
flowchart TD
    A["app/ (has __init__.py)"] --> B["Python package ✅"]
    C["folder without __init__.py"] --> D["Normal folder ❌"]
```

> 📝 In newer Python versions, imports can sometimes work without `__init__.py`, but FastAPI projects normally keep it so the package structure is clear.

---

## 4. What is `APIRouter`?

| Tool | Job |
|------|-----|
| `FastAPI()` | Creates your **main application** |
| `APIRouter()` | Organizes **related endpoints** into separate groups |
| `include_router()` | **Connects** those groups to the main application |

```mermaid
flowchart TD
    M["main.py<br/>app = FastAPI()"] -->|include_router| U["users.py<br/>router = APIRouter()"]
    M -->|include_router| T["tasks.py<br/>router = APIRouter()"]
    M -->|include_router| A["auth.py<br/>router = APIRouter()"]
```

> 💡 Think of `APIRouter` as a **mini FastAPI app** that cannot run alone. It collects routes, and the main app plugs it in.

---

## 5. Why do we need it?

Imagine building a **Task Management** application with these APIs:

| Feature | API endpoints |
|---------|---------------|
| Authentication | `/auth/login`, `/auth/register` |
| Users | `/users`, `/users/me` |
| Tasks | `/tasks`, `/tasks/{task_id}` |
| Chat | `/chat`, `/chat/history` |
| Documents | `/documents`, `/documents/upload` |

We can organize them like this:

```
backend/
│
├── main.py
│
└── routers/
    ├── auth.py
    ├── users.py
    ├── tasks.py
    ├── chat.py
    └── documents.py
```

Each router file handles **one feature**:

- `auth.py` handles login and registration.
- `users.py` handles user-related operations.
- `tasks.py` handles task-related operations.
- `chat.py` handles chatbot operations.

This makes the project easier to **maintain, test, debug, and expand**.

---

## 6. Creating a router (`users.py`)

```python
from fastapi import APIRouter

router = APIRouter()


@router.get("/users")
async def get_users():
    return {
        "users": ["Kedar", "Rahul", "Amit"]
    }


@router.get("/users/{user_id}")
async def get_user(user_id: int):
    return {
        "user_id": user_id
    }
```

We use `router.get()` instead of `app.get()` because this file registers routes with an **`APIRouter`** object, not with the main app.

| In `main.py` | In a router file |
|--------------|------------------|
| `app = FastAPI()` | `router = APIRouter()` |
| `@app.get("/users")` | `@router.get("/users")` |

---

## 7. Connecting the router to `main.py`

```python
from fastapi import FastAPI
from app.routers import users

app = FastAPI()

app.include_router(users.router)
```

**How it works**

```mermaid
flowchart TD
    M["main.py"] -->|include_router| R["users.router"]
    R --> G1["GET /users"]
    R --> G2["GET /users/{user_id}"]
```

So:

```python
app.include_router(users.router)
```

means:

> *"FastAPI, include all the routes from this router in my application."*

**Request**

```
GET /users
```

**Output (response)**

```json
{
  "users": ["Kedar", "Rahul", "Amit"]
}
```

**Request**

```
GET /users/5
```

**Output (response)**

```json
{
  "user_id": 5
}
```

---

## 8. Real Task Management project structure

A structure that works well for a Task Management backend:

```
task-management-app/
│
├── app/
│   │
│   ├── __init__.py
│   ├── main.py
│   ├── dependencies.py
│   │
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── users.py
│   │   └── tasks.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── task.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── task.py
│   │
│   └── services/
│       ├── __init__.py
│       ├── auth.py
│       └── task.py
│
├── .env
├── requirements.txt
└── README.md
```

| Folder / File | Purpose |
|---------------|---------|
| `main.py` | Creates the `FastAPI()` app and includes the routers |
| `dependencies.py` | Shared dependencies (for example, getting the current user) |
| `routers/` | API endpoints, grouped by feature |
| `models/` | Database models (tables) |
| `schemas/` | Pydantic models for request and response data |
| `services/` | Business logic, so routers stay small |
| `.env` | Secret settings (database URL, keys) |
| `requirements.txt` | Python packages needed by the project |

```mermaid
flowchart LR
    C[Client] --> R["routers/<br/>endpoints"]
    R --> S["schemas/<br/>validate data"]
    R --> SV["services/<br/>business logic"]
    SV --> M["models/<br/>database"]
```

---

## 9. `prefix`

`prefix` is a **common starting path** that FastAPI adds to every endpoint inside a router.

**Without prefix**

```python
router = APIRouter()


@router.get("/tasks")
async def get_tasks():
    ...


@router.get("/tasks/{task_id}")
async def get_task(task_id: int):
    return task_id
```

You repeat `/tasks` in every route.

**With prefix**

```python
router = APIRouter(prefix="/tasks")


@router.get("/")
async def get_tasks():
    ...


@router.get("/{task_id}")
async def get_task(task_id: int):
    return task_id
```

The final paths are the same:

| Route in file | Final URL |
|---------------|-----------|
| `@router.get("/")` | `/tasks/` |
| `@router.get("/{task_id}")` | `/tasks/{task_id}` |
| `@router.post("/")` | `/tasks/` |

**Complete example (`tasks.py`)**

```python
from fastapi import APIRouter

router = APIRouter(prefix="/tasks")


@router.get("/")
async def get_tasks():
    return {
        "tasks": [
            "Learn FastAPI",
            "Learn PostgreSQL"
        ]
    }


@router.get("/{task_id}")
async def get_task(task_id: int):
    return {
        "task_id": task_id
    }


@router.post("/")
async def create_task():
    return {
        "message": "Task created"
    }
```

**Request**

```
GET /tasks/
```

**Output (response)**

```json
{
  "tasks": ["Learn FastAPI", "Learn PostgreSQL"]
}
```

**Request**

```
GET /tasks/3
```

**Output (response)**

```json
{
  "task_id": 3
}
```

**Request**

```
POST /tasks/
```

**Output (response)**

```json
{
  "message": "Task created"
}
```

```mermaid
flowchart LR
    P["APIRouter(prefix='/tasks')"] --> A["'/'  →  /tasks/"]
    P --> B["'/{task_id}'  →  /tasks/{task_id}"]
```

> 💡 You can also add the prefix when including the router: `app.include_router(tasks.router, prefix="/tasks")`.

---

## 10. `tags`

```python
router = APIRouter(
    prefix="/tasks",
    tags=["Tasks"]
)
```

`tags` organize your API in the **Swagger / OpenAPI documentation**.

| | Result in `/docs` |
|---|-------------------|
| **Without tags** | Endpoints may appear together without meaningful grouping |
| **With tags** | Endpoints are grouped under a clear section name |

Open:

```
http://127.0.0.1:8000/docs
```

You will see:

```
Tasks

GET    /tasks/
GET    /tasks/{task_id}
POST   /tasks/
```

```mermaid
flowchart TD
    D["Swagger /docs"] --> T["Tasks"]
    D --> U["Users"]
    D --> A["Auth"]
    T --> T1["GET /tasks/"]
    T --> T2["GET /tasks/{task_id}"]
    T --> T3["POST /tasks/"]
```

---

## 11. `responses`

```python
router = APIRouter(
    prefix="/tasks",
    responses={
        404: {
            "description": "Task not found"
        }
    }
)
```

> ⚠️ `responses` **documents** the error. It does **not** automatically create the error.

You still need to raise the error yourself:

```python
from fastapi import HTTPException

@router.get("/{task_id}")
async def get_task(task_id: int):
    if task_id != 1:
        raise HTTPException(status_code=404, detail="Task not found")
    return {"task_id": task_id}
```

| Part | Job |
|------|-----|
| `responses={404: ...}` | Shows `404 Task not found` in Swagger docs |
| `raise HTTPException(404)` | Actually returns the `404` error |

---

## 12. Extra: Running the app

Run from the **project root** (the folder that contains `app/`):

```bash
fastapi dev app/main.py
# or: uvicorn app.main:app --reload
```

Open **http://127.0.0.1:8000/docs** to see all your routers in one place.

> 📝 Run the command from the project root, not from inside `app/`. Otherwise imports like `from app.routers import users` will fail.

---

## 13. Extra: Common mistakes

| ❌ Mistake | ✅ Fix |
|-----------|--------|
| Using `@app.get()` inside a router file | Use `@router.get()` |
| Forgetting `app.include_router(...)` | The routes will not appear. Always include every router in `main.py` |
| Forgetting `__init__.py` | Add it to every package folder (`app`, `routers`, ...) |
| Repeating `/tasks` in every route | Use `APIRouter(prefix="/tasks")` |
| Using `prefix` and also writing `/tasks` inside the routes | You will get `/tasks/tasks`. Use one or the other |
| Expecting `responses={404: ...}` to raise the error | It only documents it. Use `raise HTTPException` |
| Running `uvicorn` from inside the `app/` folder | Run from the project root: `uvicorn app.main:app --reload` |

---

## 14. Quick summary

| Concept | One-liner |
|---------|-----------|
| **Bigger application** | Split code into multiple files instead of one huge `main.py`. |
| **`__init__.py`** | Makes a folder a Python package. |
| **`APIRouter`** | A group of related endpoints (a mini app). |
| **`include_router()`** | Connects a router to the main app. |
| **`prefix`** | Common starting path added to all routes of a router. |
| **`tags`** | Groups endpoints in the Swagger docs. |
| **`responses`** | Documents possible error responses (does not raise them). |
| **Project structure** | `routers/` + `models/` + `schemas/` + `services/` keeps code clean. |

> ⭐ **Rule of thumb:** *`FastAPI()` creates the app. `APIRouter()` groups the endpoints. `include_router()` plugs the group into the app.*