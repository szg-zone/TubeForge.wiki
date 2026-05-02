# 🚀 Deploy on Railway

This guide explains how to deploy the **TubeForge backend (Spring Boot)** on Railway.

---

## 🎯 Overview

Railway is used to host the **backend API** of TubeForge.

- Runs Spring Boot app
- Connects to PostgreSQL
- Handles all AI API calls

---

## 📋 Prerequisites

- GitHub repository (TubeForge)
- Railway account → https://railway.app
- NVIDIA + Picsart API keys

---

## ⚙️ Step 1: Create Project

1. Go to Railway Dashboard  
2. Click **New Project**  
3. Select **Deploy from GitHub Repo**  
4. Choose your TubeForge repository  

Railway will automatically detect the `Dockerfile`.

---

## 🗄 Step 2: Add Database

1. Click **New Service**  
2. Select **Database → PostgreSQL**  
3. Railway auto-generates:
   - DATABASE_URL
   - PGHOST, PGPORT, etc.

---

## 🔑 Step 3: Configure Environment Variables

Go to **Variables tab** and add:

```env
NVIDIA_API_KEY=your_nvidia_key
PICSART_API_KEY=your_picsart_key
```

Railway already provides:
```env
DATABASE_URL=auto_generated
```

---

## 🐳 Step 4: Deployment

Railway will automatically:

- Build using Dockerfile  
- Install dependencies  
- Start Spring Boot app  

After deployment, you’ll get a URL:

```
https://your-app-name.railway.app
```

---

## 🔗 Step 5: Connect Frontend

Update API base in frontend:

```javascript
const API_BASE = 'https://your-railway-url';
```

Update in:
- `app.js`
- `index.html`
- `payment.html`

---

## 🔄 Auto Deploy

Railway auto-deploys when you push to `main` branch.

---

## ⚠️ Common Issues

### ❌ App not starting
- Check logs in Railway dashboard  
- Ensure Java 17 is used  

---

### ❌ API not working
- Verify environment variables  
- Check API keys  

---

### ❌ CORS errors
- Ensure backend allows all origins  

---

## 🎯 Summary

Railway handles:
- Backend hosting  
- Database  
- Environment variables  

---

**Backend deployed successfully 🚀**
