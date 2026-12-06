# CivicPulse

Intelligent civic complaint and municipal operations platform powered by AI, rule-based prioritization, geographic clustering and analytics.

Citizens submit complaints with a description, location and photo. The backend turns free text into structured data, detects duplicate and related reports, prioritizes them with a rule-based engine and shows them to municipal staff on dashboards and a map.

---

## Features

- **AI complaint analysis.** A local Ollama model (`llama3.2:3b`) converts complaint text into structured JSON, validated with Pydantic. If the model is unavailable or returns bad output, a deterministic fallback keeps submissions working.
- **Duplicate and related-report detection.** Each complaint gets a lightweight hashed feature vector (standard library only, no external AI APIs) and is compared with cosine similarity plus geographic distance:

  | Match type | Text similarity | Distance |
  |---|---|---|
  | Duplicate | ≥ 0.60 | within 400 m |
  | Related | ≥ 0.50 | within 1 km |

- **Clustering.** Repeat reports are merged into a single incident.
- **Priority engine.** A deterministic, rule-based service ranks complaints.
- **Authentication.** JWT-based login with hashed passwords.
- **Image uploads.** Photos are stored through Cloudinary or the local `uploads/` folder.
- **Admin, analytics and map APIs** for staff dashboards.
- **NYC 311 import tools** for seeding realistic data.

The similarity method is deliberately lightweight so the backend runs on small deployment instances such as Render's free tier.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn, Pydantic, Motor (async MongoDB), pandas |
| Auth and storage | python-jose (JWT), bcrypt, Cloudinary |
| AI | Ollama (`llama3.2:3b`), httpx |
| Database | MongoDB |
| Frontend | React, Vite |

---

## Project Structure

```
backend/
  app/
    core/        config, database, security
    models/      enums
    routers/     auth, public, complaints, clusters, admin, analytics, map
    services/    ai_analyzer, similarity_service, cluster_service,
                 priority_engine, complaint_service, nyc311_*, storage
    main.py      FastAPI app
  seed.py, test_ai.py, test_embeddings.py
frontend/        React dashboard (Vite)
data/raw/        raw datasets
docs/            specification documents
```

---

## Getting Started

### Prerequisites

- Python 3.11+
- Node.js 18+
- A MongoDB instance
- Optional: [Ollama](https://ollama.com) with `ollama pull llama3.2:3b`

### 1. Configure environment

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `MONGODB_URL` | MongoDB connection string |
| `DATABASE_NAME` | Database name (default `civicpulse`) |
| `JWT_SECRET` | Secret used to sign tokens |
| `AI_MODEL_PATH` | AI model setting |
| `VITE_API_BASE_URL` | API URL for the frontend (default `http://localhost:8000`) |

### 2. Run the backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The API runs at `http://localhost:8000`, with a health check at `/api/health`. Without Ollama running, complaint analysis falls back to the deterministic path.

### 3. Run the frontend

```bash
cd frontend
npm install
npm run dev
```

---

## API Overview