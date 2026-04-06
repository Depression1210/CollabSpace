# Deploy CollabSpace Online with Railway (Free Account)

## 🎯 What You'll Do

1. Create free Railway account
2. Connect your GitHub repo
3. Add MySQL & MongoDB databases
4. Deploy your code
5. Get online URL (https://yourdomain.railway.app)

**Total time: 15-20 minutes**

---

## 📋 Prerequisites

- GitHub account (you have one)
- Your code pushed to GitHub (we'll do this)
- Internet connection

---

## Step 1: Push Code to GitHub

### 1.1 Create Your GitHub Repository

```bash
# If you don't have your own repo yet
# Go to https://github.com/new
# Create new repo named: my-collabspace

# Then in your local folder:
cd d:\code\CollabSpace

# Change remote to your repo (NOT friend's)
git remote set-url origin https://github.com/YOUR-USERNAME/my-collabspace.git

# Push code
git push -u origin main
```

### 1.2 Verify Code on GitHub

Go to: `https://github.com/YOUR-USERNAME/my-collabspace`

You should see all your code!

---

## Step 2: Create Railway Account

### 2.1 Sign Up

1. Go to **https://railway.app**
2. Click **"Start Free"**
3. Click **"Login with GitHub"**
4. Authorize Railway to access your GitHub
5. ✅ Account created!

---

## Step 3: Create Railway Project

### 3.1 New Project

1. In Railway dashboard, click **"Create New Project"**
2. Select **"Deploy from GitHub"**
3. Click **"Connect with GitHub"**
4. Choose your **my-collabspace** repository
5. Click **"Deploy"**

Railway will start deploying!

---

## Step 4: Add Databases

### 4.1 Add MySQL

1. Click **"Add Service"** (or **"+"** button)
2. Click **"Database"** or search **"MySQL"**
3. Select **"MySQL"**
4. Click **"Deploy"**

Wait ~2 minutes for MySQL to start.

### 4.2 Add MongoDB

1. Click **"Add Service"** again
2. Search **"MongoDB"**
3. Select **"MongoDB"**
4. Click **"Deploy"**

Wait ~2 minutes for MongoDB to start.

### 4.3 Verify Databases Created

After both finish, you should see 3 services:
- Backend
- Realtime
- Frontend
- MySQL ✓
- MongoDB ✓

---

## Step 5: Get Database Connection Strings

### 5.1 MySQL URL

1. Click on **MySQL** service
2. Click **"Variables"** tab
3. Copy the entire **`DATABASE_URL`** value
4. Example: `mysql+aiomysql://username:password@host:port/...`

### 5.2 MongoDB URL

1. Click on **MongoDB** service
2. Click **"Variables"** tab
3. Copy the entire **`MONGODB_URL`** value
4. Example: `mongodb+srv://username:password@host:port/...`

---

## Step 6: Configure Environment Variables

### 6.1 Backend Service

1. Click on **Backend** service
2. Click **"Variables"** tab
3. Add these variables:

```
MYSQL_URI=paste-your-mysql-url-here
MONGO_URI=paste-your-mongodb-url-here
SECRET_KEY=generate-random-key-here
ALLOWED_ORIGINS=https://yourdomain.railway.app
DATABASE_NAME=collabspace_boards
```

**Generate SECRET_KEY:**
```
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Click **"Add Variable"** and paste the output.

### 6.2 Frontend Service

1. Click on **Frontend** service
2. Click **"Variables"** tab
3. Add these variables:

```
VITE_API_URL=https://api.yourdomain.railway.app
VITE_SOCKET_URL=wss://realtime.yourdomain.railway.app
```

(Railway will give you the actual domain names)

### 6.3 Realtime Service

1. Click on **Realtime** service
2. Click **"Variables"** tab
3. Add these variables:

```
PORT=4000
ALLOWED_ORIGINS=https://yourdomain.railway.app
BACKEND_URL=http://backend:8000
NODE_ENV=production
```

---

## Step 7: Link Services Together

### 7.1 Set Dependencies

**Backend depends on:**
1. Click Backend → **"Deploy"** tab
2. Scroll to **"References"**
3. Add MySQL and MongoDB

**Realtime depends on:**
1. Click Realtime → **"Deploy"** tab
2. Add Backend service

**Frontend depends on:**
1. Click Frontend → **"Deploy"** tab
2. Add Backend and Realtime services

---

## Step 8: Deploy & Get Your URLs

### 8.1 Start Deployment

Once all variables are set:
1. Each service auto-redeploys
2. Wait 5-10 minutes for all services to be healthy
3. Each service should show **green checkmark** ✓

### 8.2 Get Service URLs

In Railway dashboard, each service shows its URL:

- **Backend URL**: `https://collabspace-backend-xyz.railway.app`
- **Realtime URL**: `https://collabspace-realtime-xyz.railway.app`
- **Frontend URL**: `https://collabspace-frontend-xyz.railway.app`

Copy these!

### 8.3 Update Frontend Variables Again

Now that you have the real URLs:

1. Click **Frontend** service
2. Update variables with **real URLs**:

```
VITE_API_URL=https://collabspace-backend-xyz.railway.app
VITE_SOCKET_URL=wss://collabspace-realtime-xyz.railway.app
```

Services will redeploy automatically.

---

## Step 9: Access Your Application

### 9.1 Open in Browser

Go to: `https://collabspace-frontend-xyz.railway.app`

(Replace with your actual frontend URL from Railway)

### 9.2 Test

- ✅ Frontend loads
- ✅ API responds at `/api/...` endpoints
- ✅ WebSocket connects
- ✅ Can create/edit boards

---

## 🌐 Your Online URLs

After successful deployment:

| Service | URL |
|---------|-----|
| **Frontend** | `https://collabspace-frontend-xyz.railway.app` |
| **Backend API** | `https://collabspace-backend-xyz.railway.app` |
| **API Docs** | `https://collabspace-backend-xyz.railway.app/docs` |
| **WebSocket** | `wss://collabspace-realtime-xyz.railway.app` |

Share the **Frontend URL** with others!

---

## 🔄 Auto-Deploy on Code Push

Now whenever you push to GitHub:

```bash
# Make changes
git add .
git commit -m "Update feature"

# Push to GitHub
git push origin main

# Railway automatically redeploys! (5-10 minutes)
```

---

## 📊 Monitor Your Deployment

In Railway dashboard:

1. Click each service to see **logs**
2. Check **health status** (green = healthy)
3. View **resource usage** (CPU, memory)
4. Control **replicas** (scale up/down)

---

## 🆘 Troubleshooting

### Services not deploying?

```bash
# Check logs in Railway dashboard
# Click service → Logs tab

# Common issues:
1. Missing environment variables
2. Database not running yet
3. Docker build failed
```

### "Cannot connect to database"

```
1. Verify MYSQL_URI and MONGO_URI are correct
2. Check both databases are created in MySQL/MongoDB services
3. Wait 5 minutes - databases might still initializing
```

### Frontend shows blank page

```
1. Check VITE_API_URL and VITE_SOCKET_URL are correct
2. Open browser console (F12) for errors
3. Verify backend URL is accessible
```

### WebSocket connection fails

```
1. Check VITE_SOCKET_URL has "wss://" (not "ws://")
2. Verify realtime service is healthy
3. Check ALLOWED_ORIGINS includes frontend URL
```

---

## 💰 Costs

- **First $5/month**: FREE
- **After that**: ~$7/month for basic setup
  - 3 services × ~$2 each = ~$6
  - MySQL database = ~$10/month
  - MongoDB = ~$10/month
  - **Estimated total**: $26-30/month

You can upgrade/downgrade anytime!

---

## 🎯 Deployment Checklist

- [ ] Code pushed to GitHub
- [ ] Railway account created
- [ ] Project created and connected to GitHub
- [ ] MySQL database added
- [ ] MongoDB database added
- [ ] All environment variables set
- [ ] Services linked together
- [ ] All services show green ✓
- [ ] Frontend URL accessible
- [ ] API responding
- [ ] WebSocket connecting
- [ ] Can create/edit content

---

## 🚀 Next Steps

1. Create Railway account (5 min)
2. Connect GitHub (3 min)
3. Add databases (5 min)
4. Set variables (5 min)
5. Wait for deployment (10 min)
6. **Done! Your app is online! 🎉**

---

## 📖 Full Railway Docs

For more details: https://docs.railway.app

---

**Ready? Go to https://railway.app and start! 🚀**
