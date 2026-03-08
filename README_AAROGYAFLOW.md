# AarogyaFlow: Proactive Medical Supply Chain Agent

## Overview

AarogyaFlow is an AI-powered healthcare logistics platform designed for India's Primary Health Centers (PHCs). It combines disease outbreak prediction, medicine demand forecasting, and intelligent inventory optimization to transform reactive supply chain management into proactive, data-driven decision-making.

The system uses seven specialized AI agents that work together to provide comprehensive supply chain intelligence, enabling PHC administrators and health officials to make informed decisions about medicine procurement and distribution.

## Key Features

### 1. Disease Outbreak Prediction
- **Environmental Risk Predictor**: Analyzes weather and air quality data to identify disease risk signals
- **Local News Analyzer**: Detects outbreak indicators from news RSS feeds
- **Seasonal Model**: Identifies disease patterns based on historical seasonal trends
- **Prediction Aggregator**: Combines signals using weighted scoring (Environmental 30%, News 40%, Seasonal 30%)

### 2. Medicine Demand Forecasting
- Predicts medicine requirements based on predicted disease outbreaks
- Adjusts forecasts based on historical consumption rates
- Prioritizes critical medicines for high-risk diseases

### 3. Inventory Analysis
- Identifies stock shortages (stock < 7-day consumption)
- Detects expiring medicines (< 30 days to expiry)
- Flags surplus stock for potential redistribution
- Calculates optimal stock levels

### 4. Logistics Planning
- Generates purchase orders for critical shortages
- Recommends store-to-store transfers to prevent waste
- Optimizes distribution based on geographic proximity
- Prioritizes actions by urgency level

### 5. Explainable AI Reasoning
- Generates human-readable reports explaining predictions
- Details signals contributing to each recommendation
- Provides actionable insights for medical officers
- Supports multi-language alerts (English, Hindi)

## System Architecture

```
Frontend (React + TailwindCSS)
    ↓
API Gateway (Express + tRPC)
    ↓
AI Agent Orchestration Service
    ├── Environmental Risk Predictor
    ├── Local News Analyzer
    ├── Seasonal Model
    ├── Prediction Aggregator
    ├── Stock Analyzer
    ├── Logistics Planner
    └── Explainability Agent
    ↓
Database (MySQL)
    ├── PHCs
    ├── Medicines
    ├── Inventory
    ├── Predictions
    ├── Logistics Plans
    └── Reasoning Reports
```

## Mock Data

The system includes 10 simulated PHCs across different Indian districts:

| PHC Name | District | State | Population |
|----------|----------|-------|-----------|
| PHC Rajendra Nagar | Patna | Bihar | 15,000 |
| PHC Karol Bagh | Delhi | Delhi | 25,000 |
| PHC Bandra | Mumbai | Maharashtra | 30,000 |
| PHC Koramangala | Bangalore | Karnataka | 20,000 |
| PHC Salt Lake | Kolkata | West Bengal | 18,000 |
| PHC Jubilee Hills | Hyderabad | Telangana | 22,000 |
| PHC Whitefield | Bangalore | Karnataka | 16,000 |
| PHC Indiranagar | Bangalore | Karnataka | 19,000 |
| PHC Sector 5 | Chandigarh | Chandigarh | 14,000 |
| PHC Kochi | Ernakulam | Kerala | 21,000 |

### Core Medicines

The system tracks these essential medicines:
- **Paracetamol** (500mg tablets) - Fever and pain management
- **ORS** (Oral Rehydration Solution) - Dehydration treatment
- **Amoxicillin** (500mg tablets) - Antibiotic for infections
- **Salbutamol Inhaler** (100mcg) - Respiratory management
- **Dengue Test Kit** - Diagnostic for dengue detection

## API Endpoints

### PHC Management
- `GET /api/trpc/phc.list` - List all PHCs with current status
- `GET /api/trpc/phc.details` - Get detailed PHC information including inventory

