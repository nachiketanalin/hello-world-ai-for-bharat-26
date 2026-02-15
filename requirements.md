# AarogyaFlow - Requirements Specification

## 1. Executive Summary

AarogyaFlow is an AI-driven predictive healthcare supply chain management system designed to transform India's public health infrastructure from reactive to proactive. The system leverages AWS Bedrock's multi-agent orchestration to predict medicine demand based on environmental and epidemiological factors, enabling preemptive restocking and intelligent resource allocation across Primary Health Centers (PHCs).

## 2. Problem Statement

### Current Challenges
- **Reactive Supply Chain**: Dispensaries order medicines only after stockouts occur
- **Crisis Response Delays**: During localized health crises (smog-induced asthma, monsoon dengue), delayed restocking costs lives
- **Inefficient Resource Allocation**: No mechanism to redistribute surplus medicines between nearby PHCs
- **Lack of Predictive Intelligence**: Existing systems (e.g., e-Aushadhi) are static digital ledgers without forecasting capabilities

### Impact
- Patient care delays during health emergencies
- Wastage due to medicine expiry in low-demand centers
- Inefficient use of taxpayer funds on emergency procurement

## 3. Solution Overview

AarogyaFlow acts as an AI Supply Chain Officer that:
- Continuously ingests hyper-local external data (AQI, weather, regional news)
- Correlates environmental data with PHC inventory levels
- Predicts disease outbreaks 7-14 days in advance
- Automates preemptive restocking and inter-PHC transfers
- Provides explainable AI decisions for government officials

## 4. Functional Requirements

### 4.1 Data Ingestion Layer ("Senses")

#### FR-1.1: External Data Integration
- **Priority**: Critical
- **Description**: System must ingest real-time data from multiple external sources
- **Sources**:
  - OpenWeather API (temperature, humidity, rainfall forecasts)
  - Air Quality Index (AQI) APIs
  - Regional news feeds (disease outbreak reports)
  - Government vendor/GeM API (dealer stock and pricing)
- **Frequency**: Hourly updates for weather/AQI, daily for news/vendor data
- **Storage**: Raw data stored in Amazon S3 (Data Lake)

#### FR-1.2: Internal Inventory Management
- **Priority**: Critical
- **Description**: Digitize and track PHC inventory in real-time
- **Data Points**:
  - Current stock levels per medicine per PHC
  - Expiry dates
  - Consumption rates (historical)
  - PHC location coordinates
  - PHC footfall statistics
- **Integration**: e-Aushadhi API or manual paper record digitization via Amazon Textract
- **Storage**: Amazon Aurora Serverless v2 (structured inventory database)

### 4.2 Data Processing & Knowledge Base ("Memory")

#### FR-2.1: Document Processing
- **Priority**: High
- **Description**: Extract structured data from unstructured sources
- **Capabilities**:
  - Digitize handwritten PHC inventory records using Amazon Textract
  - Parse vendor catalogs and pricing documents
  - Extract disease outbreak information from news articles
- **Output**: Structured data stored in knowledge base

#### FR-2.2: Knowledge Store Management
- **Priority**: Critical
- **Description**: Maintain a queryable knowledge base for AI agents
- **Components**:
  - Amazon Bedrock Knowledge Base (vector embeddings)
  - Historical stock levels and consumption patterns
  - Current stock across all PHCs
  - Dealer database (stock availability, pricing, delivery times)
  - Disease-environment correlation rules
- **Update Frequency**: Real-time for inventory, daily for historical patterns

#### FR-2.3: Demand Forecasting
- **Priority**: Critical
- **Description**: Predict medicine demand using ML models
- **Approach**: Amazon SageMaker Canvas (no-code forecasting)
- **Inputs**:
  - Historical consumption data
  - Weather forecasts
  - AQI predictions
  - Seasonal patterns
  - Regional health trends
- **Output**: 7-14 day demand forecasts per medicine per PHC
- **Accuracy Target**: >85% prediction accuracy

### 4.3 Intelligent Core ("Brain & Reason")

#### FR-3.1: Multi-Agent Orchestration
- **Priority**: Critical
- **Description**: AWS Bedrock agents with tool-calling capabilities
- **Model**: Claude 3.5 Sonnet
- **Agent Types**:
  - **Agent A (Forecaster)**: Analyzes environmental data and predicts health risks
  - **Agent B (Inventory Manager)**: Monitors stock levels and identifies shortages
  - **Agent C (Logistics Coordinator)**: Finds optimal supply sources and routes
- **Capabilities**:
  - Independent reasoning and decision-making
  - Tool invocation (API calls, database queries)
  - Inter-agent communication

