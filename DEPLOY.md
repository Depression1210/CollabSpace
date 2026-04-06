# CollabSpace Deployment Guide

## 📋 Prerequisites

- Docker & Docker Compose installed
- Git for version control
- Basic understanding of Docker containers

## 🔧 Step 1: Fix Critical Issues BEFORE Deployment

### Issue 1: Fix Port Mismatch (Realtime Server)

Edit docker-compose.yml:

```yaml
# Change from:
realtime:
  ports:
    - "3000:3000"
  environment:
    PORT: 3000

# Change to:
realtime:
  ports:
    - "4000:4000"
  environment:
    PORT: 4000
    ALLOWED_ORIGINS: "http://localhost,http://localhost:80,http://localhost:3000"
    BACKEND_URL: "http://backend:8000"
```

### Issue 2: Fix Frontend Environment Variables

Edit docker-compose.yml frontend section:

```yaml
# Change from:
frontend:
  build:
    context: ./frontend
    args:
      VITE_API_URL: ""
      VITE_SOCKET_URL: ""

# Change to:
frontend:
  build:
    context: ./frontend
    args:
      VITE_API_URL: "http://localhost:8000"
      VITE_SOCKET_URL: "ws://localhost:4000"
```

### Issue 3: Add Backend Environment Variables

Edit docker-compose.yml backend section:

```yaml
# Add to environment section:
backend:
  environment:
    MYSQL_URI: "mysql+aiomysql://root:mysecretpassword@mysql:3306/collabspace_users"
    MONGO_URI: "mongodb://root:mysecretpassword@mongodb:27017"
    SECRET_KEY: "your-secret-key-change-in-production"
    ALLOWED_ORIGINS: "http://localhost,http://localhost:80,http://localhost:3000"
    DATABASE_NAME: "collabspace_boards"
```

### Issue 4: Add Database Health Checks

Edit docker-compose.yml to add healthchecks:

```yaml
mysql:
  image: mysql:8.0
  container_name: collab_mysql
  restart: always
  environment:
    MYSQL_ROOT_PASSWORD: mysecretpassword
    MYSQL_DATABASE: collabspace_users
  volumes:
    - mysql_data:/var/lib/mysql
  healthcheck:
    test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
    timeout: 20s
    retries: 10
    interval: 10s

mongodb:
  image: mongo:latest
  container_name: collab_mongo
  restart: always
  environment:
    MONGO_INITDB_ROOT_USERNAME: root
    MONGO_INITDB_ROOT_PASSWORD: mysecretpassword
    MONGO_INITDB_DATABASE: collabspace_boards
  volumes:
    - mongo_data:/data/db
  healthcheck:
    test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017
    timeout: 20s
    retries: 10
    interval: 10s
```

### Issue 5: Fix Frontend npm Vulnerabilities

```bash
cd frontend
npm audit fix
cd ..
```

---

## 🚀 Step 2: Local Deployment (Development)

### Option A: Docker Compose (Recommended)

```bash
# Navigate to project root
cd CollabSpace

# Build all images
docker-compose build

# Start all services
docker-compose up -d

# Wait for containers to be healthy (check logs)
docker-compose logs -f

# Access the application
# - Frontend: http://localhost
# - Backend: http://localhost:8000
# - Backend Docs: http://localhost:8000/docs
# - Realtime: ws://localhost:4000
```

### Option B: Manual Local Setup

**Terminal 1 - MySQL & MongoDB:**
```bash
docker-compose -f backend/docker-compose.yml up
```