### Inventory Analysis
- `POST /api/trpc/inventory.analyze` - Analyze PHC inventory for shortages and expiring medicines

### Disease Prediction
- `POST /api/trpc/predict.outbreak` - Generate disease outbreak predictions

### Logistics Planning
- `POST /api/trpc/logistics.generate` - Create supply logistics plan
- `GET /api/trpc/logistics.list` - Retrieve pending logistics plans
- `POST /api/trpc/logistics.approve` - Approve a logistics plan

### Reasoning Reports
- `POST /api/trpc/reasoning.generate` - Generate explainable AI reasoning report
- `GET /api/trpc/reasoning.list` - Retrieve previous reasoning reports

### Full Analysis
- `POST /api/trpc/analysis.full` - Run complete analysis for a PHC

## Getting Started

### Prerequisites
- Node.js 18+
- MySQL database
- npm or pnpm package manager

### Installation

1. **Install dependencies**
   ```bash
   pnpm install
   ```

2. **Setup environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your database URL and API keys
   ```

3. **Push database schema**
   ```bash
   pnpm db:push
   ```

4. **Seed mock data**
   ```bash
   node scripts/seed-data.mjs
   ```

5. **Start development server**
   ```bash
   pnpm dev
   ```

The application will be available at `http://localhost:3000`

## Usage Workflow

### Step 1: View PHC Overview
1. Navigate to the AarogyaFlow dashboard
2. View the list of 10 monitored PHCs
3. See key metrics: Total PHCs, High Risk, Shortages, Recommendations

### Step 2: Select a PHC
1. Click on a PHC from the selection panel
2. View PHC details: name, district, population served
3. Review current inventory levels for all medicines

### Step 3: Generate Analysis
1. Click "Generate Analysis" button
2. System runs all AI agents:
   - Environmental risk prediction
   - News-based outbreak detection
   - Seasonal pattern analysis
   - Inventory shortage detection
   - Expiry analysis
   - Logistics planning

### Step 4: Review Recommendations
1. View disease risk predictions with confidence scores
2. See inventory shortages and expiring medicines
3. Review AI-generated supply recommendations:
   - Purchase orders for critical shortages
   - Transfer recommendations for expiring medicines
   - Quantity and priority for each action

### Step 5: Read Reasoning Report
1. Access the AI Reasoning Report section
2. Understand the logic behind each prediction
3. See detailed justification for recommendations
4. Review signals from all three prediction models

### Step 6: Approve & Execute
1. Review logistics plans
2. Approve recommendations (status: pending → approved)
3. Execute transfers and purchase orders
4. Track completion status

## Dashboard Features

### Key Metrics Cards
- **Total PHCs**: Number of monitored health centers
- **High Risk**: Count of PHCs with disease outbreak predictions
- **Stock Shortages**: Number of medicines below minimum threshold
- **Pending Recommendations**: Total supply chain actions awaiting approval

### PHC Selection Panel
- Searchable list of all PHCs
- Display district, state, and population served
- Visual indicator of selected PHC
- Generate Analysis button

### PHC Overview Card
- PHC name, district, and state
- Population served
- Contact person and phone number

### Inventory Status Card
- Current stock levels for all medicines
- Daily consumption rates
- Low stock warnings (⚠️)
- Healthy stock indicators (✓)

### Risk Alerts
- High-priority outbreak warnings
- Recommended actions for each alert
- Color-coded severity levels

### Supply Recommendations
- Purchase orders with quantities and priorities
- Transfer recommendations between PHCs
- Estimated costs for each action
- Reasoning for each recommendation

### AI Reasoning Report
- Disease risk analysis with confidence scores
- Inventory assessment and gap analysis
- Detailed recommendations with justification
- Multi-signal reasoning explanation

## AI Agent Details

### Environmental Risk Predictor
Analyzes weather and air quality data:
- **Inputs**: Temperature, humidity, rainfall, AQI
- **Output**: Risk scores for weather-sensitive diseases
- **Diseases**: Dengue, Malaria, Respiratory infections

