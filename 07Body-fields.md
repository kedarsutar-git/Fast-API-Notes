# Pydantic Field() Notes

## Table of Contents

0. [Short Theory: Definition, Use, Why we use Field()](#short-theory-definition-use-why-we-use-field)
1. [Remember: Request Body](#1-remember-request-body)
2. [What is Field()?](#2-what-is-field)
3. [Why do we need Field()?](#3-why-do-we-need-field)
4. [Important Field() validations](#4-important-field-validations)
5. [Field() with string validation](#5-field-with-string-validation)
6. [Field() with optional fields](#6-field-with-optional-fields)
7. [Complete example](#7-complete-example)
8. [Field() vs Query() vs Path() vs Body()](#8-field-vs-query-vs-path-vs-body)
9. [Very easy mental model](#9-very-easy-mental-model)
10. [Field() with Annotated](#10-field-with-annotated)
11. [json_schema_extra](#11-json_schema_extra)

---

## Short Theory: Definition, Use, Why we use Field()

### Definition

`Field()` is a function from **Pydantic** that adds **validation rules and extra information (metadata)** to a field inside a Pydantic model.

```python
price: float = Field(gt=0)
#      ↑          ↑
#    type       rule
```

### Use

| Use | Example |
|-----|---------|
| Number rules | `Field(gt=0)`, `Field(ge=0, le=100)` |
| String length rules | `Field(min_length=3, max_length=20)` |
| Optional field with default | `Field(default=None)` |
| Extra info for docs | `title=`, `description=`, `json_schema_extra=` |

### Why we use it

- A type hint like `price: float` only checks the **type**, not the **value**.
- `Field()` lets us check the **value** too (for example price > 0).
- Invalid data is rejected **automatically** with a clear error message (422 in FastAPI), so we don't write `if` checks by hand.
- The rules and descriptions also appear in the **auto-generated docs** (`/docs`).

```mermaid
flowchart LR
    T["Type hint only: price: float"] -->|"checks"| A["Type"]
    F["Type hint + Field(gt=0)"] -->|"checks"| B["Type + Value rules"]
    F --> C["Better error messages and docs"]
```

### Short theory of each concept

| Concept | Definition | Use | Why we use it |
|---------|------------|-----|---------------|
| `gt`, `ge`, `lt`, `le` | Number limits (greater/less than, with or without equal) | Set the allowed range of a number | Stop impossible values like a negative price or a 150% discount |
| `min_length`, `max_length` | Limits on how many characters a string has | Control the size of text | Avoid empty or too long text such as names or descriptions |
| `default=None` with `str \| None` | Makes a field optional | The client may skip the field | Not every field is required in every request |
| `title`, `description` | Extra text about a field | Describe the field | Makes `/docs` clear for other developers |
| `Annotated[float, Field(gt=0)]` | A way to attach `Field()` to a type | Same validation, different writing style | Recommended by the FastAPI documentation |
| `json_schema_extra` | Extra data added to the JSON Schema | Add an `example` value | Shows sample data in `/docs` |
| `Field()` vs `Query()`, `Path()`, `Body()` | `Field()` works inside models, the others work on function parameters | Pick by where the data comes from | Each one validates its own place in the request |

---

## 1. Remember: Request Body

Previously, we created a Pydantic model:

```python
from pydantic import BaseModel
from fastapi import FastAPI

class Item(BaseModel):
    name: str
    price: float
    description: str | None = None


app = FastAPI()

@app.post("/items")
async def create_item(item: Item):
    return item
```

The JSON request could be:

```json
{
    "name": "Laptop",
    "price": 75000,
    "description": "Gaming laptop"
}
```

### Output

**Request:** `POST /items`

```
Status: 200
```
```json
{"name": "Laptop", "price": 75000.0, "description": "Gaming laptop"}
```

But currently, `price: float` only tells FastAPI/Pydantic the **type**.

What if we want to say: **Price must be greater than 0**?

That's where `Field()` comes in.

### Output (without Field)

**Request:** `POST /items` with `{"name": "Laptop", "price": -500}`

```
Status: 200
```
```json
{"name": "Laptop", "price": -500.0, "description": null}
```

A negative price is accepted, because only the type (`float`) is checked.

```mermaid
flowchart LR
    A["price: float"] --> B{"Is it a float?"}
    B -->|"75000"| C["Accepted"]
    B -->|"-500"| D["Also accepted (no rule about > 0)"]
```

---

## 2. What is Field()?

```python
from pydantic import BaseModel, Field

class Item(BaseModel):
    name : str
    price : float = Field(gt=0)
```

This means:

- Price must be a floating-point number
- **and** Price must be greater than 0

So:

```json
{ "name": "Laptop", "price": 75000 }
```
**Valid**

```json
{ "name": "Laptop", "price": -500 }
```
**Invalid**, because price is less than 0.

### Output

```python
Item(name="Laptop", price=75000)
```
```
VALID -> {'name': 'Laptop', 'price': 75000.0}
```

```python
Item(name="Laptop", price=-500)
```
```
INVALID -> ('price',) greater_than | Input should be greater than 0
```

```python
Item(name="Laptop", price=0)
```
```
INVALID -> ('price',) greater_than | Input should be greater than 0
```

`gt=0` means strictly greater, so `0` is also invalid.

```mermaid
flowchart TD
    A["price value"] --> B{"is float?"}
    B -->|No| X["Invalid"]
    B -->|Yes| C{"gt=0: price > 0 ?"}
    C -->|"75000"| V["Valid"]
    C -->|"-500 or 0"| X
```

---

## 3. Why do we need Field()?

**1. Without Field()**

```python
class Item(BaseModel):
    price: float
```

```
price
 ↓
must be a float
```

**2. With Field()**

```python
class Item(BaseModel):
    price: float = Field(gt=0)
```

```
price
 ↓
must be a float
 ↓
must be > 0
```

```mermaid
flowchart LR
    subgraph W["Without Field()"]
        A1["price"] --> A2["must be a float"]
    end
    subgraph F["With Field()"]
        B1["price"] --> B2["must be a float"] --> B3["must be > 0"]
    end
```

---

## 4. Important Field() validations

```python
Field(gt=0)    # Greater than
Field(ge=0)    # Greater than or equal to
Field(lt=100)  # Less than
Field(le=100)  # Less than or equal to
```

| Option | Meaning                  | Symbol |
|--------|--------------------------|--------|
| `gt`   | Greater than             | `>`    |
| `ge`   | Greater than or equal to | `>=`   |
| `lt`   | Less than                | `<`    |
| `le`   | Less than or equal to    | `<=`   |

**For example:**

```python
class Product(BaseModel):
    price : float = Field(gt=0)
    discount : float = Field(ge=0,le=100)
```

```
price
  > 0

discount
  >= 0
  <= 100
```

### Output

```python
Product(price=100, discount=10)
```
```
VALID -> {'price': 100.0, 'discount': 10.0}
```

```python
Product(price=100, discount=150)
```
```
INVALID -> ('discount',) less_than_equal | Input should be less than or equal to 100
```

```python
Product(price=100, discount=-5)
```
```
INVALID -> ('discount',) greater_than_equal | Input should be greater than or equal to 0
```

```python
Product(price=100, discount=100)
```
```
VALID -> {'price': 100.0, 'discount': 100.0}
```

`le=100` includes 100, so `discount=100` is valid.

`lt` vs `le` with the value `100`:

```
lt=100 with 100 -> INVALID: Input should be less than 100
lt=100 with 99  -> VALID
le=100 with 100 -> VALID
```

```mermaid
flowchart LR
    N["Number line"] --> L["... 0 ........ 100 ..."]
    G["gt=0: after 0, excludes 0"] --> L
    E["ge=0: from 0, includes 0"] --> L
    T["lt=100: before 100, excludes 100"] --> L
    Q["le=100: up to 100, includes 100"] --> L
```

---

## 5. Field() with string validation

You can also use `Field` with strings.

```python
class User(BaseModel):
    name : str = Field(min_length=3, max_length=20)
```

This means:

```
        name
         ↓
 minimum 3 characters
 maximum 20 characters
```

So:

```json
{ "name": "Kedar" }
```
**Valid**

```json
{ "name": "Ke" }
```
**Invalid**, because it has fewer than 3 characters.

### Output

```python
User(name="Kedar")
```
```
VALID -> {'name': 'Kedar'}
```

```python
User(name="Ke")
```
```
INVALID -> ('name',) string_too_short | String should have at least 3 characters
```

```python
User(name="a" * 21)    # 21 characters
```
```
INVALID -> ('name',) string_too_long | String should have at most 20 characters
```

```mermaid
flowchart TD
    A["name"] --> B{"length >= 3 ?"}
    B -->|"No: 'Ke'"| X["Invalid: string_too_short"]
    B -->|Yes| C{"length <= 20 ?"}
    C -->|"No: 21 chars"| Y["Invalid: string_too_long"]
    C -->|"Yes: 'Kedar'"| V["Valid"]
```

---

## 6. Field() with optional fields

```python
class User(BaseModel):
    description: str | None = Field(
        default=None,
        title="The description of the item",
        max_length=300
    )
```

| Part              | Meaning                                  |
|-------------------|------------------------------------------|
| `str \| None`     | description can be `str` or `None`       |
| `default=None`    | makes it optional                        |
| `max_length=300`  | maximum 300 characters                   |

### Output

```python
User()                         # nothing given
```
```
VALID -> {'description': None}
```

```python
User(description="hello")
```
```
VALID -> {'description': 'hello'}
```

```python
User(description="a" * 301)    # 301 characters
```
```
INVALID -> ('description',) string_too_long | String should have at most 300 characters
```

```mermaid
flowchart TD
    A["description"] --> B{"sent in request?"}
    B -->|"No"| C["default=None is used (Valid)"]
    B -->|"Yes"| D{"length <= 300 ?"}
    D -->|Yes| V["Valid"]
    D -->|No| X["Invalid"]
```

---

## 7. Complete example

```python
from pydantic import BaseModel, Field


class Item(BaseModel):
    name: str = Field(
        min_length=3,
        max_length=50
    )

    description: str | None = Field(
        default=None,
        max_length=300
    )

    price: float = Field(
        gt=0,
        description="The price must be greater than zero"
    )

    tax: float | None = Field(
        default=None,
        ge=0
    )
```

Now our rules are:

```
name
 ├── minimum 3 characters
 └── maximum 50 characters

description
 └── maximum 300 characters

price
 └── must be > 0

tax
 └── must be >= 0
```

```mermaid
flowchart LR
    I["Item"] --> N["name: 3 to 50 characters"]
    I --> D["description: max 300 characters (optional)"]
    I --> P["price: > 0"]
    I --> T["tax: >= 0 (optional)"]
```

### Output

```python
Item(name="Laptop", price=75000)
```
```
VALID -> {'name': 'Laptop', 'description': None, 'price': 75000.0, 'tax': None}
```

```python
Item(name="Laptop", description="Gaming", price=75000, tax=18)
```
```
VALID -> {'name': 'Laptop', 'description': 'Gaming', 'price': 75000.0, 'tax': 18.0}
```

```python
Item(name="La", price=-1, tax=-5)
```
```
INVALID -> ('name',) string_too_short | String should have at least 3 characters
INVALID -> ('price',) greater_than | Input should be greater than 0
INVALID -> ('tax',) greater_than_equal | Input should be greater than or equal to 0
```

Pydantic reports **all** the errors together, not just the first one.

---

## 8. Field() vs Query() vs Path() vs Body()

| Function   | Used for                      |
|------------|-------------------------------|
| `Query()`  | Query parameters              |
| `Path()`   | Path parameters               |
| `Body()`   | Request body                  |
| `Field()`  | Fields inside Pydantic models |

---

## 9. Very easy mental model

```
URL
│
├── /items/{item_id}
│          │
│          └── Path()
│
├── ?limit=10
│      │
│      └── Query()
│
└── JSON Body
       │
       └── Pydantic Model
                │
                └── Field()
```

```mermaid
flowchart TD
    U["Request"] --> P["/items/{item_id} -> Path()"]
    U --> Q["?limit=10 -> Query()"]
    U --> B["JSON Body -> Pydantic Model -> Field()"]
```

**So:** `Field()` = validation and metadata for a field inside your Pydantic model.

---

## 10. Field() with Annotated

The current FastAPI documentation recommends using `Annotated` when possible.

For example:

```python
from typing import Annotated
from pydantic import BaseModel, Field

class Item(BaseModel):
    price: Annotated[
        float,
        Field(gt=0)
    ]
```

However, you'll commonly see the simpler form:

```python
class Item(BaseModel):
    price: float = Field(gt=0)
```

Both express the same validation. For your current learning stage, understand the second form first.

### Output

```python
Item(price=-1)    # Annotated form
```
```
INVALID -> ('price',) greater_than | Input should be greater than 0
```

```python
Item(price=5)     # Annotated form
```
```
VALID -> {'price': 5.0}
```

The result is the same as the simple form.

```mermaid
flowchart LR
    A["price: float = Field(gt=0)"] --> R["Same validation"]
    B["price: Annotated[float, Field(gt=0)]"] --> R
```

---

## 11. json_schema_extra

`Field()` can also provide extra JSON Schema information.

```python
class Item(BaseModel):
    name: str = Field(
        json_schema_extra={
            "example": "Gaming Laptop"
        }
    )
```

### Output

`Item.model_json_schema()` gives:

```json
{
  "properties": {
    "name": {
      "example": "Gaming Laptop",
      "title": "Name",
      "type": "string"
    }
  },
  "required": ["name"],
  "title": "Item",
  "type": "object"
}
```

The `example` is added to the schema, so it shows in the auto-generated docs (`/docs`).

For the complete example in section 7, `Field()` rules also appear in the schema:

| Field rule               | In the JSON schema                                |
|--------------------------|---------------------------------------------------|
| `min_length=3`           | `"minLength": 3`                                  |
| `max_length=50`          | `"maxLength": 50`                                 |
| `gt=0`                   | `"exclusiveMinimum": 0`                           |
| `ge=0`                   | `"minimum": 0`                                    |
| `description="..."`      | `"description": "The price must be greater than zero"` |

```mermaid
flowchart LR
    F["Field() rules + json_schema_extra"] --> S["JSON Schema"]
    S --> D["Auto docs at /docs"]
```