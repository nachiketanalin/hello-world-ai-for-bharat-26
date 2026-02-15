
┌─────────────────────────────────────────────────────────────────┐
│            INTELLIGENT CORE (Brain & Reason)                    │
├─────────────────────────────────────────────────────────────────┤
│                   Amazon Bedrock Agents                         │
│                   (Claude 3.5 Sonnet)                           │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│  │  Agent A:    │  │  Agent B:    │  │  Agent C:            │ │
│  │  Forecaster  │  │  Inventory   │  │  Logistics           │ │
│  │              │  │  Manager     │  │  Coordinator         │ │
│  └──────────────┘  └──────────────┘  └──────────────────────┘ │
│                                                                  │
│  Tools Available:                                               │
│  • Check_Local_Inventory                                        │
│  • Find_Nearest_Surplus_PHC                                     │
│  • Calculate_Distance                                           │
│  • Query_Dealer_Database                                        │
│  • Generate_Transfer_Order                                      │
│  • Generate_Purchase_Order                                      │
│  • Create_XAI_Report                                            │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│          ACTION & NOTIFICATION LAYER (Mouth)                    │
├─────────────────────────────────────────────────────────────────┤
│  AWS Lambda (Action Executor)                                   │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│  │  Amazon      │  │  Amazon SES  │  │  AWS Amplify         │ │
│  │  Pinpoint    │  │  (Email)     │  │  (Dashboard)         │ │
│  │  (WhatsApp)  │  │              │  │                      │ │
│  └──────────────┘  └──────────────┘  └──────────────────────┘ │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  DynamoDB (Real-time Inventory Updates via Webhooks)     │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Component Design

### 3.1 Data Source Layer

#### 3.1.1 External API Ingestion
**Component**: AWS Lambda (Scheduled via EventBridge)

**Function**: `data-ingestion-lambda`
- **Trigger**: EventBridge cron (hourly for weather/AQI, daily for news)
- **Process**:
  1. Fetch data from OpenWeather API, AQI services, news APIs
  2. Validate and normalize data
  3. Store raw data in S3 bucket: `s3://aarogyaflow-raw-data/`
  4. Trigger EventBridge event: `DataIngestionComplete`
- **Error Handling**: Retry with exponential backoff, alert on repeated failures

**Data Schema (S3)**:
```json
{
  "timestamp": "2026-02-15T10:00:00Z",
  "source": "openweather",
  "location": {"lat": 28.7041, "lon": 77.1025, "city": "Delhi"},
  "data": {
    "temperature": 18.5,
    "humidity": 65,
    "aqi": 320,
    "forecast_7day": [...]
  }
}
```

#### 3.1.2 Internal Inventory Sync
**Component**: AWS Lambda + Amazon Textract

**Function**: `inventory-sync-lambda`
- **Trigger**: 
  - API Gateway (for e-Aushadhi integration)
  - S3 upload event (for scanned paper records)
- **Process**:
  1. If API: Fetch inventory from e-Aushadhi
  2. If document: Use Textract to extract data
  3. Validate and deduplicate
  4. Update Aurora database
  5. Trigger EventBridge event: `InventoryUpdated`

**Database Schema (Aurora)**:
```sql
CREATE TABLE phc_inventory (
  phc_id VARCHAR(50) PRIMARY KEY,
  phc_name VARCHAR(200),
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  district VARCHAR(100),
  state VARCHAR(100),
  last_updated TIMESTAMP
);

CREATE TABLE medicine_stock (
  stock_id UUID PRIMARY KEY,
  phc_id VARCHAR(50) REFERENCES phc_inventory(phc_id),
  medicine_name VARCHAR(200),
  medicine_code VARCHAR(50),
  quantity INT,
  unit VARCHAR(20),
  expiry_date DATE,
  batch_number VARCHAR(50),
  last_updated TIMESTAMP
);

CREATE TABLE consumption_history (
  consumption_id UUID PRIMARY KEY,
  phc_id VARCHAR(50),
  medicine_code VARCHAR(50),
  date DATE,
  quantity_consumed INT,
  reason VARCHAR(100)
);
```

