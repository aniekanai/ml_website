# 🐍 Backend - ML Learning Website

> Flask/FastAPI backend with machine learning capabilities

## 🚀 Quick Start

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set environment variables
cp .env.example .env

# Run development server
python app.py
```

## 📁 Project Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py              # Application entry point
│   ├── config.py            # Configuration settings
│   ├── models/              # Database models
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── tutorial.py
│   ├── routes/              # API routes
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── tutorials.py
│   │   └── ml_models.py
│   ├── services/            # Business logic
│   │   ├── __init__.py
│   │   ├── auth_service.py
│   │   ├── ml_service.py
│   │   └── tutorial_service.py
│   ├── utils/               # Utility functions
│   │   ├── __init__.py
│   │   ├── validators.py
│   │   └── helpers.py
│   └── tests/               # Test files
├── migrations/              # Database migrations
├── docs/                    # API documentation
├── requirements.txt
└── .env.example
```

## 🛠️ Tech Stack

- **Framework**: Flask (with FastAPI option)
- **Language**: Python 3.9+
- **Database**: PostgreSQL + SQLAlchemy
- **Authentication**: JWT tokens
- **ML Libraries**: scikit-learn, pandas, numpy
- **API Documentation**: Flask-RESTX
- **Testing**: pytest
- **Caching**: Redis

## 🎯 Key Features

- **User Authentication**: JWT-based auth system
- **ML Model Integration**: scikit-learn models and algorithms
- **Interactive Tutorials**: API endpoints for tutorial content
- **Progress Tracking**: User learning progress and analytics
- **Real-time Predictions**: Live ML model predictions
- **Data Visualization**: Chart and plot generation

## 📋 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh` - Refresh JWT token
- `POST /api/auth/logout` - User logout

### Tutorials
- `GET /api/tutorials` - Get all tutorials
- `GET /api/tutorials/{id}` - Get specific tutorial
- `POST /api/tutorials/{id}/progress` - Update progress
- `GET /api/tutorials/{id}/exercises` - Get tutorial exercises

### ML Models
- `POST /api/ml/predict` - Make predictions
- `POST /api/ml/train` - Train models
- `GET /api/ml/models` - List available models
- `GET /api/ml/models/{id}/info` - Model information

## 🗄️ Database Schema

### Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Tutorials Table
```sql
CREATE TABLE tutorials (
    id UUID PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    content JSONB NOT NULL,
    difficulty_level INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### User Progress Table
```sql
CREATE TABLE user_progress (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    tutorial_id UUID REFERENCES tutorials(id),
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    completed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🔧 Configuration

### Environment Variables
Create a `.env` file:
```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/ml_website
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET_KEY=your-secret-key
JWT_ACCESS_TOKEN_EXPIRES=3600

# ML Models
MODEL_CACHE_DIR=./models
MAX_UPLOAD_SIZE=16777216

# Development
FLASK_ENV=development
DEBUG=True
```

## 🧪 Testing

```bash
# Run all tests
pytest

# Run tests with coverage
pytest --cov=app

# Run specific test file
pytest tests/test_auth.py

# Run tests with verbose output
pytest -v
```

## 🚀 Deployment

### Production Setup
1. Set `FLASK_ENV=production`
2. Configure production database
3. Set up Redis caching
4. Configure reverse proxy (nginx)
5. Use gunicorn as WSGI server

### Docker Deployment
```bash
# Build Docker image
docker build -t ml-website-backend .

# Run container
docker run -p 5000:5000 ml-website-backend
```

## 📚 API Documentation

API documentation is automatically generated and available at:
- Development: `http://localhost:5000/api/docs`
- Production: `https://your-domain.com/api/docs`

## 🔒 Security Considerations

- **Input Validation**: All inputs are validated and sanitized
- **Authentication**: JWT tokens with proper expiration
- **CORS**: Configured for frontend domain
- **Rate Limiting**: Implemented on API endpoints
- **SQL Injection**: Protected with SQLAlchemy ORM

## 📊 Monitoring & Logging

- **Logging**: Structured logging with Python logging module
- **Error Tracking**: Integration with Sentry (optional)
- **Metrics**: Custom metrics for API performance
- **Health Checks**: Endpoint for monitoring service health

---

*Backend development guidelines and API documentation.*