**Terminal 2 - Backend:**
```bash
cd backend
source venv/bin/activate  # or .\venv\Scripts\activate on Windows
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**Terminal 3 - Realtime Server:**
```bash
cd realtime-server
npm run dev
```

**Terminal 4 - Frontend:**
```bash
cd frontend
npm run dev
```

---

## 🔒 Step 3: Environment Configuration

### Create .env Files from Examples

```bash
# Copy templates
cp .env.example .env
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
cp realtime-server/.env.example realtime-server/.env
```

### Development .env

**Root `./.env`:**
```env
MYSQL_PASSWORD=mysecretpassword
MONGO_PASSWORD=mysecretpassword
API_HOST=localhost
API_PORT=8000
WS_PORT=4000
```

**Backend `./backend/.env`:**
```env
MYSQL_URI=mysql+aiomysql://root:mysecretpassword@localhost:3306/collabspace_users
MONGO_URI=mongodb://root:mysecretpassword@localhost:27017/collabspace_boards?authSource=admin
SECRET_KEY=dev-secret-key-change-in-production
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173,http://localhost:4000
```

**Frontend `./frontend/.env`:**
```env
VITE_API_URL=http://localhost:8000
VITE_WS_URL=ws://localhost:4000
```

**Realtime `./realtime-server/.env`:**
```env
PORT=4000
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173,http://localhost:8000
BACKEND_URL=http://localhost:8000
```

---

## 🌐 Step 4: Production Deployment

### 4.1 Create Production Environment Files

**`.env.production`:**
```env
ENVIRONMENT=production
MYSQL_PASSWORD=your-strong-password-here
MONGO_PASSWORD=your-strong-password-here
```

**`backend/.env.production`:**
```env
MYSQL_URI=mysql+aiomysql://root:your-strong-password@mysql:3306/collabspace_users
MONGO_URI=mongodb://root:your-strong-password@mongodb:27017/collabspace_boards?authSource=admin
SECRET_KEY=your-very-secure-production-secret-key-minimum-32-chars
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
ALLOWED_ORIGINS=https://yourdomain.com,https://app.yourdomain.com
DATABASE_NAME=collabspace_boards
```

**`frontend/.env.production`:**
```env
VITE_API_URL=https://api.yourdomain.com
VITE_WS_URL=wss://realtime.yourdomain.com
VITE_ENV=production
VITE_ENABLE_ANALYTICS=true
VITE_ENABLE_DEBUG=false
```

**`realtime-server/.env.production`:**
```env
PORT=4000
NODE_ENV=production
ALLOWED_ORIGINS=https://yourdomain.com,https://app.yourdomain.com
BACKEND_URL=http://backend:8000
LOG_LEVEL=info
RATE_LIMIT_ENABLED=true
RATE_LIMIT_MAX_REQUESTS=100
```

### 4.2 Use Production Compose File

Create `docker-compose.production.yml`:

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: collab_mysql_prod
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_PASSWORD}
      MYSQL_DATABASE: collabspace_users
    volumes:
      - mysql_data_prod:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      timeout: 20s
      retries: 10
    networks:
      - collab_network

  mongodb:
    image: mongo:latest
    container_name: collab_mongo_prod
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_PASSWORD}
      MONGO_INITDB_DATABASE: collabspace_boards
    volumes:
      - mongo_data_prod:/data/db
    healthcheck:
      test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017
      timeout: 20s
      retries: 10
    networks:
      - collab_network

  backend:
    build:
      context: ./backend
    container_name: collab_backend_prod
    restart: always
    depends_on:
      mysql:
        condition: service_healthy
      mongodb:
        condition: service_healthy
    environment:
      MYSQL_URI: mysql+aiomysql://root:${MYSQL_PASSWORD}@mysql:3306/collabspace_users
      MONGO_URI: mongodb://root:${MONGO_PASSWORD}@mongodb:27017/collabspace_boards?authSource=admin
      SECRET_KEY: ${BACKEND_SECRET_KEY}
      ALLOWED_ORIGINS: ${ALLOWED_ORIGINS}
      ENVIRONMENT: production
    expose:
      - 8000
    networks:
      - collab_network

  realtime:
    build:
      context: ./realtime-server
    container_name: collab_realtime_prod
    restart: always
    environment:
      PORT: 4000
      ALLOWED_ORIGINS: ${ALLOWED_ORIGINS}
      BACKEND_URL: http://backend:8000
      NODE_ENV: production
    expose:
      - 4000
    networks:
      - collab_network

  frontend:
    build:
      context: ./frontend
      args:
        VITE_API_URL: ${VITE_API_URL}
        VITE_WS_URL: ${VITE_WS_URL}
    container_name: collab_frontend_prod
    restart: always
    expose:
      - 80
    networks:
      - collab_network

  nginx:
    image: nginx:latest
    container_name: collab_nginx_prod
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./frontend/nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro
    depends_on:
      - frontend
      - backend
      - realtime
    networks:
      - collab_network

volumes:
  mysql_data_prod:
  mongo_data_prod:

networks:
  collab_network:
    driver: bridge
```

