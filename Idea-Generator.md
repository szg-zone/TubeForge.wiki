# 💡 Idea Generator

The **Idea Generator** is the first step in TubeForge’s workflow.  
It helps creators quickly generate high-quality, relevant video ideas based on a niche and target audience.

---

## 🎯 Purpose

- Eliminate ideation fatigue  
- Generate multiple video concepts instantly  
- Provide a strong starting point for content creation  

---

## ⚙️ How It Works

1. User enters:
   - Niche (required)
   - Audience (optional)

2. Frontend sends request to:
```
POST /api/ideas
```

3. Backend:
   - Builds a structured prompt  
   - Sends it to NVIDIA AI  
   - Receives generated ideas  

4. Response is displayed as a list

---

## 📥 Input Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| niche | String | ✅ | Topic or domain (e.g., "Fitness", "Tech") |
| audience | String | ❌ | Target audience (e.g., "Beginners") |
| email | String | ❌ | Used for tracking usage |

---

## 📤 Output

- 3–5 video ideas  
- Each idea is:
  - Clear  
  - Click-worthy  
  - Relevant to niche  

---

## 🔄 Workflow Integration

Each generated idea includes a **"Use This Idea"** action.

```
Idea → Title Generator → Script → Thumbnail
```

Clicking an idea automatically passes it to the next step.

---

## 🧠 AI Behavior

The AI is prompted to:
- Avoid duplicate ideas  
- Focus on engagement  
- Generate diverse concepts  

---

## 🧪 Example

### Input:
```json
{
  "niche": "Fitness",
  "audience": "Beginners"
}
```

### Output:
- “10 Minute Home Workout for Beginners”
- “Why Most People Fail at Fitness (And How to Fix It)”
- “Beginner Mistakes That Kill Your Progress”

---

## ⚠️ Limitations

- Depends on AI response quality  
- Requires valid API key  
- May vary slightly per request  

---

## 🚀 Future Improvements

- Save favorite ideas  
- Add SEO keyword scoring  
- Trending topic suggestions  

---

## 🎯 Summary

The Idea Generator is the **entry point of the TubeForge pipeline**, helping users move from a blank state to actionable content ideas within seconds.

---

**Next: Title Generator →**
