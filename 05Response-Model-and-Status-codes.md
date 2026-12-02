# 📤 FastAPI: Response Body, Response Model & Status Codes

> What your API sends **back** to the client: the **response body**, how a **response model** validates and *filters* it, and how **HTTP status codes** tell the client what happened.

---

## 📑 Table of Contents

1. [What is a Response Body?](#1-what-is-a-response-body)
2. [What is a Response Model?](#2-what-is-a-response-model)
3. [Why do we need a Response Model?](#3-why-do-we-need-a-response-model)
4. [Response Model with a List](#4-response-model-with-a-list)
5. [Security example: hiding the password](#5-security-example-hiding-the-password)
6. [Response Model = API Contract](#6-response-model--api-contract)
7. [What happens internally?](#7-what-happens-internally)
8. [HTTP Status Codes](#8-http-status-codes)
9. [Default status code: 200](#9-default-status-code-200)
10. [Created: 201](#10-created-201)
11. [Better way: `status.HTTP_201_CREATED`](#11-better-way-statushttp_201_created)
12. [Status code table](#12-status-code-table)
13. [Real Task Management API](#13-real-task-management-api)
14. [The complete picture](#14-the-complete-picture)
15. [Extra: 404 errors and 204 No Content](#15-extra-404-errors-and-204-no-content)
16. [Extra: Common mistakes](#16-extra-common-mistakes)
17. [Quick summary](#17-quick-summary)

---

## 1. What is a Response Body?

When the client sends a request, your FastAPI server processes it and sends data back. That returned data is the **response body**.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/hello")
def hello():
    return {
        "message": "Hello Kedar"
    }
```

**Output (the client receives)**

```json
{
  "message": "Hello Kedar"
}
```

```mermaid
sequenceDiagram
    participant C as Client
    participant F as FastAPI
    C->>F: GET /hello
    Note over F: process
    F-->>C: Response body<br/>{"message": "Hello Kedar"}
```

---

## 2. What is a Response Model?

A response model tells FastAPI:

> *"This is the structure of data that my API should return."*

FastAPI can use a **Pydantic model** as the response model. It uses that model to **validate, document, serialize, and (importantly) filter** the returned data.

```python
from fastapi import FastAPI
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    age: int

app = FastAPI()

@app.get("/user", response_model=User)
def get_user():
    return {
        "id": 1,
        "name": "kedar",
        "age": 21
    }
```

**Output**

```json
{
  "id": 1,
  "name": "kedar",
  "age": 21
}
```

---

## 3. Why do we need a Response Model?

Suppose your database contains:

```
username
email
age
password
credit_card
internal_id
```

But you only want to send:

```
username
email
age
```

Create an **output model** with only the safe fields:

```python
from fastapi import FastAPI
from pydantic import BaseModel

class UserOut(BaseModel):
    username: str
    email: str
    age: int

app = FastAPI()

@app.get("/user", response_model=UserOut)
def user_info():
    return {
        "username": "kedar",
        "email": "kedar@example.com",
        "age": 22,
        "password": "secret123",
        "credit_card": "1234"
    }
```

FastAPI **filters** the response according to `UserOut`.

**Output (the client receives only)**

```json
{
  "username": "kedar",
  "email": "kedar@example.com",
  "age": 22
}
```

```mermaid
flowchart LR
    D["Returned dict<br/>username, email, age,<br/>password, credit_card"] --> M{{"response_model<br/>UserOut"}}
    M --> O["Client gets<br/>username, email, age"]
    M -.->|dropped| X["password<br/>credit_card"]
```

> ⚠️ **Fixed from the original notes:** the model had a typo `emial`, but the function returned `email`. FastAPI validates the returned data against the model, so a mismatch like that raises a **500 Internal Server Error** (`ResponseValidationError`, "Field required"). Field names must match exactly.

---

## 4. Response Model with a List

When you return a **list**, the response model must be a list too: `list[Model]`.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Users(BaseModel):
    username: str
    email: str

@app.get("/users", response_model=list[Users])
def user_info():
    return [
        {"username": "kedar",  "email": "kedar@example.com"},
        {"username": "kishor", "email": "kishor@example.com"},
    ]
```

**Output**

```json
[
  { "username": "kedar",  "email": "kedar@example.com" },
  { "username": "kishor", "email": "kishor@example.com" }
]
```

| `response_model` | Function returns | Result |
|------------------|------------------|--------|
| `Users` | a list | ❌ **500** error (a list is not a single `Users`) |
| `list[Users]` | a list | ✅ each item validated and filtered |

---

## 5. Security example: hiding the password

Suppose your **input** model is:

```python
class UserIn(BaseModel):
    username: str
    email: str
    password: str
```

You shouldn't return the password. Create a **separate output model**:

```python
class UserOut(BaseModel):
    username: str
    email: str

@app.post("/users", response_model=UserOut)
async def create_user(user: UserIn):
    return user
```

**Input (request body)**

```json
{
  "username": "kedar",
  "email": "kedar@example.com",
  "password": "secret123"
}
```

Your Python function **receives** the password, but the API **response** becomes:

```json
{
  "username": "kedar",
  "email": "kedar@example.com"
}
```

```mermaid
flowchart LR
    I["Request body<br/>UserIn<br/>username, email, <b>password</b>"] --> F["Your function<br/>(has the password)"]
    F --> R{{"response_model<br/>UserOut"}}
    R --> O["Response<br/>username, email<br/>(no password ✅)"]
```

---

## 6. Response Model = API Contract

A very useful way to think about it:

```mermaid
flowchart TD
    B[Backend] --> R["response_model<br/>UserOut"]
    R --> C[Client]
```

It tells the frontend:

> *"This is the structure of the data you can expect from this API."*

FastAPI also uses the response model to generate the **response schema in OpenAPI**, which appears in the automatic API documentation (`/docs`) and can be used by client-generation tools.

---

## 7. What happens internally?

```python
@app.get("/user", response_model=UserOut)
async def get_user():
    return {
        "username": "kedar",
        "email": "kedar@example.com",
        "password": "secret"
    }
```

```mermaid
flowchart TD
    A[Function returns data] --> B[FastAPI]
    B --> C["Pydantic / response model"]
    C --> D["Validate + serialize + filter"]
    D --> E[JSON Response]
    E --> F[Client]
```

**Output (client gets)**

```json
{
  "username": "kedar",
  "email": "kedar@example.com"
}
```

---

## 8. HTTP Status Codes

A **status code** tells the client **what happened** with the request.

FastAPI lets you specify it in the path operation decorator:

```python
@app.post("/users", status_code=201)
```

```mermaid
flowchart LR
    S["Status code"] --> A["2xx ✅ Success"]
    S --> B["3xx ↪ Redirect"]
    S --> C["4xx ❌ Client error<br/>(your request was wrong)"]
    S --> D["5xx 💥 Server error<br/>(the server failed)"]
```

---

## 9. Default status code: 200

For many successful requests, FastAPI uses **200 OK**.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def get_user():
    return {"message": "Users found"}
```

**Output**

```
HTTP 200 OK
```
```json
{ "message": "Users found" }
```

---

## 10. Created: 201

When you're **creating a new resource**, **201** is commonly used.

```python
from fastapi import FastAPI

app = FastAPI()

@app.post("/users", status_code=201)
def create_user():
    return {"message": "User created"}
```

**Output**

```
HTTP 201 Created
```
```json
{ "message": "User created" }
```

---

## 11. Better way: `status.HTTP_201_CREATED`

Named constants are easier to read than magic numbers:

```python
from fastapi import FastAPI, status

app = FastAPI()

@app.post("/users", status_code=status.HTTP_201_CREATED)
async def create_user():
    return {
        "message": "User created"
    }
```

**Output**

```
HTTP 201 Created
```
```json
{ "message": "User created" }
```

---

## 12. Status code table

| Code | Meaning | Common use |
|------|---------|------------|
| `200` | OK | Successful GET |
| `201` | Created | Successful POST |
| `204` | No Content | Successful DELETE/update with no body |
| `400` | Bad Request | Invalid client request |
| `401` | Unauthorized | Authentication required/failed |
| `403` | Forbidden | Authenticated but not allowed |
| `404` | Not Found | Resource doesn't exist |
| `409` | Conflict | Duplicate/conflicting resource |
| `422` | Unprocessable Content | Validation error |
| `500` | Internal Server Error | Server-side failure |

```mermaid
flowchart TD
    R[Request arrives] --> V{Valid request body?}
    V -->|No| E422["422 Validation error"]
    V -->|Yes| A{Authenticated?}
    A -->|No| E401["401 Unauthorized"]
    A -->|Yes| P{Allowed?}
    P -->|No| E403["403 Forbidden"]
    P -->|Yes| X{Resource exists?}
    X -->|No| E404["404 Not Found"]
    X -->|Yes| OK["200 / 201 / 204 ✅"]
```

---

## 13. Real Task Management API

```python
from fastapi import FastAPI, status
from pydantic import BaseModel

app = FastAPI()

class TaskCreate(BaseModel):
    title: str
    description: str | None = None

class TaskOut(BaseModel):
    id: int
    title: str
    description: str | None = None

@app.post("/tasks", response_model=TaskOut, status_code=status.HTTP_201_CREATED)
def create_task(task: TaskCreate):
    new_task = {
        "id": 1,
        "title": task.title,
        "description": task.description
    }
    return new_task
```

**Client sends**

```
POST /tasks
```
```json
{
  "title": "Learn FastAPI",
  "description": "Study response models"
}
```

**Output**

```
HTTP 201 Created
```
```json
{
  "id": 1,
  "title": "Learn FastAPI",
  "description": "Study response models"
}
```

Why two models? The client **doesn't send** an `id` (the server creates it), but the client **does receive** one:

| Model | Direction | Has `id`? |
|-------|-----------|-----------|
| `TaskCreate` | Request in | ❌ no |
| `TaskOut` | Response out | ✅ yes |

```mermaid
flowchart TD
    A[Request Body] --> B[TaskCreate]
    B --> C[Your function]
    C --> D["new_task (dict)"]
    D --> E[TaskOut]
    E --> F[JSON Response + 201]
```

> ⚠️ **Fixed from the original notes:** the route was `/createuser` while the diagram said `POST /tasks`. I used `/tasks`, which is the RESTful name for a task collection. The snippet also needs `status` in its import (`from fastapi import FastAPI, status`).

---

## 14. The complete picture

```mermaid
sequenceDiagram
    participant C as Client
    participant F as FastAPI
    participant TC as TaskCreate
    participant Fn as create_task()
    participant TO as TaskOut
    C->>F: POST /tasks + JSON
    F->>TC: validate request body
    TC-->>F: TaskCreate object
    F->>Fn: call function
    Fn-->>F: new_task dict
    F->>TO: validate + filter response
    TO-->>F: TaskOut data
    F-->>C: HTTP 201 Created + JSON
```

---

## 15. Extra: 404 errors and 204 No Content

### Returning an error status: `HTTPException`

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()
tasks = {1: {"id": 1, "title": "Learn FastAPI"}}

@app.get("/tasks/{task_id}")
def get_task(task_id: int):
    if task_id not in tasks:
        raise HTTPException(status_code=404, detail="Task not found")
    return tasks[task_id]
```

**Output**

| Request | Response |
|---------|----------|
| `GET /tasks/1` | `200 OK` → `{"id": 1, "title": "Learn FastAPI"}` |
| `GET /tasks/99` | `404 Not Found` → `{"detail": "Task not found"}` |

### 204 No Content (delete)

```python
from fastapi import Response, status

@app.delete("/tasks/{task_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_task(task_id: int):
    tasks.pop(task_id, None)
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

**Output:** `HTTP 204 No Content` with an **empty** body.

### Return type annotation (modern alternative)

Instead of `response_model=UserOut`, you can annotate the return type:

```python
@app.get("/user")
def get_user() -> UserOut:
    return {"username": "kedar", "email": "kedar@example.com", "password": "secret"}
```

FastAPI uses `UserOut` the same way, and the password is still filtered out.

---

## 16. Extra: Common mistakes

| ❌ Mistake | ✅ Fix |
|-----------|--------|
| Typo in model field (`emial` vs `email`) | Field names must match exactly, or you get a 500 error |
| `response_model=Users` but returning a list | Use `response_model=list[Users]` |
| Returning the input model that contains `password` | Use a separate `UserOut` without sensitive fields |
| Returning `{"error": "..."}` with status 200 | Raise `HTTPException(status_code=404, ...)` |
| Using `200` after creating something | Use `201 Created` |
| Sending a body with `204` | `204` means **no content**, so the body must be empty |
| Real emails/passwords in example code | Use dummy values like `kedar@example.com` / `secret123` before pushing to GitHub |

---

## 17. Quick summary

| Concept | One-liner |
|---------|-----------|
| **Response body** | The data your API sends back. |
| **`response_model`** | A Pydantic model describing what to return. It validates, serializes, documents and **filters**. |
| **`list[Model]`** | Use for endpoints that return many items. |
| **Input vs output model** | Keep separate (`UserIn` / `UserOut`) so secrets are never returned. |
| **API contract** | The response model tells the frontend what structure to expect. |
| **`status_code=`** | Set in the decorator; use `status.HTTP_201_CREATED` for readability. |
| **200 / 201 / 204** | Success: OK / Created / No Content. |
| **4xx / 5xx** | Client error / Server error. |

> ⭐ **Rule of thumb:** *Request model = what the client may send. Response model = what the client may see.*