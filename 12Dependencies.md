# 🧩 FastAPI: Dependencies & `Depends()`

> A **dependency** is a reusable helper function (without an `@app.get(...)` decorator) that accepts the exact same request parameters (query params, headers, cookies, etc.) as a normal route. FastAPI uses **`Depends()`** and **`Annotated`** to share that logic across multiple endpoints automatically.

---

## 📑 Table of Contents

1. [What is a Dependency?](#1-what-is-a-dependency)
2. [How Dependencies Work](#2-how-dependencies-work)
3. [Complete FastAPI Example](#3-complete-fastapi-example)
4. [Example with Required Parameters](#4-example-with-required-parameters)
5. [Very Important: Don't Call the Function Yourself](#5-very-important-dont-call-the-function-yourself)
6. [Request Flow Step-by-Step](#6-request-flow-step-by-step)
7. [What is `Annotated`?](#7-what-is-annotated)
8. [Old Style vs New Style (`Annotated`)](#8-old-style-vs-new-style-annotated)
9. [Extra: Testing in Swagger UI](#9-extra-testing-in-swagger-ui)
10. [Extra: Common Mistakes](#10-extra-common-mistakes)
11. [Quick Summary](#11-quick-summary)

---

## 1. What is a Dependency?

Think of a dependency as a **reusable path operation function without the route decorator** (no `@app.get("/some-path")`).

It has the same shape and structure as your normal endpoint functions:
- It can accept **query parameters, path parameters, headers, cookies, or request bodies**.
- It can **return anything you want** (a `dict`, a Pydantic model, a database session, a user object, etc.).

```mermaid
flowchart LR
    D["Dependency Function<br/>(No @app.get decorator)"] --> E1["GET /users/"]
    D --> E2["GET /items/"]
    D --> E3["GET /orders/"]
```

> 📝 Instead of copy-pasting the same parameters and logic across every endpoint, you write the function **once** and plug it in wherever you need it.

---

## 2. How Dependencies Work

You wire a dependency into an endpoint using FastAPI's **`Depends()`** together with Python's **`Annotated`**:

```python
from typing import Annotated
from fastapi import Depends, FastAPI

def common_parameters(q: str | None = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}

CommonsDep = Annotated[dict, Depends(common_parameters)]
```

In this dependency, FastAPI automatically expects three **optional query parameters**:

| Parameter | Type | Default | Meaning |
|-----------|------|---------|---------|
| `q` | `str \| None` | `None` | Optional search query string |
| `skip` | `int` | `0` | Optional number of records to skip |
| `limit` | `int` | `100` | Optional max number of records to return |

When a request hits any endpoint using `CommonsDep`, FastAPI extracts `q`, `skip`, and `limit` from the URL query string, runs `common_parameters`, and passes the returned dictionary into your endpoint.

---

## 3. Complete FastAPI Example

```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

def common_parameters(q: str | None = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}

CommonsDep = Annotated[dict, Depends(common_parameters)]

@app.get("/users/")
async def get_users(commons: CommonsDep):
    return commons

@app.get("/items/")
async def get_items(commons: CommonsDep):
    return commons
```

**Request 1 (with query parameters)**

```
GET /users/?q=kedar&skip=10&limit=20
```

**Output (response)**

```json
{
  "q": "kedar",
  "skip": 10,
  "limit": 20
}
```

**Request 2 (different endpoint, same dependency)**

```
GET /items/?q=python&skip=10&limit=20
```

**Output (response)**

```json
{
  "q": "python",
  "skip": 10,
  "limit": 20
}
```

**Request 3 (using default values)**

```
GET /items/
```

**Output (response)**

```json
{
  "q": null,
  "skip": 0,
  "limit": 100
}
```

---

## 4. Example with Required Parameters

Dependencies follow the exact same **required vs optional** rules as normal endpoints. Parameters with no default value become **required**:

```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

def common_property(id: int, name: str, price: int):
    return {
        "id": id,
        "name": name,
        "price": price,
    }

CommonDep = Annotated[dict, Depends(common_property)]

@app.get("/user/")
async def get_user(common: CommonDep):
    return common

@app.get("/item/")
async def get_product(common: CommonDep):
    return common
```

**Request**

```
GET /item/?id=101&name=Laptop&price=75000
```

**Output (response)**

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 75000
}
```

If any required query parameter (`id`, `name`, or `price`) is missing, FastAPI automatically returns a **`422 Unprocessable Entity`** validation error.

> ⚠️ **Fixed from the original notes:**
> 1. The original `Commonproperty` function returned `"name": str` and `"price": int` (the Python type objects instead of the variable values `name` and `price`), which causes a JSON serialization error.
> 2. The alias was defined as `CommonDep`, but the routes referenced `CommonsDep` (which raises a `NameError`).
> 3. The example URLs `?q=kedar&skip=10&limit=202` belonged to `common_parameters`; for `common_property`, the URL must supply `id`, `name`, and `price`.

---

## 5. Very Important: Don't Call the Function Yourself

Always pass the **function reference** to `Depends()` **without parentheses `()`**. FastAPI calls it for you when each request arrives.

❌ **Wrong:**

```python
Depends(common_property())   # Calls the function immediately at startup!
```

✅ **Correct:**

```python
Depends(common_property)     # Passes the function to FastAPI to call per request
```

```mermaid
flowchart TD
    A["Depends(common_property)"] --> B["FastAPI stores the function reference"]
    B --> C["HTTP request arrives"]
    C --> D["FastAPI calls common_property(...)"]
    D --> E["Gets returned result"]
    E --> F["Injects result into your endpoint"]
```

---

## 6. Request Flow Step-by-Step

Suppose the client sends:

```
GET /items/?q=python&skip=10&limit=20
```

Here is everything FastAPI does behind the scenes:

```mermaid
flowchart TD
    C["Client<br/>GET /items/?q=python&skip=10&limit=20"] --> F["FastAPI receives request"]
    F --> D["Sees Depends(common_parameters)"]
    D --> X["Extracts query params:<br/>q = 'python', skip = 10, limit = 20"]
    X --> Call["Calls common_parameters(q='python', skip=10, limit=20)"]
    Call --> Ret["Returns dict:<br/>{'q': 'python', 'skip': 10, 'limit': 20}"]
    Ret --> EP["Passes dict as commons to get_items(commons)"]
    EP --> Res["JSON Response sent to Client"]
```

---

## 7. What is `Annotated`?

```python
from typing import Annotated

commons: Annotated[dict, Depends(common_parameters)]
```

Think of `Annotated` as saying:

> **"This variable has this Python type, plus some extra metadata."**

### Example 1: General pattern

```python
name: Annotated[str, something]
```

```mermaid
flowchart LR
    V["name"] --> T["Type: str"]
    V --> M["Extra metadata: something"]
```

### Example 2: With FastAPI `Depends()`

```python
commons: Annotated[dict, Depends(common_parameters)]
```

```mermaid
flowchart LR
    V["commons"] --> T["Type: dict"]
    V --> M["Dependency: Depends(common_parameters)"]
```

You can also save it into a reusable type alias so you don't repeat `Annotated[...]` in every route:

```python
CommonsDep = Annotated[dict, Depends(common_parameters)]
```

---

## 8. Old Style vs New Style (`Annotated`)

### 1. Older / non-`Annotated` style

```python
from fastapi import Depends, FastAPI

app = FastAPI()

def common_parameters(q: str | None = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}

@app.get("/items/")
async def read_item(common: dict = Depends(common_parameters)):
    return common
```

### 2. New style (`Annotated` — Recommended)

```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

async def common_info(id: int, name: str, price: int):
    return {
        "id": id,
        "name": name,
        "price": price,
    }

CommonDep = Annotated[dict, Depends(common_info)]

@app.get("/user/")
async def get_user(common: CommonDep):
    return common

@app.get("/item/")
async def get_product(common: CommonDep):
    return common
```

> ⚠️ **Fixed from the original notes:** Added the missing `Depends` import and `@app.get("/items/")` decorator in the old-style example, and added the missing `@app.get("/item/")` decorator above `get_product` in the new-style example.

### Why prefer `Annotated`?

| Feature | Old Style (`= Depends(...)`) | New Style (`Annotated[..., Depends(...)]`) |
|---------|------------------------------|--------------------------------------------|
| **Reusable alias** | ❌ Must repeat `= Depends(...)` everywhere | ✅ Define `CommonsDep` once and reuse |
| **Default values** | ❌ Conflicts with normal Python default values | ✅ Keeps metadata separate from defaults |
| **Type checkers & IDEs** | ⚠️ Sometimes confused by `= Depends(...)` | ✅ Clean standard Python type hints |
| **FastAPI docs status** | Supported (legacy) | ✅ Official recommended style |

---

## 9. Extra: Testing in Swagger UI

Run your app:

```bash
fastapi dev main.py
# or: uvicorn main:app --reload
```

Open **http://127.0.0.1:8000/docs**.

```mermaid
flowchart LR
    A["Open /docs"] --> B["Pick GET /items/ or GET /users/"]
    B --> C["Click Try it out"]
    C --> D["Enter q, skip, limit"]
    D --> E["Execute"]
    E --> F["Inspect JSON response + status code"]
```

> 💡 Notice that Swagger UI automatically displays the dependency's parameters (`q`, `skip`, `limit`) directly under every endpoint that uses `CommonsDep`.

---

## 10. Extra: Common Mistakes

| ❌ Mistake | ✅ Fix |
|-----------|--------|
| Calling the function inside `Depends(common_property())` | Pass the function name without parentheses: `Depends(common_property)` |
| Returning types (`"name": str`) instead of values | Return the actual parameter variables (`"name": name`) |
| Forgetting the `@app.get(...)` decorator on a second route | Every endpoint function needs its own route decorator |
| Mismatched alias names (`CommonDep` vs `CommonsDep`) | Keep the type alias name consistent across definitions and routes |
| Forgetting to import `Depends` or `Annotated` | Import `Depends` from `fastapi` and `Annotated` from `typing` |

---

## 11. Quick Summary

| Concept | One-liner |
|---------|-----------|
| **Dependency** | A reusable helper function (no route decorator) that extracts and processes request data. |
| **`Depends(fn)`** | Tells FastAPI to run `fn` on each request and inject its return value into the endpoint. |
| **No parentheses** | Always write `Depends(fn)`, never `Depends(fn())`. |
| **`Annotated[T, Depends(fn)]`** | Attaches the dependency metadata cleanly to type `T`. |
| **Type alias (`CommonsDep`)** | Saves `Annotated[...]` in a variable so multiple routes can reuse it in one word. |

> ⭐ **Rule of thumb:** *Write shared request logic once as a plain function, wrap it in `Annotated[..., Depends(fn)]`, and let FastAPI inject it wherever it's needed.*