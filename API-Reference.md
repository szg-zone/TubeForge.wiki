# 📡 API Reference

This document provides details about all available API endpoints in **TubeForge**.

---

## 🧾 Base URL

### Local
```
http://localhost:8080
```

### Production
```
https://your-railway-url
```

---

## 📌 Response Format

All endpoints return a standard JSON response:

```json
{
  "result": "AI generated content",
  "success": true,
  "error": null
}
```

---

## 🎯 Endpoints

---

### 1. Generate Ideas

**POST** `/api/ideas`

#### Request Body:
```json
{
  "niche": "Tech",
  "audience": "Beginners",
  "email": "user@example.com"
}
```

#### Description:
Generates 3–5 expanded content ideas.

---

### 2. Generate Titles

**POST** `/api/title`

#### Request Body:
```json
{
  "idea": "AI tools for students",
  "niche": "Education",
  "audience": "Students",
  "tone": "Casual",
  "hookStyle": "Question",
  "targetLength": "Medium",
  "email": "user@example.com"
}
```

#### Description:
Generates 5–7 optimized YouTube titles.

---

### 3. Generate Script

**POST** `/api/script`

#### Request Body:
```json
{
  "title": "Best AI Tools for Students",
  "idea": "AI tools helping students",
  "audience": "Students",
  "videoLength": "5 min",
  "scriptStyle": "Educational",
  "sections": ["Hook", "Main Content", "CTA"],
  "email": "user@example.com"
}
```

#### Description:
Generates a full structured video script.

---

### 4. Generate Thumbnail Brief

**POST** `/api/thumbnail`

#### Request Body:
```json
{
  "sourceType": "title",
  "title": "Best AI Tools for Students",
  "topic": "Education",
  "email": "user@example.com"
}
```

#### Description:
Generates a detailed thumbnail design brief.

---

### 5. Generate Image

**POST** `/api/image/generate`

#### Request Body:
```json
{
  "prompt": "A futuristic AI student workspace",
  "model": "flux",
  "width": 1024,
  "height": 1024
}
```

#### Description:
Generates an image using Picsart API.

---

### 6. Verify Payment

**POST** `/api/payment/verify`

#### Request Body:
```json
{
  "email": "user@example.com",
  "utr": "123456789012",
  "plan": "pro"
}
```

#### Description:
Verifies payment and activates membership.

---

### 7. Get Membership Status

**GET** `/api/membership/status?email=user@example.com`

#### Description:
Returns current user membership details.

---

## ⚠️ Error Handling

```json
{
  "result": null,
  "success": false,
  "error": "Error message"
}
```

---

## 🔐 Authentication

Currently:
- Email-based tracking
- No JWT (planned for future)

---

## 🧠 Notes

- All endpoints expect `Content-Type: application/json`
- AI responses may take 3–8 seconds
- Image generation may require polling (async)

---

## 🎯 Next

→ Project Structure  
→ Deployment Guide  

---

**API ready 🚀**