### 3.2 Data Processing & Knowledge Base

#### 3.2.1 Data Aggregation Pipeline
**Component**: AWS Lambda (EventBridge triggered)

**Function**: `data-aggregation-lambda`
- **Trigger**: EventBridge events (`DataIngestionComplete`, `InventoryUpdated`)
- **Process**:
  1. Read raw data from S3
  2. Join with inventory data from Aurora
  3. Calculate derived metrics:
     - Stock-to-consumption ratio
     - Days until stockout
     - Expiry risk score
  4. Store aggregated data in Aurora `analytics` schema
  5. Update Bedrock Knowledge Base with latest context

**Aggregated Data Schema**:
```sql
CREATE TABLE phc_analytics (
  phc_id VARCHAR(50),
  date DATE,
  avg_aqi DECIMAL(5, 2),
  temperature DECIMAL(4, 2),
  rainfall DECIMAL(6, 2),
  respiratory_cases_predicted INT,
  waterborne_cases_predicted INT,
  PRIMARY KEY (phc_id, date)
);
```

#### 3.2.2 Bedrock Knowledge Base
**Component**: Amazon Bedrock Knowledge Base

**Data Sources**:
1. **Inventory Context**: Current stock levels, consumption patterns
2. **Environmental Context**: Weather, AQI, seasonal trends
3. **Medical Knowledge**: Disease-environment correlations
4. **Dealer Database**: Supplier stock, pricing, delivery times

**Embedding Model**: Amazon Titan Embeddings G1
**Vector Store**: Amazon OpenSearch Serverless

**Update Frequency**: Real-time for inventory, daily for other sources

#### 3.2.3 Demand Forecasting Model
**Component**: Amazon SageMaker Canvas

**Model Type**: Time-series forecasting (AutoML)
**Input Features**:
- Historical consumption (past 90 days)
- Weather forecast (7-14 days)
- AQI forecast
- Seasonal indicators (month, festival calendar)
- Regional health alerts

**Output**: Predicted daily demand per medicine per PHC for next 14 days
**Retraining**: Weekly with latest data
**Deployment**: SageMaker endpoint for real-time inference

### 3.3 Intelligent Core (AI Agents)

#### 3.3.1 Multi-Agent Architecture
**Component**: Amazon Bedrock Agents (Claude 3.5 Sonnet)

**Agent A: Forecaster**
- **Role**: Analyze environmental data and predict health risks
- **Tools**:
  - `get_weather_forecast(location, days)`
  - `get_aqi_data(location)`
  - `query_news_alerts(region, keywords)`
  - `calculate_risk_score(aqi, weather, historical_data)`
- **Output**: Risk assessment report with predicted disease surge

**Agent B: Inventory Manager**
- **Role**: Monitor stock levels and identify shortages
- **Tools**:
  - `check_local_inventory(phc_id, medicine_code)`
  - `get_consumption_rate(phc_id, medicine_code, days)`
  - `calculate_days_until_stockout(current_stock, consumption_rate, predicted_demand)`
  - `identify_near_expiry_stock(phc_id, days_threshold)`
- **Output**: List of PHCs with predicted shortages and urgency levels

**Agent C: Logistics Coordinator**
- **Role**: Find optimal supply sources and create action plans
- **Tools**:
  - `find_nearest_surplus_phc(medicine_code, source_phc_id, radius_km)`
  - `calculate_distance(phc_id_1, phc_id_2)`
  - `query_dealer_stock(medicine_code, region)`
  - `generate_transfer_order(source_phc, dest_phc, medicine, quantity)`
  - `generate_purchase_order(phc_id, medicine, quantity, dealer_id)`
  - `create_xai_report(decision_data)`
- **Output**: Actionable recommendations (transfer or purchase) with XAI report

#### 3.3.2 Agent Orchestration Workflow
**Component**: AWS Step Functions

