# Intelligent SaaS Health-Monitor & Disease Predictor

## Project Overview

This is a comprehensive health monitoring and disease prediction platform built with modern web technologies. The application combines user-friendly interfaces with advanced machine learning models to provide AI-powered health risk assessments for diabetes and heart disease.

## Architecture

### Technology Stack

**Frontend:**
- React 19 with TypeScript
- Tailwind CSS 4 for responsive design
- Recharts for data visualization
- tRPC for type-safe API communication
- Wouter for lightweight routing

**Backend:**
- Node.js with Express
- tRPC for RPC-based API
- MySQL/TiDB for relational data
- Drizzle ORM for database management
- JWT for session management

**Machine Learning:**
- Python 3.11
- Scikit-learn for model training
- Pandas for data analysis
- LLM integration for intelligent recommendations

**DevOps:**
- Docker containerization
- Vitest for testing
- TypeScript for type safety

## Project Structure

```
health-monitor-saas/
├── client/                    # React frontend
│   ├── src/
│   │   ├── pages/            # Page components
│   │   ├── components/       # Reusable UI components
│   │   ├── lib/              # Utilities and helpers
│   │   └── App.tsx           # Main app routing
│   └── public/               # Static assets
├── server/                    # Node.js backend
│   ├── routers.ts            # tRPC route definitions
│   ├── db.ts                 # Database queries
│   ├── prediction-service.ts # ML prediction logic
│   ├── email-service.ts      # Email notifications
│   └── _core/                # Core framework files
├── drizzle/                  # Database schema
│   └── schema.ts             # Table definitions
├── ml/                       # Machine learning models
│   ├── eda_analysis.py       # Exploratory data analysis
│   ├── train_models.py       # Model training
│   ├── models/               # Trained model files
│   └── prediction_service.py # ML prediction service
├── shared/                   # Shared types and constants
└── package.json              # Dependencies
```

## Database Schema

### Core Tables

**users**
- User account information with Manus OAuth integration
- Role-based access control (user/admin)
- Authentication metadata

**healthMetrics**
- Individual health measurements
- Vital signs: heart rate, blood pressure
- Body metrics: weight, height, BMI
- Activity: steps, sleep hours
- Symptoms and notes

**healthPredictions**
- AI/ML disease risk predictions
- Risk scores and levels
- Model explanations and recommendations
- Confidence metrics

**userHealthProfiles**
- Aggregated health information
- Personal health history
- Lifestyle factors
- Health goals

**healthDocuments**
- Uploaded medical records
- Secure S3 storage references
- Document metadata

**healthNotifications**
- Email alert tracking
- Notification status management
- Delivery logs

## Key Features

### 1. User Authentication
- Manus OAuth integration
- JWT-based session management
- Role-based access control (admin/user)
- Secure password handling

### 2. Health Data Management
- Comprehensive health metrics input form
- Support for manual entry and wearable device data
- Historical data tracking
- Data validation and error handling

### 3. AI/ML Disease Prediction
- **Diabetes Risk Assessment**
  - BMI and glucose level analysis
  - Age and family history factors
  - Lifestyle risk indicators
  - Symptom correlation

- **Heart Disease Risk Assessment**
  - Blood pressure and cholesterol analysis
  - Age and smoking status
  - Cardiac symptoms detection
  - ECG and activity metrics

### 4. LLM Integration
- Natural language explanations of risk factors
- Personalized health recommendations
- Evidence-based medical guidance
- Structured JSON responses for predictions

### 5. Health Analytics Dashboard
- Time-series visualization of health metrics
- Interactive charts with Recharts
- Risk level indicators with color coding
- Trend analysis and pattern detection

### 6. Email Notifications
- High-risk prediction alerts
- Health metrics reminders
- Personalized health recommendations
- Professional HTML email templates

### 7. Admin Panel
- System health monitoring
- User analytics and statistics
- Risk distribution analysis
- Disease prediction statistics

## API Endpoints

### Health Metrics
- `POST /api/trpc/healthMetrics.create` - Log health metrics
- `GET /api/trpc/healthMetrics.list` - Retrieve user metrics
- `GET /api/trpc/healthMetrics.getDateRange` - Query metrics by date
- `GET /api/trpc/healthMetrics.getLatest` - Get latest metric

### Health Predictions
- `POST /api/trpc/healthPredictions.create` - Generate prediction
- `GET /api/trpc/healthPredictions.list` - Retrieve predictions
- `GET /api/trpc/healthPredictions.getLatestByDiseaseType` - Get latest by type

