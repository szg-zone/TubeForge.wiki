# 🏗 Architecture

This document explains the overall system architecture of **TubeForge**, including how the frontend, backend, and AI services interact.

---

## 🧠 Overview

TubeForge follows a **2-tier architecture**:

Frontend → Backend → AI APIs

- **Frontend:** Handles UI and user interactions  
- **Backend:** Processes requests, applies logic, and calls AI services  
- **AI APIs:** Generate text and images  

---

## 🌐 High-Level Architecture

```
┌──────────────────────────────┐
│           USER               │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│     FRONTEND (Vercel)        │
│ HTML + CSS + JavaScript      │
└──────────────┬───────────────┘
               │ API Calls
               ▼
┌──────────────────────────────┐
│   BACKEND (Spring Boot)      │
│   Railway Deployment         │
└──────────────┬───────────────┘
       ┌───────┴────────┐
       ▼                ▼
┌──────────────┐  ┌──────────────┐
│ NVIDIA API   │  │ Picsart API  │
│ (Text AI)    │  │ (Image Gen)  │
└──────────────┘  └──────────────┘
```

---

## ⚙️ Frontend Architecture

**Location:**
```
src/main/resources/static/
```

### Responsibilities:
- UI rendering
- User input handling
- API calls to backend
- Displaying AI-generated output

### Key Files:
- `index.html` → Main app interface  
- `app.js` → API calls + logic  
- `style.css` → UI styling  

---

## 🔧 Backend Architecture

**Technology:** Java + Spring Boot  

### Layers:

#### 1. Controller Layer
Handles HTTP requests

```
/api/ideas
/api/title
/api/script
/api/thumbnail
/api/image/generate
```

#### 2. Service Layer
- Business logic  
- Builds prompts  
- Calls AI APIs  

#### 3. Model Layer
- Request/response structures  
- Membership data  

---

## 🔄 Request Flow

Example: Script Generation

```
1. User enters title
2. Frontend sends POST /api/script
3. Backend receives request
4. Service builds AI prompt
5. Request sent to NVIDIA API
6. AI returns response
7. Backend sends result to frontend
8. UI displays script
```

---

## 🤖 AI Integration

### NVIDIA API (Text)

Used for:
- Ideas
- Titles
- Scripts
- Thumbnail briefs  

**Model:** qwen/qwen3-next-80b-a3b-instruct  

---

### Picsart API (Images)

Used for:
- Image generation  

**Note:**
- Called directly from frontend  
- Uses polling for async results  

---

## 🔐 Security Design

- API keys stored **server-side**
- Backend acts as **proxy layer**
- Prevents exposing sensitive credentials

---

## 🧩 Workflow System

TubeForge is designed as a **connected pipeline**:

```
Idea → Title → Script → Thumbnail → Image
```

Each step feeds into the next.

---

## 🗄 Data Handling

### Current:
- localStorage (frontend)
- JSON-based membership tracking

### Future:
- PostgreSQL database
- Persistent user data

---

## 🚀 Deployment Architecture

### Frontend (Vercel)
- Static hosting
- Fast global CDN

### Backend (Railway)
- Spring Boot app
- API endpoints

---

## 📊 Key Design Decisions

- No frontend framework → lightweight  
- Backend handles AI logic → secure  
- Modular endpoints → scalable  

---

## 🎯 Summary

TubeForge combines:
- Simple frontend  
- Structured backend  
- Powerful AI APIs  

to create a **complete content generation system**.

---

**Next: API Reference →**
