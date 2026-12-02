# ⚙️ FastAPI: Settings and Environment Variables

> **Settings** keep configuration (database URL, secret keys, API keys, debug mode) **outside your source code**. FastAPI uses **environment variables**, a `.env` file and **Pydantic Settings** (`BaseSettings`) to read, convert and validate that configuration.

---

## 📑 Table of Contents

1. [What are Settings?](#1-what-are-settings)
2. [What is an Environment Variable?](#2-what-is-an-environment-variable)
3. [Reading environment variables in Python](#3-reading-environment-variables-in-python)
4. [Why use environment variables?](#4-why-use-environment-variables)
5. [Why do we need Pydantic Settings?](#5-why-do-we-need-pydantic-settings)
6. [Using settings inside FastAPI](#6-using-settings-inside-fastapi)
7. [Setting environment variables when running the app](#7-setting-environment-variables-when-running-the-app)
8. [Settings in another module (`config.py`)](#8-settings-in-another-module-configpy)
9. [What is `.env`?](#9-what-is-env)
10. [Create `.env` and tell Pydantic to read it](#10-create-env-and-tell-pydantic-to-read-it)
11. [Complete `.env` example for the AI Task Management project](#11-complete-env-example-for-the-ai-task-management-project)
12. [Project structure and `.gitignore`](#12-project-structure-and-gitignore)
13. [`get_settings()` with `@lru_cache` and `Depends`](#13-get_settings-with-lru_cache-and-depends)
14. [Complete flow](#14-complete-flow)
15. [Extra: Priority order](#15-extra-priority-order)
16. [Extra: Common mistakes](#16-extra-common-mistakes)
17. [Quick summary](#17-quick-summary)

---

## 1. What are Settings?

Imagine you have this code:

```python
DATABASE_URL = "postgresql://postgres:password@localhost/mydb"

SECRET_KEY = "my-super-secret-key"
```

❌ This is a **problem**. Why?

Because configuration and **secrets are directly inside your source code**. If you push this code to GitHub, everyone can see your password and secret key.

Instead, we want:

```mermaid
flowchart TD
    A["Python code"] --> B["Settings object"]
    B --> C["Environment variables"]
    C --> D["DATABASE_URL"]
    C --> E["SECRET_KEY"]
    C --> F["API_KEY"]
    C --> G["DEBUG"]
```

---

## 2. What is an Environment Variable?

An **environment variable** is a value stored **outside your Python code** and made available to your application through the **operating system**.

For example:

```
APP_NAME=Task Management API
ADMIN_EMAIL=admin@example.com
DATABASE_URL=postgresql://...
SECRET_KEY=abc123
```

```mermaid
flowchart LR
    OS["Operating System<br/>(environment variables)"] --> APP["Your Python app<br/>reads the values"]
```

---

## 3. Reading environment variables in Python

```python
import os

name = os.getenv("MY_NAME", "World")
print(f"Hello {name} from python")
```

| Part | Meaning |
|------|---------|
| `os.getenv("MY_NAME", "World")` | Read `MY_NAME`. If it doesn't exist, use `"World"` |

**Output** (when `MY_NAME` is not set)

```
Hello World from python
```

**Output** (when `MY_NAME=Kedar`)

```
Hello Kedar from python
```

> 📝 `os.getenv()` always returns a **string** (or the default / `None`). Even `PORT=8000` comes back as `"8000"`, not `8000`.

---

## 4. Why use environment variables?

Suppose you have three environments:

| Environment | `DATABASE_URL` |
|-------------|----------------|
| **Development** | `postgresql://localhost/dev_db` |
| **Testing** | `postgresql://localhost/test_db` |
| **Production** | `postgresql://production-server/prod_db` |

```mermaid
flowchart LR
    CODE["Same Python code"] --> D["Dev<br/>dev_db"]
    CODE --> T["Test<br/>test_db"]
    CODE --> P["Production<br/>prod_db"]
```

✅ Your Python code **doesn't need to change**. Only the environment variables change.

---

## 5. Why do we need Pydantic Settings?

Without Pydantic Settings, you could manually read environment variables:

```python
import os

database_url = os.getenv("DATABASE_URL")
```

But then you have to manually handle:

1. Type conversion
2. Validation
3. Default values
4. Missing values
5. Configuration organization

**Pydantic Settings** makes this much cleaner. First install it (in Pydantic v2 it is a separate package):

```bash
pip install pydantic-settings
```

Then define:

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    port: int = 8000
    debug: bool = False
```

and Pydantic handles the **conversion and validation**.

| Field | Meaning |
|-------|---------|
| `database_url: str` | **Required**. No default, so it must be provided |
| `port: int = 8000` | Optional. Default `8000`, and `"8080"` is converted to `8080` |
| `debug: bool = False` | Optional. `"true"`, `"1"`, `"yes"` are converted to `True` |

```mermaid
flowchart LR
    ENV["Environment variables<br/>(all strings)"] --> BS["BaseSettings"]
    BS --> V["Convert types + validate"]
    V --> S["Settings object<br/>(typed values)"]
```

> 💡 Environment variable names are **not case-sensitive** here: `DATABASE_URL` fills the field `database_url`.

---

## 6. Using settings inside FastAPI

```python
from fastapi import FastAPI
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    app_name: str = "Task Management API"
    admin_email: str
    items_per_user: int = 50


settings = Settings()

app = FastAPI()


@app.get("/info")
def info():
    return {
        "app_name": settings.app_name,
        "admin_email": settings.admin_email,
        "items_per_user": settings.items_per_user
    }
```

| Line | What it does |
|------|--------------|
| `class Settings(BaseSettings)` | Defines which settings exist, their types and defaults |
| `settings = Settings()` | Creates the object. Values are read from the environment **here** |
| `settings.app_name` | Use the value anywhere in your code |

> ⚠️ **Fixed from the original notes:** the original used `class settings(...)` and then `settings = settings()`. That gives the **class and the object the same name**, so the class is lost. Use a capital `Settings` for the class and a small `settings` for the object. The original also used `response_model=settings` (the object, not a model), so I removed it.

---

## 7. Setting environment variables when running the app

**Windows PowerShell**

```powershell
$Env:ADMIN_EMAIL = "deadpool@example.com"
$Env:APP_NAME = "ChimichangApp"
fastapi run main.py
```

**Linux / macOS (bash)**

```bash
export ADMIN_EMAIL="deadpool@example.com"
export APP_NAME="ChimichangApp"
fastapi run main.py
```

(If you use `uv`, run `uv run fastapi run main.py`.)

Result:

| Setting | Value | Why |
|---------|-------|-----|
| `admin_email` | `"deadpool@example.com"` | Set by `ADMIN_EMAIL` |
| `app_name` | `"ChimichangApp"` | Set by `APP_NAME` |
| `items_per_user` | `50` | Not set, so it keeps the **default** |

**Request**

```
GET /info
```

**Output (response)**

```json
{
  "app_name": "ChimichangApp",
  "admin_email": "deadpool@example.com",
  "items_per_user": 50
}
```

**What if a required value is missing?** If `ADMIN_EMAIL` is not set, the app **fails at startup** (before any request):

```
pydantic_core._pydantic_core.ValidationError: 1 validation error for Settings
admin_email
  Field required [type=missing, input_value={}, input_type=dict]
```

> 💡 This is good. You find the configuration problem immediately, not later when a user hits the endpoint.

---

## 8. Settings in another module (`config.py`)

For a larger application, you shouldn't put your settings class inside `main.py`.

Instead:

```
app/
│
├── __init__.py
├── main.py
└── config.py
```

**`config.py`**

```python
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    app_name: str = "Task Management API"
    admin_email: str
    items_per_user: int = 50


settings = Settings()
```

**`main.py`**

```python
from fastapi import FastAPI

from .config import settings


app = FastAPI()


@app.get("/info")
async def info():
    return {
        "app_name": settings.app_name,
        "admin_email": settings.admin_email,
        "items_per_user": settings.items_per_user
    }
```

```mermaid
flowchart LR
    C["config.py<br/>Settings + settings"] -->|"from .config import settings"| M["main.py"]
    C -->|"from ..config import settings"| R["routers/tasks.py"]
```

> 📝 `from .config import settings` is a **relative import**. It works when you run the app as a package (`fastapi dev app/main.py` or `uvicorn app.main:app`). See the *Bigger Applications* notes.

---

## 9. What is `.env`?

Setting variables manually in the terminal every time is boring:

```
APP_NAME="Task Management API"
ADMIN_EMAIL="admin@example.com"
ITEMS_PER_USER=50
```

A **`.env` file** stores these values in a normal text file in your project. Your app reads it automatically.

```mermaid
flowchart LR
    F[".env file"] --> P["Pydantic Settings"] --> S["settings object"]
```

---

## 10. Create `.env` and tell Pydantic to read it

Project:

```
task-management/
│
├── app/
│   ├── main.py
│   └── config.py
│
├── .env
└── requirements.txt
```

**`.env`**

```
APP_NAME="Task Management API"
ADMIN_EMAIL="admin@example.com"
ITEMS_PER_USER=100
```

**`config.py`**

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):

    app_name: str = "Awesome API"
    admin_email: str
    items_per_user: int = 50

    model_config = SettingsConfigDict(
        env_file=".env"
    )
```

The important part is:

```python
model_config = SettingsConfigDict(
    env_file=".env"
)
```

This tells Pydantic:

> *"Read configuration values from the `.env` file."*

**Output** (`GET /info`)

```json
{
  "app_name": "Task Management API",
  "admin_email": "admin@example.com",
  "items_per_user": 100
}
```

The value `100` comes from `.env`, not from the default `50`.

---

## 11. Complete `.env` example for the AI Task Management project

For a Task Management + AI backend, you might eventually have:

**`.env`**

```
APP_NAME="AI Task Management API"
ENVIRONMENT="development"

DATABASE_URL="postgresql://postgres:password@localhost/task_db"

SECRET_KEY="your-secret-key"

JWT_ALGORITHM="HS256"

ACCESS_TOKEN_EXPIRE_MINUTES=30

REDIS_URL="redis://localhost:6379"

QDRANT_URL="http://localhost:6333"

OPENAI_API_KEY="your-api-key"
```

Then your settings model could be:

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):

    app_name: str = "AI Task Management API"

    environment: str = "development"

    database_url: str

    secret_key: str

    jwt_algorithm: str = "HS256"

    access_token_expire_minutes: int = 30

    redis_url: str

    qdrant_url: str

    openai_api_key: str

    model_config = SettingsConfigDict(
        env_file=".env"
    )


settings = Settings()
```

| `.env` key | Settings field | Type |
|-----------|----------------|------|
| `APP_NAME` | `app_name` | `str` (default available) |
| `DATABASE_URL` | `database_url` | `str` (**required**) |
| `SECRET_KEY` | `secret_key` | `str` (**required**) |
| `JWT_ALGORITHM` | `jwt_algorithm` | `str` (default `"HS256"`) |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `access_token_expire_minutes` | `int` (`"30"` → `30`) |
| `REDIS_URL` | `redis_url` | `str` (**required**) |
| `QDRANT_URL` | `qdrant_url` | `str` (**required**) |
| `OPENAI_API_KEY` | `openai_api_key` | `str` (**required**) |

---

## 12. Project structure and `.gitignore`

```
task-management/
│
├── app/
│   │
│   ├── __init__.py
│   │
│   ├── main.py
│   │
│   ├── config.py
│   │
│   ├── dependencies.py
│   │
│   └── routers/
│       ├── __init__.py
│       ├── auth.py
│       ├── users.py
│       └── tasks.py
│
├── .env
│
├── .gitignore
│
└── requirements.txt
```

| File | Purpose |
|------|---------|
| `config.py` | The `Settings` class |
| `.env` | The **real** values (secrets). **Never push it to GitHub** |
| `.gitignore` | Tells Git which files to ignore |
| `requirements.txt` | Python packages (`fastapi`, `pydantic-settings`, ...) |

> 🔒 **Very important:** add `.env` to `.gitignore`, so your passwords and API keys never reach GitHub.

**`.gitignore`**

```
.env
__pycache__/
.venv/
```

A common practice is to also commit a **`.env.example`** file with fake values, so other people know which variables the project needs:

```
APP_NAME="Task Management API"
DATABASE_URL="postgresql://user:password@localhost/dbname"
SECRET_KEY="change-me"
```

```mermaid
flowchart LR
    A[".env<br/>real secrets"] -->|"in .gitignore"| X["❌ Not pushed"]
    B[".env.example<br/>fake values"] -->|"committed"| Y["✅ On GitHub"]
```

---

## 13. `get_settings()` with `@lru_cache` and `Depends`

**`config.py`**

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):

    app_name: str = "Task Management API"

    environment: str = "development"

    database_url: str

    secret_key: str

    jwt_algorithm: str = "HS256"

    access_token_expire_minutes: int = 30

    model_config = SettingsConfigDict(
        env_file=".env"
    )
```

**`main.py`**

```python
from functools import lru_cache
from typing import Annotated

from fastapi import Depends, FastAPI

from .config import Settings


app = FastAPI(
    title="Task Management API"
)


@lru_cache
def get_settings():
    return Settings()


@app.get("/info")
async def info(
    settings: Annotated[
        Settings,
        Depends(get_settings)
    ]
):
    return {
        "app_name": settings.app_name,
        "environment": settings.environment
    }
```

**`.env`**

```
APP_NAME="AI Task Management API"
ENVIRONMENT="development"

DATABASE_URL="postgresql://postgres:password@localhost/task_db"

SECRET_KEY="change-this-secret"

JWT_ALGORITHM="HS256"

ACCESS_TOKEN_EXPIRE_MINUTES=30
```

**Request**

```
GET /info
```

**Output (response)**

```json
{
  "app_name": "AI Task Management API",
  "environment": "development"
}
```

| Part | Why we use it |
|------|---------------|
| `get_settings()` | A function that creates the `Settings` object |
| `@lru_cache` | Remembers the result, so `Settings()` (and the `.env` file read) runs **only once**, not on every request |
| `Depends(get_settings)` | FastAPI **injects** the settings into the endpoint |
| `Annotated[Settings, Depends(...)]` | Gives the parameter its type (`Settings`) **and** tells FastAPI where it comes from |

> ⚠️ Only return **safe** values. Do **not** return `secret_key`, `database_url` or API keys in a response. Here `/info` returns only `app_name` and `environment`.

---

## 14. Complete flow

```mermaid
flowchart TD
    ENV[".env"] --> K1["APP_NAME<br/>SECRET_KEY"]
    ENV --> K2["DATABASE_URL<br/>JWT_ALGORITHM"]
    K1 --> BS["BaseSettings"]
    K2 --> BS
    BS --> S["Settings()"]
    S --> G["get_settings()"]
    G --> L["@lru_cache"]
    L --> D["FastAPI Depends"]
    D --> E["API endpoint"]
```

| Step | What happens |
|------|--------------|
| 1 | Values are written in `.env` |
| 2 | `BaseSettings` reads them and converts / validates the types |
| 3 | `Settings()` creates the settings object |
| 4 | `get_settings()` returns it, and `@lru_cache` keeps it in memory |
| 5 | `Depends` gives it to your endpoint |

---

## 15. Extra: Priority order

If the same setting is defined in several places, Pydantic Settings uses this order (highest priority first):

| Priority | Source | Example |
|----------|--------|---------|
| 1 | Values passed directly in code | `Settings(app_name="Test")` |
| 2 | **Environment variables** | `$Env:APP_NAME = "ChimichangApp"` |
| 3 | **`.env` file** | `APP_NAME="Task Management API"` |
| 4 | **Default value** in the class | `app_name: str = "Awesome API"` |

```mermaid
flowchart LR
    A["Code arguments"] --> B["Environment variables"] --> C[".env file"] --> D["Class defaults"]
```

So a real environment variable **overrides** the `.env` file. This is useful in production, where you set the variables on the server and don't use a `.env` file at all.

---

## 16. Extra: Common mistakes

| ❌ Mistake | ✅ Fix |
|-----------|--------|
| Secrets written directly in the code | Put them in `.env` / environment variables |
| Pushing `.env` to GitHub | Add `.env` to `.gitignore`. Commit `.env.example` instead |
| `class settings(...)` and `settings = settings()` | Class `Settings`, object `settings` |
| Different names in code and notes (`item_per_user` vs `items_per_user`) | Keep names consistent. They must also match the `.env` key (`ITEMS_PER_USER`) |
| Forgetting `pip install pydantic-settings` | Pydantic v2 needs this extra package |
| `.env` not found | `env_file=".env"` is relative to the folder where you **run** the app. Run from the project root |
| Extra keys in `.env` that are not in `Settings` | Add the fields, or use `SettingsConfigDict(env_file=".env", extra="ignore")` |
| Returning `secret_key` or API keys in a response | Return only safe values |
| Calling `Settings()` on every request | Use `@lru_cache` on `get_settings()` |
| Quotes or spaces mistakes in `.env` (`APP_NAME = x`) | Use `KEY=value` or `KEY="value"` |

---

## 17. Quick summary

| Concept | One-liner |
|---------|-----------|
| **Settings** | Configuration kept outside the source code. |
| **Environment variable** | A value stored in the operating system and read by the app. |
| **`os.getenv()`** | Reads one variable as a string, manually. |
| **`BaseSettings`** | Pydantic class that reads, converts and validates settings. |
| **`.env` file** | Text file with `KEY=value` lines for local development. |
| **`SettingsConfigDict(env_file=".env")`** | Tells Pydantic to read the `.env` file. |
| **`config.py`** | A separate module that holds `Settings` and `settings`. |
| **`@lru_cache`** | Creates the settings only once and reuses them. |
| **`Depends(get_settings)`** | Injects the settings into an endpoint. |
| **`.gitignore`** | Keeps `.env` (secrets) out of GitHub. |

> ⭐ **Rule of thumb:** *Code stays the same. Only the settings change. Keep secrets in `.env` or the environment, never in the code, and never push `.env` to GitHub.*