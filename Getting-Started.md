# 🚀 Installation Guide

This guide will help you set up and run **TubeForge** locally for development.

---

## 📋 Prerequisites

Make sure you have the following installed:

| Tool | Version | Check Command |
|------|--------|---------------|
| Java | 17+ | `java -version` |
| Maven | 3.6+ | `mvn -version` |
| Git | Latest | `git --version` |

---

## 📦 1. Clone the Repository

```bash
git clone https://github.com/szg-zone/TubeForge.git
cd TubeForge
```
--- 
## ⚙️ 2. Configure Environment Variables

Create a .env file in the root directory:

```
cp .env.example .env
```

Now open .env and configure the following:

```
# =========================
# SERVER CONFIG
# =========================
SERVER_PORT=8080

# =========================
# NVIDIA AI (TEXT GENERATION)
# =========================
NVIDIA_API_KEY=your_nvidia_api_key
NVIDIA_API_URL=https://integrate.api.nvidia.com/v1/chat/completions
NVIDIA_MODEL=qwen/qwen3-next-80b-a3b-instruct
NVIDIA_MAX_TOKENS=4096
NVIDIA_TEMPERATURE=0.6
NVIDIA_TOP_P=0.7

# =========================
# PICSART (IMAGE GENERATION)
# =========================
PICSART_API_KEY=your_picsart_api_key

# =========================
# DATABASE (OPTIONAL / RAILWAY)
# =========================
PGHOST=localhost
PGPORT=5432
PGDATABASE=tubeforge
PGUSER=postgres
PGPASSWORD=your_password
```
--- 

## 🛠 3. Build the Project
```
mvn clean package -DskipTests
```
This will generate the JAR file inside:
```
target/tubeforge-1.0.0.jar
```
---

## ▶️ 4. Run the Application
```
java -jar target/tubeforge-1.0.0.jar
```
---

## 🌐 5. Access the Application

Open your browser and go to:
```
http://localhost:8080
```
---

## 🔁 Alternative: Run Using Maven

Instead of building the JAR:
```
mvn spring-boot:run
```
---

## 🧪 Verify Installation

After running the app:

- Open the homepage
- Navigate to the Ideas tab
- Enter a niche (e.g., "Tech Reviews")
- Click Generate

If you see results → ✅ Setup is working

---

## ⚠️ Common Issues & Fixes
### ❌ Port already in use

Change port in .env:
```
SERVER_PORT=8081
```

### ❌ API not responding
- Check API keys are correct
- Ensure .env file exists
- Restart the application

### ❌ Backend not being called (Frontend issue)

Check:
```
// src/main/resources/static/app.js
const API_BASE = '';
```
For local development, it should remain:
```
const API_BASE = '';
```

### ❌ Build fails
Ensure Java 17 is installed
Run:
```
mvn -version
```