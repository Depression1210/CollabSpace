# CollabSpace Setup Guide

## Prerequisites
- Node.js 16+ (for frontend and realtime-server)
- Python 3.9+ (for backend)
- Docker & Docker Compose (for database services)
- Git

## Installation Steps

### 1. Clone Repository
```bash
git clone <repository-url>
cd CollabSpace
```

### 2. Environment Setup
Copy the example environment files and configure them:

```bash
# Root level
cp .env.example .env

# Backend
cp backend/.env.example backend/.env

# Frontend
cp frontend/.env.example frontend/.env

# Realtime Server
cp realtime-server/.env.example realtime-server/.env
```

Edit each `.env` file with your actual configuration.

### 3. Start Infrastructure (Databases)
```bash
docker-compose up -d
```

This starts:
- MySQL (port 3306)
- MongoDB (port 27017)

### 4. Backend Setup
```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate venv
# Windows:
.\venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start backend
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Backend runs at: `http://localhost:8000`

### 5. Realtime Server Setup
```bash
cd realtime-server

# Install dependencies
npm install

# Start server
npm run dev
```

Realtime server runs at: `ws://localhost:4000`

### 6. Frontend Setup
```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

Frontend runs at: `http://localhost:5173`

## Accessing the Application
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8000
- **API Docs**: http://localhost:8000/docs
- **Realtime WS**: ws://localhost:4000

## One-Command Setup
Use the start script:
```bash
# Windows
.\start_all.bat

# Linux/Mac
./start_all.sh
```

## Database Configuration
- **MySQL**: Root password is `mysecretpassword` (change in production!)
- **MongoDB**: Root password is `mysecretpassword` (change in production!)

## Docker Deployment
```bash
docker-compose up -d
```

All services will run in containers with proper networking.

## Troubleshooting

### Port Already in Use
If ports are already in use, edit the docker-compose.yml or .env files to use different ports.

### Database Connection Errors
Ensure Docker containers are running:
```bash
docker-compose ps
```

### Frontend can't reach Backend
Check VITE_API_URL in frontend/.env matches your backend URL.

## Production Deployment
1. Update all `.env` files with production values
2. Set `DEBUG=false`
3. Change all default passwords
4. Use proper SECRET_KEY
5. Update ALLOWED_ORIGINS with production domains
6. Deploy using docker-compose or Kubernetes
