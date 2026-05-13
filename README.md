# Autonomous AI Operations Analyst

An AI-powered operations monitoring platform that watches system metrics and logs, detects infrastructure anomalies, scores operational risk, and explains incidents in plain language for administrators.

The project combines a FastAPI intelligence backend, trained ML models, an optional local LLM explainer, and a React dashboard for live observability.

## AI Highlights

| Capability | What it does |
| --- | --- |
| Log anomaly detection | Cleans incoming log lines, vectorizes them with TF-IDF, and flags suspicious behavior with an Isolation Forest model. |
| Metric risk scoring | Converts CPU and memory pressure into normalized risk signals for real-time analysis. |
| Fusion intelligence | Combines metric risk and log anomaly signals into one decision layer. |
| AI incident explanations | Uses a local Ollama `mistral` model to generate short, practical admin-facing explanations. |
| Alert orchestration | Raises high-risk alerts and can forward critical state to an ESP32 endpoint. |
| Live operations UI | React dashboard polls backend history and visualizes CPU trends, anomalies, severity, incidents, and performance. |

## System Overview

```text
Telemetry Input
  -> FastAPI /api/process
  -> Metrics Analyzer + Log ML Predictor
  -> Fusion Layer
  -> Risk Decision Engine
  -> AI Explanation Generator
  -> Alerts + Dashboard History
  -> React Operations Dashboard
```

## Tech Stack

| Layer | Tools |
| --- | --- |
| Backend | Python, FastAPI, Uvicorn |
| ML | scikit-learn, joblib, TF-IDF, Isolation Forest |
| AI explanation | Ollama with `mistral` |
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Charts/UI | Recharts, Radix UI, Lucide icons |
| Hardware bridge | Optional ESP32 alert integration |

## Repository Structure

```text
backend/
  main.py                     FastAPI app and main telemetry pipeline
  routes/                     Prediction and intelligence API routes
  services/                   ML prediction, fusion, alerts, AI explanation
  model/                      Serialized ML models and vectorizers
  testing/                    Sample metrics and test utilities

frontend/Edge-AI/
  src/pages/                  Landing, dashboard, performance, incidents
  src/hooks/                  Backend polling and live data mapping
  src/components/             Layout, notifier, and UI components
  package.json                Frontend scripts and dependencies
```

## Core Backend Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Backend health check |
| `POST` | `/api/process` | Run the full AI operations pipeline on telemetry input |
| `GET` | `/api/active-node` | Return the latest processed node state |
| `GET` | `/api/process-history` | Return recent processed telemetry history |
| `GET` | `/api/alerts` | Return generated alerts |
| `DELETE` | `/api/alerts` | Clear generated alerts |
| `POST` | `/predict/predict` | Run log anomaly prediction |
| `POST` | `/intelligence/analyze` | Run intelligence analysis route |

## Example Telemetry Payload

```json
{
  "node_id": "edge-node-01",
  "cpu": 87,
  "memory": 74,
  "temperature": 61,
  "log": "unauthorized root login attempt denied from 10.0.0.4"
}
```

## Getting Started

### 1. Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --host 127.0.0.1 --port 8081
```

The backend will be available at `http://127.0.0.1:8081`.

### 2. Optional AI Explanation Model

Install and run Ollama, then pull the local model used by the explainer:

```bash
ollama pull mistral
ollama serve
```

If Ollama is not running, the backend still returns pipeline results, but the AI explanation field will contain an error message.

### 3. Frontend

```bash
cd frontend/Edge-AI
npm install
npm run dev
```

The frontend runs on `http://127.0.0.1:8080` and reads from `VITE_BACKEND_URL` when provided. By default it uses `http://127.0.0.1:8081`.

To override the backend URL:

```bash
VITE_BACKEND_URL=http://127.0.0.1:8081 npm run dev
```

## How The Intelligence Pipeline Works

1. A telemetry payload enters `/api/process`.
2. CPU and memory are normalized into risk values.
3. The log line is cleaned, vectorized, and checked by the anomaly model.
4. Rule-based security keyword boosts catch obvious suspicious activity.
5. The fusion layer combines metric risk and log risk.
6. The decision engine classifies the system as `SAFE`, `WARNING`, or `CRITICAL`.
7. The AI explainer converts the decision into an admin-friendly summary.
8. High-risk decisions create alerts and can trigger an ESP32 alert endpoint.
9. The dashboard polls process history and turns backend decisions into live UI signals.

## Testing

Backend smoke tests and sample metrics are available under `backend/testing`.

```bash
cd backend
python testing/run_tests.py
```

Frontend tests can be run with:

```bash
cd frontend/Edge-AI
npm test
```

## Notes

- Do not commit `node_modules`, build folders, virtual environments, or local cache files.
- ML model files live in `backend/model` and are required for the predictor service.
- The ESP32 alert URL in `backend/main.py` is optional and should be updated for your network if used.
- This project is designed for demonstration, research, and prototype AI operations workflows.