**Workflow**: `AnomalyDetectionWorkflow`
```yaml
States:
  1. TriggerForecaster:
      Type: Task
      Resource: arn:aws:bedrock:agent:forecaster
      Next: EvaluateRisk
  
  2. EvaluateRisk:
      Type: Choice
      Choices:
        - Variable: $.risk_level
          StringEquals: HIGH
          Next: TriggerInventoryCheck
      Default: EndWorkflow
  
  3. TriggerInventoryCheck:
      Type: Task
      Resource: arn:aws:bedrock:agent:inventory-manager
      Next: EvaluateShortages
  
  4. EvaluateShortages:
      Type: Choice
      Choices:
        - Variable: $.shortages_detected
          BooleanEquals: true
          Next: TriggerLogisticsCoordinator
      Default: EndWorkflow
  
  5. TriggerLogisticsCoordinator:
      Type: Task
      Resource: arn:aws:bedrock:agent:logistics-coordinator
      Next: SendNotifications
  
  6. SendNotifications:
      Type: Task
      Resource: arn:aws:lambda:function:notification-sender
      End: true
```

**Trigger**: EventBridge rule (hourly check + manual trigger)

#### 3.3.3 Tool Implementation (Lambda Functions)

**Tool**: `check_local_inventory`
```python
# Lambda: tool-check-inventory
import boto3
import json

def lambda_handler(event, context):
    phc_id = event['phc_id']
    medicine_code = event['medicine_code']
    
    # Query Aurora
    rds_client = boto3.client('rds-data')
    response = rds_client.execute_statement(
        resourceArn='arn:aws:rds:...',
        secretArn='arn:aws:secretsmanager:...',
        database='aarogyaflow',
        sql=f"""
            SELECT quantity, expiry_date 
            FROM medicine_stock 
            WHERE phc_id = :phc_id AND medicine_code = :medicine_code
        """,
        parameters=[
            {'name': 'phc_id', 'value': {'stringValue': phc_id}},
            {'name': 'medicine_code', 'value': {'stringValue': medicine_code}}
        ]
    )
    
    return {
        'statusCode': 200,
        'body': json.dumps(response['records'])
    }
```

**Tool**: `find_nearest_surplus_phc`
```python
# Lambda: tool-find-surplus
import boto3
from math import radians, cos, sin, asin, sqrt

def haversine(lon1, lat1, lon2, lat2):
    # Calculate distance between two coordinates
    lon1, lat1, lon2, lat2 = map(radians, [lon1, lat1, lon2, lat2])
    dlon = lon2 - lon1
    dlat = lat2 - lat1
    a = sin(dlat/2)**2 + cos(lat1) * cos(lat2) * sin(dlon/2)**2
    c = 2 * asin(sqrt(a))
    km = 6371 * c
    return km

def lambda_handler(event, context):
    medicine_code = event['medicine_code']
    source_phc_id = event['source_phc_id']
    radius_km = event.get('radius_km', 20)
    
    # Get source PHC coordinates
    # Query all PHCs with surplus stock
    # Calculate distances
    # Return nearest PHCs within radius
    
    # Implementation details...
    pass
```

#### 3.3.4 Explainable AI (XAI) Report Generation
**Component**: AWS Lambda + Bedrock

**Function**: `generate-xai-report`
- **Input**: Decision data (risk scores, inventory levels, chosen action)
- **Process**:
  1. Use Claude 3.5 Sonnet to generate human-readable explanation
  2. Include data citations (AQI value, stock level, distance)
  3. Explain reasoning chain
  4. Translate to regional language using Amazon Translate
  5. Generate PDF using ReportLab
  6. Store in S3 and return URL
- **Output**: PDF report URL

**Report Template**:
```
AAROGYAFLOW DECISION REPORT
Generated: 2026-02-15 10:30 IST

ALERT: High Respiratory Risk Detected

DATA POINTS:
• AQI Level: 320 (Severe) - Source: CPCB API
• Temperature: 18.5°C - Source: OpenWeather
• Current Salbutamol Stock at PHC-Delhi-North: 150 units
• Average Daily Consumption: 20 units
• Predicted Demand Surge: +40% (28 units/day)

REASONING:
1. Severe AQI (>300) historically correlates with 35-45% increase in respiratory cases
2. Current stock sufficient for only 5 days at normal consumption
3. With predicted surge, stockout expected in 3 days
4. PHC-Delhi-East has surplus of 800 units expiring in 45 days
5. Distance between PHCs: 8 km (within transfer feasibility)

RECOMMENDATION:
Transfer 500 units of Salbutamol from PHC-Delhi-East to PHC-Delhi-North

CONFIDENCE: 92%
COST SAVINGS: ₹0 (internal transfer vs. emergency procurement)
```

