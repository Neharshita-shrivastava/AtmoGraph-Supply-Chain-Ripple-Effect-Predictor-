<<<<<<< HEAD
# AtmoGraph

AtmoGraph is a prototype supply-chain ripple-effect prediction system combining a Neo4j knowledge graph, NLP disruption detection, a PyTorch Geometric graph convolutional network, FastAPI, and an interactive React/D3 dashboard.

> **Scope:** The committed model is evaluated on synthetic scenarios. Its outputs demonstrate the architecture and are not production logistics forecasts.

## System flow

```mermaid
flowchart LR
    A["RSS or news text"] --> B["NLP analysis"]
    B --> C["Neo4j graph"]
    C --> D["RippleGCN prediction"]
    D --> E["FastAPI live events"]
    E --> F["React and D3 dashboard"]
```

## Features

- Neo4j supply-chain nodes and operational relationships
- Entity matching and rule-based disruption classification
- Idempotent ingestion and dashboard-safe deduplication
- Two-layer RippleGCN node-impact prediction
- Authenticated FastAPI endpoints and server-sent live updates
- Geographic map and force-directed topology views
- Search, node details, risk overlays, and 30/60/90-day projections
- Automated backend tests, frontend checks, and model evaluation

## Technology

| Layer | Technology |
|---|---|
| Graph database | Neo4j |
| Backend | FastAPI, Python |
| NLP | spaCy, RapidFuzz, rule-based classification |
| Machine learning | PyTorch, PyTorch Geometric |
| Frontend | React, Vite, D3.js |
| Validation | pytest, Oxlint, Vite, GitHub Actions |

## Model evaluation

The committed report uses 15 held-out synthetic scenarios and 160 node-level predictions.

| Metric | RippleGCN | Training-mean baseline |
|---|---:|---:|
| MAE | 0.009256 | 0.038189 |
| RMSE | 0.011282 | 0.050464 |
| R² | 0.948684 | — |

This is a 75.76% MAE reduction and 77.64% RMSE reduction relative to the training-target mean baseline. Reproduce it with `python -m backend.python.evaluate_gnn`.

See [the final evaluation report](backend/reports/final_evaluation.md) for methodology and limitations.

## Local setup

```powershell
git clone https://github.com/AtmoGraph/AtmoGraph.git
Set-Location AtmoGraph
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r .\backend\requirements.txt
python -m spacy download en_core_web_sm
Copy-Item .env.example .env
```

Replace the placeholders in `.env`, start Neo4j, and seed the graph:

```powershell
python -m backend.python.seed_graph
python -m uvicorn backend.api.main:app --reload --port 8001
```

In another terminal:

```powershell
npm --prefix frontend install
npm --prefix frontend run dev -- --port 5174
```

Dashboard: http://localhost:5174 — API docs: http://127.0.0.1:8001/docs

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Backend status |
| GET | `/api/graph` | Graph and derived summary |
| GET | `/api/disruptions` | Active deduplicated disruptions |
| POST | `/api/predictions` | Node-impact projection |
| POST | `/api/nlp/analyze` | Analyse text without persistence |
| POST | `/api/nlp/ingest` | Analyse and persist a disruption |
| POST | `/api/nlp/feeds/{feed_key}/analyze` | Analyse allowlisted RSS |
| GET | `/api/realtime/events` | Authenticated SSE stream |
| POST | `/api/realtime/scenarios` | Publish a live scenario |

## Validation

```powershell
python -m pytest backend/tests -v
python -m backend.python.evaluate_gnn
npm --prefix frontend run lint
npm --prefix frontend run build
```

The Week 4 checkpoint passed 39 backend tests, frontend linting, and a production build.

## Projection interpretation

The GNN predicts node impact for the validated baseline scenario. The 60-day and 90-day views apply a documented recovery curve; they are **not** independently trained forecasting models.

## Known limitations

- The dataset is synthetic and the canonical ML graph is small.
- Entity recognition is constrained to known entities and aliases.
- Disruption classification is rule-based, not a fine-tuned transformer.
- RSS availability depends on an external allowlisted source.
- Live events use an in-memory broker rather than a durable queue.
- Production use requires historical outcomes, temporal validation, calibration, monitoring, and a larger graph.