#### FR-3.2: Anomaly Detection
- **Priority**: High
- **Description**: Identify unusual patterns indicating potential outbreaks
- **Triggers**:
  - AQI > 300 (severe air pollution) → Respiratory medicine demand spike
  - Heavy rainfall + temperature 25-30°C → Dengue/malaria risk
  - News mentions of disease outbreak in region
- **Action**: Trigger alert workflow and demand recalculation

#### FR-3.3: Smart Reallocation Logic
- **Priority**: Critical
- **Description**: Zero-cost medicine transfers between PHCs
- **Algorithm**:
  1. Identify PHC with predicted shortage
  2. Query neighboring PHCs within 20km radius
  3. Check for surplus stock (especially near-expiry)
  4. Calculate transfer feasibility (distance, quantity, urgency)
  5. Generate transfer recommendation
- **Constraints**:
  - Maximum transfer distance: 20km
  - Minimum transfer quantity: 100 units
  - Expiry buffer: Prioritize medicines expiring within 90 days

#### FR-3.4: Purchase Order Generation
- **Priority**: High
- **Description**: Automated procurement when local reallocation is insufficient
- **Process**:
  1. Check local surplus availability
  2. If insufficient, query dealer database
  3. Compare pricing and delivery times
  4. Generate draft purchase order
  5. Send for official approval
- **Integration**: GeM (Government e-Marketplace) API

#### FR-3.5: Explainable AI (XAI)
- **Priority**: Critical
- **Description**: Generate human-readable reasoning reports for every AI decision
- **Report Contents**:
  - Data points used (AQI values, weather forecasts, current stock)
  - Reasoning chain (why this decision was made)
  - Confidence score
  - Alternative options considered
  - Risk assessment
- **Format**: PDF report in English and regional language
- **Delivery**: Attached to WhatsApp notifications and email

### 4.4 Action & Notification Layer ("Mouth")

#### FR-4.1: WhatsApp Integration
- **Priority**: Critical
- **Description**: Multilingual alerts and 1-click approvals via WhatsApp
- **Platform**: Amazon Pinpoint (WhatsApp Business API)
- **Languages**: Hindi, Marathi, Tamil, Telugu, Bengali, Gujarati, Kannada
- **Message Types**:
  - **Alert**: "High AQI detected. Predicted 40% increase in asthma cases. Recommend transferring 500 Salbutamol inhalers from PHC-B to PHC-A."
  - **Approval Request**: "Reply '1' to approve transfer, '2' to reject, '3' for more details"
  - **Confirmation**: "Transfer approved. Logistics initiated. ETA: 2 days."
- **Response Handling**: AWS Lambda processes replies and updates database

#### FR-4.2: Email Notifications
- **Priority**: Medium
- **Description**: Detailed reports for Chief Medical Officers
- **Platform**: Amazon SES
- **Content**:
  - Weekly summary reports
  - Detailed XAI reasoning documents
  - Inventory status dashboards
  - Cost savings analysis

#### FR-4.3: Risk Dashboard
- **Priority**: High
- **Description**: Web-based visualization for officials
- **Platform**: AWS Amplify (frontend hosting)
- **Features**:
  - Real-time inventory heatmap
  - Predicted demand charts
  - Active alerts and their status
  - Historical accuracy metrics
  - Cost savings tracker
- **Access Control**: Role-based (State, District, PHC levels)

#### FR-4.4: Database Updates
- **Priority**: Critical
- **Description**: Automated inventory updates post-action
- **Triggers**:
  - Transfer approval → Update source and destination PHC inventory
  - Purchase order placement → Create pending stock entry
  - Medicine delivery → Update actual stock levels
- **Platform**: DynamoDB (real-time updates via webhooks)

### 4.5 Expiry Management

#### FR-5.1: Near-Expiry Detection
- **Priority**: High
- **Description**: Identify medicines approaching expiry
- **Thresholds**:
  - Red Alert: <30 days to expiry
  - Yellow Alert: 30-90 days to expiry
- **Action**: Flag for priority transfer to high-demand PHCs

#### FR-5.2: Expiry-Based Reallocation
- **Priority**: High
- **Description**: Proactively transfer near-expiry stock
- **Logic**:
  - Match near-expiry medicines in low-footfall clinics
  - Identify high-demand zones for same medicine
  - Prioritize transfers to maximize utilization before expiry

## 5. Non-Functional Requirements

### 5.1 Performance
- **NFR-1.1**: System must process data ingestion within 5 minutes of API updates
- **NFR-1.2**: AI agent reasoning must complete within 30 seconds for anomaly detection
- **NFR-1.3**: WhatsApp notifications must be delivered within 2 minutes of alert generation
- **NFR-1.4**: Dashboard must load within 3 seconds

