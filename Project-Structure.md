# 📁 Project Structure

This document provides an overview of the **TubeForge** project structure and explains how different parts of the application are organized.

---

## 🧠 Overview

TubeForge follows a **full-stack architecture** with:

- Backend → Java (Spring Boot)
- Frontend → HTML, CSS, JavaScript
- Resources → Configs, prompts, static assets

---

## 📂 Root Structure

```
TubeForge/
├── src/
├── pom.xml
├── Dockerfile
├── railway.json
├── vercel.json
├── .env.example
└── README.md
```

---

## 🔧 Backend Structure (Spring Boot)

```
src/main/java/com/tubeforge/
│
├── TubeForgeApplication.java   # Main entry point
│
├── controller/                # REST API Controllers
│   ├── AIController.java
│   ├── PaymentController.java
│   └── ImageController.java
│
├── service/                   # Business logic layer
│   ├── AIService.java
│   ├── MembershipService.java
│   └── ImageService.java
│
├── model/                     # Data models (DTOs)
│   ├── AIRequest.java
│   ├── AIResponse.java
│   ├── Membership.java
│   └── PaymentVerifyRequest.java
│
└── config/                    # Configuration files
    └── CorsConfig.java
```

---

## 🌐 Frontend Structure

```
src/main/resources/static/
│
├── index.html        # Main application UI
├── login.html        # Authentication page
├── payment.html      # Payment interface
├── style.css         # Global styling
├── app.js            # Core frontend logic
│
└── payment/          # QR code assets
    ├── 149 pay.jpeg
    ├── 349 pay.jpeg
    └── 699 pay.jpeg
```

---

## 📦 Resources & Configuration

```
src/main/resources/
│
├── prompts/                   # AI prompt templates
│   ├── ideas-prompt.txt
│   ├── title-prompt.txt
│   ├── script-prompt.txt
│   └── thumbnail-prompt.txt
│
├── application.properties    # Spring Boot configuration
└── static/                   # Frontend files
```

---

## ⚙️ Key Files Explained

| File | Purpose |
|------|--------|
| `pom.xml` | Maven dependencies & build config |
| `Dockerfile` | Container setup for Railway |
| `vercel.json` | Frontend routing config |
| `railway.json` | Backend deployment config |
| `.env.example` | Environment variable template |

---

## 🔄 Data Flow Mapping

```
Frontend (app.js)
        ↓
Controller Layer
        ↓
Service Layer
        ↓
External APIs (NVIDIA / Picsart)
        ↓
Response → Frontend UI
```

---

## 🧩 Separation of Concerns

| Layer | Responsibility |
|------|----------------|
| Controller | Handles HTTP requests |
| Service | Business logic + AI integration |
| Model | Data structure |
| Frontend | UI + user interaction |

---

## 🚀 Why This Structure Works

- Clean separation between frontend and backend  
- Scalable for adding new features  
- Easy to maintain and debug  
- Clear API boundaries  

---

## 🎯 Next Steps

→ Feature Documentation  
→ Deployment Guide  

---

**Structure understood 📁**
