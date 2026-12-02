from fastapi import FastAPI,HTTPException
from pydantic import BaseModel,Field
from mockData import products



# Request Body
class ProductResponse(BaseModel):
    id: int
    name: str
    count: int = Field(ge=0,le=2000)
    Price : int  =Field(ge=100,le=1000000)


app = FastAPI()
@app.get("/user/{user_id}",response_model =ProductResponse)
def get_User(user_id:int):
    for oneproduct in products:
        if oneproduct["id"]==user_id:
            return oneproduct

    raise HTTPException(status_code=404,detail="prouct is not found")

    
# Response Body   
class productRequest(BaseModel):
    Status:str
    product : list["productRequest"]

@app.post("/productCreate",response_model=productRequest,status_code=202)

def productcreate(productData:productRequest):
    productData = productData.model_dump()
    products.append(productData)

    return {"Status":"Product is Created",
            "Product":products}

    


# FastAPI Notes: Pydantic Models, response_model & HTTPException

## Table of Contents

0. [Request Body vs Response Body (simple explanation)](#request-body-vs-response-body-simple-explanation)
1. [Imports](#1-imports)
2. [ProductResponse model with Field validation](#2-productresponse-model-with-field-validation)
3. [GET /user/{user_id} with response_model](#3-get-useruser_id-with-response_model)
4. [HTTPException (404)](#4-httpexception-404)
5. [productRequest model](#5-productrequest-model)
6. [POST /productCreate with status_code=202](#6-post-productcreate-with-status_code202)

---

## Full code

```python
from fastapi import FastAPI,HTTPException
from pydantic import BaseModel,Field
from mockData import products



# Request Body
class ProductResponse(BaseModel):
    id: int
    name: str
    count: int = Field(ge=0,le=2000)
    Price : int  =Field(ge=100,le=1000000)


app = FastAPI()
@app.get("/user/{user_id}",response_model =ProductResponse)
def get_User(user_id:int):
    for oneproduct in products:
        if oneproduct["id"]==user_id:
            return oneproduct

    raise HTTPException(status_code=404,detail="prouct is not found")

    
# Response Body   
class productRequest(BaseModel):
    Status:str
    product : list["productRequest"]

@app.post("/productCreate",response_model=productRequest,status_code=202)

def productcreate(productData:productRequest):
    productData = productData.model_dump()
    products.append(productData)

    return {"Status":"Product is Created",
            "Product":products}
```

**Sample `mockData.py` used to produce the outputs below** (your file was not shared, so this is an assumed example):

```python
products = [
    {"id": 1, "name": "Laptop", "count": 50, "Price": 55000},
    {"id": 2, "name": "Mouse", "count": 200, "Price": 500},
]
```

```mermaid
flowchart LR
    M["mockData.py: products list"] --> A["main.py"]
    A --> G["GET /user/{user_id}"]
    A --> P["POST /productCreate"]
```

---

## Request Body vs Response Body (simple explanation)

Think of ordering food at a restaurant:

- **Request body** = the **order you give** to the waiter (data going **to** the server).
- **Response body** = the **food the waiter brings back** (data coming **from** the server).

| | Request Body | Response Body |
|---|---|---|
| Direction | Client -> Server | Server -> Client |
| Who sends it | The client (user, browser, app) | The server (your FastAPI app) |
| Used with | Mostly `POST`, `PUT`, `PATCH` (data to create or update) | Every endpoint (`GET`, `POST`, ...) |
| In FastAPI | A function parameter with a Pydantic model type | The `response_model=` in the decorator |
| FastAPI checks | The incoming JSON is valid, or sends **422** | The outgoing data matches the model, or sends **500** |

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI

    Client->>FastAPI: Request Body (JSON data you send)
    Note over FastAPI: Validate with the parameter model
    FastAPI-->>Client: Response Body (JSON data you get back)
    Note over FastAPI: Shaped with response_model
```

### Where each one is in your code

```python
# REQUEST BODY: the parameter type of the function
def productcreate(productData: productRequest):

# RESPONSE BODY: response_model in the decorator
@app.post("/productCreate", response_model=productRequest, status_code=202)
@app.get("/user/{user_id}", response_model=ProductResponse)
```

| Endpoint | Request body (comes in) | Response body (goes out) |
|----------|-------------------------|--------------------------|
| `GET /user/{user_id}` | none (the id is in the URL path) | `ProductResponse` |
| `POST /productCreate` | `productRequest` | `productRequest` (set by `response_model`) |

```mermaid
flowchart LR
    C1["Client"] -->|"Request Body: {Status, product}"| E["POST /productCreate"]
    E -->|"Response Body: checked by response_model"| C2["Client"]
    C3["Client"] -->|"No body, only /user/1 in the URL"| G["GET /user/{user_id}"]
    G -->|"Response Body: ProductResponse"| C4["Client"]
```

> **Note:** In your code the comment `# Request Body` sits above `ProductResponse`, but that class is used as a **response model**. And `# Response Body` sits above `productRequest`, which is used as the **request body** in the POST function. The comments are the opposite of how the classes are used.

### Quick way to remember

- **Request** = what the **client sends** -> declared as a **function parameter**.
- **Response** = what the **server sends back** -> declared with **`response_model`**.

---

## 1. Imports

```python
from fastapi import FastAPI,HTTPException
from pydantic import BaseModel,Field
from mockData import products
```

| Import          | Purpose                                              |
|-----------------|------------------------------------------------------|
| `FastAPI`       | Creates the app                                      |
| `HTTPException` | Sends an error response with a status code           |
| `BaseModel`     | Base class to define a Pydantic model                |
| `Field`         | Adds extra validation rules to a model field         |
| `products`      | The data list imported from `mockData.py`            |

---

## 2. ProductResponse model with Field validation

```python
class ProductResponse(BaseModel):
    id: int
    name: str
    count: int = Field(ge=0,le=2000)
    Price : int  =Field(ge=100,le=1000000)
```

A Pydantic model describes the **shape of the data** and the type of each field.

`Field(ge=..., le=...)` adds range rules:

| Field   | Type  | Rule                                         |
|---------|-------|----------------------------------------------|
| `id`    | `int` | must be an integer                           |
| `name`  | `str` | must be a string                             |
| `count` | `int` | `ge=0` (>= 0) and `le=2000` (<= 2000)        |
| `Price` | `int` | `ge=100` (>= 100) and `le=1000000` (<= 1000000) |

- `ge` = greater than or equal
- `le` = less than or equal

```mermaid
flowchart TD
    A["count value"] --> B{"0 <= count <= 2000 ?"}
    B -->|Yes| C["Valid"]
    B -->|No| D["Validation error"]
    E["Price value"] --> F{"100 <= Price <= 1000000 ?"}
    F -->|Yes| C
    F -->|No| D
```

---

## 3. GET /user/{user_id} with response_model

```python
app = FastAPI()
@app.get("/user/{user_id}",response_model =ProductResponse)
def get_User(user_id:int):
    for oneproduct in products:
        if oneproduct["id"]==user_id:
            return oneproduct
```

- `user_id: int` -> the path value must be an integer (same idea as the earlier notes).
- `response_model=ProductResponse` -> the data returned from the function is validated and shaped using `ProductResponse`.
- The function loops through `products` and returns the product whose `id` matches `user_id`.

```mermaid
flowchart TD
    A["GET /user/1"] --> B["user_id converted to int 1"]
    B --> C["Loop through products"]
    C --> D{"oneproduct id == user_id ?"}
    D -->|Yes| E["return oneproduct"]
    E --> F["Checked with ProductResponse"]
    F --> G["200 OK + JSON"]
    D -->|"No match in whole list"| H["raise HTTPException 404"]
```

### Output

**Request:** `GET /user/1`

```
Status: 200
```
```json
{"id": 1, "name": "Laptop", "count": 50, "Price": 55000}
```

**Request:** `GET /user/abc`

```
Status: 422
```
```json
{
  "detail": [
    {
      "type": "int_parsing",
      "loc": ["path", "user_id"],
      "msg": "Input should be a valid integer, unable to parse string as an integer",
      "input": "abc"
    }
  ]
}
```

---

## 4. HTTPException (404)

```python
raise HTTPException(status_code=404,detail="prouct is not found")
```

- If the loop finishes without finding a match, this line runs.
- `status_code=404` -> "Not Found".
- `detail` -> the message sent to the client in the JSON body.

### Output

**Request:** `GET /user/99`

```
Status: 404
```
```json
{"detail": "prouct is not found"}
```

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI
    participant Function as get_User()

    Client->>FastAPI: GET /user/99
    FastAPI->>Function: get_User(99)
    Function->>Function: loop, no id matches
    Function-->>FastAPI: raise HTTPException 404
    FastAPI-->>Client: 404 + {"detail": "prouct is not found"}
```

---

## 5. productRequest model

```python
class productRequest(BaseModel):
    Status:str
    product : list["productRequest"]
```

| Field     | Type                     | Meaning                                          |
|-----------|--------------------------|--------------------------------------------------|
| `Status`  | `str`                    | a text value                                     |
| `product` | `list["productRequest"]` | a list whose items are `productRequest` objects  |

`list["productRequest"]` refers to the **same class inside itself** (a self-referencing model), so the data can be nested.

```mermaid
classDiagram
    class productRequest {
        +str Status
        +list~productRequest~ product
    }
    productRequest --> productRequest : product contains
```

Example JSON that matches this model:

```json
{
  "Status": "new",
  "product": [
    { "Status": "x", "product": [] }
  ]
}
```

### Output (missing field)

**Request:** `POST /productCreate` with body `{"Status": "new"}`

```
Status: 422
```
```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "product"],
      "msg": "Field required",
      "input": {"Status": "new"}
    }
  ]
}
```

---

## 6. POST /productCreate with status_code=202

```python
@app.post("/productCreate",response_model=productRequest,status_code=202)

def productcreate(productData:productRequest):
    productData = productData.model_dump()
    products.append(productData)

    return {"Status":"Product is Created",
            "Product":products}
```

Line by line:

| Code | What it does |
|------|--------------|
| `@app.post("/productCreate", ...)` | Creates a POST endpoint at `/productCreate` |
| `response_model=productRequest` | The returned data is checked against `productRequest` |
| `status_code=202` | Success status code is 202 (Accepted) instead of the default 200 |
| `productData: productRequest` | The JSON body is read and validated using `productRequest` |
| `productData.model_dump()` | Converts the Pydantic model into a normal Python `dict` |
| `products.append(productData)` | Adds that dict to the `products` list |
| `return {...}` | Returns a dictionary with `Status` and `Product` |

```mermaid
flowchart TD
    A["POST /productCreate + JSON body"] --> B{"Body matches productRequest?"}
    B -->|No| C["422 Validation Error"]
    B -->|Yes| D["model_dump(): model to dict"]
    D --> E["products.append(dict)"]
    E --> F["return Status + Product"]
    F --> G{"Returned data matches response_model productRequest?"}
    G -->|Yes| H["202 Accepted"]
    G -->|No| I["500 Internal Server Error"]
```

### Output (valid body)

**Request:** `POST /productCreate` with body

```json
{"Status": "new", "product": []}
```

**Result with the code exactly as written:**

```
Status: 500
Internal Server Error
```

**Why:** FastAPI checks the returned dictionary against `response_model=productRequest`. The model expects a field named `product` (lowercase), but the function returns the key `"Product"` (capital P). FastAPI raises this error internally:

```
ResponseValidationError: 1 validation error:
  {'type': 'missing', 'loc': ('response', 'product'), 'msg': 'Field required', ...}
```

Also, the items inside the returned list (`id`, `name`, `count`, `Price`) do not match the `productRequest` shape (`Status`, `product`).

```mermaid
flowchart LR
    R["Function returns: Status, Product"] --> V{"response_model expects: Status, product"}
    V -->|"'Product' is not 'product'"| E["ResponseValidationError"]
    E --> X["500 Internal Server Error"]
```

---

## Summary

| Concept | Where used in the code | Result |
|---------|------------------------|--------|
| Path type hint | `user_id: int` | `/user/abc` gives 422 |
| `Field(ge, le)` | `count`, `Price` in `ProductResponse` | range validation |
| `response_model` | GET and POST decorators | response is validated and shaped by the model |
| `HTTPException` | no matching id | 404 with the `detail` message |
| `status_code=202` | POST decorator | success code is 202 |
| `model_dump()` | inside `productcreate` | model becomes a dict |