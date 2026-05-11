<div align="center">

# ⚡ GlucoVision CGM Integration Service

**The medical device data bridge connecting GlucoVision to continuous glucose monitors.**  
*Dexcom G6/G7 · FreeStyle Libre · InfluxDB time-series · Celery polling · OAuth2*

[![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?style=for-the-badge&logo=fastapi)](#)
[![InfluxDB](https://img.shields.io/badge/InfluxDB-Time--Series-22ADF6?style=for-the-badge&logo=influxdb)](#)
[![Celery](https://img.shields.io/badge/Celery-Polling-37814A?style=for-the-badge)](#)
[![Redis](https://img.shields.io/badge/Redis-Broker-DC382D?style=for-the-badge&logo=redis)](#)
[![Docker](https://img.shields.io/badge/Docker-Containerised-2496ED?style=for-the-badge&logo=docker)](#)
[![Status](https://img.shields.io/badge/Status-In%20Development-f59e0b?style=for-the-badge)](#)

</div>

---

## 📌 Purpose

GlucoVision CGM Integration bridges the platform to **continuous glucose monitors** (Dexcom G6/G7, Abbott FreeStyle Libre). CGM devices have proprietary vendor APIs, their own OAuth flows, rate limits, and failure modes. This service isolates that complexity, normalizes all formats to standard `mmol/L` time-series, and streams data to `12` glucose prediction.

> Supports **Dexcom** (OAuth2 polling every 5 min), **FreeStyle Libre** (NFC + LibreLinkUp API), and **manual entry** fallback.

---

## 📁 Project Structure

```
14-glucovision-cgm-integration-service/
└── (Git repository initialised — structure to be scaffolded)
```

---

## ✨ Planned Features (by phase)

### Phase 1 — Dexcom Integration
- [ ] Dexcom G6/G7 OAuth2 authorization flow
- [ ] Automated glucose polling (Celery Beat, every 5 min)
- [ ] mg/dL → mmol/L normalisation
- [ ] InfluxDB time-series writing

### Phase 2 — Libre & Manual
- [ ] FreeStyle Libre NFC integration + LibreLinkUp API
- [ ] Manual glucose entry endpoint
- [ ] Per-patient CGM sync status API

### Phase 3 — Streaming & Monitoring
- [ ] Real-time glucose feed to `13` risk-alert-engine
- [ ] Historical glucose export for web dashboard
- [ ] Sync health monitoring and alerting

---

## 🚀 Getting Started

### Prerequisites

- Python ≥ 3.11, InfluxDB, Redis, PostgreSQL, Docker & Docker Compose

### Setup (once scaffolded)

```bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8009

# Celery polling worker
celery -A worker worker --loglevel=info
celery -A worker beat --loglevel=info

docker compose up --build
```

---

## 🏗️ Planned Tech Stack

| Layer | Technology |
|---|---|
| Framework | FastAPI (Python) |
| HTTP Client | HTTPX (async) |
| OAuth2 | authlib |
| Task Queue | Celery + Redis |
| Scheduler | Celery Beat |
| Time-Series DB | InfluxDB |
| Database | PostgreSQL (OAuth tokens, device registrations) |
| Containerisation | Docker |

---

## 🔗 Backend Dependencies

| Service | Interaction |
|---|---|
| Dexcom Clarity API | External CGM glucose data |
| LibreLinkUp API | External Libre glucose data |
| `12` glucose-prediction | Consumes InfluxDB glucose stream |
| `13` risk-alert-engine | Receives real-time readings |
| `07` user-service | Patient CGM device registration |

---

## 🔐 Security Notes

- OAuth tokens encrypted in PostgreSQL (AES-256)
- Glucose readings = PHI — InfluxDB encrypted at rest
- Per-patient token isolation — one revocation doesn't affect others
- Dexcom OAuth scopes limited to `offline_access egv` only

---

## 🧪 Testing (Planned)

```bash
pytest tests/normalizer/   # mg/dL → mmol/L conversion
pytest tests/integration/  # Dexcom sandbox → poll → InfluxDB
pytest tests/polling/      # Celery Beat 5-min interval
pytest tests/oauth/        # Token refresh on expiry
```

---

<div align="center">

*Part of the [GlucoVision Platform](../01-glucovision-platform-architecture) — 21-Repo AI Diabetes Management System*

</div>