## Repository layout

```text
backend/api/       FastAPI, authentication, predictions and live events
backend/nlp/       Entity extraction, classification, RSS and Neo4j writing
backend/python/    Dataset, graph, training and evaluation pipeline
backend/reports/   Reproducible evaluation outputs
backend/tests/     Backend automated tests
frontend/src/      React dashboard and D3 visualisations
```
=======
# AtmoGraph-Supply-Chain-Ripple-Effect-Predictor-
AI-powered Supply Chain Disruption and Ripple Effect Prediction System

An AI-powered supply chain monitoring and ripple effect prediction system designed for the Electronics Manufacturing Industry.

## 1. Overview

AtmoGraph is an intelligent supply chain prediction system that aims to identify, analyze, and predict the impact of disruptions across interconnected electronics supply chains.

The system focuses on understanding how a disruption at one supplier, manufacturer, or logistics point can affect other businesses throughout the supply chain.

For example, a semiconductor shortage in Taiwan can affect chip suppliers, smartphone manufacturers, distributors, and retailers across different countries.

AtmoGraph aims to visualize these dependencies and predict potential risks using Natural Language Processing (NLP), Graph Databases, and Graph Neural Networks (GNN).

## 2. Problem Statement

Traditional supply chain monitoring systems often analyze businesses and historical data independently.

However, global electronics supply chains are highly interconnected.

A disruption in one location can create unexpected consequences across multiple suppliers, manufacturers, and distributors.

AtmoGraph aims to address this challenge by modeling supply chain relationships and predicting the potential ripple effects of disruptions.

## 3. Project Objectives

- Build an interconnected electronics supply chain network.
- Store supplier and manufacturer relationships using a graph database.
- Extract disruption-related information from news articles.
- Identify affected companies and supply chain entities.
- Predict potential disruption risks using Graph Neural Networks.
- Visualize supply chain dependencies through an interactive dashboard.

## 4. Electronics Industry Use Case

The initial implementation focuses on the smartphone manufacturing supply chain.

Example components:

- Semiconductors
- Batteries
- Display panels
- Camera sensors
- Raw materials

Example supply chain:

Raw Material Suppliers → Component Manufacturers → Smartphone Manufacturer → Distributors → Retailers → Customers

A disruption affecting semiconductor supply may impact multiple downstream businesses.

## 5. Key Modules

### Module 1: Graph Database
Technology: Neo4j

- Store suppliers, manufacturers, distributors, and retailers.
- Define relationships between supply chain entities.
- Identify connected businesses and dependencies.

### Module 2: NLP Ingestion Engine
Technology: Python, spaCy, Hugging Face

- Collect disruption-related news.
- Process and analyze text.
- Perform Named Entity Recognition (NER).
- Extract companies, locations, industries, and disruption events.
- Update relevant supply chain information.

### Module 3: Graph Neural Network
Technology: PyTorch, PyTorch Geometric

- Learn relationships between interconnected supply chain entities.
- Analyze potential disruption propagation.
- Predict risk levels and potential downstream impacts.

### Module 4: Interactive Dashboard
Technology: React, D3.js / React Flow

- Visualize the electronics supply chain.
- Display interconnected businesses.
- Highlight potentially affected entities.
- Show predicted disruption risks.

## 6. Technology Stack

| Component | Technology |

| Programming Language | Python |
| Backend | FastAPI |
| Graph Database | Neo4j |
| NLP | spaCy, Hugging Face |
| Machine Learning | PyTorch |
| Graph Learning | PyTorch Geometric |
| Frontend | React.js |
| Visualization | D3.js / React Flow |
| Version Control | Git & GitHub |

## 7. Project Structure
AtmoGraph/
│
├── backend/
├── frontend/
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
├── scripts/
├── tests/
│
├── requirements.txt
├── .gitignore
└── README.md
>>>>>>> d84d51d088f55319603b7162801cefb8d29d340a
