
# Autonomous AI Operations Analyst

An AI-powered infrastructure monitoring and predictive incident analysis platform that watches system metrics and logs, detects operational anomalies, scores infrastructure risk, and explains incidents in plain language for administrators.

The project combines a FastAPI intelligence backend, trained machine learning models, an optional local LLM explainer, and a React dashboard for real-time observability and operational intelligence.

The platform is designed to simulate modern AIOps workflows by combining telemetry ingestion, ML-driven anomaly detection, fusion intelligence, alert orchestration, and AI-assisted incident explanation into a unified monitoring system.

---

## AI Highlights

| Capability | What it does |
| --- | --- |
| Log anomaly detection | Cleans incoming log lines, vectorizes them using TF-IDF, and flags suspicious behavior using an Isolation Forest model. |
| Metric risk scoring | Converts CPU and memory pressure into normalized operational risk signals. |
| Fusion intelligence | Combines metric risk and log anomaly signals into a unified decision layer. |
| Predictive operational analysis | Detects abnormal system behavior and predicts infrastructure instability before escalation. |
| AI incident explanations | Uses a local Ollama `mistral` model to generate concise admin-facing operational explanations. |
| Alert orchestration | Raises high-risk alerts and can optionally forward critical states to an ESP32 endpoint. |
| Live operations dashboard | React dashboard visualizes telemetry history, anomalies, risk severity, incidents, and operational performance in real time. |

---

## Key Features

### Real-Time Infrastructure Monitoring
- CPU, memory, and temperature telemetry tracking
- Continuous operational telemetry ingestion
- Infrastructure node simulation
- Historical telemetry visualization
- Live dashboard updates

### AI & ML Intelligence
- TF-IDF-based log vectorization
- Isolation Forest anomaly detection
- Predictive operational risk scoring
- Rule-enhanced threat detection
- Fusion intelligence decision engine
- AI-generated operational explanations

### Alerting & Automation
- Dynamic severity classification
- High-risk alert generation
- ESP32 edge-device alert integration
- Risk escalation workflows
- Operational event orchestration

### Interactive Dashboard
- Live metrics visualization
- CPU and risk trend graphs
- Incident monitoring dashboard
- Historical telemetry analysis
- Real-time backend polling

### Edge & Deployment Support
- Optional ESP32 telemetry bridge
- Local AI inference support with Ollama
- Vercel + Render deployment compatibility
- Environment-based backend configuration

---

## System Architecture

```text
ESP32 Edge Device / Simulated Telemetry Nodes
                    ↓
        FastAPI Telemetry Ingestion Layer
                    ↓
     Metrics Analyzer + Log Intelligence Engine
                    ↓
     ML Risk Prediction + Anomaly Detection
                    ↓
        Fusion Intelligence Decision Layer
                    ↓
      AI Incident Explanation Generator
                    ↓
        Alert Orchestration & History Store
                    ↓
        React Operations Dashboard
```

---

## Tech Stack

| Layer | Tools |
| --- | --- |
| Backend | Python, FastAPI, Uvicorn |
| ML & AI | scikit-learn, joblib, TF-IDF, Isolation Forest |
| AI Explanation | Ollama with `mistral` |
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Charts & UI | Recharts, Radix UI, Lucide Icons |
| Data Processing | Pandas, NumPy |
| Deployment | Render, Vercel |
| Edge / IoT | ESP32 telemetry integration |

---

## Repository Structure

```text
backend/
│
├── main.py                     FastAPI app and telemetry pipeline
├── routes/                     Prediction and intelligence API routes
├── services/                   ML prediction, fusion, alerts, AI explanation
├── model/                      Serialized ML models and vectorizers
├── testing/                    Sample telemetry and smoke tests
└── requirements.txt

frontend/Edge-AI/
│
├── src/pages/                  Dashboard, incidents, performance pages
├── src/hooks/                  Backend polling and telemetry mapping
├── src/components/             Layout, notifier, and UI components
├── public/
├── package.json
└── vite.config.ts
```

