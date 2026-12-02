# Python Types & FastAPI Notes

## Table of Contents

1. [What are Python Types?](#1-what-are-python-types)
2. [Function Type Hints](#2-function-type-hints)
3. [Why does FastAPI care about types?](#3-why-does-fastapi-care-about-types)

---

## 1. What are Python Types?

Python is **dynamically typed**, but you can specify what type of data a variable or function expects.

```python
name: str = "Kedar"
age: int = 20
height: float = 5.8
is_student: bool = True
```

| Variable     | Type hint | Value     |
|--------------|-----------|-----------|
| `name`       | `str`     | `"Kedar"` |
| `age`        | `int`     | `20`      |
| `height`     | `float`   | `5.8`     |
| `is_student` | `bool`    | `True`    |

```mermaid
flowchart LR
    A["name: str = 'Kedar'"] --> B["variable name"]
    A --> C["type hint"]
    A --> D["value"]
```

---

## 2. Function Type Hints

```python
def add(a: int, b: int) -> int:
    return a + b

# a      -> int
# b      -> int
# return -> int

result = add(10, 20)

print(result)
```

```mermaid
flowchart LR
    A["a: int"] --> F["add(a, b)"]
    B["b: int"] --> F
    F --> R["return: int"]
```

---

## 3. Why does FastAPI care about types?

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id}
```

`user_id: int` tells FastAPI: **"This parameter should be an integer."**

So if someone requests:

- `/users/25` -> FastAPI converts and validates `25` as an integer.
- `/users/abc` -> invalid, because `"abc"` cannot be interpreted as an `int`.

```mermaid
flowchart TD
    A["Request: /users/{user_id}"] --> B{"user_id: int"}
    B -->|"/users/25"| C["Converted and validated as int"]
    C --> D["get_user(25) runs"]
    B -->|"/users/abc"| E["Invalid: 'abc' is not an int"]
```

FastAPI uses Python type hints together with **Pydantic** to:

- provide data validation
- generate OpenAPI documentation automatically

```mermaid
flowchart LR
    T["Python type hints"] --> P["Pydantic"]
    P --> V["Data validation"]
    T --> O["Automatic OpenAPI documentation"]
```