### Local News Analyzer
Detects outbreak indicators from news:
- **Inputs**: RSS feeds, news keywords (outbreak, cases, epidemic, cluster)
- **Output**: News-based risk signals
- **Confidence**: Based on news source reliability

### Seasonal Model
Identifies seasonal disease patterns:
- **Monsoon (Jun-Sep)**: Dengue, Malaria, Cholera
- **Winter (Dec-Feb)**: Flu, Pneumonia
- **Summer (Mar-May)**: Typhoid, Gastroenteritis

### Prediction Aggregator
Combines signals using weighted scoring:
- Environmental signals: 30% weight
- News indicators: 40% weight
- Seasonal patterns: 30% weight
- Output: Final disease risk score (0-100)

### Stock Analyzer
Analyzes inventory for optimization:
- Identifies shortages (stock < 7-day consumption)
- Flags expiring medicines (< 30 days)
- Detects surplus stock (> 80% capacity)
- Calculates transfer candidates

### Logistics Planner
Generates supply recommendations:
- Purchase orders for critical shortages
- Transfer recommendations for expiring medicines
- Demand-based supply increases for high-risk diseases
- Optimized routing and prioritization

### Explainability Agent
Creates human-readable reports:
- Summarizes disease predictions
- Details inventory analysis
- Explains recommendation reasoning
- Provides actionable next steps

## Database Schema

