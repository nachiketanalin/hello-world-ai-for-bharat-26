# AarogyaFlow - Project TODO

## Database & Data Layer
- [x] Create PHC table in schema with location, population, coordinates
- [x] Create Medicine table with name, unit price, standard dosage
- [x] Create Inventory table linking PHC to Medicine with stock levels and expiry dates
- [x] Create PredictionSignal table for storing outbreak predictions
- [x] Create LogisticsPlan table for supply recommendations
- [x] Create AlertLog table for tracking sent messages
- [x] Seed mock data for 10 PHCs across Indian districts
- [x] Create database query helpers in server/db.ts

## Backend API Layer
- [x] Implement tRPC procedure: phc.list (get all PHCs)
- [x] Implement tRPC procedure: phc.details (get single PHC with inventory)
- [x] Implement tRPC procedure: inventory.analyze (stock shortage detection)
- [x] Implement tRPC procedure: predict.outbreak (disease prediction)
- [x] Implement tRPC procedure: logistics.generate (supply plan creation)
- [ ] Implement tRPC procedure: alerts.send (WhatsApp alert simulation)
- [x] Implement tRPC procedure: reasoning.report (explainable report generation)
- [x] Implement tRPC procedure: stock.transfer (approve/execute transfers)

## AI Agent Integration
- [x] Create Environmental Risk Predictor agent logic
- [x] Create Local News Analyzer agent logic
- [x] Create Seasonal Model agent logic
- [x] Create Prediction Aggregator with weighted scoring
- [x] Create Stock Analyzer agent logic
- [x] Create Logistics Planner agent logic
- [x] Create Explainability Agent for report generation
- [x] Implement Bedrock integration (with mock fallback)
- [x] Create agent orchestration service

## Frontend Dashboard
- [x] Create DashboardLayout with sidebar navigation (using existing template)
- [x] Create PHC Overview page with metrics cards
- [ ] Create Risk Map component with geographic visualization
- [ ] Create Demand Forecast panel with charts
- [x] Create Transfer Recommendations component
- [x] Create AI Reasoning Viewer for detailed reports
- [x] Create Alerts & Notifications panel
- [ ] Implement real-time data updates (polling)

## Frontend Components
- [ ] Create PHCCard component for displaying PHC status
- [ ] Create InventoryTable component for stock display
- [ ] Create RiskMap component (using Google Maps or canvas)
- [ ] Create PredictionChart component with disease trends
- [ ] Create LogisticsTable component for transfer plans
- [ ] Create ReasoningReport component for explainable AI
- [ ] Create AlertMessage component for WhatsApp-style messages
- [ ] Create MetricsCard component for KPIs

## Data Ingestion & Processing
- [ ] Create mock weather data generator
- [ ] Create mock AQI data generator
- [ ] Create mock news RSS feed parser
- [ ] Create data normalization pipeline
- [ ] Implement scheduled data ingestion (every 6 hours)
- [ ] Create signal generation from raw data

## Testing & Validation
- [ ] Write unit tests for prediction algorithms
- [ ] Write unit tests for inventory analysis logic
- [ ] Write unit tests for logistics planning
- [ ] Write integration tests for API endpoints
- [ ] Test WhatsApp alert message formatting
- [ ] Test multi-language support (English + Hindi)
- [ ] Test error handling and edge cases

## Deployment & Documentation
- [ ] Create Lambda deployment structure
- [ ] Create environment configuration file
- [x] Write API documentation (in README_AAROGYAFLOW.md)
- [x] Create demo workflow guide (in DEMO_GUIDE.md)
- [x] Create setup instructions (in README_AAROGYAFLOW.md)
- [x] Document mock data structure (in README_AAROGYAFLOW.md)
- [x] Create user guide for dashboard (in README_AAROGYAFLOW.md)

## Polish & Refinement
- [ ] Add loading states and spinners
- [ ] Add error boundaries and error messages
- [ ] Implement responsive design for mobile
- [ ] Add keyboard navigation support
- [ ] Optimize performance (lazy loading, caching)
- [ ] Add accessibility features (ARIA labels, contrast)
- [ ] Create sample reports and visualizations
