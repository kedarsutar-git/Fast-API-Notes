# 🚀 FastAPI: Lifespan Events

> A **lifespan event** runs setup code **once when your FastAPI app starts** (before handling any requests) and cleanup code **once when the app shuts down**. It is the official way to manage shared, application-wide resources like ML models, database connection pools, and HTTP or Redis clients.

> 📖 **Official docs:** [FastAPI Lifespan Events](https://fastapi.tiangolo.com/advanced/events/)

---

## 📑 Table of Contents

1. [What is a Lifespan Event?](#1-what-is-a-lifespan-event)
2. [Basic Lifespan Pattern](#2-basic-lifespan-pattern)
3. [Understanding `yield` in Lifespan](#3-understanding-yield-in-lifespan)
4. [Real-World Example: Machine Learning Model](#4-real-world-example-machine-learning-model)
5. [Real-World Example: Database Connection Pool](#5-real-world-example-database-connection-pool)
6. [Why `@asynccontextmanager`?](#6-why-asynccontextmanager)
7. [Lifespan vs Dependencies](#7-lifespan-vs-dependencies)
8. [Old `on_event` vs New `lifespan`](#8-old-on_event-vs-new-lifespan)
9. [Important Detail: Startup Runs Before Requests](#9-important-detail-startup-runs-before-requests)
10. [The Most Important Template to Remember](#10-the-most-important-template-to-remember)
11. [Extra: Testing Startup & Shutdown Logs](#11-extra-testing-startup--shutdown-logs)
12. [Extra: Common Mistakes](#12-extra-common-mistakes)
13. [Quick Summary](#13-quick-summary)

---

## 1. What is a Lifespan Event?

Lifespan code wraps the **entire lifecycle** of your FastAPI application:

```mermaid
flowchart TD
    A["Server starts"] --> B["Code BEFORE yield<br/>(runs once before accepting requests)"]
    B --> C["Endpoints handle many requests"]
    C --> D["Code AFTER yield<br/>(runs once during shutdown)"]
    D --> E["Server stops"]
```

Use lifespan for **expensive resources shared across many requests**:
- A **database connection pool**
- A **machine-learning model** loaded into memory
- An **HTTP client** (`httpx.AsyncClient`) or **Redis client**
- A **message-queue connection**

> 📝 Avoid loading heavy shared resources at module top level if they should only be initialized when the server actually starts. Lifespan also gives every resource a matching place to be cleaned up on shutdown.

---

## 2. Basic Lifespan Pattern

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    print("Application starting...")

    yield

    # Shutdown
    print("Application shutting down...")

app = FastAPI(lifespan=lifespan)
```

Think of `yield` as the **boundary** between startup and shutdown:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # BEFORE yield → Startup code
    yield
    # AFTER yield → Shutdown code
```

> ⚠️ **Fixed from the original notes:**
> 1. Fixed typos (`# Statup` → `# Startup`, `"shutting dewn.."` → `"shutting down..."`).
> 2. Added the required `app: FastAPI` parameter to the boundary example (`async def lifespan(app: FastAPI):`). FastAPI always passes `app` when calling `lifespan`—omitting it raises a `TypeError` at startup.

---

## 3. Understanding `yield` in Lifespan

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    print("START")
    yield
    print("STOP")

app = FastAPI(lifespan=lifespan)
```

```mermaid
flowchart TD
    A["FastAPI starts"] --> B["print('START')"]
    B --> C["yield (pause lifespan)"]
    C --> D["Application runs & handles requests"]
    D --> E["Application stops (Ctrl+C / SIGTERM)"]
    E --> F["print('STOP')"]
```

Unlike a `yield` dependency (which runs on **every single request**), `lifespan` runs **only once** for the entire lifetime of the server process.

---

## 4. Real-World Example: Machine Learning Model

Loading an ML model on every request is slow and wastes RAM. With `lifespan`, you load it **once at startup**, reuse it across all requests, and release memory at shutdown:

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

ml_models = {}

def load_model():
    print("Loading model...")
    return "MY ML MODEL"

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: load the ML model once
    ml_models["model"] = load_model()

    yield

    # Shutdown: clean up ML models and release resources
    ml_models.clear()

app = FastAPI(lifespan=lifespan)

@app.get("/predict")
async def predict():
    model = ml_models["model"]
    return {
        "model": model,
        "prediction": "Cat",
    }
```

**Request**

```
GET /predict
```

**Output (response)**

```json
{
  "model": "MY ML MODEL",
  "prediction": "Cat"
}
```

### Workflow

```mermaid
flowchart TD
    S["FastAPI starts"] --> L["lifespan() runs"]
    L --> LM["load_model()"]
    LM --> Mem["Model loaded in memory"]
    Mem --> Y["yield"]
    Y --> Run["Application running"]
    Run --> R1["Request 1"]
    Run --> R2["Request 2"]
    Run --> R3["Request 3"]
    R1 & R2 & R3 --> Same["All reuse the SAME ML model"]
    Same --> Stop["Application stops"]
    Stop --> Clr["ml_models.clear()"]
```

> ⚠️ **Fixed from the original notes:** Standardized the dictionary name to `ml_models` across both the code and the cleanup step (the original notes mixed `ml_model` in code with `ml_models.clear()` in the workflow diagram).

---

## 5. Real-World Example: Database Connection Pool

You can attach shared objects directly to **`app.state`** instead of using global dictionaries:

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: create connection pool once
    app.state.db_pool = await create_db_pool()

    yield

    # Shutdown: close connection pool cleanly
    await app.state.db_pool.close()

app = FastAPI(lifespan=lifespan)

@app.get("/health")
async def health_check(request: Request):
    pool = request.app.state.db_pool
    return {"db_connected": pool is not None}
```

```mermaid
flowchart TD
    A["START"] --> B["Create DB pool (app.state.db_pool)"]
    B --> C["Application handles requests"]
    C --> D["Requests reuse DB pool"]
    D --> E["STOP"]
    E --> F["Close DB pool"]
```

> 💡 `create_db_pool()` here represents an async pool initializer from your database driver (such as `asyncpg.create_pool(...)` or SQLAlchemy's async engine).

---

## 6. Why `@asynccontextmanager`?

`@asynccontextmanager` (from Python's standard `contextlib` module) converts your `async def` generator function (one that uses `yield`) into an **async context manager**. FastAPI then enters it at startup and exits it at shutdown.

```mermaid
flowchart TD
    A["@asynccontextmanager"] --> B["Converts async generator into<br/>an Async Context Manager"]
    B --> C["FastAPI enters context at startup"]
    C --> D["Code before yield → Startup"]
    D --> E["Code after yield → Shutdown"]
```

---

## 7. Lifespan vs Dependencies

Both use `yield` for setup and cleanup, but they operate at **completely different scopes**:

### Dependency (`Depends()`) — Request-Level

```mermaid
flowchart LR
    R["Single Request"] --> D["Dependency"] --> E["Endpoint"] --> Res["Response"]
```

Used for:
- Authentication & authorization (current user)
- Per-request database sessions
- Query/header validation and request-specific resources

### Lifespan (`lifespan=`) — Application-Level

```mermaid
flowchart LR
    S["App Starts"] --> LS["Lifespan Startup"] --> M["Many Requests"] --> LD["Lifespan Shutdown"] --> E["App Stops"]
```

Used for:
- Machine learning models
- Database connection pools
- Redis / HTTP clients and shared resources
- Application initialization & final cleanup

### Side-by-Side Comparison

| Aspect | Dependency | Lifespan |
|--------|------------|----------|
| **Scope** | Request-level | Application-level |
| **When it runs** | On every matching request | Once at startup & once at shutdown |
| **How it's wired** | `Depends(...)` | `FastAPI(lifespan=lifespan)` |
| **Auth / User** | ✅ Current user | ❌ Not request-specific |
| **Database** | Per-request DB session | Shared DB connection pool |
| **Heavy objects** | ❌ Too slow per request | ✅ ML models, clients, caches |

---

## 8. Old `on_event` vs New `lifespan`

### 1. Old style (Deprecated)

```python
from fastapi import FastAPI

app = FastAPI()

@app.on_event("startup")
async def startup():
    print("Starting")

@app.on_event("shutdown")
async def shutdown():
    print("Stopping")
```

### 2. New style (`lifespan` — Recommended)

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    print("Starting")
    yield
    print("Stopping")

app = FastAPI(lifespan=lifespan)
```

> ⚠️ **Fixed from the original notes:** The legacy FastAPI decorator is `@app.on_event("startup")` / `@app.on_event("shutdown")`, not `@app.event(...)` (which raises an `AttributeError`). Also added `app = FastAPI()` so the snippet is complete.

| Feature | `@app.on_event(...)` | `lifespan` |
|---------|----------------------|------------|
| **Status** | ⚠️ Deprecated | ✅ Officially recommended |
| **Shared state between startup & shutdown** | ❌ Needs global variables | ✅ Local variables stay in scope around `yield` |
| **Clean resource pairing** | Split across two separate functions | ✅ Setup and teardown sit in one function |

---

## 9. Important Detail: Startup Runs Before Requests

FastAPI **does not accept any incoming HTTP requests** until everything **before `yield`** has finished executing.

```mermaid
flowchart TD
    A["Server starts"] --> B["lifespan startup begins"]
    B --> C["Load ML model"]
    C --> D["Connect DB pool / Redis"]
    D --> E["yield reached"]
    E --> F["READY ✅"]
    F --> G["Now accepts HTTP requests"]
```

> 📝 This guarantees your endpoints will never receive a request while `ml_models["model"]` or `app.state.db_pool` is still uninitialized.

---

## 10. The Most Important Template to Remember

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    # =========================
    # STARTUP
    # =========================
    print("Application starting...")

    # Load shared resources
    # app.state.model = load_model()
    # app.state.db_pool = await create_database_pool()
    # app.state.redis = await create_redis_client()

    yield

    # =========================
    # SHUTDOWN
    # =========================
    print("Application shutting down...")

    # Release shared resources
    # app.state.model = None
    # await app.state.db_pool.close()
    # await app.state.redis.close()

app = FastAPI(lifespan=lifespan)
```

```mermaid
flowchart TD
    F["FASTAPI"] --> Start["Application Start"]
    Start --> LF["lifespan()"]
    LF --> Up["STARTUP CODE<br/>Load resources"]
    Up --> Y["yield"]
    Y --> Run["Application Running"]
    Run --> R1["Request 1"]
    Run --> R2["Request 2"]
    Run --> R3["Request 3"]
    R1 & R2 & R3 --> Stop["Application Stop"]
    Stop --> Down["SHUTDOWN CODE<br/>Cleanup resources"]
    Down --> End["STOP"]
```

---

## 11. Extra: Testing Startup & Shutdown Logs

Run your app:

```bash
fastapi dev main.py
# or: uvicorn main:app --reload
```

```mermaid
flowchart LR
    A["Run server"] --> B["See 'Application starting...' in terminal"]
    B --> C["Send requests via /docs or curl"]
    C --> D["Press Ctrl+C to stop server"]
    D --> E["See 'Application shutting down...' in terminal"]
```

> 💡 When writing automated tests with `TestClient`, wrap it in a `with` statement (`with TestClient(app) as client:`) so FastAPI actually triggers the `lifespan` startup and shutdown events.

---

## 12. Extra: Common Mistakes

| ❌ Mistake | ✅ Fix |
|-----------|--------|
| Forgetting `@asynccontextmanager` above `lifespan` | Always decorate `async def lifespan(app: FastAPI):` with `@asynccontextmanager` |
| Defining `async def lifespan():` without `app: FastAPI` | Always accept `app: FastAPI` as the parameter |
| Passing `FastAPI(lifespan=lifespan())` with parentheses | Pass the function reference without calling it: `FastAPI(lifespan=lifespan)` |
| Mixing `@app.on_event(...)` and `lifespan=` in the same app | Use `lifespan=` only—if `lifespan` is set, `on_event` handlers are ignored |
| Using `@app.event("startup")` | The old decorator was `@app.on_event("startup")` (now replaced by `lifespan`) |
| Loading a heavy ML model inside a route or `Depends()` | Load it once inside `lifespan` before `yield` |

---

## 13. Quick Summary

| Concept | One-liner |
|---------|-----------|
| **Lifespan event** | Runs once at app startup (before `yield`) and once at app shutdown (after `yield`). |
| **`@asynccontextmanager`** | Turns the `async def` generator into an async context manager FastAPI can manage. |
| **Before `yield`** | Startup code—completes before the server accepts any requests. |
| **After `yield`** | Shutdown code—closes pools, clients, and frees memory cleanly. |
| **`app.state`** | Built-in place to store shared lifespan resources without global variables. |
| **Lifespan vs `Depends()`** | Lifespan = app-wide shared resources; `Depends()` = per-request logic and sessions. |

> ⭐ **Rule of thumb:** *Shared by the whole app? Put it in `lifespan`. Needed per request? Put it in `Depends()`.*