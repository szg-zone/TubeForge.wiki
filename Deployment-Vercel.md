# 🚀 Deploy on Vercel

This guide explains how to deploy the **TubeForge frontend (HTML/CSS/JS)** on Vercel.

---

## 🎯 Overview

Vercel is used to host the **frontend** of TubeForge.

- Serves static files (HTML, CSS, JS)
- Handles routing
- Connects to Railway backend APIs

---

## 📋 Prerequisites

- GitHub repository (TubeForge)
- Vercel account → https://vercel.com
- Deployed backend on Railway

---

## ⚙️ Step 1: Import Project

1. Go to Vercel Dashboard  
2. Click **New Project**  
3. Import your GitHub repository  
4. Select the TubeForge repo  

---

## ⚙️ Step 2: Configure Project

Use these settings:

- Framework Preset: **Other**
- Build Command: *(leave empty)*
- Output Directory: *(leave empty)*

---

## 📁 Step 3: Ensure `vercel.json` Exists

```json
{
  "outputDirectory": "target/classes/static",
  "rewrites": [
    { "source": "/payment", "destination": "/payment.html" },
    { "source": "/login", "destination": "/login.html" },
    { "source": "/api/(.*)", "destination": "/api/$1" },
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

---

## 🔗 Step 4: Connect Backend

Update API base URL in frontend:

```javascript
const API_BASE = 'https://your-railway-url';
```

Update in:
- `app.js`
- `index.html`
- `payment.html`

---

## 🚀 Step 5: Deploy

Click **Deploy** in Vercel.

After deployment, your app will be live at:

```
https://your-project-name.vercel.app
```

---

## 🔄 Auto Deploy

Vercel automatically redeploys when you push changes to GitHub.

---

## ⚠️ Common Issues

### ❌ API not working
- Ensure Railway backend is running  
- Check `API_BASE` URL  

---

### ❌ Routing issues
- Verify `vercel.json` rewrites  
- Ensure paths match HTML files  

---

### ❌ Blank page
- Check browser console for errors  
- Ensure static files exist in correct path  

---

## 🎯 Summary

Vercel handles:
- Frontend hosting  
- Routing  
- Fast global delivery  

---

**Frontend deployed successfully 🚀**
