# 📦 FastAPI: Request Body & Pydantic Models

> A **request body** is data that the client sends to your API, usually as JSON. FastAPI uses **Pydantic** models to define, parse, validate, and document that data.

---

## 📑 Table of Contents

1. [What is a Request Body?](#1-what-is-a-request-body)
2. [Request Body vs Path vs Query](#2-request-body-vs-path-vs-query)
3. [Why do we use Pydantic?](#3-why-do-we-use-pydantic)
4. [Complete FastAPI example](#4-complete-fastapi-example)
5. [Why inherit `BaseModel`?](#5-why-inherit-basemodel)
6. [Client sends JSON](#6-client-sends-json)
7. [Automatic validation](#7-automatic-validation)
8. [Required vs Optional fields](#8-required-vs-optional-fields)
9. [Accessing the body inside the function](#9-accessing-the-body-inside-the-function)
10. [`model_dump()`](#10-model_dump)
11. [Request body + path parameter](#11-request-body--path-parameter)
12. [Request body + path + query parameters](#12-request-body--path--query-parameters)
13. [Extra: Testing in Swagger UI](#13-extra-testing-in-swagger-ui)
14. [Extra: Common mistakes](#14-extra-common-mistakes)
15. [Quick summary](#15-quick-summary)

---

## 1. What is a Request Body?

Suppose your frontend wants to create a new product. It sends:

```json
{
    "name": "Laptop",
    "description": "Gaming laptop",
    "price": 75000,
    "tax": 5000
}
```

This JSON is the **request body**.

An HTTP request looks like this:

```mermaid
flowchart TD
    C["Client<br/>POST /items/<br/>JSON body"] --> F[FastAPI]
    F --> P[Pydantic Model]
    P --> V[Validation]
    V --> Y[Your Python function]
```

> 📝 Request bodies are sent with `POST`, `PUT`, `PATCH` (and sometimes `DELETE`). A `GET` request normally has no body.

---

## 2. Request Body vs Path vs Query

Suppose we have:

```
PUT /items/101?q=update
```

and JSON:

```json
{
    "name": "Laptop",
    "price": 75000
}
```

There are **three different places** where data comes from:

```mermaid
flowchart LR
    R["PUT /items/101?q=update<br/>+ JSON body"] --> A["/items/<b>101</b><br/>Path parameter"]
    R --> B["?q=<b>update</b><br/>Query parameter"]
    R --> C["{ 'name': 'Laptop', 'price': 75000 }<br/>Request body"]
```

| Source | Where it lives | Example |
|--------|----------------|---------|
| **Path parameter** | Inside the URL path | `101` |
| **Query parameter** | After `?` in the URL | `q=update` |
| **Request body** | Inside the HTTP request (JSON) | `{"name": "Laptop", "price": 75000}` |

---

## 3. Why do we use Pydantic?

FastAPI recommends using **Pydantic models** to declare request bodies.

**Pydantic** is a Python library for **data validation**. By defining models that inherit from `BaseModel`, you can automatically **validate, parse, and serialize** data, ensuring it conforms to the specified types and constraints before processing.

Create a model:

```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None
```

We are creating a Pydantic model called `Item`:

| Field | Meaning |
|-------|---------|
| `name: str` | **required**, string |
| `description: str \| None = None` | **optional**, string or `None` |
| `price: float` | **required**, float |
| `tax: float \| None = None` | **optional**, float or `None` |

---

## 4. Complete FastAPI example

```python
from fastapi import FastAPI
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None

app = FastAPI()

@app.post("/items/")
def create_item(item: Item):
    return item
```

`Item` inherits from Pydantic's `BaseModel`. This tells FastAPI:

> *"`Item` describes the structure of the request body."*

**Request**

```
POST /items/
```
```json
{ "name": "Laptop", "price": 75000 }
```

**Output (response)**

```json
{
  "name": "Laptop",
  "description": null,
  "price": 75000.0,
  "tax": null
}
```

Missing optional fields get their default (`None` → JSON `null`), and `75000` is converted to the float `75000.0`.

You can also create the model manually in Python:

```python
item = Item(name="Laptop", price=75000)
print(item)
```

**Output**

```
name='Laptop' description=None price=75000.0 tax=None
```

So `item` now holds:

```python
Item(
    name="Laptop",
    description=None,
    price=75000.0,
    tax=None
)
```

---

## 5. Why inherit `BaseModel`?

```python
class Item(BaseModel):
    ...
```

means: **"Create `Item` with all the normal behavior of a Pydantic model."**

Inheritance lets `Item` reuse `BaseModel`'s capabilities while adding its own fields (`name`, `price`, etc.).

A **plain class** would only store (annotated) data:

```python
class Item:
    name: str
    price: float
```

It would **not** automatically validate input, convert types, return useful validation errors, create API documentation, or safely serialize data. `BaseModel` provides those features.

```mermaid
flowchart LR
    subgraph Plain["Plain class"]
        P1["✗ validation"]
        P2["✗ type conversion"]
        P3["✗ error messages"]
        P4["✗ API docs"]
    end
    subgraph Base["class Item(BaseModel)"]
        B1["✓ validation"]
        B2["✓ type conversion"]
        B3["✓ clear errors"]
        B4["✓ API docs (Swagger)"]
        B5["✓ serialization"]
    end
```

---

## 6. Client sends JSON

The client sends:

```json
{
    "name": "Gaming Laptop",
    "description": "RTX 3050 laptop",
    "price": 75000,
    "tax": 5000
}
```

FastAPI receives it:

```mermaid
flowchart LR
    J[JSON] --> P[Pydantic] --> I["Item object"] --> F["create_item(item)"]
```

Inside the function, these are available directly:

```python
item.name
item.description
item.price
item.tax
```

**Output (response from `create_item`)**

```json
{
  "name": "Gaming Laptop",
  "description": "RTX 3050 laptop",
  "price": 75000.0,
  "tax": 5000.0
}
```

---

## 7. Automatic validation

This is one of the biggest advantages. Suppose the client sends:

```json
{
    "name": "Laptop",
    "price": "hello"
}
```

But your model says `price: float`. FastAPI/Pydantic detects that the data doesn't satisfy the model and returns a **validation error** instead of giving your function an invalid `Item`.

```mermaid
flowchart TD
    A[Request JSON] --> B[Parse JSON]
    B --> C[Convert types if needed]
    C --> D{Validate data}
    D -->|Valid| E[Item object]
    E --> F[Your function runs]
    D -->|Invalid| G[Validation error 422]
```

**Output (response)**: `422 Unprocessable Entity`

```json
{
  "detail": [
    {
      "type": "float_parsing",
      "loc": ["body", "price"],
      "msg": "Input should be a valid number, unable to parse string as a number",
      "input": "hello"
    }
  ]
}
```

`loc` tells you exactly **where** the problem is (`body` → `price`).

### Type conversion also happens

| `price` sent | Result |
|--------------|--------|
| `75000` | ✅ becomes `75000.0` |
| `"75000"` | ✅ the string is converted to `75000.0` |
| `"hello"` | ❌ 422 error |

---

## 8. Required vs Optional fields

**Required:**

```python
name: str
price: float
```

✅ Valid:

```json
{ "name": "Laptop", "price": 75000 }
```

❌ Missing `price`:

```json
{ "name": "Laptop" }
```

**Output (response)**: `422 Unprocessable Entity`

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "price"],
      "msg": "Field required",
      "input": { "name": "Laptop" }
    }
  ]
}
```

**Optional:**

```python
description: str | None = None
tax: float | None = None
```

Therefore `{ "name": "Laptop", "price": 75000 }` is also valid, because `description` and `tax` can be left out.

| Field style | Required? |
|-------------|-----------|
| `name: str` | ✅ required |
| `description: str \| None = None` | ❌ optional (has a default) |
| `tax: float \| None` (no default) | ✅ required, but may be `null` |

---

## 9. Accessing the body inside the function

```python
from pydantic import BaseModel
from fastapi import FastAPI

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None

app = FastAPI()

@app.post("/items/")
def create_item(item: Item):
    return {
        "name": item.name,
        "price": item.price
    }
```

If the client sends:

```json
{
    "name": "RTX Laptop",
    "price": 80000
}
```

then:

```python
item.name    # RTX Laptop
```

**Output (response)**

```json
{
  "name": "RTX Laptop",
  "price": 80000.0
}
```

> ⚠️ **Fixed from the original notes:** the original model had `tax: int` with no default, which makes `tax` **required**, so this request would actually fail with a 422 (`Field required` for `tax`). Making it `float | None = None` (optional) matches the "if client sends only name and price" example.

---

## 10. `model_dump()`

```python
item_dict = item.model_dump()
```

`model_dump()` is the primary Pydantic method for converting a validated model instance into a standard **Python dictionary**.

```python
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str

user = User(id=1, name="Kedar")
print(user)                # the validated model instance
print(user.model_dump())   # the standard Python dictionary
```

**Output**

```
id=1 name='Kedar'
{'id': 1, 'name': 'Kedar'}
```

```mermaid
flowchart LR
    M["User(id=1, name='Kedar')<br/>Pydantic model"] -->|model_dump| D["{'id': 1, 'name': 'Kedar'}<br/>Python dict"]
```

> 💡 Older Pydantic v1 code uses `.dict()`. In Pydantic v2 (what current FastAPI uses) the method is `model_dump()`.

---

## 11. Request body + path parameter

```python
from fastapi import FastAPI
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None

app = FastAPI()

@app.put("/items/{item_id}")
async def update_item(item_id: int, item: Item):
    return {"item_id": item_id, **item.model_dump()}
```

**Request**

```
PUT /items/101
```
```json
{ "name": "Laptop", "price": 75000 }
```

**Output (response)**

```json
{
  "item_id": 101,
  "name": "Laptop",
  "description": null,
  "price": 75000.0,
  "tax": null
}
```

`**item.model_dump()` unpacks the dictionary, so its keys sit next to `item_id`.

```mermaid
flowchart TD
    R["PUT /items/101 + JSON body"] --> A["item_id = 101<br/>(in the path)"]
    R --> B["item = Item(...)<br/>(a Pydantic model → body)"]
    A & B --> O["{ item_id, **item.model_dump() }"]
```

---

## 12. Request body + path + query parameters

```python
from fastapi import FastAPI
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None

app = FastAPI()

@app.put("/items/{item_id}")
async def update_item(item_id: int, item: Item, q: str | None = None):
    result = {"item_id": item_id, **item.model_dump()}
    if q:
        result.update({"q": q})
    return result
```

**Request**

```
PUT /items/101?q=update
```
```json
{ "name": "Laptop", "price": 75000 }
```

**Output (response)**

```json
{
  "item_id": 101,
  "name": "Laptop",
  "description": null,
  "price": 75000.0,
  "tax": null,
  "q": "update"
}
```

Without `?q=update`, the `q` key is simply **not added** to the response.

### 🧠 How FastAPI decides where each parameter comes from

```mermaid
flowchart TD
    P[Function parameter] --> A{"Declared in the path<br/>as {name}?"}
    A -->|Yes| PA[Path parameter]
    A -->|No| B{"Type is a Pydantic model?"}
    B -->|Yes| BO[Request body]
    B -->|No| QU[Query parameter]
```

| Parameter | Rule | Source |
|-----------|------|--------|
| `item_id: int` | name is in `/items/{item_id}` | **Path** |
| `item: Item` | type is a Pydantic model | **Body** |
| `q: str \| None = None` | simple type, not in path | **Query** |

---

## 13. Extra: Testing in Swagger UI

Run the app:

```bash
fastapi dev main.py
# or: uvicorn main:app --reload
```

Open **http://127.0.0.1:8000/docs**.

```mermaid
flowchart LR
    A["Open /docs"] --> B["Pick POST /items/"]
    B --> C["Try it out"]
    C --> D["Edit the JSON body"]
    D --> E["Execute"]
    E --> F["See response + status code"]
```

FastAPI builds the example JSON and the schema from your `Item` model automatically. That is the "documents the data" part of Pydantic.

---

## 14. Extra: Common mistakes

| ❌ Mistake | ✅ Fix |
|-----------|--------|
| Field with no default but expected to be optional (`tax: int`) | Give it a default: `tax: float \| None = None` |
| Typos in field names (`des` vs `description`) | Keep names consistent; extra keys are ignored by default, so the typo goes unnoticed |
| Using a `GET` endpoint with a body | Use `POST` / `PUT` / `PATCH` |
| Using `.dict()` in new code | Use `.model_dump()` (Pydantic v2) |
| Returning a failure with status 200 | Raise `HTTPException(status_code=...)` |
| Creating a plain class instead of `BaseModel` | Inherit from `BaseModel` to get validation |

---

## 15. Quick summary

| Concept | One-liner |
|---------|-----------|
| **Request body** | JSON data the client sends (POST/PUT/PATCH). |
| **Pydantic model** | A class inheriting `BaseModel` that describes the body. |
| **Validation** | Wrong or missing data returns a clear **422** error automatically. |
| **Required field** | No default value. |
| **Optional field** | `type \| None = None`. |
| **`model_dump()`** | Converts the model into a Python dict. |
| **Body + path + query** | Path = in `{ }`, Body = Pydantic model, Query = everything else. |

> ⭐ **Rule of thumb:** *Path identifies the resource. Query tunes the request. Body carries the data.*