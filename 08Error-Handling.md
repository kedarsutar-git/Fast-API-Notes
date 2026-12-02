# 🚨 FastAPI: Error Handling

> **Error handling** means deciding what your API should return when something goes wrong: a resource doesn't exist, the input is invalid, access is unauthorized, or an internal problem happens. FastAPI uses `HTTPException` and **exception handlers** to turn errors into clean JSON responses with the correct HTTP status code.

---

## 📑 Table of Contents

1. [Why do we need error handling?](#1-why-do-we-need-error-handling)
2. [`HTTPException`](#2-httpexception)
3. [What happens internally?](#3-what-happens-internally)
4. [Important HTTP status codes](#4-important-http-status-codes)
5. [`detail` can contain more than a string](#5-detail-can-contain-more-than-a-string)
6. [`RequestValidationError`](#6-requestvalidationerror)
7. [Error handling flow](#7-error-handling-flow)
8. [Extra: Custom handler for `RequestValidationError`](#8-extra-custom-handler-for-requestvalidationerror)
9. [Extra: Common mistakes](#9-extra-common-mistakes)
10. [Quick summary](#10-quick-summary)

---

## 1. Why do we need error handling?

Suppose the client sends:

```
GET /tasks/100
```

But task `100` **doesn't exist**.

❌ Instead of returning:

```json
null
```

✅ you should tell the frontend what went wrong:

```json
{
    "detail": "Task not found"
}
```

with the HTTP status:

```
404 Not Found
```

```mermaid
flowchart LR
    C["Client<br/>GET /tasks/100"] --> F[FastAPI]
    F --> E{"Task exists?"}
    E -->|Yes| OK["200 OK + task data"]
    E -->|No| ERR["404 Not Found<br/>{ 'detail': 'Task not found' }"]
```

> 📝 A good error response has **two parts**: the right **status code** (what kind of problem) and a clear **message** (what exactly went wrong).

---

## 2. `HTTPException`

`HTTPException` is the main tool for returning errors from your endpoint.

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

@app.get("/tasks/{task_id}")
def get_task(task_id: int):
    if task_id != 1:
        raise HTTPException(status_code=404, detail="Task not found")

    return {
        "task_id": 1,
        "title": "Learn FastAPI"
    }
```

| Argument | Meaning |
|----------|---------|
| `status_code` | The HTTP status code sent to the client (`404`, `400`, ...) |
| `detail` | The error message (or data) sent in the response body |

**Request**

```
GET /tasks/1
```

**Output (response)**: `200 OK`

```json
{
  "task_id": 1,
  "title": "Learn FastAPI"
}
```

**Request**

```
GET /tasks/50
```

**Output (response)**: `404 Not Found`

```json
{
  "detail": "Task not found"
}
```

> ⚠️ Use **`raise`**, not `return`. `raise HTTPException(...)` stops the function immediately. If you `return` it, FastAPI will treat it as normal data.

---

## 3. What happens internally?

Suppose the user sends:

```
GET /tasks/50
```

but only `task_id == 1` exists.

```mermaid
flowchart TD
    A["GET /tasks/50"] --> B["get_task(task_id=50)"]
    B --> C{"task_id != 1 ?"}
    C -->|Yes| D["raise HTTPException(404)"]
    D --> E["Function stops here"]
    E --> F["FastAPI catches the exception"]
    F --> G["Converts it to a JSON response"]
    G --> H["Client receives 404 + detail"]
```

The client receives:

```
404 Not Found
```

and

```json
{
  "detail": "Task not found"
}
```

> 💡 You don't write any `try/except` yourself. FastAPI catches `HTTPException` automatically and builds the response.

---

## 4. Important HTTP status codes

| Status | Meaning | Example |
|--------|---------|---------|
| `400` | **Bad Request** | Invalid request |
| `401` | **Unauthorized** | Login / token required |
| `403` | **Forbidden** | User doesn't have permission |
| `404` | **Not Found** | Task doesn't exist |
| `409` | **Conflict** | Email already exists |
| `422` | **Validation Error** | Invalid request data |
| `500` | **Internal Server Error** | Server-side problem |

```mermaid
flowchart LR
    S[Status code] --> A["4xx<br/>Client's mistake"]
    S --> B["5xx<br/>Server's mistake"]
    A --> A1["400, 401, 403, 404, 409, 422"]
    B --> B1["500"]
```

> 📝 **Rule of thumb:** `4xx` = the client did something wrong, `5xx` = the server has a problem.

Example of `409 Conflict`:

```python
@app.post("/users")
def create_user(email: str):
    if email == "kedar@example.com":      # already registered
        raise HTTPException(status_code=409, detail="Email already exists")
    return {"email": email}
```

---

## 5. `detail` can contain more than a string

`detail` is not limited to text. It can be a **dictionary** (or a list), so the frontend gets structured information.

```python
raise HTTPException(
    status_code=400,
    detail={
        "field": "priority",
        "message": "Priority must be between 1 and 5"
    }
)
```

**Output (response)**: `400 Bad Request`

```json
{
  "detail": {
    "field": "priority",
    "message": "Priority must be between 1 and 5"
  }
}
```

| `detail` type | When to use |
|---------------|-------------|
| `str` | Simple message: `"Task not found"` |
| `dict` | Extra info: which field failed and why |
| `list` | Multiple errors at once |

---

## 6. `RequestValidationError`

Suppose you have:

```python
from pydantic import BaseModel

class Task(BaseModel):
    title: str
    priority: int

@app.post("/tasks")
async def create_task(task: Task):
    return task
```

The frontend sends:

```json
{
    "title": "Learn FastAPI",
    "priority": "HIGH"
}
```

But the model says:

```python
priority: int
```

It expects an **integer**, so FastAPI detects the invalid request data and **internally raises**:

```
RequestValidationError
```

You don't raise it yourself. FastAPI does it **before your endpoint runs**.

**Output (response)**: `422 Unprocessable Entity`

```json
{
  "detail": [
    {
      "type": "int_parsing",
      "loc": ["body", "priority"],
      "msg": "Input should be a valid integer, unable to parse string as an integer",
      "input": "HIGH"
    }
  ]
}
```

`loc` tells you exactly **where** the problem is (`body` → `priority`).

### `HTTPException` vs `RequestValidationError`

| | `HTTPException` | `RequestValidationError` |
|---|-----------------|--------------------------|
| **Who raises it?** | **You**, inside your endpoint | **FastAPI**, automatically |
| **When?** | Your own logic fails (task missing, no permission) | Request data doesn't match the Pydantic model |
| **Status code** | You choose (`404`, `403`, ...) | Always `422` by default |
| **Your function runs?** | Yes, until the `raise` | ❌ No, it never starts |

---

## 7. Error handling flow

```mermaid
flowchart TD
    C[Client] --> R[FastAPI Request]
    R --> V{Validate Request}
    V -->|Valid| E[Your Endpoint]
    V -->|Invalid| RVE[RequestValidationError]
    RVE --> H[Exception Handler]
    H --> ER["Error Response (422)"]
    E --> OK["Response (200)"]
```

And inside your endpoint:

```mermaid
flowchart TD
    E[Your endpoint] --> A["Everything OK ──► 200"]
    E --> B["Task missing ──► HTTPException 404"]
    E --> C["Unauthorized ──► HTTPException 401"]
    E --> D["Forbidden ──► HTTPException 403"]
```

| Situation | What happens | Status |
|-----------|--------------|--------|
| Request data is invalid | `RequestValidationError` (raised by FastAPI) | `422` |
| Everything is OK | Endpoint returns normally | `200` |
| Task is missing | You `raise HTTPException` | `404` |
| User not logged in | You `raise HTTPException` | `401` |
| User has no permission | You `raise HTTPException` | `403` |

---

## 8. Extra: Custom handler for `RequestValidationError`

By default FastAPI returns its own `422` format. You can **change the response** by registering an exception handler:

```python
from fastapi import FastAPI, Request
from fastapi.encoders import jsonable_encoder
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

app = FastAPI()

@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request: Request, exc: RequestValidationError):
    return JSONResponse(
        status_code=422,
        content={
            "message": "Invalid request data",
            "errors": jsonable_encoder(exc.errors()),
        },
    )
```

**Output (response)** for `{"title": "Learn FastAPI", "priority": "HIGH"}`: `422`

```json
{
  "message": "Invalid request data",
  "errors": [
    {
      "type": "int_parsing",
      "loc": ["body", "priority"],
      "msg": "Input should be a valid integer, unable to parse string as an integer",
      "input": "HIGH"
    }
  ]
}
```

```mermaid
flowchart LR
    A[RequestValidationError] --> B["@app.exception_handler(...)"]
    B --> C["Your custom JSONResponse"]
```

> 💡 `@app.exception_handler(SomeError)` works for any exception type, so you can also create handlers for your own custom exceptions.

---

## 9. Extra: Common mistakes

| ❌ Mistake | ✅ Fix |
|-----------|--------|
| `return HTTPException(...)` | Use `raise HTTPException(...)` |
| Returning `null` / `{"error": ...}` with status `200` | Raise `HTTPException` with the correct status code |
| Using `400` for everything | Pick the right code: `404` not found, `409` conflict, `401`/`403` for auth |
| Confusing `401` and `403` | `401` = not logged in, `403` = logged in but not allowed |
| Different error messages in notes vs code (`"Task is not found"` vs `"Task not found"`) | Keep the message in code and in the example response the same |
| Trying to catch `RequestValidationError` inside the endpoint | It happens **before** the endpoint runs, so use `@app.exception_handler` |

---

## 10. Quick summary

| Concept | One-liner |
|---------|-----------|
| **Error handling** | Decide what the API returns when something goes wrong. |
| **`HTTPException`** | `raise HTTPException(status_code=..., detail=...)` to return an error. |
| **Status codes** | `4xx` = client error, `5xx` = server error. |
| **`404`** | Resource not found. |
| **`detail`** | Can be a string, dict, or list. |
| **`RequestValidationError`** | Raised automatically by FastAPI when body/query data is invalid → `422`. |
| **Exception handler** | `@app.exception_handler(...)` customizes the error response. |

> ⭐ **Rule of thumb:** *`raise HTTPException` for your own errors. FastAPI raises `RequestValidationError` for invalid input. Always send the right status code with a clear `detail`.*