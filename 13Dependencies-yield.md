# 🔄 FastAPI: Dependencies with `yield` (Resource Cleanup)

> A dependency using **`yield`** lets FastAPI run **setup code before** your endpoint executes and **cleanup code after** your endpoint finishes—ideal for managing resources like database connections, files, or network sessions.

---

## 📑 Table of Contents

1. [What Problem Does `yield` Solve?](#1-what-problem-does-yield-solve)
2. [`return` vs `yield`](#2-return-vs-yield)
3. [The Most Important Example: Database Connection](#3-the-most-important-example-database-connection)
4. [Full Request & Cleanup Flow](#4-full-request--cleanup-flow)
5. [Why `try` + `finally`?](#5-why-try--finally)
6. [The Three Phases of a `yield` Dependency](#6-the-three-phases-of-a-yield-dependency)
7. [`Annotated` Version (Recommended)](#7-annotated-version-recommended)
8. [Exact Execution Order Around `yield`](#8-exact-execution-order-around-yield)
9. [Extra: Testing in Swagger UI & Terminal Logs](#9-extra-testing-in-swagger-ui--terminal-logs)
10. [Extra: Common Mistakes](#10-extra-common-mistakes)
11. [Quick Summary](#11-quick-summary)

---

## 1. What Problem Does `yield` Solve?

Suppose your API needs a **database connection** for every request. You want four steps to happen reliably:

1. **Open** the database connection
2. **Give** that connection to your API endpoint
3. **Execute** database operations inside the endpoint
4. **Close** the connection afterward

```mermaid
flowchart TD
    A["1. Open Database"] --> B["2. Give DB to Endpoint"]
    B --> C["3. Endpoint Uses DB"]
    C --> D["4. Endpoint Finishes"]
    D --> E["5. Close Database"]
```

> 📝 If you forget to close connections after requests finish, your server will leak connections and eventually crash under load.

---

## 2. `return` vs `yield`

### 1. Using `return`

```python
def get_data():
    print("Start")
    return "Hello"
    print("End")   # Never executes!
```

`return` exits the function **immediately**. Any cleanup code written after `return` is completely unreachable.

### 2. Using `yield`

```python
def get_data():
    print("Start")
    yield "Hello"
    print("End")   # Runs after the endpoint finishes!
```

`yield` **pauses** the function, hands `"Hello"` to your endpoint, and **resumes** after the endpoint completes.

```mermaid
flowchart TD
    S["print('Start')"] --> Y["yield 'Hello'<br/>(pause dependency)"]
    Y --> E["Endpoint executes"]
    E --> F["Endpoint finishes"]
    F --> End["print('End')<br/>(resume dependency)"]
```

| Behavior | `return` | `yield` |
|----------|----------|---------|
| **Sends value to endpoint** | ✅ Yes | ✅ Yes |
| **Runs cleanup code afterward** | ❌ Never | ✅ Yes, after endpoint finishes |
| **Best for** | Simple values, query parsing, auth checks | Databases, file handles, HTTP clients |

> 💡 **Python note:** Calling `print(get_data())` directly in plain Python prints `<generator object get_data at ...>` because `yield` turns the function into a **generator**. FastAPI automatically drives that generator for you (calling `next()` before the endpoint and finishing it afterward).

---

## 3. The Most Important Example: Database Connection

```python
from fastapi import Depends, FastAPI

app = FastAPI()

def get_db():
    db = "Database Connection"
    print("Database opened")

    try:
        yield db
    finally:
        print("Database closed")

@app.get("/users/")
def get_users(db = Depends(get_db)):
    print("Using database")
    return {
        "message": "Users fetched"
    }
```

**Request**

```
GET /users/
```

**Output (response)**

```json
{
  "message": "Users fetched"
}
```

**Terminal Output (execution order)**

```
Database opened
Using database
Database closed
```

> ⚠️ **Fixed from the original notes:** Fixed the typo `"Database opend"` → `"Database opened"`, and aligned the route path (`/users/`) with the request flow diagram (`GET /users/`).

---

## 4. Full Request & Cleanup Flow

```mermaid
flowchart TD
    C1["Client<br/>GET /users/"] --> F["FastAPI receives request"]
    F --> D["Sees Depends(get_db)"]
    D --> G["Calls get_db()"]
    G --> O["Prints: Database opened"]
    O --> Y["yield db"]
    Y --> EP["Runs get_users(db)"]
    EP --> U["Prints: Using database"]
    U --> R["Generates JSON response"]
    R --> Fin["finally block runs"]
    Fin --> Cl["Prints: Database closed"]
    Cl --> C2["Response sent to Client"]
```

---

## 5. Why `try` + `finally`?

In real apps, `get_db()` opens a real database session (for example, `DBSession()` from SQLAlchemy or your database module):

```python
from dtos import DBSession

def get_db():
    db = DBSession()
    try:
        yield db
    finally:
        db.close()
```

You wrap `yield db` inside `try ... finally` because you want **`Open DB → Use DB → Close DB` to happen even if the endpoint crashes**.

### What happens when an endpoint raises an error?

```python
@app.get("/users/")
def get_users(db = Depends(get_db)):
    raise Exception("Something went wrong")
```

Even though `get_users` throws an exception, Python **guarantees** the `finally` block executes:

```mermaid
flowchart TD
    A["get_db() starts"] --> B["Open DB"]
    B --> C["yield db"]
    C --> D["get_users(db) runs"]
    D --> E["ERROR ❌<br/>Exception raised"]
    E --> F["finally block still executes"]
    F --> G["db.close() ✅"]
```

Without `try ... finally`, an exception in the endpoint would skip `db.close()` and leave the database connection hanging open.

---

## 6. The Three Phases of a `yield` Dependency

```mermaid
flowchart LR
    P1["Before yield<br/>Preparation (open DB)"] --> P2["yield db<br/>Give resource to endpoint"] --> P3["After yield / finally<br/>Cleanup (close DB)"]
```

| Phase | Code Location | Responsibility |
|-------|---------------|----------------|
| **1. Preparation** | Before `yield` | Open connection, acquire lock, start transaction |
| **2. Injection** | `yield db` | Hand the resource to the endpoint |
| **3. Cleanup** | Inside `finally` (after `yield`) | Close connection, release lock, free memory |

---

## 7. `Annotated` Version (Recommended)

Using `Annotated` gives you clean type hints and a reusable dependency alias:

```python
from typing import Annotated
from fastapi import Depends, FastAPI
from dtos import DBSession

app = FastAPI()

def get_db():
    db = DBSession()
    try:
        yield db
    finally:
        db.close()

DBDep = Annotated[DBSession, Depends(get_db)]

@app.get("/users/")
def get_users(db: DBDep):
    return {
        "status": "Users fetched"
    }
```

```mermaid
flowchart LR
    V["db"] --> T["Type: DBSession"]
    V --> D["Dependency: Depends(get_db)"]
```

> ⚠️ **Fixed from the original notes:**
> 1. Changed `Annotated[dict, Depends(get_db)]` to `Annotated[DBSession, Depends(get_db)]` because `get_db()` yields a `DBSession` object, not a `dict`.
> 2. Added the missing `from dtos import DBSession` import.
> 3. Fixed the typo `"Uset Fetched"` → `"Users fetched"`.

---

## 8. Exact Execution Order Around `yield`

Trace all five steps with print statements:

```python
from fastapi import Depends, FastAPI
from dtos import DBSession

app = FastAPI()

def get_db():
    print("1. Open DB")
    db = DBSession()

    try:
        print("2. Before yield")
        yield db
        print("4. After yield")
    finally:
        print("5. Close DB")
        db.close()

@app.get("/users/")
def users(db = Depends(get_db)):
    print("3. Endpoint")
    return {"message": "success"}
```

**Terminal Output (normal request)**

```
1. Open DB
2. Before yield
3. Endpoint
4. After yield
5. Close DB
```

```mermaid
flowchart TD
    S1["1. Open DB"] --> S2["2. Before yield"]
    S2 --> Y["yield db"]
    Y --> S3["3. Endpoint runs"]
    S3 --> Res["Response generated"]
    Res --> S4["4. After yield"]
    S4 --> S5["5. Close DB (finally)"]
```

> 📝 **Subtle detail:** If step **3 (Endpoint)** raises an exception, step **4 (`After yield`)** is **skipped**, while step **5 (`Close DB` inside `finally`)** still runs. Always put mandatory cleanup inside `finally`!

---

## 9. Extra: Testing in Swagger UI & Terminal Logs

Run the server:

```bash
fastapi dev main.py
# or: uvicorn main:app --reload
```

Open **http://127.0.0.1:8000/docs**.

```mermaid
flowchart LR
    A["Open /docs"] --> B["Pick GET /users/"]
    B --> C["Click Try it out → Execute"]
    C --> D["See JSON response in browser"]
    D --> E["Check terminal logs for 1 → 5 order"]
```

---

## 10. Extra: Common Mistakes

| ❌ Mistake | ✅ Fix |
|-----------|--------|
| Putting cleanup code after `return` | Use `yield` instead of `return` |
| Writing cleanup after `yield` without `try ... finally` | Always wrap `yield` in `try: yield db` + `finally: db.close()` |
| Yielding more than once in a dependency | Only `yield` **once** per dependency function |
| Wrong type inside `Annotated[dict, Depends(get_db)]` | Match the yielded type: `Annotated[DBSession, Depends(get_db)]` |
| Expecting `print(get_db())` to run the body | `get_db()` returns a generator; FastAPI runs it automatically per request |

---

## 11. Quick Summary

| Concept | One-liner |
|---------|-----------|
| **`yield` dependency** | Pauses to hand a resource to the endpoint, then resumes to clean it up. |
| **Before `yield`** | Setup / preparation code (open DB, allocate resource). |
| **At `yield`** | Injects the resource into the route function. |
| **`finally` (after `yield`)** | Guaranteed cleanup (close DB), even if the endpoint raises an error. |
| **`Annotated[DBSession, Depends(get_db)]`** | Clean, reusable type hint linking the resource type to its dependency. |

> ⭐ **Rule of thumb:** *Before `yield` = open it. `yield` = use it. `finally` = always close it.*