### 4.3 Deploy to Production

```bash
# Build images
docker-compose -f docker-compose.production.yml build

# Start services with production env file
docker-compose -f docker-compose.production.yml --env-file .env.production up -d

# Check logs
docker-compose -f docker-compose.production.yml logs -f

# View running services
docker-compose -f docker-compose.production.yml ps
```

---

## ☁️ Step 5: Cloud Deployment (Railway, Heroku, AWS, etc.)

### Railway Deployment

Each service has `railway.json` already configured:

```bash
# Install railway CLI
npm install -g @railway/cli

# Login
railway login

# Deploy
railway up

# View logs
railway logs
```

### AWS Deployment (ECS)

```bash
# Push to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com

docker tag collab-backend:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/collab-backend:latest
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/collab-backend:latest

# Create ECS task definition and service
# Use CloudFormation or AWS Console
```

---

## 🔍 Step 6: Verification & Testing

### Check Service Health

```bash
# All services running
docker-compose ps

# Check backend
curl http://localhost:8000/health

# Check logs for errors
docker-compose logs backend
docker-compose logs realtime
docker-compose logs frontend

# Enter backend container for debugging
docker exec -it collab_backend bash
```

### Test API Connection

```bash
# Test backend API
curl http://localhost:8000/docs

# Test WebSocket
# Use Socket.IO client library or web console:
# const socket = io('http://localhost:4000');
# socket.on('connect', () => console.log('Connected'));
```

### Frontend Testing

```bash
# Build frontend for production
cd frontend
npm run build

# Check build output
ls -la dist/
```

---

## 📊 Step 7: Monitoring & Logs

```bash
# View all logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f backend
docker-compose logs -f realtime

# Follow logs with timestamps
docker-compose logs -f --timestamps

# View last 100 lines
docker-compose logs --tail=100 backend

# Save logs to file
docker-compose logs > logs.txt
```

---

## 🧹 Step 8: Cleanup

```bash
# Stop all services
docker-compose down

# Remove volumes (WARNING: deletes data!)
docker-compose down -v

# Remove images
docker-compose down --rmi all

# Remove specific service
docker-compose down --remove-orphans
```

---

## ✅ Deployment Checklist

- [ ] All 5 critical issues fixed
- [ ] Environment variables created
- [ ] `npm audit fix` run in frontend
- [ ] `docker-compose build` succeeds
- [ ] `docker-compose up -d` starts all services
- [ ] All services show as "healthy"
- [ ] Frontend loads at http://localhost
- [ ] API responds at http://localhost:8000/health
- [ ] WebSocket connects at ws://localhost:4000
- [ ] CORS not blocking requests
- [ ] No errors in `docker-compose logs`
- [ ] Production passwords updated
- [ ] Production URLs configured
- [ ] SSL/TLS certificates ready (production)
- [ ] Backup database before production deploy

---

## 🆘 Troubleshooting

### Services Not Starting

```bash
# Check error logs
docker-compose logs

# Rebuild images
docker-compose build --no-cache

# Start with verbose output
docker-compose --verbose up
```

### Database Connection Failed

```bash
# Check MySQL is running and healthy
docker-compose exec mysql mysqladmin -u root -pmysecretpassword ping

# Check MongoDB is running
docker-compose exec mongodb mongosh --eval "db.adminCommand('ping')"

# View database logs
docker-compose logs mongodb
```

### CORS Errors

```bash
# Check ALLOWED_ORIGINS in each service
docker-compose exec backend printenv | grep ALLOWED
docker-compose exec realtime printenv | grep ALLOWED

# Update docker-compose.yml and rebuild
docker-compose build --no-cache
docker-compose up -d
```

### WebSocket Not Connecting

```bash
# Check realtime server logs
docker-compose logs realtime

# Verify port 4000 is exposed
docker-compose ps realtime

# Check Socket.IO connection in browser console
# Open http://localhost - check browser console for errors
```

### Docker Out of Disk Space

```bash
# Clean up unused images/containers
docker system prune -a

# Remove unused volumes
docker volume prune

# Check disk usage
docker system df
```

---

## 🚀 Next Steps

1. Follow the deployment steps above
2. Test thoroughly in staging first
3. Configure SSL/TLS for production
4. Set up monitoring and alerts
5. Configure backups for databases
6. Document any custom configurations