### 5.2 Scalability
- **NFR-2.1**: Support 10,000+ PHCs across India
- **NFR-2.2**: Handle 1 million+ inventory records
- **NFR-2.3**: Process 100+ concurrent AI agent workflows
- **NFR-2.4**: Scale to 50,000+ WhatsApp messages per day

### 5.3 Reliability
- **NFR-3.1**: System uptime: 99.9% (excluding planned maintenance)
- **NFR-3.2**: Data backup: Automated daily backups with 30-day retention
- **NFR-3.3**: Disaster recovery: RTO < 4 hours, RPO < 1 hour

### 5.4 Security
- **NFR-4.1**: Data encryption at rest (AES-256) and in transit (TLS 1.3)
- **NFR-4.2**: Role-based access control (RBAC) for all user interfaces
- **NFR-4.3**: Audit logging for all AI decisions and approvals
- **NFR-4.4**: Compliance with Indian data protection regulations

### 5.5 Usability
- **NFR-5.1**: WhatsApp interface must support users with basic literacy
- **NFR-5.2**: Dashboard must be accessible on mobile devices
- **NFR-5.3**: Regional language support with accurate translations
- **NFR-5.4**: XAI reports must be understandable by non-technical officials

### 5.6 Cost Efficiency
- **NFR-6.1**: Serverless architecture to minimize idle costs
- **NFR-6.2**: Target 30% reduction in medicine wastage due to expiry
- **NFR-6.3**: Target 20% reduction in emergency procurement costs
- **NFR-6.4**: Optimize AI model inference costs using batch processing where possible

## 6. Integration Requirements

### 6.1 External APIs
- OpenWeather API (weather forecasts)
- AQI monitoring services (e.g., CPCB, IQAir)
- WhatsApp Business API (via Amazon Pinpoint)
- Government e-Marketplace (GeM) API
- e-Aushadhi API (if available)

### 6.2 AWS Services
- Amazon Bedrock (Claude 3.5 Sonnet for agents)
- Amazon SageMaker Canvas (demand forecasting)
- Amazon S3 (data lake)
- Amazon Aurora Serverless v2 (structured inventory DB)
- Amazon DynamoDB (real-time updates)
- AWS Lambda (serverless processing)
- Amazon EventBridge (event orchestration)
- Amazon Textract (document digitization)
- Amazon Pinpoint (WhatsApp notifications)
- Amazon SES (email notifications)
- AWS Amplify (dashboard hosting)
- Amazon CloudWatch (monitoring and logging)

## 7. User Roles & Permissions

### 7.1 Chief Medical Officer (CMO)
- View all PHCs in district
- Approve/reject transfer and purchase recommendations
- Access XAI reasoning reports
- View cost savings analytics

### 7.2 PHC In-Charge
- View own PHC inventory
- Update stock levels manually
- Receive transfer notifications
- View demand forecasts for own PHC

### 7.3 State Health Administrator
- View state-wide analytics
- Configure alert thresholds
- Manage user access
- Export compliance reports

### 7.4 System Administrator
- Configure AI agent parameters
- Manage API integrations
- Monitor system health
- Access audit logs

## 8. Success Metrics

### 8.1 Operational Metrics
- Reduction in stockout incidents: Target 70% reduction
- Medicine wastage due to expiry: Target 30% reduction
- Average time to restock: Target <3 days (from 7-10 days)
- Forecast accuracy: Target >85%

### 8.2 Financial Metrics
- Cost savings from smart reallocation: Target ₹50 lakhs per district per year
- Reduction in emergency procurement: Target 20%
- ROI timeline: 18 months

### 8.3 User Adoption Metrics
- WhatsApp response rate: Target >80%
- Average approval time: Target <4 hours
- Dashboard active users: Target 70% of registered officials

## 9. Constraints & Assumptions

### 9.1 Constraints
- Limited internet connectivity in rural PHCs (offline-first mobile app may be needed in future)
- Varying data quality from manual inventory records
- Budget limitations for AWS infrastructure
- Regulatory approval timelines for government deployment

### 9.2 Assumptions
- PHCs have basic smartphone access for WhatsApp
- Officials are willing to adopt digital workflows
- External APIs (weather, AQI) remain accessible and affordable
- Government provides initial inventory data for system seeding

## 10. Future Enhancements (Out of Scope for MVP)

- Mobile app for PHC staff (offline inventory updates)
- Integration with patient health records for demand correlation
- Blockchain-based supply chain transparency
- Drone delivery integration for remote PHCs
- Predictive maintenance for medical equipment
- AI-powered patient triage recommendations

## 11. Compliance & Regulatory

- Adherence to Indian Medical Council regulations
- Compliance with Digital Personal Data Protection Act, 2023
- Government procurement guidelines (GFR compliance)
- Drug storage and transportation regulations
- Audit trail requirements for public fund utilization
