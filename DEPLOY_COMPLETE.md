# Complete Deployment Guide for CollabSpace

## 📋 Prerequisites Checklist

Before starting deployment:

- [ ] Docker & Docker Compose installed and running
- [ ] All code committed to Git
- [ ] Environment files configured (.env, .env.production)
- [ ] Databases backed up (if updating existing deployment)
- [ ] Domain name ready (for production)
- [ ] SSL certificates prepared (for HTTPS)

---

## 🚀 Step 1: Local/Development Deployment

### 1.1 Basic Setup

```bash
# Navigate to project root
cd d:\code\CollabSpace

# Create .env file from example
cp .env.example .env

# (Optional) Edit .env if needed
# nano .env
```

### 1.2 Start Services

```bash
# Build all Docker images
docker-compose build

# Start all services in background
docker-compose up -d

# Monitor startup (Ctrl+C to exit)
docker-compose logs -f
```

### 1.3 Verify Services

```bash
# Check if all containers are running
docker-compose ps

# Should show:
# NAME              STATUS          PORTS
# collab_mysql      Up (healthy)    3306/tcp
# collab_mongo      Up (healthy)    27017/tcp
# collab_backend    Up (healthy)    8000/tcp
# collab_realtime   Up (healthy)    3000/tcp (should be 4000!)
# collab_frontend   Up              80/tcp
```

### 1.4 Test Access

```bash
# Frontend
curl http://localhost

# Backend API
curl http://localhost:8000/health
# Response: {"status":"ok","uptime":...}

# Backend Docs
# Open browser: http://localhost:8000/docs

# Check logs for errors
docker-compose logs backend
docker-compose logs realtime
```

---

## 🌐 Step 2: Production Deployment (Docker)

### 2.1 Prepare Production Configuration

```bash
# Copy and edit production env file
cp .env.example .env.production

# Edit with strong credentials
nano .env.production
# OR use VS Code
code .env.production
```

**Set these values:**
```env
MYSQL_PASSWORD=your-strong-mysql-password-32-chars
MONGO_PASSWORD=your-strong-mongo-password-32-chars
BACKEND_SECRET_KEY=your-very-secure-key-minimum-32-chars-xyz123abc
ALLOWED_ORIGINS=https://yourdomain.com,https://app.yourdomain.com
VITE_API_URL=https://api.yourdomain.com
VITE_SOCKET_URL=wss://realtime.yourdomain.com
```

### 2.2 Build for Production

```bash
# Build images optimized for production
docker-compose -f docker-compose.production.yml build

# Test build (optional)
docker-compose -f docker-compose.production.yml config
```

### 2.3 Deploy to Production Server

```bash
# Copy files to production server (via SSH, Git, or manual)
# Example with SCP:
scp -r . user@production-server:/app/collabspace

# SSH into production server
ssh user@production-server

# Navigate to app directory
cd /app/collabspace

# Copy env file (should be already there)
# Verify .env.production has correct values
cat .env.production

# Start services
docker-compose -f docker-compose.production.yml --env-file .env.production up -d

# Wait for containers to be healthy (30-60 seconds)
sleep 30
docker-compose -f docker-compose.production.yml ps
```

### 2.4 Verify Production Deployment

```bash
# Check all services are healthy
docker-compose -f docker-compose.production.yml ps

# Check logs
docker-compose -f docker-compose.production.yml logs -f

# Test endpoints
curl https://yourdomain.com/health
curl https://api.yourdomain.com/health

# Monitor for errors
docker-compose -f docker-compose.production.yml logs
```

---

## ☁️ Step 3: Cloud Deployment (Railway)

Railway.json files are already configured. Deploy with:

### 3.1 Using Railway CLI

```bash
# Install railway CLI (if not already installed)
npm install -g @railway/cli

# Login to Railway
railway login

# Initialize (select project or create new)
railway init

# Deploy
railway up

# View logs
railway logs

# View environment
railway variables

# Trigger redeploy
railway redeploy
```

### 3.2 Using Railway Dashboard

