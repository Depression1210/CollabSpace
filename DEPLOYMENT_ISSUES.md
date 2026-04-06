# Deployment Issues & Problems

## 🚨 CRITICAL ISSUES

### 1. **Port Mismatch - Realtime Server**
- **Problem**: docker-compose.yml exposes port `3000:3000`, but server.js defaults to port `4000`
- **File**: docker-compose.yml line 57
- **Impact**: Realtime server unreachable, Socket.IO connections fail
- **Fix**: 
  ```yaml
  # Option A: Change docker-compose
  ports:
    - "4000:4000"  # Not 3000
  environment:
    PORT: 4000  # Match the default
  
  # Option B: Or change server.js default to 3000
  const PORT = process.env.PORT || 3000;
  ```

### 2. **Frontend Build-Time Environment Variables Empty**
- **Problem**: docker-compose.yml passes empty strings for VITE_API_URL and VITE_SOCKET_URL
- **File**: docker-compose.yml lines 69-70
- **Impact**: Frontend builds with undefined API/Socket endpoints, requests fail at runtime
- **Fix**:
  ```yaml
  frontend:
    build:
      context: ./frontend
      args:
        VITE_API_URL: "http://localhost:8000"  # Not empty!
        VITE_SOCKET_URL: "ws://localhost:4000"  # Not empty!
  ```

### 3. **Missing Environment Variables in Services**
- **Problem**: Backend requires MYSQL_URI, MONGO_URI, SECRET_KEY but not set in docker-compose
- **File**: docker-compose.yml backend section
- **Impact**: Backend crashes on startup with missing config
- **Fix**: Add environment section:
  ```yaml
  backend:
    environment:
      MYSQL_URI: "mysql+aiomysql://root:mysecretpassword@mysql:3306/collabspace_users"
      MONGO_URI: "mongodb://root:mysecretpassword@mongodb:27017"
      SECRET_KEY: "your-production-secret-key"
      ALLOWED_ORIGINS: "http://localhost,http://localhost:80,http://localhost:3000"
  ```

---

## ⚠️ HIGH PRIORITY ISSUES

### 4. **Hardcoded Credentials (Security Risk)**
- **Problem**: All passwords hardcoded as `mysecretpassword` 
- **Files**: 
  - docker-compose.yml
  - backend/docker-compose.yml
- **Impact**: Security vulnerability, exposed in source control
- **Fix**: Use environment variables
  ```yaml
  environment:
    MYSQL_ROOT_PASSWORD: ${MYSQL_PASSWORD:-mysecretpassword}
    MONGO_INITDB_ROOT_PASSWORD: ${MONGO_PASSWORD:-mysecretpassword}
  ```

### 5. **Missing Health Checks**
- **Problem**: No health checks for database services
- **Impact**: Backend might start before MySQL/MongoDB are ready, causing crashes
- **Fix**: Add healthchecks:
  ```yaml
  mysql:
    healthcheck:
      test: [ "CMD", "mysqladmin", "ping", "-h", "localhost" ]
      timeout: 20s
      retries: 10
  
  mongodb:
    healthcheck:
      test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017
      timeout: 20s
      retries: 10
  ```

### 6. **Nginx Configuration Issues**
- **Problem**: Nginx proxies `/api/` to `http://backend:8000` but frontend might be trying `http://localhost:8000`
- **File**: frontend/nginx.conf
- **Impact**: Frontend requests to `/api/` might work in Docker but not in development
- **Fix**: Ensure frontend uses relative paths or `/api/` prefix:
  ```javascript
  // frontend/api/client.js
  const API_URL = process.env.VITE_API_URL || '/api';
  ```

### 7. **Realtime Server Missing ALLOWED_ORIGINS in Docker-Compose**
- **Problem**: Environment variable not set for realtime service
- **File**: docker-compose.yml realtime section
- **Impact**: CORS will default to "*" instead of restricted origins
- **Fix**:
  ```yaml
  realtime:
    environment:
      PORT: 4000  # Fix port mismatch
      ALLOWED_ORIGINS: "http://localhost,http://localhost:80,http://localhost:3000"
      BACKEND_URL: "http://backend:8000"
  ```

---

## 📋 MODERATE PRIORITY ISSUES

### 8. **Frontend npm Vulnerabilities**
- **Problem**: 4 vulnerabilities found (2 moderate, 2 high)
- **Severity**: Moderate/High
- **Fix**:
  ```bash
  cd frontend
  npm audit fix  # or npm audit fix --force
  ```

### 9. **Deprecated Dependency**
- **Problem**: `lodash.isequal@4.5.0` is deprecated
- **File**: frontend/package.json (dependency)
- **Fix**: Replace with Node.js built-in or remove if unused:
  ```javascript
  // Instead of:
  // import isEqual from 'lodash.isequal';
  
  // Use:
  const util = require('util');
  const isEqual = util.isDeepStrictEqual;
  ```

### 10. **Backend Socket.IO Not Using Realtime Server**
- **Problem**: backend/api/ws.py might not be integrated with realtime-server
- **Files**: 
  - backend/app/api/ws.py
  - realtime-server/server.js
- **Impact**: WebSocket functionality might not work as expected
- **Fix**: Ensure connection URL is correct:
  ```python
  # backend/api/ws.py
  WS_URL = os.getenv('REALTIME_SERVER_URL', 'ws://realtime:4000')
  ```

### 11. **Missing .env File Error Handling**
- **Problem**: Application crashes if .env not found, rather than using defaults
- **Files**: 
  - backend/app/core/config.py
  - realtime-server/server.js
- **Fix**: Backend already uses pydantic_settings which handles this, but ensure frontis:
  ```python
  # backend config already OK (has defaults)
  ```

### 12. **Realtime Server npm --production Flag**
- **Problem**: Dockerfile uses `npm install --production` which excludes devDependencies
- **File**: realtime-server/Dockerfile
- **Impact**: If any build tools are needed, they won't be available
- **Current**: Actually GOOD for production (smaller image)
- **Status**: No change needed (this is correct)

---

## 📝 LOW PRIORITY ISSUES

### 13. **Missing .env.example Files**
- **Status**: ✅ FIXED (Already created)
- Files now exist for setup guidance

### 14. **No Production .dockerignore in Root**
- **Status**: ✅ FIXED (Already created)

---

## 🔧 DEPLOYMENT CHECKLIST

- [ ] Fix port mismatch: realtime server should be 4000
- [ ] Fix frontend VITE_ environment variables (not empty)
- [ ] Add missing environment variables to docker-compose backend section
- [ ] Replace hardcoded credentials with environment variables
- [ ] Add database healthchecks
- [ ] Fix ALLOWED_ORIGINS for all services
- [ ] Run `npm audit fix` in frontend
- [ ] Test CORS configuration
- [ ] Verify Socket.IO connection works
- [ ] Update production SECRET_KEY
- [ ] Test full Docker build: `docker-compose up`

---

## 🚀 Quick Fix Commands

```bash
# 1. Install frontend dependencies
cd frontend && npm audit fix && cd ..

# 2. Test Docker build
docker-compose build

# 3. Start all services
docker-compose up

# 4. Check logs
docker-compose logs backend
docker-compose logs realtime
docker-compose logs frontend
```

---

## Production Deployment Notes

1. **Use environment files**:
   ```bash
   docker-compose --env-file .env.production up -d
   ```

2. **Never commit .env files**
3. **Change all default passwords**
4. **Set ENVIRONMENT=production**
5. **Update ALLOWED_ORIGINS with your domain**
6. **Use https in production CORS origins**
7. **Configure reverse proxy/load balancer**
