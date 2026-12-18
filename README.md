# 🏭 Tennessee Eastman Process (TEP) Predictive Maintenance Platform.
### Industrial SCADA Advisory Platform for Predictive Maintenance, 21-Class Fault Isolation & Control-Room Operations

[![Status](https://img.shields.io/badge/Status-Active-emerald)](#)
[![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12%20%7C%203.13-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-REST%20%2B%20WS-009688)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18-61dafb)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6)](https://www.typescriptlang.org)
[![Docker](https://img.shields.io/badge/Docker-Multi--Stage-2496ed)](https://docker.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **SAFETY NOTICE: ADVISORY MODE ONLY (HUMAN-IN-THE-LOOP)**  
> This platform is a read-only industrial decision-support tool. It provides telemetry analytics, early-warning risk scoring, root-cause isolation, and advisory guidance. It does **not** perform automated physical valve or actuator manipulation—all control actions must be validated manually by certified operators.

---

## 👥 Project Team & Contributors

| Contributor | Role & Contributions | Profile |
| :--- | :--- | :--- |
| **Karthikeyan S** | Platform Architecture, 3-Pillar Ensemble Integration, FastAPI Streaming Backend, React P&ID Digital Twin & Responsive UI | [@Karthikeyan-S7](https://github.com/Karthikeyan-S7) |
| **Krishna Paralkar** | Core Concept, Initial Prototype, Exploratory Data Analysis & Benchmark Foundations | [@KrishnaParalkar-5034](https://github.com/KrishnaParalkar-5034) |
| **Lokesh T A** | Process Control Domain Research, 52-Variable P&ID Mapping & Feature Engineering | Contributor |
| **Tejaswi Kanuri** | Signal Quality Monitoring, Data Validation & Model Benchmarking | Contributor | [https://github.com/Tejaswikanuri2006]
| **Namratha** | System Documentation, QA & Testing Review | Contributor |
 
---

## 🚀 Key Capabilities

1. **Full-Stack SCADA Web Application (`backend/` + `frontend/`):**
   - **FastAPI Backend:** REST APIs, real-time WebSocket telemetry streaming, persistent alarm/audit storage (SQLite WAL / PostgreSQL), and Prometheus metrics (`/metrics`).
   - **Responsive React + TypeScript Console:** Interactive SVG P&ID Digital Twin across 6 process units, `Ctrl+K` Command Palette, and responsive desktop (`1280×720+`) and mobile (`375×812`) navigation, charts, cards, and modals.
   - **6 Operational Views:** Plant Cockpit & P&ID, Telemetry Explorer, AI Diagnostics & XAI (TreeSHAP), Model Benchmarks, ISA-18.2 Alarm Console & Shift Handover, and Utilities (Batch CSV Inference, Audit Trail & System Ops).

2. **3-Pillar Heterogeneous ML Pipeline (`ml/`):**
   - **Pillar 1 (XGBoost):** Binary fault risk detection and 21-class root-cause fault isolation over multi-scale rolling statistical features.
   - **Pillar 2 (PyTorch LSTM-FCN):** Sequence model combining 1D convolutions and LSTM layers to capture slow process drift.
   - **Pillar 3 (PyTorch Dense Autoencoder):** Unsupervised reconstruction-error detector trained on nominal baseline data for novel anomalies.
   - **Calibrated Stacked Ensemble & XAI:** Meta-learner fusion with validation-fitted calibration, TreeSHAP feature/unit attribution, Time-to-Critical (TTC) estimation, and advisory recommendations.

3. **Live Cyclic Simulation & Fault Injection:**
   - Coupled live simulation stream with an automatic nominal → warning/critical → recovery demo cycle alongside held-out replay runs.
   - On-demand injection and recovery across all 21 benchmark TEP fault modes, signal-quality flags (`FROZEN`, `NAN_DROPOUT`, `SPIKE`), and validated ANSI/ISA-18.2 alarm deadbands.
   - Offline CSV batch scoring using the same 3-pillar ensemble pipeline and structured Shift Handover HTML/JSON export.

---

## 📁 Project Overview

```text
├── ml/                 # Feature engineering, 3-pillar models, XAI, signal quality, ISA-18.2 alarms
├── backend/            # FastAPI server, inference engine, replay/simulator adapters, ORM historian
├── frontend/           # React 18 + TypeScript + Tailwind CSS + Recharts responsive control-room UI
├── models/             # Serialized model artifacts, replay sample data, and evaluation metrics
├── notebooks/          # Optional GPU training notebook
├── docker/             # Backend & Nginx frontend Dockerfiles + reverse proxy config
├── tests/              # Automated pytest suite (35 unit, ML, contract & API tests)
├── Dockerfile          # Multi-stage single-container build
├── docker-compose.yml  # Multi-service orchestration (TimescaleDB/PostgreSQL, API, Nginx)
├── start_local.bat     # Windows local dev launcher
├── app.py & src/       # Original exploratory Streamlit prototype
└── requirements.txt    # Python dependencies
```

---

## 📊 Held-Out Benchmark Summary

Evaluated across held-out runs from the Downs & Vogel Tennessee Eastman Process benchmark with strict run-stratified splitting:

| Component | Precision | Recall | F1 Score | ROC-AUC | Role |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Pillar 1: XGBoost (Binary)** | 0.8892 | 0.8318 | 0.8595 | 0.8232 | Calibrated tabular fault detector |
| **Pillar 1: XGBoost (21-Class)** | — | — | 0.6667 *(Macro)* | — | Root-cause fault classification |
| **Pillar 2: LSTM-FCN** | 1.0000 | 0.1881 | 0.3166 | 0.7693 | Temporal sequence drift detector |
| **Pillar 3: Autoencoder** | 0.9988 | 0.2030 | 0.3375 | 0.7621 | Unsupervised anomaly safety net |
| **★ Stacked Ensemble** | **0.9853** | **0.5362** | **0.6945** | **0.8703** | Unified calibrated risk scorer |

- **Detectable Fault Coverage:** 88.9% (16 of 18 detectable fault modes)
- **Normal-Run False Positive Rate:** 4.58% (< 5% target, 0 false alarms on clean baseline run)

---

## ⚡ Quickstart

### Local Development (Python 3.11+ & Node.js 18+)

```bash
# 1. Install backend dependencies & start API server
pip install -r requirements.txt
uvicorn backend.main:app --host 127.0.0.1 --port 8000

# 2. In a second terminal, install frontend dependencies & start UI
cd frontend
npm install
npm run dev
```

Or on Windows, launch both services via `start_local.bat`.

### Docker Compose

Configure any required database environment variables locally before starting containers:

```bash
docker compose up --build -d
docker compose ps
```

### Verification

```bash
# Run automated backend, ML, and API contract tests (35 tests)
python -m pytest tests -v

# Type-check and build frontend bundle
cd frontend && npm run build
```

---

## 📄 License & Reference

- **License:** MIT License ([LICENSE](LICENSE))
- **Benchmark Source:** Downs, J. J., & Vogel, E. F. (1993). *A plant-wide industrial process control problem.* Computers & Chemical Engineering, 17(3), 245–255.