1. **Go to https://railway.app**
2. **Create new project**
3. **Connect GitHub repository**
4. **Add services:**
   - MySQL (from marketplace)
   - MongoDB (from marketplace)
   - Backend (from Git)
   - Realtime (from Git)
   - Frontend (from Git)
5. **Configure environment variables** in Railway dashboard
6. **Deploy** (auto-deploys on Git push)

### 3.3 Set Environment Variables in Railway

In Railway Dashboard → Project → Variables:

```
MYSQL_PASSWORD=your-password
MONGO_PASSWORD=your-password
BACKEND_SECRET_KEY=your-secret-key
ALLOWED_ORIGINS=https://yourdomain.railway.app
VITE_API_URL=https://api.yourdomain.railway.app
VITE_SOCKET_URL=wss://realtime.yourdomain.railway.app
```

---

## ☁️ Step 4: AWS Deployment (ECS)

### 4.1 Push Images to ECR (Elastic Container Registry)

```bash
# Authenticate with ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com

# Create ECR repositories
aws ecr create-repository --repository-name collab-backend --region us-east-1
aws ecr create-repository --repository-name collab-realtime --region us-east-1
aws ecr create-repository --repository-name collab-frontend --region us-east-1

# Build and tag images
docker build -t collab-backend:latest ./backend
docker tag collab-backend:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/collab-backend:latest

docker build -t collab-realtime:latest ./realtime-server
docker tag collab-realtime:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/collab-realtime:latest

docker build -t collab-frontend:latest ./frontend
docker tag collab-frontend:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/collab-frontend:latest

# Push to ECR
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/collab-backend:latest
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/collab-realtime:latest
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/collab-frontend:latest
```

### 4.2 Create RDS Databases

```bash
# MySQL RDS
aws rds create-db-instance \
  --db-instance-identifier collab-mysql \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --master-username root \
  --master-user-password your-password \
  --allocated-storage 20

# MongoDB Atlas (manual or use AWS DocumentDB)
# Go to https://www.mongodb.com/cloud/atlas
```

### 4.3 Create ECS Cluster

```bash
# Create cluster
aws ecs create-cluster --cluster-name collab-prod

# Create task definitions for each service
# (See AWS_ECS_SETUP.md for detailed JSON)

# Create services
aws ecs create-service \
  --cluster collab-prod \
  --service-name collab-backend \
  --task-definition collab-backend:1 \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-xxx],securityGroups=[sg-xxx],assignPublicIp=ENABLED}"
```

---

## 🔧 Step 5: GitHub Actions CI/CD (Automated Deployment)

### 5.1 Create GitHub Actions Workflow

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Production

on:
  push:
    branches: [main, production]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      
      - name: Build and push backend
        uses: docker/build-push-action@v4
        with:
          context: ./backend
          push: true
          tags: yourregistry/collab-backend:latest
      
      - name: Build and push realtime
        uses: docker/build-push-action@v4
        with:
          context: ./realtime-server
          push: true
          tags: yourregistry/collab-realtime:latest
      
      - name: Build and push frontend
        uses: docker/build-push-action@v4
        with:
          context: ./frontend
          push: true
          tags: yourregistry/collab-frontend:latest
      
      - name: Deploy to production
        run: |
          ssh user@server 'cd /app/collabspace && docker-compose -f docker-compose.production.yml pull && docker-compose -f docker-compose.production.yml up -d'
        env:
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
```

### 5.2 Set GitHub Secrets

In GitHub repo → Settings → Secrets:

```
DOCKER_USERNAME=your-docker-username
DOCKER_PASSWORD=your-docker-password
SSH_PRIVATE_KEY=your-ssh-private-key
```

---

## 📊 Step 6: Monitoring & Maintenance

### 6.1 View Logs

```bash
# All services
docker-compose -f docker-compose.production.yml logs

# Specific service
docker-compose -f docker-compose.production.yml logs backend

# Follow in realtime
docker-compose -f docker-compose.production.yml logs -f realtime

# Last 100 lines
docker-compose -f docker-compose.production.yml logs --tail=100 backend

