# 💰 Payment System

The **Payment System** in TubeForge enables users to upgrade their membership plans using UPI-based payments.

It connects directly with the Membership System to activate plans after payment verification.

---

## 🎯 Purpose

- Allow users to upgrade plans  
- Enable monetization  
- Activate premium features  
- Verify user payments  

---

## ⚙️ How It Works

1. User selects a plan (Basic / Pro / Premium)  
2. A payment modal opens with a QR code  
3. User pays using UPI (GPay, PhonePe, Paytm)  
4. User enters:
   - Email  
   - UTR (transaction ID)  

5. Frontend sends request:
```
POST /api/payment/verify
```

6. Backend:
   - Validates UTR format  
   - Matches plan  
   - Activates membership  

---

## 💳 Payment Methods

- UPI QR Code  
- Apps supported:
  - Google Pay  
  - PhonePe  
  - Paytm  

---

## 🧾 Plans & Pricing

| Plan | Price | Duration |
|------|------|----------|
| Basic | ₹149 | 24 days |
| Pro | ₹349 | 24 days |
| Premium | ₹699 | Lifetime |

---

## 📥 Payment Request

```json
{
  "email": "user@example.com",
  "utr": "123456789012",
  "plan": "pro"
}
```

---

## 📤 Response

```json
{
  "success": true,
  "message": "Payment verified. Plan activated."
}
```

---

## 🔄 Backend Flow

```
User Payment → UTR Submission → Backend Verification → Membership Update
```

- Valid UTR → Plan activated  
- Invalid UTR → Request rejected  

---

## 🧠 Verification Logic

Current system:
- Checks UTR format (10–20 characters)  
- Assumes valid payment  

---

## ⚠️ Limitations

- No real bank/payment gateway verification  
- Relies on manual UTR input  
- Vulnerable to fake UTR submissions  

---

## 🚀 Future Improvements

- Razorpay / Stripe integration  
- Webhook-based verification  
- Automatic payment confirmation  
- Fraud detection  

---

## 🎯 Summary

The Payment System enables **plan upgrades and monetization**, connecting user payments to feature access within TubeForge.

---

**Next: Authentication →**
