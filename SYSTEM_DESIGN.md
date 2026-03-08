# AarogyaFlow: System Design & Architecture

## 1. System Overview

AarogyaFlow is an AI-powered proactive medical supply chain management system designed for India's Primary Health Centers (PHCs). The system transforms reactive inventory management into predictive, data-driven decision-making by combining disease outbreak predictions, medicine demand forecasting, and intelligent stock optimization.

### Core Capabilities

The system orchestrates seven specialized AI agents that work together to provide comprehensive supply chain intelligence:

1. **Environmental Risk Predictor** – Analyzes weather and air quality data to identify disease risk signals
2. **Local News Analyzer** – Detects outbreak indicators from news RSS feeds
3. **Seasonal Model** – Identifies disease patterns based on historical seasonal trends
4. **Prediction Aggregator** – Combines signals from all prediction models using weighted scoring
5. **Stock Analyzer** – Analyzes PHC inventory, identifies shortages, expiring drugs, and transfer candidates
6. **Logistics Planner** – Generates supply plans (purchase orders and store-to-store transfers)
7. **Explainability Agent** – Creates human-readable reasoning reports

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend Layer                            │
│  React Dashboard (Vite) - TailwindCSS                           │
│  - PHC Overview, Risk Map, Demand Forecast, Transfers, Reports  │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    API Gateway Layer                             │
│  Express.js + tRPC (Type-safe RPC)                              │
│  - /api/trpc/phc.list                                           │
│  - /api/trpc/inventory.analyze                                  │
│  - /api/trpc/predict.outbreak                                   │
│  - /api/trpc/logistics.generate                                 │
│  - /api/trpc/alerts.send                                        │
└────────────────────────┬────────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ AI Agent     │ │   Database   │ │ External     │
│ Orchestrator │ │   Layer      │ │ Services     │
│ (Bedrock)    │ │ (MySQL/DDB)  │ │ (OpenWeather,│
│              │ │              │ │  AQI, News)  │
└──────────────┘ └──────────────┘ └──────────────┘
```

## 3. Data Model

### PHC Entity
Each Primary Health Center is characterized by:
- **Location** – Geographic coordinates and district
- **Population Served** – Service area population
- **Inventory** – Current stock levels for 5 core medicines
- **Consumption Rate** – Historical daily/weekly consumption
- **Expiry Tracking** – Medicine expiration dates

### Core Medicines
The system tracks these essential medicines:
- Paracetamol (fever, pain management)
- ORS (oral rehydration solution)
- Antibiotics (infection treatment)
- Asthma Inhalers (respiratory management)
- Dengue Test Kits (diagnostic)

### Prediction Signals
Each prediction model generates signals with:
- **Signal Type** – Environmental, News, Seasonal
- **Disease** – Predicted disease (Dengue, Malaria, Flu, etc.)
- **Risk Score** – 0-100 normalized score
- **Confidence** – Model confidence level
- **Timestamp** – When signal was generated

### Logistics Plan
Supply recommendations include:
- **Action Type** – Purchase order or store transfer
- **Medicine** – Which medicine to supply
- **Quantity** – How much to supply
- **Source** – Where from (dealer or PHC)
- **Destination** – Target PHC
- **Priority** – Urgency level (High/Medium/Low)
- **Reasoning** – Explainable justification

## 4. Data Flow

```
External Data Sources
├── OpenWeather API → Weather signals
├── AQI API → Air quality signals
└── News RSS Feeds → Outbreak indicators
        │
        ▼