### 3.4 Action & Notification Layer

#### 3.4.1 WhatsApp Integration
**Component**: Amazon Pinpoint + AWS Lambda

**Function**: `whatsapp-notification-sender`
- **Trigger**: Step Functions completion
- **Process**:
  1. Retrieve CMO contact from user database
  2. Translate message to preferred language (Amazon Translate)
  3. Format message with 1-click approval options
  4. Send via Pinpoint WhatsApp channel
  5. Store message ID for response tracking

**Message Format**:
```
🚨 AarogyaFlow Alert

PHC: Delhi North
Medicine: Salbutamol Inhaler
Action: Transfer 500 units from Delhi East PHC

Reason: High AQI (320) - Respiratory surge expected

📊 View Report: [link]

Reply:
1️⃣ Approve Transfer
2️⃣ Reject
3️⃣ More Details
```

**Function**: `whatsapp-response-handler`
- **Trigger**: API Gateway (webhook from WhatsApp)
- **Process**:
  1. Parse user response (1/2/3)
  2. If approved: Trigger transfer workflow
  3. If rejected: Log reason and alert system admin
  4. If more details: Send full XAI report
  5. Update DynamoDB with approval status

#### 3.4.2 Email Notifications
**Component**: Amazon SES + Lambda

**Function**: `email-notification-sender`
- **Recipients**: CMOs, State Health Administrators
- **Email Types**:
  - Immediate alerts (same as WhatsApp)
  - Daily summary reports
  - Weekly analytics digest
- **Attachments**: XAI PDF reports, inventory CSVs

#### 3.4.3 Risk Dashboard
**Component**: AWS Amplify (React Frontend)

**Features**:
1. **Inventory Heatmap**: Color-coded map showing stock levels across PHCs
2. **Active Alerts**: List of pending approvals with status
3. **Demand Forecast Charts**: 14-day predictions per medicine
4. **Cost Savings Tracker**: Cumulative savings from smart reallocation
5. **Accuracy Metrics**: Historical forecast accuracy

**Backend API**: API Gateway + Lambda (REST API)
**Authentication**: Amazon Cognito (role-based access)
**Hosting**: Amplify with CloudFront CDN

**API Endpoints**:
- `GET /api/phcs` - List all PHCs with current stock
- `GET /api/alerts` - Active alerts and recommendations
- `POST /api/approve/{alert_id}` - Approve recommendation
- `GET /api/forecasts/{phc_id}` - Demand forecasts
- `GET /api/analytics/savings` - Cost savings report

#### 3.4.4 Database Updates (Real-time)
**Component**: DynamoDB + DynamoDB Streams + Lambda

**Table**: `inventory_transactions`
```json
{
  "transaction_id": "uuid",
  "type": "TRANSFER | PURCHASE | CONSUMPTION",
  "source_phc_id": "PHC-123",
  "dest_phc_id": "PHC-456",
  "medicine_code": "MED-789",
  "quantity": 500,
  "status": "PENDING | APPROVED | COMPLETED",
  "approved_by": "user_id",
  "approved_at": "timestamp",
  "completed_at": "timestamp"
}
```

**Function**: `inventory-update-handler`
- **Trigger**: DynamoDB Stream (on transaction status change)
- **Process**:
  1. If status = APPROVED: Update Aurora inventory tables
  2. If status = COMPLETED: Log in consumption_history
  3. Trigger EventBridge event for downstream processing

## 4. Data Flow Diagrams

