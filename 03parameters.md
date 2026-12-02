# 🛣️ FastAPI: Path Parameters & Query Parameters

> Notes on how to read values from the URL in FastAPI: **path parameters** (identify *which* resource) and **query parameters** (filter, search, paginate), how FastAPI tells them apart, and how to combine them.

---

## 📑 Table of Contents

1. [Anatomy of a URL](#1-anatomy-of-a-url)
2. [Path Parameters](#2-path-parameters)
3. [Why use Path Parameters?](#3-why-use-path-parameters)
4. [Multiple Path Parameters](#4-multiple-path-parameters)
5. [Query Parameters](#5-query-parameters)
6. [How does FastAPI know which is which?](#6-how-does-fastapi-know-which-is-which)
7. [Path + Query together](#7-path--query-together)
8. [Path vs Query: when to use which](#8-path-vs-query-when-to-use-which)
9. [Practical example: product lookup](#9-practical-example-product-lookup)
10. [Extra: Validation and automatic errors](#10-extra-validation-and-automatic-errors)
11. [Extra: Common mistakes](#11-extra-common-mistakes)
12. [Quick summary](#12-quick-summary)

---

## 1. Anatomy of a URL

```
http://localhost:8000/users/101?q=python&limit=5
└──────────┬─────────┘└──┬───┘└─┬─┘ └─────┬──────┘
        host           path   path   query string
                              param  (key=value pairs)
```

```mermaid
flowchart LR
    U["/users/101?q=python&limit=5"] --> P["Path<br/>/users/101"]
    U --> Q["Query string<br/>?q=python&limit=5"]
    P --> PP["101 → path parameter<br/>(which resource?)"]
    Q --> QP["q, limit → query parameters<br/>(how do I want it?)"]
```

---

## 2. Path Parameters

A **path parameter** is a value that is part of the URL path.

Example:

```
/users/101
```

Here, `101` is part of the path and can represent the user's ID.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"Userid": user_id}
```

```mermaid
sequenceDiagram
    participant C as Client
    participant F as FastAPI
    C->>F: GET /users/101
    Note over F: Route: /users/{user_id}<br/>user_id = 101 (converted to int)
    F-->>C: {"Userid": 101}
```

---

## 3. Why use Path Parameters?

Path parameters are normally used when **identifying a specific resource**.

```
/users/101
/products/500
/orders/2001
/videos/123
```

> 🧠 Think: **"Which exact resource do I want?"**

---

## 4. Multiple Path Parameters

You can have more than one placeholder in the path:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}/items/{item_id}")
def get_items(user_id: int, item_id: int):
    return {
        "user_id": user_id,
        "item_id": item_id
    }
```

Request: `GET /users/7/items/42`

```mermaid
flowchart LR
    R["/users/7/items/42"] --> A["user_id = 7"]
    R --> B["item_id = 42"]
    A & B --> O["{ 'user_id': 7, 'item_id': 42 }"]
```

---

## 5. Query Parameters

A **query parameter** comes after `?` in the URL. Query parameters are **key-value pairs separated by `&`**.

```
/items/?skip=0&limit=10
```

`skip` and `limit` are query parameters.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items/")
def get_items(skip: int = 0, limit: int = 13):
    return {
        "skip": skip,
        "limit": limit
    }
```

Request:

```
GET /items/?skip=20&limit=5
```

Response:

```json
{ "skip": 20, "limit": 5 }
```

If the client sends nothing (`GET /items/`), the **default values** are used: `skip=0`, `limit=13`.

```mermaid
flowchart TD
    R["GET /items/?skip=20&limit=5"] --> S["skip = 20"]
    R --> L["limit = 5"]
    N["GET /items/ (no query)"] --> D["skip = 0, limit = 13<br/>(defaults)"]
```

> 🧠 Think: **"How do I want the data?"** (filter, search, sort, paginate)

---

## 6. How does FastAPI know which is which?

```python
@app.get("/items/{item_id}")
async def get_item(
    item_id: int,
    q: str | None = None
):
    ...
```

FastAPI looks at the **URL template**:

| Parameter | Is it inside `{ }` in the path? | Type |
|-----------|--------------------------------|------|
| `item_id` | ✅ Yes, `/items/{item_id}` | **Path parameter** |
| `q` | ❌ No | **Query parameter** |

```mermaid
flowchart TD
    A[Function parameter] --> B{"Name appears in the<br/>path as {name}?"}
    B -->|Yes| C[Path parameter]
    B -->|No| D{Has a default value<br/>or is Optional?}
    D -->|Yes| E["Optional query parameter"]
    D -->|No| F["Required query parameter"]
```

---

## 7. Path + Query together

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}")
def get_user(user_id: int, q: str | None = None):
    return {
        "user_id": user_id,
        "search": q
    }
```

Request:

```
GET /users/101?q=python
```

FastAPI interprets it as:

```mermaid
flowchart LR
    R["GET /users/101?q=python"] --> P["Path parameter<br/>user_id = 101"]
    R --> Q["Query parameter<br/>q = 'python'"]
    P & Q --> O["Response"]
```

Response:

```json
{
  "user_id": 101,
  "search": "python"
}
```

---

## 8. Path vs Query: when to use which

| | Path parameter | Query parameter |
|---|---|---|
| Position | Inside the path: `/users/101` | After `?`: `?q=python` |
| Purpose | **Identify** a specific resource | **Modify / filter** the result |
| Required? | Always required | Usually optional (has default) |
| Examples | `/products/500`, `/orders/2001` | `?skip=0&limit=10`, `?search=phone`, `?sort=price` |
| Ask yourself | "Which exact resource?" | "How do I want it?" |

---

## 9. Practical example: product lookup

Your `mockData.py` holds a list of product dictionaries:

```python
# mockData.py
products = [
    {"id": 1, "name": "Laptop", "price": 55000},
    {"id": 2, "name": "Phone",  "price": 20000},
    {"id": 3, "name": "Watch",  "price": 5000},
]
```

Looking up a product by `id`:

```python
from fastapi import FastAPI
from mockData import products

app = FastAPI()

@app.get("/products/{id}")
def get_product(id: int):
    for one_product in products:
        if one_product.get("id") == id:
            return one_product

    return {"Status": "Product is not found"}
```

```mermaid
flowchart TD
    R["GET /products/2"] --> L[Loop through products]
    L --> C{"product['id'] == 2 ?"}
    C -->|Yes| F["Return that product"]
    C -->|No, keep looping| L
    L -->|End of list| N["Return 'Product is not found'"]
```

> 📝 **Note:** a function only becomes an endpoint when it has a route decorator like `@app.get(...)`. Without it, FastAPI never calls the function.

### ⭐ Better version: return a real 404

Returning `{"Status": "..."}` still sends HTTP **200 OK**, which tells the client "success". Use `HTTPException` so the status code is correct:

```python
from fastapi import FastAPI, HTTPException
from mockData import products

app = FastAPI()

@app.get("/products/{product_id}")
def get_product(product_id: int):
    for one_product in products:
        if one_product["id"] == product_id:
            return one_product
    raise HTTPException(status_code=404, detail="Product not found")
```

### ⭐ Path + Query together: search products

```python
@app.get("/products/")
def list_products(
    search: str | None = None,
    max_price: int | None = None,
    skip: int = 0,
    limit: int = 10,
):
    result = products
    if search:
        result = [p for p in result if search.lower() in p["name"].lower()]
    if max_price is not None:
        result = [p for p in result if p["price"] <= max_price]
    return result[skip : skip + limit]
```

Request: `GET /products/?search=lap&max_price=60000&limit=5`

---

## 10. Extra: Validation and automatic errors

FastAPI uses the **type hints** to convert and validate values for you.

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"Userid": user_id}
```

| Request | Result |
|---------|--------|
| `GET /users/101` | ✅ `{"Userid": 101}` (string `"101"` converted to `int`) |
| `GET /users/abc` | ❌ **422 Unprocessable Entity**: "Input should be a valid integer" |

```mermaid
flowchart TD
    R["GET /users/abc"] --> V{"Can 'abc' become int?"}
    V -->|No| E["422 Validation Error<br/>(function never runs)"]
    V -->|Yes| F["Function runs"]
```

### Stricter validation with `Path` and `Query`

```python
from fastapi import FastAPI, Path, Query

app = FastAPI()

@app.get("/users/{user_id}")
def get_user(
    user_id: int = Path(..., gt=0, description="User ID must be positive"),
    q: str | None = Query(None, min_length=2, max_length=20),
):
    return {"user_id": user_id, "search": q}
```

| Rule | Meaning |
|------|---------|
| `gt=0` | greater than 0 |
| `ge=1` | greater than or equal to 1 |
| `le=100` | less than or equal to 100 |
| `min_length`, `max_length` | length limits for strings |

### Required query parameter

No default value = **required**:

```python
@app.get("/search/")
def search(q: str):          # required: /search/ returns 422, /search/?q=fastapi works
    return {"q": q}
```

---

## 11. Extra: Common mistakes

### ❌ 1. Parameter names are case-sensitive

```python
def get_items(Skip: int = 0): ...   # expects ?Skip=20, NOT ?skip=20
```

Use lowercase (`skip`) so `?skip=20` works. The same goes for URLs: `/Items/` and `/items/` are **different** routes.

### ❌ 2. Route order matters

```python
@app.get("/users/{user_id}")   # matches "/users/me" too!
def get_user(user_id: int): ...

@app.get("/users/me")          # never reached
def get_me(): ...
```

Put **fixed paths first**, dynamic ones after:

```python
@app.get("/users/me")
def get_me(): ...

@app.get("/users/{user_id}")
def get_user(user_id: int): ...
```

### ❌ 3. Using a path parameter for filters

`/products/phone/under/500/page/2` is messy. Use query parameters instead: `/products/?search=phone&max_price=500&page=2`.

---

## 12. Quick summary

| Concept | One-liner |
|---------|-----------|
| **Path parameter** | Part of the URL path: `/users/{user_id}`. Identifies **which** resource. |
| **Query parameter** | After `?`, as `key=value` joined by `&`. Controls **how** you want the data. |
| **Detection** | In `{ }` in the path → path param. Otherwise → query param. |
| **Default value** | Makes a query parameter optional. |
| **Type hints** | FastAPI converts and validates automatically; bad input gives a **422**. |
| **Not found** | Raise `HTTPException(status_code=404)` instead of returning a normal dict. |

> ⭐ **Rule of thumb:** *Path = which resource. Query = how to filter, sort or paginate it.*