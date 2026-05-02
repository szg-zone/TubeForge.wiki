# 💳 Membership System

The **Membership System** controls user access, feature availability, and usage limits within TubeForge.

It enables monetization through tiered plans and ensures fair usage of AI resources.

---

## 🎯 Purpose

- Limit API usage per user  
- Enable paid plans  
- Control feature access  
- Track daily usage  

---

## ⚙️ How It Works

1. User logs in with email  
2. Membership data is fetched from backend  
3. Each API request checks:
   - Current plan  
   - Daily usage  
   - Feature permissions  

4. Request is:
   - Allowed → processed  
   - Blocked → error returned  

---

## 🧾 Plans Overview

| Plan | Price | Duration | Daily Requests | Features |
|------|------|----------|----------------|----------|
| Free | ₹0 | Forever | Limited | Ideas + Script |
| Basic | ₹149 | 24 days | Medium | Ideas + Script |
| Pro | ₹349 | 24 days | Higher | + Thumbnail |
| Premium | ₹699 | Lifetime | Unlimited | All features |

---

## 🔐 Feature Access Control

| Feature | Free | Basic | Pro | Premium |
|--------|------|------|-----|----------|
| Ideas | ✅ | ✅ | ✅ | ✅ |
| Titles | ❌ | ❌ | ✅ | ✅ |
| Script | ✅ | ✅ | ✅ | ✅ |
| Thumbnail | ❌ | ❌ | ✅ | ✅ |
| Image Gen | ❌ | ❌ | ✅ | ✅ |

---

## 📊 Usage Tracking

Each user has:

- `requestsUsedToday`  
- `dailyLimit`  
- `lastRequestDate`  

### Daily Reset Logic

- If current date ≠ last request date  
→ reset usage counter  

---

## 🗄 Data Structure

Example membership record:

```json
{
  "email": "user@example.com",
  "plan": "pro",
  "expiryDate": "2026-05-13",
  "requestsUsedToday": 5,
  "lastRequestDate": "2026-04-19"
}
```

---

## 🔄 Backend Flow

```
API Request → Membership Check → Allow / Block → Response
```

- If limit exceeded → request blocked  
- If plan expired → fallback to free  

---

## 🧠 Plan Logic

- Free plan has strict limits  
- Paid plans increase limits  
- Premium removes limits entirely  

---

## ⚠️ Limitations

- No real-time payment validation (UTR-based)  
- Basic local storage / JSON persistence  
- No JWT authentication  

---

## 🚀 Future Improvements

- Database-backed memberships  
- Secure payment verification  
- Subscription auto-renewal  
- Role-based access control  

---

## 🎯 Summary

The Membership System ensures **controlled access, fair usage, and monetization**, making TubeForge scalable and sustainable.

---

**Next: Payment System →**