### 4.1 Anomaly Detection Flow
```
External APIs → Lambda (Ingest) → S3 (Raw Data)
                                    ↓
                          Lambda (Aggregate) → Aurora + Bedrock KB
                                    ↓
                          EventBridge (Hourly Trigger)
                                    ↓
                          Step Functions (Orchestration)
                                    ↓
                    ┌───────────────┼───────────────┐
                    ↓               ↓               ↓
              Agent A         Agent B         Agent C
            (Forecaster)   (Inventory Mgr) (Logistics)
                    ↓               ↓               ↓
                    └───────────────┼───────────────┘
                                    ↓
                          Lambda (Notification Sender)
                                    ↓
                    ┌───────────────┼───────────────┐
                    ↓               ↓               ↓
              WhatsApp          Email         Dashboard
```

### 4.2 Approval Workflow
```
WhatsApp Response → API Gateway → Lambda (Response Handler)
                                         ↓
                                  DynamoDB (Update Status)
                                         ↓
                                  DynamoDB Stream
                                         ↓
                            Lambda (Inventory Update)
                                         ↓
                            Aurora (Update Stock Levels)
                                         ↓
                            EventBridge (TransferCompleted)
                                         ↓
                            Lambda (Confirmation Notification)
                                         ↓
                                    WhatsApp
```

## 5. Security Architecture

### 5.1 Authentication & Authorization
- **User Authentication**: Amazon Cognito with MFA
- **API Security**: API Gateway with IAM authorization
- **Service-to-Service**: IAM roles with least privilege
- **WhatsApp Verification**: Webhook signature validation

### 5.2 Data Protection
- **Encryption at Rest**: 
  - S3: SSE-S3
  - Aurora: Encryption enabled
  - DynamoDB: AWS-managed keys
- **Encryption in Transit**: TLS 1.3 for all API calls
- **Secrets Management**: AWS Secrets Manager for API keys

### 5.3 Network Security
- **VPC Configuration**: Private subnets for Aurora, Lambda
- **Security Groups**: Restrictive inbound/outbound rules
- **API Gateway**: Rate limiting (1000 req/min per user)
- **WAF**: Protect against common web exploits

### 5.4 Audit & Compliance
- **CloudTrail**: Log all API calls
- **CloudWatch Logs**: Application logs with 90-day retention
- **Audit Table**: DynamoDB table for all AI decisions and approvals
- **Compliance**: HIPAA-eligible services where applicable

## 6. Deployment Architecture

### 6.1 Infrastructure as Code
**Tool**: AWS CDK (Python)

**Stacks**:
1. `DataStack`: S3, Aurora, DynamoDB
2. `ProcessingStack`: Lambda functions, EventBridge rules
3. `AIStack`: Bedrock agents, SageMaker endpoints
4. `NotificationStack`: Pinpoint, SES, SNS
5. `FrontendStack`: Amplify, CloudFront, Cognito

### 6.2 CI/CD Pipeline
**Tool**: AWS CodePipeline

**Stages**:
1. Source: GitHub repository
2. Build: CodeBuild (run tests, build Lambda packages)
3. Deploy to Dev: CDK deploy to dev environment
4. Integration Tests: Run automated tests
5. Manual Approval: Require approval for production
6. Deploy to Prod: CDK deploy to production

### 6.3 Environment Strategy
- **Dev**: Single region (ap-south-1), minimal resources
- **Staging**: Production-like, used for UAT
- **Production**: Multi-AZ deployment, auto-scaling enabled

### 6.4 Monitoring & Alerting
**Tools**: CloudWatch, X-Ray

**Metrics**:
- Lambda execution duration and errors
- API Gateway latency and 4xx/5xx errors
- Bedrock agent invocation success rate
- SageMaker endpoint latency
- DynamoDB read/write capacity utilization

**Alarms**:
- Lambda error rate > 5%
- API Gateway latency > 3 seconds
- Aurora CPU > 80%
- Bedrock throttling errors

**Dashboards**:
- Operational health dashboard
- Cost optimization dashboard
- AI agent performance dashboard

## 7. Cost Optimization

### 7.1 Estimated Monthly Costs (10,000 PHCs)