### PHCs Table
```sql
CREATE TABLE phcs (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  district VARCHAR(128) NOT NULL,
  state VARCHAR(128) NOT NULL,
  latitude FLOAT NOT NULL,
  longitude FLOAT NOT NULL,
  populationServed INT NOT NULL,
  contactPerson VARCHAR(255),
  phoneNumber VARCHAR(20),
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### Medicines Table
```sql
CREATE TABLE medicines (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL UNIQUE,
  category VARCHAR(128) NOT NULL,
  unitPrice DECIMAL(10, 2) NOT NULL,
  standardDosage VARCHAR(255),
  unit VARCHAR(50) NOT NULL,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Inventory Table
```sql
CREATE TABLE inventory (
  id INT PRIMARY KEY AUTO_INCREMENT,
  phcId INT NOT NULL,
  medicineId INT NOT NULL,
  currentStock INT NOT NULL,
  minThreshold INT NOT NULL,
  maxCapacity INT NOT NULL,
  expiryDate TIMESTAMP,
  dailyConsumptionRate FLOAT NOT NULL,
  lastRestockDate TIMESTAMP,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### Predictions Table
```sql
CREATE TABLE predictions (
  id INT PRIMARY KEY AUTO_INCREMENT,
  phcId INT NOT NULL,
  disease VARCHAR(128) NOT NULL,
  riskScore FLOAT NOT NULL,
  confidence FLOAT NOT NULL,
  environmentalWeight FLOAT DEFAULT 0.3,
  newsWeight FLOAT DEFAULT 0.4,
  seasonalWeight FLOAT DEFAULT 0.3,
  predictedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Logistics Plans Table
```sql
CREATE TABLE logisticsPlans (
  id INT PRIMARY KEY AUTO_INCREMENT,
  actionType ENUM('purchase', 'transfer') NOT NULL,
  medicineId INT NOT NULL,
  quantity INT NOT NULL,
  sourcePHCId INT,
  destinationPHCId INT NOT NULL,
  priority ENUM('high', 'medium', 'low') NOT NULL,
  status ENUM('pending', 'approved', 'completed', 'rejected') DEFAULT 'pending',
  reasoning TEXT,
  estimatedCost DECIMAL(12, 2),
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

## Testing

### Unit Tests
Run tests for AI agent logic:
```bash
pnpm test
```

### Manual Testing Workflow

1. **Test PHC Listing**
   ```bash
   curl http://localhost:3000/api/trpc/phc.list
   ```

2. **Test PHC Details**
   ```bash
   curl http://localhost:3000/api/trpc/phc.details?input={"phcId":1}
   ```

3. **Test Prediction**
   ```bash
   curl -X POST http://localhost:3000/api/trpc/predict.outbreak \
     -H "Content-Type: application/json" \
     -d '{"phcId":1}'
   ```

4. **Test Inventory Analysis**
   ```bash
   curl -X POST http://localhost:3000/api/trpc/inventory.analyze \
     -H "Content-Type: application/json" \
     -d '{"phcId":1}'
   ```

## Deployment

### Build for Production
```bash
pnpm build
```

### Environment Variables
Required for production:
- `DATABASE_URL`: MySQL connection string
- `JWT_SECRET`: Session signing secret
- `VITE_APP_ID`: OAuth application ID
- `OAUTH_SERVER_URL`: OAuth provider URL
- `BUILT_IN_FORGE_API_KEY`: API key for external services

### AWS Lambda Deployment
The application is optimized for AWS Lambda:
1. Build: `pnpm build`
2. Deploy: Upload `dist/` to Lambda function
3. Set environment variables in Lambda configuration
4. Configure API Gateway to route `/api/*` to Lambda

## Performance Optimization

- **Database Indexing**: Indexed queries on phcId, medicineId, status
- **Caching**: Redis for frequently accessed PHC lists
- **Lazy Loading**: Inventory loaded on demand
- **Async Processing**: Background jobs for report generation
- **CDN**: Static assets served from edge locations

## Security Considerations

- **Authentication**: Manus OAuth integration
- **Authorization**: Role-based access control (Medical Officer, Admin)
- **Data Privacy**: Encrypted storage of sensitive health data
- **Audit Trail**: All supply chain decisions logged
- **API Security**: tRPC type safety prevents injection attacks

## Multi-Language Support

The system supports alerts and reports in multiple languages:
- **English**: Default language
- **Hindi**: Regional language support
- **Extensible**: Easy to add more languages

Example Hindi alert:
```
"उच्च डेंगू जोखिम चेतावनी: PHC Rajendra Nagar में डेंगू का जोखिम स्कोर 78/100 है।"
```

## Troubleshooting

### Database Connection Issues
- Verify DATABASE_URL is correct
- Check MySQL server is running
- Ensure database user has proper permissions

### Missing Predictions
- Run seed script: `node scripts/seed-data.mjs`
- Check database has PHC and medicine records
- Verify tRPC endpoints are accessible

### Slow Analysis
- Check database query performance
- Verify indexes are created
- Consider caching frequently accessed data

### Frontend Not Loading
- Clear browser cache
- Check Vite dev server is running
- Verify port 3000 is available

## Future Enhancements

1. **Real-time Data Integration**
   - Live weather API integration
   - Real-time news feed parsing
   - IoT sensor data from PHCs

2. **Advanced ML Models**
   - Time-series forecasting for demand prediction
   - Anomaly detection for outbreak signals
   - Reinforcement learning for optimization

3. **Mobile App**
   - Native iOS/Android apps
   - Offline support for PHCs with limited connectivity
   - WhatsApp integration for alerts

4. **Blockchain Integration**
   - Immutable audit trail for supply chain
   - Smart contracts for automated transfers
   - Transparency for stakeholders

5. **Expanded Coverage**
   - Support for other health facilities (CHCs, District Hospitals)
   - Integration with national health systems
   - Cross-border supply chain optimization

## Support & Feedback

For issues, feature requests, or feedback:
- Create an issue in the project repository
- Contact the development team
- Submit feedback through the dashboard

## License

AarogyaFlow is released under the MIT License. See LICENSE file for details.

## Acknowledgments

This system was developed as a hackathon prototype to demonstrate AI-driven healthcare logistics optimization for India's public health system. Special thanks to all contributors and medical professionals who provided insights into PHC operations.

---

**Version**: 1.0.0  
**Last Updated**: March 2026  
**Status**: Hackathon Prototype - Ready for Demonstration
