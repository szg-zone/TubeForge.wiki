# 🔐 Authentication

The **Authentication System** in TubeForge manages user login, registration, and session handling.

It is a lightweight system designed for MVP usage without a full backend authentication service.

---

## 🎯 Purpose

- Allow users to create accounts  
- Enable login/logout functionality  
- Track user identity for features like membership  
- Associate activity with a specific user  

---

## ⚙️ How It Works

1. User visits login page (`login.html`)  
2. User can:
   - Sign up (new account)
   - Log in (existing account)

3. Data is stored in browser using **localStorage**

4. On login:
   - User data is retrieved  
   - Session is created  

---

## 📥 User Data Structure

Stored in `localStorage`:

```json
[
  {
    "name": "User Name",
    "email": "user@example.com",
    "password": "hashed_or_plain",
    "plan": "free",
    "created": "2026-01-01"
  }
]
```

---

## 🔄 Session Handling

Current user is stored as:

```javascript
localStorage.setItem('tubeforge_user', JSON.stringify(currentUser))
```

Additional keys:
- `tubeforge_users` → all registered users  
- `tubeforge_email` → active session email  

---

## 🧾 Features

- Login / Signup toggle  
- Password confirmation  
- Auto-redirect after login  
- Profile dropdown after authentication  
- Logout functionality  

---

## 🔐 Security Model (Current)

- Uses **localStorage (client-side only)**  
- No encryption or hashing (basic implementation)  
- No token-based authentication  

---

## ⚠️ Limitations

- Not secure for production  
- Passwords stored in plain text  
- No backend validation  
- No session expiration  

---

## 🚀 Future Improvements

- JWT-based authentication  
- Password hashing (bcrypt)  
- Backend user database  
- OAuth (Google / GitHub login)  
- Session expiration & refresh  

---

## 🔄 Authentication Flow

```
User → Login Page → localStorage Check → Session Created → Access Granted
```

---

## 🎯 Summary

The Authentication system provides a **basic user identity layer** for TubeForge, enabling personalized features like membership and usage tracking.

---

**Next: Deployment →**
