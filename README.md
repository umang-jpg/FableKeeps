

<div align="center">

<img src="frontend/src/assets/banner.png" alt="FableKeeps — a digital journal of kept memories" width="100%" />

<br />

**A digital journaling app where every memory is preserved as a _Keep_.**

<br />

![Status](https://img.shields.io/badge/status-early%20development-b78bff?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-d9b66a?style=flat-square)

</div>

---

## 📖 About

**FableKeeps** is a personal journaling platform. You write down a moment, give it a title, and it is stored as a **Keep**: a small, permanent entry in your own archive.

This repository is also a long-term learning project. It is built in small vertical slices (frontend → API → database and back) so that every part of the request lifecycle is understood, not just assembled.

> [!NOTE]
> The project is in its early stages. This README documents only what exists in the repository today, and it grows as the project does.

---

## ✅ What's Done So Far

| Area | Feature | Status |
| :-- | :-- | :--: |
| **Backend** | FastAPI application with a root health route | ✅ |
| **Backend** | Create, read (all), read (one) and delete **Keeps** | ✅ |
| **Backend** | Request and response validation with Pydantic | ✅ |
| **Database** | PostgreSQL connection through SQLAlchemy | ✅ |
| **Database** | `keeps` table created automatically on startup | ✅ |
| **Config** | Database URL loaded from a `.env` file | ✅ |
| **Frontend** | React + Vite project scaffolded and running | ✅ |
| **Frontend** | Placeholder landing page with animated gradient | ✅ |
| **Tooling** | ESLint configured with React Hooks and Fast Refresh rules | ✅ |

---

## 🧰 Tech Stack

| Layer | Technology | Purpose |
| :-- | :-- | :-- |
| **API** | [FastAPI](https://fastapi.tiangolo.com/) | HTTP endpoints, dependency injection, automatic docs |
| **Validation** | [Pydantic](https://docs.pydantic.dev/) | Request and response schemas |
| **ORM** | [SQLAlchemy](https://www.sqlalchemy.org/) | Python models mapped to database tables |
| **Database** | [PostgreSQL](https://www.postgresql.org/) | Persistent storage |
| **Config** | [python-dotenv](https://pypi.org/project/python-dotenv/) | Loads environment variables from `.env` |
| **UI** | [React 19](https://react.dev/) | Component-based frontend |
| **Build tool** | [Vite 8](https://vite.dev/) | Dev server and bundler |
| **Linting** | [ESLint 10](https://eslint.org/) | Code quality checks for the frontend |

---

## 🗂️ Project Structure

```text
FableKeeps/
├── backend/
│   ├── main.py                # App entry point: creates the app, registers routes, creates tables
│   └── app/
│       ├── database.py        # Engine, session factory, Base, get_db() dependency
│       ├── models.py          # SQLAlchemy models (Keep)
│       ├── schemas.py         # Pydantic schemas (Keep, KeepResponse)
│       └── routes/
│           └── keeps.py       # /keeps endpoints
│
├── frontend/
│   ├── index.html             # HTML shell that Vite serves
│   ├── vite.config.js         # Vite + React plugin
│   ├── eslint.config.js       # Lint rules
│   ├── package.json
│   └── src/
│       ├── main.jsx           # Mounts <App /> into #root
│       ├── App.jsx            # Placeholder landing page
│       ├── App.css            # Animated gradient styles
│       └── index.css          # Global styles and theme variables
│
├── LICENSE
└── README.md
```

---

## ⚙️ How It Works

### Request lifecycle: creating a Keep

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Route as FastAPI route
    participant Schema as Pydantic (Keep)
    participant Session as DB session (get_db)
    participant DB as PostgreSQL

    Client->>Route: POST /keeps/ with title and content
    Route->>Schema: Validate the JSON body
    Schema-->>Route: Valid Keep object
    Route->>Session: Depends(get_db) opens a session
    Route->>DB: INSERT (db.add + db.commit)
    DB-->>Route: Stored row with generated id
    Route->>DB: db.refresh() reloads the row
    Route-->>Client: 200 OK with KeepResponse JSON
    Note over Session: The session is always closed afterwards (finally block)
```

### Layers and responsibilities

| Layer | File | Responsibility |
| :-- | :-- | :-- |
| **Route** | `routes/keeps.py` | Receives the HTTP request, calls the database, returns a response |
| **Schema** | `schemas.py` | Defines what data is allowed in and what shape comes out |
| **Model** | `models.py` | Defines how a Keep is stored as a database row |
| **Session** | `database.py` | Opens one database session per request and guarantees it is closed |

---

## 🗄️ Data Model

A **Keep** is stored in the `keeps` table.

| Column | Type | Constraints | Description |
| :-- | :-- | :-- | :-- |
| `id` | `Integer` | Primary key, indexed | Unique identifier, auto-generated |
| `title` | `String` | Not null | Short title of the memory |
| `content` | `Text` | Not null | The body of the memory |
| `created_at` | `DateTime` | Defaults to current UTC time | When the Keep was created |

---

## 🔌 API Reference

Base URL during local development: `http://127.0.0.1:8000`

| Method | Endpoint | Description | Request body |
| :-: | :-- | :-- | :-- |
| `GET` | `/` | Health check | none |
| `POST` | `/keeps/` | Create a new Keep | `title`, `content` |
| `GET` | `/keeps/` | List all Keeps | none |
| `GET` | `/keeps/{id}` | Get one Keep by its id | none |
| `DELETE` | `/keeps/{id}` | Delete a Keep by its id | none |

### Example: create a Keep

**Request**

```http
POST /keeps/
Content-Type: application/json

{
  "title": "First snow",
  "content": "It snowed this morning and the whole street went quiet."
}
```

**Response**

```json
{
  "id": 1,
  "title": "First snow",
  "content": "It snowed this morning and the whole street went quiet.",
  "created_at": "2026-12-14T09:30:00.123456"
}
```

> [!TIP]
> FastAPI generates interactive documentation automatically. Once the server is running, open **`/docs`** (Swagger UI) or **`/redoc`** and try every endpoint from the browser.

---

## 🚀 Getting Started

### Prerequisites

- **Python** 3.10 or newer
- **Node.js** 20.19+ or 22.12+ (required by Vite 8)
- **PostgreSQL** installed and running locally

### 1. Clone the repository

```bash
git clone https://github.com/umang-jpg/FableKeeps.git
cd FableKeeps
```

### 2. Set up the database

Create an empty PostgreSQL database for the project:

```sql
CREATE DATABASE fablekeeps;
```

The `keeps` table does not need to be created by hand. It is created automatically when the backend starts.

### 3. Run the backend

```bash
cd backend

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# Install dependencies
pip install fastapi uvicorn sqlalchemy psycopg2-binary python-dotenv
```

Create a file named `.env` inside `backend/`:

```env
DATABASE_URL=postgresql://<user>:<password>@localhost:5432/fablekeeps
```

Start the server from inside the `backend/` folder:

```bash
uvicorn main:app --reload
```

The API is now available at **http://127.0.0.1:8000** and the docs at **http://127.0.0.1:8000/docs**.

> [!IMPORTANT]
> `.env` is already listed in `.gitignore`, so your database credentials are never committed. Keep it that way.

### 4. Run the frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite prints a local URL (usually **http://localhost:5173**). You will see the placeholder landing page.

### Useful frontend scripts

| Command | What it does |
| :-- | :-- |
| `npm run dev` | Starts the dev server with hot reload |
| `npm run build` | Creates a production build in `dist/` |
| `npm run preview` | Serves the production build locally |
| `npm run lint` | Runs ESLint on the project |

---

## ⚠️ Known Limitations

These are documented honestly so they can be fixed deliberately later.

- **Missing-id handling:** `GET /keeps/{id}` and `DELETE /keeps/{id}` return a `{"message": "not found"}` body instead of a proper `404` response.
- **No update endpoint:** Keeps can be created, read and deleted, but not edited yet.
- **Frontend is not connected to the API:** the React app is currently a placeholder page and does not call the backend.
- **CORS is not configured:** `CORSMiddleware` is imported in `main.py` but not yet added to the app, so browsers will block requests from the frontend dev server.
- **No migrations:** tables are created with `create_all()`, which cannot change an existing table later.
- **No automated tests yet.**
- **No `requirements.txt` yet:** dependencies are installed manually as shown above.

---

## 📄 License

Released under the [MIT License](LICENSE). Copyright © 2026 Umang Pawar.

<div align="center">

<sub>Built one Keep at a time. 🏰</sub>

</div>