---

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

---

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

---

## Getting Started

### 1. Backend Setup

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt

uvicorn main:app --reload --host 127.0.0.1 --port 8081
```

The backend will run on:

```text
http://127.0.0.1:8081
```

---

### 2. Optional AI Explanation Model

Install and run Ollama, then pull the local model used by the AI explainer.

```bash
ollama pull mistral
ollama serve
```

If Ollama is unavailable, the backend still returns telemetry intelligence results, but the AI explanation field will contain an error response.

---

### 3. Frontend Setup

```bash
cd frontend/Edge-AI

npm install
npm run dev
```

The frontend runs on:

```text
http://127.0.0.1:8080
```

By default, the frontend reads telemetry from:

```text
http://127.0.0.1:8081
```

To override the backend URL:

```bash
VITE_BACKEND_URL=http://127.0.0.1:8081 npm run dev
```

---

## How The Intelligence Pipeline Works

1. A telemetry payload enters `/api/process`.
2. CPU and memory metrics are normalized into operational risk signals.
3. Log lines are cleaned, vectorized, and evaluated using the anomaly detection model.
4. Rule-based keyword boosts identify suspicious operational or security activity.
5. Metric risk and log anomaly signals are combined in the fusion intelligence layer.
6. The decision engine classifies operational severity as `SAFE`, `WARNING`, or `CRITICAL`.
7. The AI explanation engine generates administrator-friendly incident summaries.
8. High-risk decisions generate alerts and can optionally trigger ESP32 notifications.
9. The dashboard continuously polls telemetry history and visualizes live operational intelligence.

---

## Operational Intelligence Flow

The platform continuously ingests infrastructure telemetry and operational logs, transforming raw system activity into actionable operational intelligence.

Incoming telemetry is normalized into risk signals while log events are vectorized and evaluated using trained anomaly detection models. These intelligence signals are fused into a unified operational severity score that determines whether infrastructure behavior is safe, degraded, or critical.

When abnormal conditions are detected, the platform generates AI-assisted incident explanations, raises operational alerts, and streams live intelligence updates to the dashboard for administrators.

This architecture simulates modern AIOps and predictive infrastructure monitoring workflows used in real-world operational environments.

---

## Testing

Backend smoke tests and telemetry simulations are available under `backend/testing`.

### Backend Tests

```bash
cd backend
python testing/run_tests.py
```

### Frontend Tests

```bash
cd frontend/Edge-AI
npm test
```

---

## Deployment Notes

- Frontend is compatible with Vercel deployment
- Backend is compatible with Render deployment
- Environment-based backend configuration supported
- Supports both local and cloud-hosted AI workflows
- Optional local LLM inference using Ollama

---

## Demo Video

https://github.com/user-attachments/assets/ef574110-d8f3-472e-9fd1-787114f650d4

---

## Real-World Use Cases

- AI-powered infrastructure monitoring
- DevOps and AIOps observability workflows
- Predictive incident detection systems
- Industrial IoT telemetry analysis
- Edge AI operational monitoring
- Smart infrastructure analytics
- Autonomous operational intelligence platforms

---

## Future Enhancements

- Multi-node distributed monitoring
- Kubernetes telemetry integration
- Root cause analysis engine
- Grafana and Prometheus integration
- Distributed log aggregation pipelines
- Real-time notification integrations
- Agentic auto-remediation workflows
- Cloud infrastructure observability
- Advanced LLM-powered incident summarization

---

## Notes

- Do not commit `node_modules`, virtual environments, build folders, or cache files.
- ML model files inside `backend/model` are required for anomaly prediction services.
- The ESP32 alert endpoint in `backend/main.py` is optional and should be updated for your network if used.
- This project is intended for demonstration, research, AI systems experimentation, and prototype AIOps workflows.

---

## Author

Aditya  
Dayananda Sagar College of Engineering