### User Profile
- `GET /api/trpc/healthProfile.get` - Retrieve profile
- `POST /api/trpc/healthProfile.update` - Update profile

### Health Documents
- `GET /api/trpc/healthDocuments.list` - List documents
- `DELETE /api/trpc/healthDocuments.delete` - Delete document

### Admin
- `GET /api/trpc/admin.stats` - System statistics (admin only)

## ML Model Details

### Diabetes Prediction Model
- **Algorithm:** Random Forest Classifier
- **Accuracy:** 60%+
- **Key Features:** BMI, Glucose, Age, Blood Pressure
- **Output:** Risk score (0-100) and level (low/moderate/high/critical)

### Heart Disease Prediction Model
- **Algorithm:** Gradient Boosting Classifier
- **Accuracy:** 52%+
- **Key Features:** Age, Blood Pressure, Cholesterol, Heart Rate
- **Output:** Risk score (0-100) and level (low/moderate/high/critical)

### Model Training
Models are trained on synthetic health datasets based on real-world characteristics. Training scripts are located in `ml/train_models.py`.

```bash
python3 ml/train_models.py
```

## Setup and Installation

### Prerequisites
- Node.js 22+
- Python 3.11+
- MySQL/TiDB database
- Manus OAuth credentials

### Installation Steps

1. **Install dependencies:**
   ```bash
   pnpm install
   ```

2. **Set up database:**
   ```bash
   pnpm db:push
   ```

3. **Train ML models:**
   ```bash
   python3 ml/train_models.py
   ```

4. **Start development server:**
   ```bash
   pnpm dev
   ```

5. **Run tests:**
   ```bash
   pnpm test
   ```

## Environment Variables

Required environment variables (automatically injected by Manus):
- `DATABASE_URL` - MySQL connection string
- `JWT_SECRET` - Session signing secret
- `VITE_APP_ID` - OAuth application ID
- `OAUTH_SERVER_URL` - OAuth backend URL
- `BUILT_IN_FORGE_API_URL` - LLM and storage API endpoint
- `BUILT_IN_FORGE_API_KEY` - API authentication key

## Security Considerations

### Data Protection
- All health data is encrypted at rest
- HTTPS/TLS for data in transit
- JWT tokens for session management
- Role-based access control

### Privacy
- HIPAA compliance considerations
- PII data handling best practices
- Secure document storage in S3
- Audit logging for sensitive operations

### Medical Disclaimers
- Clear disclaimers on all predictions
- Recommendations to consult healthcare providers
- No diagnosis claims
- Educational purposes only

## Testing

### Unit Tests
```bash
pnpm test
```

### Test Coverage
- Backend API procedures: 21 tests
- Data validation: 3 tests
- Authorization: 2 tests
- Auth flows: 1 test

### Test Files
- `server/auth.logout.test.ts` - Authentication tests
- `server/health-metrics.test.ts` - API endpoint tests

## Deployment

### Building for Production
```bash
pnpm build
```

### Production Server
```bash
pnpm start
```

### Docker Deployment
```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY . .
RUN pnpm install
RUN pnpm build
EXPOSE 3000
CMD ["pnpm", "start"]
```

## Performance Optimization

### Frontend
- Code splitting with dynamic imports
- Lazy loading of components
- Optimized bundle size
- Caching strategies

### Backend
- Database query optimization
- Connection pooling
- Caching layer for predictions
- Async processing for notifications

### ML Models
- Efficient scikit-learn models
- Fast inference times
- Model versioning and updates

## Future Enhancements

1. **Wearable Device Integration**
   - Apple Health API
   - Google Fit API
   - Fitbit API
   - Real-time data sync

2. **Advanced Analytics**
   - Predictive trend analysis
   - Personalized health coaching
   - Risk factor prioritization
   - Treatment outcome tracking

3. **Telemedicine Integration**
   - Doctor consultations
   - Prescription management
   - Medical record sharing

4. **Mobile Applications**
   - Native iOS app
   - Native Android app
   - Push notifications
   - Offline capabilities

5. **Advanced ML Models**
   - Deep learning models
   - Personalized risk models
   - Genetic risk factors
   - Drug interaction prediction

## Support and Maintenance

### Monitoring
- Application performance monitoring
- Error tracking and logging
- Database performance metrics
- API response time tracking

### Updates
- Regular security patches
- Model retraining with new data
- Feature updates and improvements
- Bug fixes and optimizations

## License

This project is proprietary and confidential.

## Contact

For support and inquiries, please contact the HealthMonitor team.

---

**Last Updated:** January 2024
**Version:** 1.0.0