# Save to file
docker-compose -f docker-compose.production.yml logs > /var/log/collab.log
```

### 6.2 Database Backups

```bash
# Backup MySQL
docker-compose exec mysql mysqldump -u root -pmysecretpassword --all-databases > mysql_backup_$(date +%Y%m%d_%H%M%S).sql

# Backup MongoDB
docker-compose exec mongodb mongodump --out ./backup_$(date +%Y%m%d_%H%M%S)

# Upload to cloud storage
aws s3 cp mysql_backup*.sql s3://your-bucket/backups/
```

### 6.3 Health Checks

```bash
# API Health
curl https://yourdomain.com/api/health

# Backend Health
curl https://api.yourdomain.com/health

# Check container health
docker-compose -f docker-compose.production.yml ps
# All should show "healthy" status

# View health logs
docker-compose exec backend curl http://localhost:8000/health
```

### 6.4 Common Maintenance Tasks

```bash
# Scale backend service (if using Kubernetes)
docker-compose -f docker-compose.production.yml up -d --scale backend=3

# Update images
docker-compose -f docker-compose.production.yml pull
docker-compose -f docker-compose.production.yml up -d

# View resource usage
docker stats

# Clean up unused images/containers
docker system prune -a

# Restart a specific service
docker-compose -f docker-compose.production.yml restart backend
```

---

## 🆘 Troubleshooting Deployment

### Services Not Starting

```bash
# Check error logs
docker-compose logs

# Check resources (disk space, memory)
docker system df
df -h
free -h

# Rebuild with verbose output
docker-compose -f docker-compose.production.yml build --no-cache --progress=plain
```

### Database Connection Failed

```bash
# Check if databases are healthy
docker-compose ps

# Test MySQL connection
docker-compose exec backend mysql -h mysql -u root -pmysecretpassword -e "SELECT 1"

# Test MongoDB connection
docker-compose exec backend python -c "import pymongo; pymongo.MongoClient('mongodb://root:password@mongodb:27017')"
```

### CORS Errors

```bash
# Check ALLOWED_ORIGINS
docker-compose exec backend printenv ALLOWED_ORIGINS

# Update and restart
docker-compose exec -e ALLOWED_ORIGINS="https://yourdomain.com" backend bash
docker-compose restart backend
```

### Port Already in Use

```bash
# Change port in docker-compose.yml
# Or kill process using port
lsof -i :80
kill -9 <PID>

# On Windows:
netstat -ano | findstr :80
taskkill /PID <PID> /F
```

---

## ✅ Deployment Checklist

- [ ] Code committed to Git
- [ ] Environment files created and configured
- [ ] Docker images built successfully
- [ ] All containers starting and healthy
- [ ] Frontend accessible at domain
- [ ] API responding at /health endpoint
- [ ] WebSocket connecting properly
- [ ] Database backups created
- [ ] SSL/TLS certificates installed (production)
- [ ] Monitoring/logging configured
- [ ] Auto-restart policies set
- [ ] Firewall rules configured
- [ ] DNS pointing to server/load-balancer
- [ ] Environment variables secured (not in git)
- [ ] Documentation updated

---

## 📞 Quick Reference Commands

```bash
# Start all services
docker-compose -f docker-compose.production.yml up -d

# Stop all services
docker-compose -f docker-compose.production.yml down

# View status
docker-compose -f docker-compose.production.yml ps

# View logs
docker-compose -f docker-compose.production.yml logs -f

# Restart a service
docker-compose -f docker-compose.production.yml restart backend

# Update and restart
docker-compose -f docker-compose.production.yml pull
docker-compose -f docker-compose.production.yml up -d

# Execute command in container
docker-compose -f docker-compose.production.yml exec backend bash

# View resource usage
docker stats
```

---

## 🎯 Post-Deployment

1. **Monitor for 24 hours** to catch any runtime issues
2. **Set up uptime monitoring** (UptimeRobot, Datadog, etc.)
3. **Configure alerts** for critical errors
4. **Document any customizations made**
5. **Create runbooks** for common issues
6. **Schedule regular backups**
7. **Plan disaster recovery procedure**
