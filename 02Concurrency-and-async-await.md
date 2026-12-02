# ⚡ Async in Python & FastAPI

> Notes on **asynchronous programming** — what problem it solves, how `async` / `await` work, what coroutines and the event loop are, and when async actually helps in FastAPI.

---

## 📑 Table of Contents

1. [What problem does async solve?](#1-what-problem-does-async-solve)
2. [Synchronous code](#2-synchronous-code)
3. [Asynchronous code](#3-asynchronous-code)
4. [Why this matters at scale](#4-why-this-matters-at-scale)
5. [Real-life analogy: the burger token](#5-real-life-analogy-the-burger-token)
6. [Async does NOT make everything faster](#6-async-does-not-make-everything-faster)
7. [I/O-bound vs CPU-bound](#7-io-bound-vs-cpu-bound)
8. [Concurrency vs Parallelism](#8-concurrency-vs-parallelism)
9. [How FastAPI uses `async def`](#9-how-fastapi-uses-async-def)
10. [`def` vs `async def` in FastAPI](#10-def-vs-async-def-in-fastapi)
11. [What is a Coroutine?](#11-what-is-a-coroutine)
12. [Coroutine example](#12-coroutine-example)
13. [Event Loop](#13-event-loop)
14. [Real-life analogy: the waiter](#14-real-life-analogy-the-waiter)
15. [Quick summary](#15-quick-summary)

---

## 1. What problem does async solve?

Imagine your FastAPI server receives 3 requests:

```
Request 1 → Database → waiting 2 sec
Request 2 → API      → waiting 2 sec
Request 3 → Database → waiting 2 sec
```

**Without async**, each request waits for the previous one:

```mermaid
gantt
    title Synchronous handling (≈ 6 seconds)
    dateFormat  s
    axisFormat  %Ss
    section Request 1
    Wait for DB     :a1, 0, 2s
    section Request 2
    Wait for API    :a2, after a1, 2s
    section Request 3
    Wait for DB     :a3, after a2, 2s
```

**Total ≈ 6 seconds**

### 💡 The key idea

When your program is waiting for something (database, network, file), **the CPU doesn't need to sit idle**. It can work on something else.

```mermaid
flowchart TD
    A[Request A] --> B[Ask database]
    B --> C{{WAIT}}
    C -.->|while waiting| D[Work on Request B]
    D --> E[Work on Request C]
    E --> F[Database A responds]
    C -.-> F
    F --> G[Continue Request A]
```

---

## 2. Synchronous code

A normal Python function:

```python
def get_user():
    data = get_data_from_database()
    return data
```

Conceptually:

```mermaid
flowchart TD
    S([Start]) --> C[Call database]
    C --> W{{WAIT 🛑 everything blocked}}
    W --> R[Database responds]
    R --> Ret([Return result])
```

The function is **synchronous**: nothing else can run while it waits.

---

## 3. Asynchronous code

```python
async def get_user():
    data = await get_data_from_database()
    return data
```

| Code | Meaning |
|------|---------|
| `async def get_user():` | This function can perform asynchronous operations. |
| `data = await get_data_from_database()` | Wait for this operation, but **while waiting, allow other asynchronous work to proceed.** |

---

## 4. Why this matters at scale

Suppose many users hit your server at the same time:

```
User A → Database → waiting
User B → API      → waiting
User C → Database → waiting
User D → File     → waiting
User E → Database → waiting
```

```mermaid
flowchart LR
    S((Server))
    S --> A[User A → DB → WAIT]
    S --> B[User B → API → WAIT]
    S --> C[User C → DB → WAIT]
    S --> D[User D → File → WAIT]
    A & B & C & D -.-> N[Server is free to handle other work]
```

Instead of one user blocking everyone else, the server keeps switching to whoever is **ready**.

---

## 5. Real-life analogy: the burger token

### 🧍 Synchronous: you stand at the counter

```mermaid
flowchart TD
    A[Order burger] --> B[WAIT] --> C[WAIT] --> D[WAIT] --> E[Burger ready] --> F[Continue your day]
```

### 🪑 Asynchronous: you take a token and sit down

```mermaid
flowchart TD
    A[Order burger] --> B[Get token #25] --> C[Go sit down]
    C --> D[Study] --> E[Talk] --> F[Check token] --> G[Burger ready 🍔]
```

You didn't waste the waiting time. You **did other useful things**.

---

## 6. Async does NOT make everything faster

> ⚠️ This is one of the biggest misconceptions.

If the operation is **CPU-heavy**, async isn't the main solution:

- Image processing
- Machine learning
- Deep learning
- Large matrix multiplication
- Video processing
- Heavy mathematical calculations

These are generally **CPU-bound** (or **GPU-bound**) workloads. Async helps when you are *waiting*, not when you are *calculating*.

---

## 7. I/O-bound vs CPU-bound

```mermaid
flowchart TD
    T{What is your program<br/>spending time on?}
    T -->|Waiting| IO[I/O-bound]
    T -->|Calculating| CPU[CPU-bound]
    IO --> IOX[Database · API · Network · File]
    IO --> IOU[✅ Use async def + await<br/>if the library supports it]
    CPU --> CPUX[Image processing · ML inference<br/>Matrix multiplication · Deep learning]
    CPU --> CPUU[⚙️ Use multiple processes / workers / GPU]
```

| | I/O-bound | CPU-bound |
|---|---|---|
| Time spent | **Waiting** | **Calculating** |
| Examples | Database, API, Network, File | Image processing, ML inference, Matrix multiplication |
| Best fit | `async def` + `await` (when the library supports async) | Multiprocessing, workers, GPU |

---

## 8. Concurrency vs Parallelism

### Concurrency
Multiple tasks make progress by **switching while waiting**.

```
Task A → WAIT
Task B → RUN
Task B → WAIT
Task C → RUN
Task A → CONTINUE
```

### Parallelism
Multiple tasks **actually execute at the same time** on multiple CPU cores/processes.

```
CPU Core 1 → Task A
CPU Core 2 → Task B
CPU Core 3 → Task C
CPU Core 4 → Task D
```

```mermaid
flowchart LR
    subgraph Concurrency["Concurrency: 1 worker, switching"]
        direction LR
        c1[A runs] --> c2[A waits] --> c3[B runs] --> c4[B waits] --> c5[A resumes]
    end
    subgraph Parallelism["Parallelism: many workers, same time"]
        direction TB
        p1[Core 1 → Task A]
        p2[Core 2 → Task B]
        p3[Core 3 → Task C]
    end
```

> `async` gives you **concurrency**. It does not by itself give you parallelism.

---

## 9. How FastAPI uses `async def`

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def home():
    return {"message": "Hello"}
```

---

## 10. `def` vs `async def` in FastAPI

| Situation | Use |
|-----------|-----|
| Async library with `await` | `async def` |
| Async database driver | `async def` |
| Async HTTP client | `async def` |
| Async Redis client | `async def` |
| Async Qdrant client | `async def` |
| Synchronous library | `def` can be appropriate |
| Don't know | `def` is a safe choice |
| No I/O and simple endpoint | Either can work |

```mermaid
flowchart TD
    Q{Does the endpoint use a library<br/>that supports await?}
    Q -->|Yes| A[✅ async def]
    Q -->|No: sync library| B[✅ def]
    Q -->|Not sure| C[✅ def is the safe choice]
```

---

## 11. What is a Coroutine?

A **coroutine** is an asynchronous task that can **pause while waiting** and allow other tasks to run.

### Normal function

```python
def get_data():
    return "Data"

result = get_data()
print(result)   # Data
```

```mermaid
flowchart LR
    A["get_data()"] --> B[execute] --> C["return 'Data'"]
```

### Coroutine

```python
async def get_data():
    return "Data"

result = get_data()
```

This does **not** immediately give you `"Data"`. It creates a **coroutine object**. You must `await` it (or run it with the event loop) to get the result.

### Why use coroutines?

They are useful when your application waits for I/O:

- Database requests
- HTTP/API requests
- Redis
- Qdrant
- File/network operations
- External AI/LLM APIs

```mermaid
sequenceDiagram
    participant A as Coroutine A
    participant L as Event Loop
    participant B as Other coroutines
    participant DB as Database
    A->>DB: await database
    A-->>L: PAUSE
    L->>B: run other coroutines
    DB-->>L: response ready
    L->>A: resume
```

---

## 12. Coroutine example

```python
import asyncio

async def get_data():
    print("Starting...")

    await asyncio.sleep(2)

    print("Data received")
    return "Hello"

async def main():
    result = await get_data()
    print(result)

asyncio.run(main())
```

**Output**

```
Starting...
Data received
Hello
```

**Step by step**

```mermaid
flowchart TD
    A["Call get_data()"] --> B[Coroutine starts]
    B --> C["'Starting...' printed"]
    C --> D["await asyncio.sleep(2)"]
    D --> E[Coroutine pauses]
    E --> F[2 seconds pass]
    F --> G[Coroutine resumes]
    G --> H["'Data received' printed"]
    H --> I["return 'Hello'"]
    I --> J["result = 'Hello'"]
```

### 🚀 Bonus: running tasks concurrently with `asyncio.gather`

This is where the 6 s → 2 s improvement from Section 1 actually happens:

```python
import asyncio
import time

async def fetch(name):
    print(f"{name} started")
    await asyncio.sleep(2)      # simulates DB / API wait
    print(f"{name} done")
    return name

async def main():
    start = time.perf_counter()
    results = await asyncio.gather(
        fetch("Request 1"),
        fetch("Request 2"),
        fetch("Request 3"),
    )
    print(results, f"→ {time.perf_counter() - start:.1f}s")

asyncio.run(main())
# ['Request 1', 'Request 2', 'Request 3'] → 2.0s   (not 6s!)
```

---

## 13. Event Loop

The **event loop** is a mechanism that manages and runs asynchronous tasks, switching to other tasks when the current task is waiting for I/O.

Think of it as a **manager** that keeps asking:

> *"Which task is ready to run?"*

### Without async

```mermaid
flowchart TD
    A[Request A] --> A1[Wait for database] --> A2[Finish]
    A2 --> B[Request B] --> B1[Wait for API] --> B2[Finish]
    B2 --> C[Request C]
```

The server spends a lot of time **waiting**.

### With an event loop

```mermaid
flowchart TD
    EL((EVENT LOOP))
    EL --> RA[Request A]
    EL --> RB[Request B]
    EL --> RC[Request C]
    RA --> WA[await]
    RB --> WB[await]
    RC --> WC[await]
    WA & WB & WC --> R[Run whichever task is ready]
    R --> EL
```

---

## 14. Real-life analogy: the waiter

Imagine you are a waiter with three customers:

```
Customer A → ordered pizza
Customer B → ordered burger
Customer C → ordered pasta
```

The kitchen says: *"Pizza will take 15 minutes."*

### ❌ Bad waiter (blocking)

```mermaid
flowchart TD
    A[Give pizza order] --> B[Wait] --> C[Wait] --> D[Wait] --> E[Serve pizza]
```

### ✅ Smart waiter (event loop)

```mermaid
flowchart TD
    A[Give pizza order] --> B[Go to Customer B]
    B --> C[Take burger order]
    C --> D[Go to Customer C]
    D --> E[Take pasta order]
    E --> F[Check pizza]
    F --> G[Serve pizza 🍕]
```

| Analogy | Concept |
|---------|---------|
| 🧑‍🍳 Waiter | **Event loop** |
| 🧑‍🤝‍🧑 Customers | **Tasks** |
| ⏳ Kitchen waiting | **I/O** |

---

## 15. Quick summary

| Concept | One-liner |
|---------|-----------|
| **Synchronous** | One thing at a time; waiting blocks everything. |
| **Asynchronous** | While waiting, other work can proceed. |
| **`async def`** | Defines a function that can use `await` (returns a coroutine). |
| **`await`** | Pause here until the result is ready, and let others run. |
| **Coroutine** | A task that can pause and resume. |
| **Event loop** | The manager that decides which task runs next. |
| **I/O-bound** | Mostly waiting → async helps. |
| **CPU-bound** | Mostly calculating → async doesn't help; use processes/workers/GPU. |
| **Concurrency** | Switching between tasks while they wait. |
| **Parallelism** | Truly running at the same time on multiple cores. |

> ⭐ **Rule of thumb for FastAPI:** use `async def` when your endpoint awaits an async library; use plain `def` for synchronous libraries or when unsure.