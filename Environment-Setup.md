# ⚙️ Environment Setup

This guide explains how to configure environment variables for **TubeForge** in both local development and production.

---

## 📁 Environment File

TubeForge uses a `.env` file to manage configuration.

### Create the file:

```bash
cp .env.example .env
```

---

## 🔑 Required Variables

### 🧠 NVIDIA AI (Text Generation)

```properties
NVIDIA_API_KEY=your_nvidia_api_key
NVIDIA_API_URL=https://integrate.api.nvidia.com/v1/chat/completions
NVIDIA_MODEL=qwen/qwen3-next-80b-a3b-instruct
NVIDIA_MAX_TOKENS=4096
NVIDIA_TEMPERATURE=0.6
NVIDIA_TOP_P=0.7
```

**Purpose:**
- Generates ideas, titles, scripts, and thumbnail briefs

---

### 🖼 Picsart API (Image Generation)

```properties
PICSART_API_KEY=your_picsart_api_key
```

**Purpose:**
- Generates images directly from the frontend

---

### 🌐 Server Configuration

```properties
SERVER_PORT=8080
```

**Purpose:**
- Defines the port your backend runs on

---

## 🗄 Database Configuration (Optional)

If running PostgreSQL locally:

```properties
PGHOST=localhost
PGPORT=5432
PGDATABASE=tubeforge
PGUSER=postgres
PGPASSWORD=your_password
```

**Notes:**
- Not required for basic usage  
- Required for membership & persistence features  

---

## 🧪 Local Development Setup

Example minimal `.env`:

```properties
SERVER_PORT=8080
NVIDIA_API_KEY=your_key
PICSART_API_KEY=your_key
```

### API Base (Frontend)

```javascript
const API_BASE = '';
```

---

## 🚀 Production Setup

### Backend (Railway)

Set environment variables in Railway dashboard:

| Variable | Value |
|----------|------|
| NVIDIA_API_KEY | your key |
| PICSART_API_KEY | your key |
| DATABASE_URL | auto (Railway) |

---

### Frontend (Vercel)

Update API base URL:

```javascript
const API_BASE = 'https://your-railway-url';
```

---

## 🔐 Security Notes

- API keys are stored **server-side only**
- Never expose:
  - NVIDIA_API_KEY
- Picsart key is used in frontend (API requirement)

---

## 🔁 Environment Switching

| Environment | API_BASE |
|------------|----------|
| Local | '' |
| Production | 'https://your-backend-url' |

---

## ⚠️ Common Issues

### ❌ Missing API Key
- App returns empty/failed responses  
- Fix: check `.env`

### ❌ Wrong Backend URL
- Frontend fails to fetch data  
- Fix: verify `API_BASE`

### ❌ Environment not loading
- Restart the application  

---

## 🧠 Best Practices

Ignore `.env` in Git:

```bash
.env
```

- Use `.env.example` as template  
- Separate dev and production configs  

---

## 📌 Example `.env` (Full)

```properties
SERVER_PORT=8080

NVIDIA_API_KEY=nvapi-xxxx
NVIDIA_API_URL=https://integrate.api.nvidia.com/v1/chat/completions
NVIDIA_MODEL=qwen/qwen3-next-80b-a3b-instruct

PICSART_API_KEY=paat-xxxx

PGHOST=localhost
PGPORT=5432
PGDATABASE=tubeforge
PGUSER=postgres
PGPASSWORD=password
```

---

## 🎯 Next Steps

- Architecture  
- API Reference  

---

**Environment setup complete ⚙️**