┌─────────────────────────────────┐
│  Data Ingestion Pipeline        │
│  - Fetch external data          │
│  - Normalize formats            │
│  - Store in database            │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  Prediction Engines             │
│  - Environmental Risk Model     │
│  - News Analysis Model          │
│  - Seasonal Pattern Model       │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  Prediction Aggregator          │
│  - Weighted scoring             │
│  - Confidence calculation       │
│  - Final disease risk output    │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  Stock Analyzer                 │
│  - Inventory comparison         │
│  - Shortage detection           │
│  - Expiry analysis              │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  Logistics Planner              │
│  - Generate transfer plans      │
│  - Create purchase orders       │
│  - Optimize routes              │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  Explainability Agent           │
│  - Generate reasoning reports   │
│  - Format for multi-language    │
│  - Create alert messages        │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  Alert & Notification System    │
│  - WhatsApp messages (simulated)│
│  - Dashboard updates            │
│  - Report storage               │
└─────────────────────────────────┘
```

## 5. API Endpoints

| Endpoint | Method | Purpose | Auth |
|----------|--------|---------|------|
| `/api/trpc/phc.list` | GET | List all PHCs with current status | Public |
| `/api/trpc/phc.details` | GET | Get detailed PHC information | Public |
| `/api/trpc/inventory.analyze` | POST | Analyze PHC inventory for shortages | Protected |
| `/api/trpc/predict.outbreak` | POST | Generate disease outbreak predictions | Protected |
| `/api/trpc/logistics.generate` | POST | Create supply logistics plan | Protected |
| `/api/trpc/alerts.send` | POST | Send WhatsApp alert to medical officer | Protected |
| `/api/trpc/reasoning.report` | GET | Retrieve explainable reasoning report | Protected |
| `/api/trpc/stock.transfer` | POST | Approve/execute stock transfer | Protected |

## 6. Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React 19 + Vite | UI framework and build tool |
| **Styling** | TailwindCSS 4 | Utility-first CSS framework |
| **Backend** | Node.js + Express 4 | Server runtime and framework |
| **RPC** | tRPC 11 | Type-safe API layer |
| **Database** | MySQL/DynamoDB | Data persistence |
| **ORM** | Drizzle | Database abstraction |
| **AI** | Amazon Bedrock + Claude | LLM for agent orchestration |
| **Messaging** | Twilio (simulated) | WhatsApp integration |
| **Deployment** | AWS Lambda + API Gateway | Serverless hosting |

## 7. Agent Workflow

### Phase 1: Data Collection & Signal Generation
- Fetch weather, AQI, and news data every 6 hours
- Generate risk signals from each data source
- Store signals in database with timestamps

### Phase 2: Prediction Aggregation
- Combine signals using weighted scoring:
  - Environmental Risk: 30% weight
  - News Indicators: 40% weight
  - Seasonal Patterns: 30% weight
- Calculate final disease risk score (0-100)
- Identify high-risk PHCs (score > 70)

### Phase 3: Inventory Analysis
- Compare current stock against predicted demand
- Identify shortages (stock < 7-day consumption)
- Flag expiring medicines (< 30 days to expiry)
- Locate transfer candidates in nearby PHCs

### Phase 4: Logistics Planning
- Generate store-to-store transfers for expiring medicines
- Create purchase orders for critical shortages
- Prioritize by urgency and geographic proximity
- Calculate optimal routes

### Phase 5: Explainability & Alerts
- Generate reasoning report explaining predictions
- Create WhatsApp alert message
- Translate to regional languages
- Send to medical officer for approval

## 8. Frontend Dashboard Structure

```
┌────────────────────────────────────────────┐
│         AarogyaFlow Dashboard              │
├────────────────────────────────────────────┤
│ Header: Logo | User Profile | Notifications│
├────────────────────────────────────────────┤
│ Sidebar:                                   │
│ • Dashboard                                │
│ • PHC Overview                             │
│ • Risk Map                                 │
│ • Demand Forecast                          │
│ • Transfer Recommendations                 │
│ • Reasoning Reports                        │
│ • Settings                                 │
├────────────────────────────────────────────┤
│                                            │
│  Main Content Area:                        │
│  ┌──────────────────────────────────────┐  │
│  │ Key Metrics Cards                    │  │
│  │ - High Risk PHCs                     │  │
│  │ - Stock Shortages                    │  │
│  │ - Expiring Medicines                 │  │
│  │ - Pending Transfers                  │  │
│  └──────────────────────────────────────┘  │
│                                            │
│  ┌──────────────────────────────────────┐  │
│  │ Risk Map (Geographic visualization)  │  │
│  │ - PHC locations                      │  │
│  │ - Risk level indicators              │  │
│  │ - Disease outbreak zones             │  │
│  └──────────────────────────────────────┘  │
│                                            │
│  ┌──────────────────────────────────────┐  │
│  │ Recent Alerts & Actions              │  │
│  │ - Pending approvals                  │  │
│  │ - Completed transfers                │  │
│  │ - Generated reports                  │  │
│  └──────────────────────────────────────┘  │
│                                            │
└────────────────────────────────────────────┘
```

## 9. Security & Compliance

- **Authentication** – Manus OAuth integration for user management
- **Authorization** – Role-based access control (Medical Officer, Admin)
- **Data Privacy** – Encrypted storage of sensitive health data
- **Audit Trail** – All supply chain decisions logged for compliance
- **API Security** – tRPC type safety prevents injection attacks

## 10. Scalability Considerations

- **Horizontal Scaling** – Stateless API servers behind load balancer
- **Database Optimization** – Indexed queries for PHC and inventory lookups
- **Caching** – Redis for frequently accessed data (PHC lists, medicine prices)
- **Async Processing** – Background jobs for data ingestion and report generation
- **CDN** – Static assets served from edge locations

## 11. Deployment Architecture

```
┌──────────────────────────────────────┐
│      AWS Lambda Functions            │
│  - API endpoints                     │
│  - Data ingestion jobs               │
│  - Report generation                 │
└──────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│      API Gateway                     │
│  - Route /api/* to Lambda            │
│  - CORS handling                     │
│  - Rate limiting                     │
└──────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│      CloudFront CDN                  │
│  - Frontend assets                   │
│  - Static content caching            │
└──────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│      RDS MySQL / DynamoDB            │
│  - PHC data                          │
│  - Inventory records                 │
│  - Prediction signals                │
│  - Logistics plans                   │
└──────────────────────────────────────┘
```

## 12. Mock Data Strategy

For the hackathon prototype, the system uses simulated data:

- **10 Simulated PHCs** across different Indian districts
- **Historical Consumption Rates** based on typical PHC patterns
- **Synthetic News Feeds** with outbreak-like signals
- **Mock Weather/AQI Data** with realistic variations
- **Bedrock Calls Simulated** with predefined responses (when credentials unavailable)

This allows full system demonstration without external API dependencies.

## 13. Development Phases

| Phase | Duration | Deliverables |
|-------|----------|--------------|
| Phase 1: Database & Mock Data | 1-2 hours | Schema, seed data, queries |
| Phase 2: Backend APIs | 2-3 hours | tRPC procedures, AI agent stubs |
| Phase 3: Frontend Dashboard | 2-3 hours | Components, layouts, visualizations |
| Phase 4: AI Agent Integration | 1-2 hours | Bedrock integration, agent logic |
| Phase 5: Testing & Polish | 1 hour | Unit tests, error handling, UI refinement |

---

This design provides a modular, scalable foundation for the AarogyaFlow system while maintaining focus on the core value proposition: transforming reactive inventory management into proactive, AI-driven supply chain optimization for India's healthcare system.
