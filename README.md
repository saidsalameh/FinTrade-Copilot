#  FinTrade Copilot

### *Event-Driven AI Trading Simulator – News Aware. Realistic. Modular. Cloud-Ready.*

FinTrade Copilot is a **news- and event-driven trading copilot** that simulates the impact of world events on financial markets and suggests trades based on AI analysis.

It combines:

* 🌍 **News & political event analysis**
* 📈 **Realistic stock market simulation (C++)**
* 🤖 **AI agent for sentiment + decision-making (Python)**
* ☁️ **Java-based API, cloud-ready and dockerized**
* 🖥️ **GUI for interacting with markets, news, and agent signals**

The system is fully modular and built for **local use or scalable cloud deployments**.

---

## 🚀 Features (MVP)

### **User-Facing**

* Add/manage a stock portfolio
* Input or select news events
* View AI-generated trade suggestions
* Simulate realistic trade execution
* Track PnL, trade history, and event logs
* Intuitive GUI (web or JavaFX)

### **Backend**

* Event-driven architecture
* News sentiment analysis (Python/NLP)
* Market simulation with spread, fees, slippage (C++)
* REST API for orchestration (Java/Spring Boot)
* Microservice-friendly design using Docker
* Optional continuous agent learning (future versions)

---

## 🧱 Architecture Overview

FinTrade Copilot is composed of **three core microservices**:

```
      ┌───────────────────┐
      │   Frontend GUI    │  (Web or JavaFX)
      └─────────┬─────────┘
                │ REST
      ┌─────────▼──────────┐
      │   Java Gateway API │ (Spring Boot)
      │  - orchestrator     │
      │  - DB persistence   │
      │  - session mgmt     │
      └─────────┬──────────┘
        ┌───────┴───────────────┐
        │                        │
        ▼                        ▼
┌──────────────┐         ┌────────────────┐
│  Python       │ HTTP    │   C++ Simulator│
│  Agent-ML     │◄──────►│  MarketSim      │
│  - NLP        │         │  - execution   │
│  - Signals    │         │  - PnL engine  │
└──────────────┘         └────────────────┘
```

### Responsibilities

#### **Java Gateway API**

* Exposes REST endpoints to the UI
* Calls the Python ML agent for trade decisions
* Calls the C++ simulator for execution
* Stores news, signals, trades, and portfolio state in DB
* Runs as a scalable microservice

#### **Python Agent-ML**

* FastAPI service for:

  * news sentiment
  * ticker relevance
  * decision logic (policy)
* ML/NLP implemented in Python for flexibility

#### **C++ Market Simulator**

* High-performance execution engine
* Handles realistic trade mechanics:

  * mid-price
  * spread
  * slippage
  * fees
* Returns updated portfolio & PnL

---

## 📁 Repository Structure

```
fintrade-copilot/
├── README.md
├── docker-compose.yml
├── docs/
│   ├── architecture.md
│   ├── api-contracts.md
│   └── roadmap.md
├── java/
│   └── gateway-api/
│       ├── pom.xml
│       └── src/main/java/com/fintrade/gateway/...
├── python/
│   └── agent-ml/
│       ├── requirements.txt
│       └── src/
│           ├── main.py
│           ├── nlp.py
│           ├── policy.py
│           └── models/
├── cpp/
│   └── marketsim/
│       ├── CMakeLists.txt
│       └── src/
│           ├── main.cpp
│           ├── MarketSimulator.cpp
│           ├── MarketSimulator.hpp
│           ├── Portfolio.hpp
│           └── json.hpp
└── frontend/
    └── web/
        ├── package.json
        └── src/
            ├── App.tsx
            ├── components/
            └── pages/
```

---

## 🐳 Running Everything with Docker

### Requirements:

* Docker
* Docker Compose
* (Optional) Java 17+, Python 3.10+, CMake, NodeJS for local dev

### Start the full system:

```bash
docker-compose up --build
```

Services included:

* `gateway-api` (Java)
* `agent-ml` (Python)
* `marketsim` (C++)
* `db` (PostgreSQL)
* `frontend` (web)

UI will be available at:

```
http://localhost:8080
```

---

## ⚙️ Local Development (without Docker)

### 1. Start the Python agent:

```bash
cd python/agent-ml
pip install -r requirements.txt
uvicorn src.main:app --reload
```

### 2. Build and run the C++ simulator:

```bash
cd cpp/marketsim
mkdir build && cd build
cmake ..
make
./marketsim < input.json > output.json
```

### 3. Start the Java API:

```bash
cd java/gateway-api
mvn spring-boot:run
```

### 4. Start the frontend (web):

```bash
cd frontend/web
npm install
npm start
```

---

## 🛠️ Tech Stack

**Frontend**

* React / JavaFX (optional)

**Backend**

* Java 17
* Spring Boot
* REST / JSON

**Agent**

* Python 3.10
* FastAPI
* Transformers / spaCy / NLTK

**Simulator**

* C++17
* CMake
* nlohmann/json

**Database**

* PostgreSQL or SQLite

**DevOps**

* Docker / Docker Compose
* Future: Kubernetes, CI/CD

---

## 📌 Roadmap (High-Level)

### **v0.1 — MVP (Current)**

* Portfolio CRUD
* News submission
* Sentiment parsing
* Trade suggestion (simple policy)
* Simulation with spread + fee
* GUI with basic charts
* Docker infrastructure

### **v0.2**

* Improved NLP (Transformer-based)
* Replay market history
* Training pipeline (offline first)
* Risk metrics: Sharpe, max drawdown
* WebSocket live updates

### **v1.0**

* Multi-market support
* Advanced RL trading agent
* Real news API integration
* Auto-trader mode (optional)
* Cloud deployment (K8s)
* User accounts & auth

---

## 🤝 Contributing

Pull requests are welcome.
If contributing major changes:

1. Open an issue
2. Describe the proposal
3. Discuss architecture impact
4. Submit PR with tests

---

## 📄 License

Apache 2.0 license 
