# 🔀 FastAPI: HTTP Methods (GET, POST, PUT)

> Every API endpoint uses an **HTTP method** that tells the server what the client wants to do: read, create, replace, modify, or delete data. FastAPI gives one decorator for each method: `@app.get()`, `@app.post()`, `@app.put()`, `@app.patch()` and `@app.delete()`.

---

## 📑 Table of Contents

1. [HTTP methods and FastAPI decorators](#1-http-methods-and-fastapi-decorators)
2. [Project setup (`mockData.py` and `dtos.py`)](#2-project-setup-mockdatapy-and-dtospy)
3. [GET method](#3-get-method)
4. [POST method](#4-post-method)
5. [PUT method](#5-put-method)
6. [PUT vs PATCH](#6-put-vs-patch)
7. [Extra: PATCH method](#7-extra-patch-method)
8. [Extra: DELETE method](#8-extra-delete-method)
9. [Extra: Better "not found" with `HTTPException`](#9-extra-better-not-found-with-httpexception)
10. [Extra: Common mistakes](#10-extra-common-mistakes)
11. [Quick summary](#11-quick-summary)

---

## 1. HTTP methods and FastAPI decorators

| Decorator | HTTP Method | Common Purpose |
|-----------|-------------|----------------|
| `@app.get()` | `GET` | **Retrieve** or read data from the server. |
| `@app.post()` | `POST` | **Create** new data or submit payloads. |
| `@app.put()` | `PUT` | **Replace** or completely update existing data. |
| `@app.patch()` | `PATCH` | **Partially modify** existing data. |
| `@app.delete()` | `DELETE` | **Remove** existing data from the server. |

```mermaid
flowchart LR
    C["Client"] --> G["GET<br/>Read"]
    C --> P["POST<br/>Create"]
    C --> U["PUT<br/>Replace"]
    C --> PA["PATCH<br/>Partial update"]
    C --> D["DELETE<br/>Remove"]
    G & P & U & PA & D --> F["FastAPI endpoint"]
```

> 📝 These five methods together are called **CRUD**: **C**reate (POST), **R**ead (GET), **U**pdate (PUT / PATCH), **D**elete (DELETE).

---

## 2. Project setup (`mockData.py` and `dtos.py`)

The examples use two helper files. (Below is a sample. Your own files may have different fields.)

**`mockData.py`**: a Python list that works like a small database

```python
products = [
    {"id": 1, "name": "Laptop", "price": 75000.0, "in_stock": True},
    {"id": 2, "name": "Phone",  "price": 30000.0, "in_stock": True},
]
```

**`dtos.py`**: a Pydantic model (DTO = Data Transfer Object) for the request body

```python
from pydantic import BaseModel

class productsDTO(BaseModel):
    id: int
    name: str
    price: float
    in_stock: bool = True
```

```
.
├── main.py
├── mockData.py
└── dtos.py
```

> 💡 A **DTO** is just a Pydantic model that describes the data coming into (or going out of) your API. See the *Request Body & Pydantic Models* notes.

> ⚠️ `mockData` lives in **memory**. When the server restarts, all changes (POST, PUT) are lost. A real project uses a database.

---

## 3. GET method

`GET` is used to **read** data. It has no request body.

```python
from fastapi import FastAPI
from mockData import products

app = FastAPI()


@app.get("/Products/{product_id}")
def MetaProducts(product_id: int):
    for oneproduct in products:
        if oneproduct.get("id") == product_id:
            return oneproduct

    return {"Status": "Product is not found"}
```

### How it works

```mermaid
flowchart TD
    A["GET /Products/1"] --> B["product_id = 1<br/>(path parameter)"]
    B --> C["Loop through products"]
    C --> D{"id == product_id ?"}
    D -->|Yes| E["return that product"]
    D -->|No, loop ends| F["return 'Product is not found'"]
```

**Request**

```
GET /Products/1
```

**Output (response)**: `200 OK`

```json
{
  "id": 1,
  "name": "Laptop",
  "price": 75000.0,
  "in_stock": true
}
```

**Request**

```
GET /Products/99
```

**Output (response)**: `200 OK`

```json
{
  "Status": "Product is not found"
}
```

> ⚠️ The "not found" response above still has status **200**. Section 9 shows how to return a real `404`.

---

## 4. POST method

`POST` is used to **create** new data. The new data comes in the **request body**, so we use the Pydantic model `productsDTO`.

```python
from dtos import productsDTO


@app.post("/createProducts")
def createProducts(productData: productsDTO):
    productData = productData.model_dump()

    products.append(productData)

    return {"Status": "Product is Done..!", "Data": products}
```

Step by step:

| Step | Code | What happens |
|------|------|--------------|
| 1 | `productData: productsDTO` | FastAPI reads the JSON body and **validates** it |
| 2 | `.model_dump()` | Converts the Pydantic model into a Python **dict** |
| 3 | `products.append(...)` | Adds the new product to the list |
| 4 | `return {...}` | Sends a response with the updated list |

```mermaid
flowchart LR
    J["JSON body"] --> V["productsDTO<br/>(validation)"]
    V --> D["model_dump()<br/>→ dict"]
    D --> A["products.append(dict)"]
    A --> R["Response"]
```

**Request**

```
POST /createProducts
```
```json
{
  "id": 3,
  "name": "Tablet",
  "price": 20000
}
```

**Output (response)**: `200 OK`

```json
{
  "Status": "Product is Done..!",
  "Data": [
    { "id": 1, "name": "Laptop", "price": 75000.0, "in_stock": true },
    { "id": 2, "name": "Phone", "price": 30000.0, "in_stock": true },
    { "id": 3, "name": "Tablet", "price": 20000.0, "in_stock": true }
  ]
}
```

`in_stock` was not sent, so it uses its default value `True`. `20000` is converted to `20000.0`.

**Invalid body** (`price` is text):

```json
{ "id": 3, "name": "Tablet", "price": "free" }
```

**Output (response)**: `422 Unprocessable Entity`

```json
{
  "detail": [
    {
      "type": "float_parsing",
      "loc": ["body", "price"],
      "msg": "Input should be a valid number, unable to parse string as a number",
      "input": "free"
    }
  ]
}
```

> 💡 For creating data, many APIs return status `201 Created`: `@app.post("/createProducts", status_code=201)`.

---

## 5. PUT method

`PUT` is used to **replace** an existing item completely. It needs **two inputs**: the `product_id` from the **path** and the new data from the **body**.

```python
@app.put("/update_product/{product_id}")
def update_product(productdata: productsDTO, product_id: int):
    for index, oneproduct in enumerate(products):
        if oneproduct.get("id") == product_id:
            products[index] = productdata.model_dump()

            return {"status": "product Updated Successfully..", "product": productdata}

    return {
        "error": "product is not found for this id"
    }
```

Step by step:

| Part | Meaning |
|------|---------|
| `productdata: productsDTO` | New data from the **request body** |
| `product_id: int` | Which product to update, from the **path** |
| `enumerate(products)` | Gives both the `index` and the `oneproduct` while looping |
| `products[index] = productdata.model_dump()` | **Replaces** the old product with the new one |
| `return {...}` inside the loop | Stops after the update and sends the success response |
| `return {"error": ...}` after the loop | Runs only if no product matched |

```mermaid
flowchart TD
    A["PUT /update_product/2 + JSON body"] --> B["Loop with enumerate()"]
    B --> C{"id == 2 ?"}
    C -->|Yes| D["products[index] = new data"]
    D --> E["return 'Updated Successfully'"]
    C -->|"No match in whole list"| F["return 'product is not found'"]
```

**Request**

```
PUT /update_product/2
```
```json
{
  "id": 2,
  "name": "Phone Pro",
  "price": 35000,
  "in_stock": true
}
```

**Output (response)**: `200 OK`

```json
{
  "status": "product Updated Successfully..",
  "product": {
    "id": 2,
    "name": "Phone Pro",
    "price": 35000.0,
    "in_stock": true
  }
}
```

**Request** with an id that does not exist:

```
PUT /update_product/50
```

**Output (response)**: `200 OK`

```json
{
  "error": "product is not found for this id"
}
```

> ⚠️ Two things to watch here:
> 1. The `id` inside the body can be different from `product_id` in the path. Then the stored product gets a **different id** than the one you updated. Keep them the same, or ignore the body `id`.
> 2. "Not found" again returns status `200`. See Section 9.

---

## 6. PUT vs PATCH

| | `PUT` | `PATCH` |
|---|-------|---------|
| **Purpose** | **Replace** the whole item | **Change only some fields** |
| **Body** | **All** fields required | **Only the fields** you want to change |
| **Example** | Send `id`, `name`, `price`, `in_stock` | Send only `{"price": 32000}` |
| **Missing fields** | Treated as an error (or reset to default) | Stay unchanged |

```mermaid
flowchart LR
    subgraph PUT
        A["Old: Phone, 30000, in_stock"] -->|"send ALL fields"| B["New: Phone Pro, 35000, in_stock"]
    end
    subgraph PATCH
        C["Old: Phone, 30000, in_stock"] -->|"send only price"| D["New: Phone, 32000, in_stock"]
    end
```

---

## 7. Extra: PATCH method

For `PATCH`, make a second model where **every field is optional**:

```python
from pydantic import BaseModel

class productsUpdateDTO(BaseModel):
    name: str | None = None
    price: float | None = None
    in_stock: bool | None = None
```

```python
@app.patch("/patch_product/{product_id}")
def patch_product(productdata: productsUpdateDTO, product_id: int):
    for oneproduct in products:
        if oneproduct.get("id") == product_id:
            oneproduct.update(productdata.model_dump(exclude_unset=True))
            return {"status": "product patched", "product": oneproduct}

    return {"error": "product is not found for this id"}
```

`exclude_unset=True` keeps **only the fields the client actually sent**.

**Request**

```
PATCH /patch_product/1
```
```json
{ "price": 70000 }
```

**Output (response)**

```json
{
  "status": "product patched",
  "product": {
    "id": 1,
    "name": "Laptop",
    "price": 70000.0,
    "in_stock": true
  }
}
```

Only `price` changed. `name` and `in_stock` stayed the same.

---

## 8. Extra: DELETE method

```python
@app.delete("/delete_product/{product_id}")
def delete_product(product_id: int):
    for index, oneproduct in enumerate(products):
        if oneproduct.get("id") == product_id:
            deleted = products.pop(index)
            return {"status": "product deleted", "product": deleted}

    return {"error": "product is not found for this id"}
```

**Request**

```
DELETE /delete_product/2
```

**Output (response)**

```json
{
  "status": "product deleted",
  "product": { "id": 2, "name": "Phone", "price": 30000.0, "in_stock": true }
}
```

> 📝 `list.pop(index)` removes the item **and returns it**, so we can show what was deleted.

---

## 9. Extra: Better "not found" with `HTTPException`

In the examples above, a missing product returns status `200` with a message. That is confusing for the frontend, because `200` means success. Use `HTTPException` to return a real `404`:

```python
from fastapi import FastAPI, HTTPException
from mockData import products

app = FastAPI()


@app.get("/Products/{product_id}")
def MetaProducts(product_id: int):
    for oneproduct in products:
        if oneproduct.get("id") == product_id:
            return oneproduct

    raise HTTPException(status_code=404, detail="Product is not found")
```

**Request**

```
GET /Products/99
```

**Output (response)**: `404 Not Found`

```json
{
  "detail": "Product is not found"
}
```

| | Before | After |
|---|--------|-------|
| **Status code** | `200 OK` | `404 Not Found` |
| **Body** | `{"Status": "Product is not found"}` | `{"detail": "Product is not found"}` |
| **Frontend can detect error?** | Only by reading the text | Yes, by the status code |

> 💡 Apply the same change to PUT, PATCH and DELETE. See the *Error Handling* notes.

---

## 10. Extra: Common mistakes

| ❌ Mistake | ✅ Fix |
|-----------|--------|
| Typos like `"Satatus"` in the response key | Keep key names correct and consistent (`"Status"`) |
| Writing `app = FastAPI()` again for each method | Create the app **once**. All routes use the same `app` |
| Returning "not found" with status `200` | `raise HTTPException(status_code=404, ...)` |
| Sending a body with `GET` | Use `POST` / `PUT` / `PATCH` for a body |
| Using `PUT` when only one field changes | Use `PATCH` |
| Forgetting to call `.model_dump()` before saving | Store a dict (or a model), not a mix of both |
| Using `.dict()` in new code | Use `.model_dump()` (Pydantic v2) |
| Mixing path `product_id` and body `id` | Decide which one is the source of truth |
| Expecting mock data to be permanent | In-memory data resets when the server restarts. Use a database |

---

## 11. Quick summary

| Method | Decorator | Input from | Purpose |
|--------|-----------|-----------|---------|
| **GET** | `@app.get()` | Path / query | Read data |
| **POST** | `@app.post()` | Body | Create new data |
| **PUT** | `@app.put()` | Path + body (all fields) | Replace existing data |
| **PATCH** | `@app.patch()` | Path + body (some fields) | Partially update data |
| **DELETE** | `@app.delete()` | Path | Remove data |

| Concept | One-liner |
|---------|-----------|
| **DTO** | A Pydantic model that describes request/response data. |
| **`model_dump()`** | Converts a Pydantic model into a Python dict. |
| **`enumerate()`** | Gives `index` and `item` together while looping. |
| **`exclude_unset=True`** | Keeps only the fields the client sent (used for PATCH). |

> ⭐ **Rule of thumb:** *GET reads, POST creates, PUT replaces, PATCH tweaks, DELETE removes. Always return the right status code, and use `404` when the item doesn't exist.*