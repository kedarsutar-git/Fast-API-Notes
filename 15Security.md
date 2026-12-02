# 🔐 FastAPI: Security, OAuth2 & Bearer Tokens

> **API Security** controls **who** is making a request (**Authentication**) and **what** they are allowed to access (**Authorization**). FastAPI integrates with **OpenAPI** and provides built-in security utilities like **`OAuth2PasswordBearer`** to extract tokens and document protected routes automatically.

---

## 📑 Table of Contents

1. [What is Security in an API?](#1-what-is-security-in-an-api)
2. [Authentication vs Authorization](#2-authentication-vs-authorization)
3. [OAuth2 vs OAuth1](#3-oauth2-vs-oauth1)
4. [OpenID Connect (OIDC)](#4-openid-connect-oidc)
5. [OpenAPI & Swagger UI](#5-openapi--swagger-ui)
6. [API Keys & HTTP Authentication](#6-api-keys--http-authentication)
7. [Bearer Tokens](#7-bearer-tokens)
8. [Complete Authentication Flow](#8-complete-authentication-flow)
9. [FastAPI Security Utilities: `OAuth2PasswordBearer`](#9-fastapi-security-utilities-oauth2passwordbearer)
10. [Complete FastAPI Example](#10-complete-fastapi-example)
11. [The Most Important Mental Model](#11-the-most-important-mental-model)
12. [Extra: Testing in Swagger UI](#12-extra-testing-in-swagger-ui)
13. [Extra: Common Mistakes](#13-extra-common-mistakes)
14. [Quick Summary](#14-quick-summary)

---

## 1. What is Security in an API?

When building an API, you need reliable answers to five core questions:
- **Who** is this user?
- Is this user **logged in**?
- **What** is this user allowed to access or modify?
- Is the request genuinely coming from an **authenticated user**?
- How do we **protect passwords and tokens**?

Suppose your API exposes these endpoints:

```
GET    /products
POST   /products
DELETE /products
GET    /profile
```

You do not want everyone to access everything. Some endpoints stay **public**, while others are **protected**:

```mermaid
flowchart TD
    F["FastAPI"] --> Pub["Public Routes"]
    F --> Prot["Protected Routes"]
    Pub --> P1["GET /products"]
    Prot --> P2["GET /profile<br/>🔐 Login required"]
```

### How a user accesses a protected route

```mermaid
flowchart TD
    A["User sends Username + Password"] --> B["POST /token"]
    B --> C["Verify user credentials"]
    C --> D["Server returns Access Token"]
    D --> E["Frontend stores token"]
    E --> F["Request protected API"]
    F --> G["Header: Authorization: Bearer TOKEN"]
```

---

## 2. Authentication vs Authorization

### 1. Authentication — *"Who are you?"*

**Authentication** verifies the identity of a user, service, or device before granting access to a system.

```mermaid
flowchart TD
    C["Username: kedar<br/>Password: ********"] --> V{"Are credentials valid?"}
    V -->|YES| U["User identified = Kedar ✅"]
    V -->|NO| R["401 Unauthorized ❌"]
```

#### Common Authentication Methods

| Method | How it works |
|--------|--------------|
| **Username & Password** | Verifies identity by matching a registered username/email and password against stored credentials. |
| **Multi-Factor Authentication (MFA)** | Requires two or more independent factors (for example, a password plus a fingerprint or verification code). |
| **Biometric Authentication** | Uses unique physical traits such as fingerprints, facial recognition, or iris scans. |
| **One-Time Password (OTP)** | Uses a temporary verification code sent via SMS, email, or an authenticator app (valid once or for a short window). |

---

### 2. Authorization — *"What are you allowed to do?"*

**Authorization** determines what an already-authenticated user is permitted to access or execute.

> 📝 **Real-world example:** In an online banking app, **authentication** verifies who you are when you log in, while **authorization** decides whether you are allowed to transfer money or view a specific account.

For example, comparing a normal user (**Kedar**) vs an **Admin**:

| Endpoint | Kedar (Normal User) | Admin (Administrator) |
|----------|---------------------|-----------------------|
| `GET /profile` | ✅ Allowed | ✅ Allowed |
| `GET /posts` | ✅ Allowed | ✅ Allowed |
| `DELETE /users/10` | ❌ Forbidden (`403`) | ✅ Allowed |

### Authentication vs Authorization at a Glance

| Aspect | Authentication | Authorization |
|--------|----------------|---------------|
| **Core question** | *"Who are you?"* | *"What are you allowed to do?"* |
| **Happens** | First (identity check) | Second (permission check) |
| **Driven by** | Passwords, MFA, OAuth2, OIDC | Roles, permissions, scopes |
| **Typical failure status** | `401 Unauthorized` | `403 Forbidden` |

---

## 3. OAuth2 vs OAuth1

### OAuth 2.0 (OAuth2)

**OAuth 2.0** is an **authorization framework** (a specification) defining standard ways to handle authentication and delegated authorization.

You see OAuth2 everywhere in **"Login with..."** buttons:
- Login with **Google**
- Login with **GitHub**
- Login with **Facebook** / **X**

```mermaid
flowchart TD
    A["Your App"] -->|"Click 'Login with Google'"| G["Google"]
    G -->|"Verifies user identity"| V["User approved"]
    V -->|"Returns authorization info / token"| A
```

### OAuth 1.0 (OAuth1)

**OAuth1** is an older, much more complicated specification that included custom rules for manually signing and encrypting every request. Modern web APIs (and FastAPI's docs) rarely use OAuth1—**OAuth2 over HTTPS** replaced it.

---

## 4. OpenID Connect (OIDC)

**OpenID Connect (OIDC)** is an **authentication layer built on top of OAuth 2.0** that adds standardized user identity information via an **ID token**.

```mermaid
flowchart LR
    O["OAuth2<br/>(Authorization)"] --> OIDC["OpenID Connect<br/>(Authentication + Identity Info)"]
```

| Standard | Question it answers |
|----------|---------------------|
| **OAuth2** | *"What is this application allowed to access?"* |
| **OpenID Connect (OIDC)** | *"Who is this user?"* |

---

## 5. OpenAPI & Swagger UI

**OpenAPI** is an open specification for describing REST APIs—and FastAPI is built directly on top of it. Because FastAPI knows your security schemes via OpenAPI, it automatically generates interactive docs and authentication buttons in **Swagger UI** and **ReDoc**.

```mermaid
flowchart TD
    A["FastAPI Application"] --> B["OpenAPI Schema (/openapi.json)"]
    B --> C["Swagger UI (/docs)"]
    B --> D["ReDoc (/redoc)"]
```

---

## 6. API Keys & HTTP Authentication

### API Key

An **API key** is a secret value used to identify or authorize a client application (often sent in a custom header like `X-API-Key`).

```
X-API-Key: abc123xyz
```

```mermaid
flowchart TD
    C["Client"] -->|"X-API-Key: abc123xyz"| F["FastAPI"]
    F -->|"Check API key"| DB["Database / Service"]
```

### HTTP Authentication Schemes

OpenAPI natively supports standard HTTP authentication mechanisms:
- **HTTP Basic** (Base64-encoded `username:password`)
- **HTTP Bearer** *(most common in modern REST APIs)*
- **HTTP Digest**

---

## 7. Bearer Tokens

A **Bearer token** is sent inside the HTTP `Authorization` header using the word `Bearer` followed by a space and the token:

```http
Authorization: Bearer eyJhbGciOi...
```

```mermaid
flowchart LR
    H["Authorization Header"] --> S["Scheme: Bearer"]
    H --> T["Value: TOKEN (e.g. abc123)"]
```

The word **`Bearer`** tells the server which authentication scheme the client is using.

### Why is it called "Bearer"?

Think of a **physical movie or train ticket**: whoever *bears* (holds) the ticket gets entry.

```mermaid
flowchart LR
    T1["Physical Ticket"] --> B1["Bearer (holder)"] --> A1["Allowed entry ✅"]
```

```mermaid
flowchart LR
    T2["Access Token"] --> B2["Bearer (client sending token)"] --> A2["Accesses protected resource ✅"]
```

> 📝 Because **anyone** holding a bearer token can use it, always send Bearer tokens over **HTTPS** so they cannot be intercepted in transit.

---

## 8. Complete Authentication Flow

Here is the end-to-end journey from logging in to accessing a protected endpoint:

```mermaid
flowchart TD
    U["User"] -->|"username + password"| T["FastAPI: POST /token"]
    T -->|"Verify credentials"| DB["Database"]
    DB -->|"Valid ✅"| CT["Create Access Token"]
    CT --> AT["Return Access Token to Client"]
    AT -->|"GET /users/me<br/>Authorization: Bearer TOKEN"| P["Protected API: /users/me"]
    P --> R["JSON Response"]
```

---

## 9. FastAPI Security Utilities: `OAuth2PasswordBearer`

FastAPI includes ready-to-use security classes in `fastapi.security`:

```python
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")
```

### What does `OAuth2PasswordBearer` do?

When a client sends a request with an `Authorization: Bearer ...` header:

```http
GET /users/me
Authorization: Bearer abc123
```

`OAuth2PasswordBearer` inspects the `Authorization` header, verifies the scheme is `Bearer`, and **extracts the raw token string** (`"abc123"`):

```mermaid
flowchart TD
    R["HTTP Request<br/>Authorization: Bearer abc123"] --> O["OAuth2PasswordBearer"]
    O -->|"Extracts token"| V["'abc123'"]
```

- If the `Authorization` header is **missing** or does not start with `Bearer `, FastAPI automatically stops the request and returns **`401 Unauthorized`**.
- `tokenUrl="token"` tells OpenAPI/Swagger UI that the client should send username and password to `/token` to obtain a token.

> 💡 **`tokenUrl="token"` does NOT create the `/token` endpoint for you**—it only declares the URL where your login endpoint will live so Swagger UI knows where to send credentials.

---

## 10. Complete FastAPI Example

```python
from typing import Annotated
from fastapi import Depends, FastAPI
from fastapi.security import OAuth2PasswordBearer

app = FastAPI()

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.get("/users/me")
async def read_users_me(token: Annotated[str, Depends(oauth2_scheme)]):
    return {"token": token}
```

> 💡 **Style note:** You can also write `token: str = Depends(oauth2_scheme)` (the older style). Using `Annotated[str, Depends(oauth2_scheme)]` matches FastAPI's current recommended dependency style.

**Request 1 (with valid Bearer header)**

```http
GET /users/me
Authorization: Bearer abc123
```

**Output (response)**: `200 OK`

```json
{
  "token": "abc123"
}
```

**Request 2 (missing `Authorization` header)**

```http
GET /users/me
```

**Output (response)**: `401 Unauthorized`

```json
{
  "detail": "Not authenticated"
}
```

---

## 11. The Most Important Mental Model

Don't try to memorize every acronym in isolation—anchor everything to this flow:

```mermaid
flowchart TD
    S["SECURITY"] --> AuthN["Authentication<br/>'Who are you?'"]
    S --> AuthZ["Authorization<br/>'What can you do?'"]
    AuthN --> M1["Username / Password<br/>OAuth2<br/>OIDC"]
    AuthZ --> M2["Roles<br/>Permissions<br/>Scopes"]
    M1 --> TK["TOKEN"]
    TK --> HD["Authorization: Bearer TOKEN"]
    HD --> FA["FastAPI (OAuth2PasswordBearer)"]
    FA --> EP["Protected Endpoint"]
```

---

## 12. Extra: Testing in Swagger UI

Run your app:

```bash
fastapi dev main.py
# or: uvicorn main:app --reload
```

Open **http://127.0.0.1:8000/docs**.

```mermaid
flowchart LR
    A["Open /docs"] --> B["Notice the green 'Authorize' 🔒 button"]
    B --> C["Click Authorize & enter credentials"]
    C --> D["Pick GET /users/me → Try it out"]
    D --> E["Execute & inspect response"]
```

> 📝 Until you create the actual `POST /token` endpoint, clicking **Authorize** in Swagger UI will try to call `/token` and return `404 Not Found`. To test `GET /users/me` right now, you can send a header directly with `curl`:
> ```bash
> curl -H "Authorization: Bearer abc123" [http://127.0.0.1:8000/users/me](http://127.0.0.1:8000/users/me)
> ```

---

## 13. Extra: Common Mistakes

| ❌ Mistake | ✅ Fix |
|-----------|--------|
| Confusing Authentication (`401`) with Authorization (`403`) | Authentication = identity (*who you are*); Authorization = permissions (*what you can do*) |
| Assuming `OAuth2PasswordBearer(tokenUrl="token")` creates `/token` | It only declares the URL in OpenAPI; you still write `@app.post("/token")` yourself |
| Sending `Authorization: abc123` without the word `Bearer` | Include the scheme prefix: `Authorization: Bearer abc123` |
| Thinking `OAuth2PasswordBearer` validates the token's signature | It only *extracts* the token string—you still verify/decode the token (e.g., JWT) in a dependency |
| Sending Bearer tokens over plain HTTP in production | Always enforce **HTTPS** so tokens aren't exposed in plaintext |

---

## 14. Quick Summary

| Concept | One-liner |
|---------|-----------|
| **Authentication** | Verifies *"Who are you?"* (passwords, MFA, OTP, biometrics, OIDC). |
| **Authorization** | Checks *"What are you allowed to do?"* (roles, permissions, scopes). |
| **OAuth2** | Authorization framework used for delegated access and token flows. |
| **OpenID Connect (OIDC)** | Identity/authentication layer built on top of OAuth2. |
| **OpenAPI** | Specification FastAPI uses to power Swagger UI (`/docs`) and security schemas. |
| **Bearer Token** | Secret token sent in `Authorization: Bearer <token>` granting access to whoever holds it. |
| **`OAuth2PasswordBearer`** | FastAPI dependency that extracts the Bearer token and returns `401` if missing. |

> ⭐ **Rule of thumb:** *Authenticate who the user is, issue a Bearer token, extract it with `OAuth2PasswordBearer`, and authorize what they're allowed to touch.*