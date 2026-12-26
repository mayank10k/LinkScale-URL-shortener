# 🔗 LinkScale — A Full-Stack URL Shortener

A production-style **URL shortener** with click analytics, geo-tracking, custom short codes, and link expiry. Built as a monorepo with a **React** frontend, an **Express + MongoDB** backend, and a shared **logging middleware**.

<p align="left">
  <img alt="Node" src="https://img.shields.io/badge/Node.js-18+-339933?logo=node.js&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-5.x-000000?logo=express&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-Mongoose_8-47A248?logo=mongodb&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black">
  <img alt="Tailwind" src="https://img.shields.io/badge/TailwindCSS-3-06B6D4?logo=tailwindcss&logoColor=white">
</p>

---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [High-Level Design (HLD)](#-high-level-design-hld)
- [Low-Level Design (LLD)](#-low-level-design-lld)
  - [Data Model (ER Diagram)](#data-model-er-diagram)
  - [Create Short URL — Sequence](#create-short-url--sequence-flow)
  - [Redirect + Analytics — Sequence](#redirect--analytics--sequence-flow)
  - [Short Code Generation (Base62)](#short-code-generation-base62)
- [API Reference](#-api-reference)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [License](#-license)

---

## ✨ Features

- **URL shortening** with auto-generated Base62 short codes.
- **Custom short codes** — bring your own alias (`shortCode`).
- **Link expiry** — configurable validity window (defaults to 30 minutes).
- **Click analytics** — every visit records timestamp, IP, referrer, and geo-location.
- **Geo-tracking** — country / region / city resolved via the `ip-api.com` service.
- **Stats dashboard** — view total clicks and per-click metadata for any link.
- **SPA + API in one server** — the Express server also serves the compiled React build.
- **Centralized structured logging** through a shared logging middleware.

---

## 🧰 Tech Stack

| Layer            | Technology                                              |
| ---------------- | ------------------------------------------------------- |
| **Frontend**     | React 19, React Router 7, Tailwind CSS 3, Axios         |
| **Backend**      | Node.js, Express 5, Mongoose 8                           |
| **Database**     | MongoDB                                                  |
| **Auth (ready)** | JSON Web Tokens (middleware provided)                   |
| **Utilities**    | Base62 encoder, custom API-response & HTTP-status utils |
| **Tooling**      | nodemon, dotenv, CORS, npm workspaces                   |

---

## 🏛 High-Level Design (HLD)

The system is a monorepo of three cooperating packages. The Express server is the single entry point — it exposes the REST API **and** serves the static React build, while delegating persistence to MongoDB and enriching analytics through an external Geo-IP service.

```mermaid
flowchart TB
    subgraph Client["Client (Browser)"]
        UI["React SPA<br/>Home / Redirect / Stats"]
    end

    subgraph Server["Express Server  (/api/v1)"]
        direction TB
        R["Router<br/>shorturls.js"]
        C["Controller<br/>url.controller.js"]
        S["Service<br/>url.service.js"]
        M["Mongoose Models<br/>ShortURL / Counter"]
        STATIC["Static Handler<br/>serves React build"]
    end

    subgraph External["External Services"]
        GEO["Geo-IP API<br/>ip-api.com"]
        LOGSVC["Log Service"]
    end

    DB[("MongoDB")]

    UI -- "REST / JSON" --> R
    R --> C --> S --> M --> DB
    S -- "IP lookup" --> GEO
    C -. "structured logs" .-> LOGSVC
    STATIC -- "index.html / assets" --> UI
    Server --- STATIC
```

**Request routing rule:** any path starting with `/api/v1` is handled by the API router; every other path falls through to the static handler, which returns the React SPA's `index.html` (client-side routing takes over from there).

---

## 🔬 Low-Level Design (LLD)

### Data Model (ER Diagram)

Short codes are **not** random — they are generated from a monotonically increasing counter and Base62-encoded, guaranteeing short, collision-free, and readable IDs. Click events are embedded documents inside each `ShortURL`.

```mermaid
erDiagram
    SHORTURL ||--o{ CLICK : "records"
    COUNTER  ||--|| SHORTURL : "seeds _id"

    SHORTURL {
        string _id "Base62 short code (PK)"
        string originalUrl "target long URL"
        number expireIn "validity window (ms)"
        array  clicks "embedded click events"
        date   createdAt "timestamp"
        date   updatedAt "timestamp"
    }

    CLICK {
        date   time "click timestamp"
        string ip "visitor IP"
        string referrer "HTTP referrer"
        object location "country / region / city"
    }

    COUNTER {
        string _id "sequence name (e.g. shortUrl)"
        number seq "auto-increment value"
    }
```

### Create Short URL — Sequence Flow

```mermaid
sequenceDiagram
    autonumber
    participant U as User (React)
    participant API as Controller
    participant SVC as UrlService
    participant CNT as Counter
    participant DB as MongoDB

    U->>API: POST /api/v1 { url, validity, shortCode? }
    API->>API: validate (url present & string)
    alt custom shortCode provided
        API->>SVC: createURL(url, validity, shortCode)
        SVC->>DB: findById(shortCode)
        alt already taken
            DB-->>SVC: existing doc
            SVC-->>API: throw "shortCode in use"
        end
    else auto-generate
        API->>SVC: createURL(url, validity)
    end
    SVC->>DB: create({ originalUrl, expireIn })
    Note over DB,CNT: pre-save hook fires
    DB->>CNT: findByIdAndUpdate($inc seq)
    CNT-->>DB: next sequence number
    DB->>DB: _id = Base62(seq)
    DB-->>SVC: saved ShortURL
    SVC-->>API: shortUrl
    API-->>U: 200 { shortLink, expiry }
```

### Redirect + Analytics — Sequence Flow

```mermaid
sequenceDiagram
    autonumber
    participant U as User (React)
    participant API as Controller
    participant SVC as UrlService
    participant GEO as ip-api.com
    participant DB as MongoDB

    U->>API: GET /api/v1/redirect/:id
    API->>API: extract & normalize client IP
    API->>SVC: getURLRequest(id, ip, referrer)
    SVC->>DB: findById(id)
    alt not found
        DB-->>SVC: null
        SVC-->>API: null -> 404 Not Found
    else expired
        SVC->>SVC: createdAt + expireIn < now?
        SVC-->>API: { expired:true } -> 404 Expired
    else valid
        SVC->>GEO: GET /json/:ip (country, region, city)
        GEO-->>SVC: location data
        SVC->>DB: push click { time, ip, referrer, location } & save
        DB-->>SVC: updated doc
        SVC-->>API: shortUrl
        API-->>U: 200 { redirect: originalUrl }
    end
```

### Short Code Generation (Base62)

A global `Counter` document is atomically incremented (`$inc`) on every insert, then the sequence integer is encoded into the character set `0-9 a-z A-Z` (62 symbols). This yields the shortest possible unique code with no lookups or retries.

```mermaid
flowchart LR
    A["New ShortURL<br/>pre-save hook"] --> B["Counter.findByIdAndUpdate<br/>$inc seq, upsert"]
    B --> C["seq = 12345"]
    C --> D["encodeNumber(seq)"]
    D --> E["while n > 0:<br/>CHARS[n % 62] + str<br/>n = floor(n / 62)"]
    E --> F["_id = '3d7'"]
```

> Example: `encodeNumber(0) -> "0"`, `encodeNumber(61) -> "Z"`, `encodeNumber(62) -> "10"`.

---

## 📡 API Reference

Base path: **`/api/v1`**

| Method | Endpoint             | Description                                   |
| ------ | -------------------- | --------------------------------------------- |
| `POST` | `/`                  | Create a new short URL                        |
| `GET`  | `/redirect/:id`      | Resolve a short code + record a click event   |
| `GET`  | `/:id`               | Get stats (clicks + metadata) for a short URL |
| `GET`  | `/`                  | List all short URLs                           |

<details>
<summary><b>POST /api/v1</b> — create short URL</summary>

**Request**
```json
{
  "url": "https://example.com/some/very/long/path",
  "validity": 1800000,
  "shortCode": "my-alias"
}
```
`validity` is in **milliseconds** (optional, default `1800000` = 30 min). `shortCode` is optional.

**Response `200`**
```json
{
  "success": true,
  "data": {
    "shortLink": "http://localhost:3001/3d7",
    "expiry": "2026-07-11T12:34:56.000Z"
  }
}
```
</details>

<details>
<summary><b>GET /api/v1/redirect/:id</b> — resolve + track</summary>

**Response `200`**
```json
{ "success": true, "data": { "redirect": "https://example.com/..." } }
```
Returns `404` if the code is unknown or expired.
</details>

<details>
<summary><b>GET /api/v1/:id</b> — stats</summary>

**Response `200`**
```json
{
  "success": true,
  "data": {
    "shortUrl": { "_id": "3d7", "originalUrl": "...", "clicks": [ ] },
    "clicks": 42
  }
}
```
</details>

---

## 🗂 Project Structure

```
url-go/
├── Backend Test Submission/          # Express + MongoDB API
│   ├── configs/database.js           # Mongoose connection
│   ├── controllers/url.controller.js # request handlers
│   ├── services/url.service.js       # business logic
│   ├── models/
│   │   ├── url.js                    # ShortURL schema + pre-save hook
│   │   └── sequence.js               # Counter schema (auto-increment)
│   ├── routers/shorturls.js          # /api/v1 routes
│   ├── middlewares/Authenticator.js  # JWT guard (ready to wire up)
│   ├── utils/
│   │   ├── Base62Converter.js        # encode / decode short codes
│   │   ├── APIResponse.js            # uniform success/error envelope
│   │   ├── HttpStatus.js             # status-code constants
│   │   └── Logger.js                 # structured logging
│   ├── environments/Application.js   # env config loader
│   └── index.js / server.js          # app bootstrap
│
├── Frontend Test Submission/         # React SPA
│   └── src/
│       ├── pages/                    # Home / Redirect / Stats
│       ├── components/               # Button / Input / Modal / Navbar / SearchBar
│       └── utils/Log.js              # client-side logger
│
├── Logging Middleware/               # shared logging package
│   └── index.js
│
└── package.json                      # npm workspaces root
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** 18+
- A running **MongoDB** instance (local or Atlas)

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment
Create a `.env` file inside `Backend Test Submission/` (see [Environment Variables](#-environment-variables)).

### 3. Run the app

**Full stack (frontend build + backend):**
```bash
cd "Frontend Test Submission"
npm run start      # builds the React app, then boots the server
# or, for development:
npm run dev
```

**Backend only:**
```bash
cd "Backend Test Submission"
npm run dev
```

The server runs on `http://localhost:3000` by default and serves both the API (`/api/v1`) and the compiled frontend.

---

## 🔧 Environment Variables

Backend reads the following (with sensible defaults in `environments/Application.js`):

| Variable       | Default                                | Description                          |
| -------------- | -------------------------------------- | ------------------------------------ |
| `PORT`         | `3000`                                 | Server port                          |
| `DB_URI`       | `mongodb://localhost:27017/shorturl`   | MongoDB connection string            |
| `FRONTEND_URL` | `http://localhost:3001`                | Base URL used to build short links   |
| `SECRET`       | `secret`                               | JWT signing secret                   |
| `NODE_ENV`     | `development`                          | Runtime environment                  |

> `.env` files are git-ignored — never commit real secrets.

---

## 📄 License

Released under the **ISC License**.