| Service | Usage | Cost (USD) |
|---------|-------|------------|
| Bedrock (Claude 3.5) | 100K invocations/month | $500 |
| SageMaker Canvas | 10K predictions/day | $300 |
| Lambda | 5M invocations/month | $100 |
| Aurora Serverless | 10 ACUs average | $730 |
| DynamoDB | 1M writes, 5M reads | $150 |
| S3 | 1TB storage, 10M requests | $50 |
| Pinpoint (WhatsApp) | 50K messages/month | $250 |
| API Gateway | 10M requests | $35 |
| CloudWatch | Logs + metrics | $100 |
| **Total** | | **~$2,215/month** |

### 7.2 Cost Optimization Strategies
- Use Lambda reserved concurrency for predictable workloads
- Enable S3 Intelligent-Tiering for raw data
- Use Aurora Serverless v2 auto-scaling
- Implement DynamoDB on-demand pricing for variable traffic
- Cache frequent API Gateway requests
- Batch Bedrock invocations where possible

## 8. Scalability Considerations

### 8.1 Horizontal Scaling
- Lambda: Auto-scales to 1000 concurrent executions
- Aurora: Read replicas for query offloading
- DynamoDB: On-demand mode for automatic scaling
- API Gateway: Handles millions of requests

### 8.2 Performance Optimization
- Use DynamoDB for real-time data (low latency)
- Use Aurora for complex queries (analytics)
- Implement caching with ElastiCache for frequent queries
- Use CloudFront for dashboard static assets

### 8.3 Future Scaling (100,000 PHCs)
- Migrate to Aurora Global Database for multi-region
- Implement data partitioning by state/district
- Use SageMaker batch transform for bulk predictions
- Consider Bedrock Provisioned Throughput for cost savings

## 9. Disaster Recovery

### 9.1 Backup Strategy
- **Aurora**: Automated daily backups, 30-day retention
- **DynamoDB**: Point-in-time recovery enabled
- **S3**: Versioning enabled, cross-region replication
- **Lambda**: Code stored in version control (GitHub)

### 9.2 Recovery Procedures
- **RTO (Recovery Time Objective)**: 4 hours
- **RPO (Recovery Point Objective)**: 1 hour
- **Failover**: Automated Aurora failover to standby
- **Data Restoration**: Restore from latest backup

## 10. Testing Strategy

### 10.1 Unit Testing
- Lambda functions: pytest with moto for AWS mocking
- Frontend: Jest + React Testing Library
- Target coverage: >80%

### 10.2 Integration Testing
- API Gateway endpoints: Postman collections
- Agent workflows: Bedrock agent testing framework
- Database operations: Test fixtures with sample data

### 10.3 Load Testing
- Tool: Apache JMeter
- Scenarios:
  - 1000 concurrent API requests
  - 10,000 WhatsApp messages in 1 hour
  - 100 simultaneous agent invocations

### 10.4 User Acceptance Testing (UAT)
- Pilot with 10 PHCs in one district
- Collect feedback from CMOs and PHC staff
- Iterate based on usability findings

## 11. Implementation Phases

### Phase 1: MVP (3 months)
- Basic data ingestion (weather, AQI, manual inventory)
- Single Bedrock agent for anomaly detection
- WhatsApp notifications (Hindi only)
- Simple dashboard

### Phase 2: Smart Reallocation (2 months)
- Multi-agent orchestration
- Nearest surplus PHC finder
- Transfer order generation
- XAI report generation

### Phase 3: Full Automation (2 months)
- Purchase order automation
- Multi-language support
- Advanced analytics dashboard
- Expiry management

### Phase 4: Scale & Optimize (Ongoing)
- Expand to more states
- Performance optimization
- Cost reduction initiatives
- Feature enhancements based on feedback

## 12. Success Metrics & KPIs

### 12.1 Technical KPIs
- System uptime: >99.9%
- API response time: <500ms (p95)
- Agent reasoning time: <30 seconds
- Forecast accuracy: >85%

### 12.2 Business KPIs
- Stockout reduction: >70%
- Medicine wastage reduction: >30%
- Average restock time: <3 days
- Cost savings: ₹50 lakhs per district per year

### 12.3 User Adoption KPIs
- WhatsApp response rate: >80%
- Dashboard active users: >70%
- Average approval time: <4 hours
- User satisfaction score: >4/5
