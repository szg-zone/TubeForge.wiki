# 📜 Script Generator

The **Script Generator** converts a video title into a complete, structured, production-ready script.

It is one of the most important components of TubeForge, helping creators skip hours of writing and go straight to recording.

---

## 🎯 Purpose

- Transform titles into full scripts  
- Maintain structure and flow  
- Reduce pre-production time  

---

## ⚙️ How It Works

1. User provides:
   - Title (required)
   - Audience (optional)
   - Style preferences (optional)

2. Frontend sends request to:
```
POST /api/script
```

3. Backend:
   - Builds a structured AI prompt  
   - Sends request to NVIDIA AI  
   - Receives generated script  

4. Script is displayed in formatted sections

---

## 📥 Input Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| title | String | ✅ | Video title |
| idea | String | ❌ | Supporting context |
| audience | String | ❌ | Target audience |
| videoLength | String | ❌ | Desired length (e.g., 5 min) |
| scriptStyle | String | ❌ | Tone (educational, storytelling) |
| sections | Array | ❌ | Custom sections |
| email | String | ❌ | Usage tracking |

---

## 📤 Output Structure

Generated script includes:

- **Hook** (first 5–10 seconds)
- **Introduction**
- **Main Content** (3–5 sections)
- **Call To Action (CTA)**
- **Outro**

---

## 🔄 Workflow Integration

```
Idea → Title → Script → Thumbnail
```

- Script is generated from selected title  
- Used as foundation for video production  

---

## 🧠 AI Behavior

The AI is guided to:
- Maintain logical flow  
- Use engaging tone  
- Avoid repetition  
- Match audience level  

---

## 🧪 Example

### Input:
```json
{
  "title": "Best AI Tools for Students",
  "audience": "Students"
}
```

### Output (Simplified):

**Hook:**  
"Are you wasting hours on tasks AI can do in seconds?"

**Intro:**  
"In this video, we’ll explore the best AI tools for students..."

**Main Content:**  
1. Tool #1  
2. Tool #2  
3. Tool #3  

**CTA:**  
"Subscribe for more AI productivity tips!"

---

## ⚠️ Limitations

- Output quality depends on prompt tuning  
- May require minor edits for tone  
- Not optimized for specific niches (yet)  

---

## 🚀 Future Improvements

- Adjustable script length  
- Tone presets (viral, storytelling, etc.)  
- Export formats (PDF, teleprompter)  

---

## 🎯 Summary

The Script Generator transforms ideas into **ready-to-use video scripts**, making it one of the most powerful features in TubeForge.

---

**Next: Thumbnail Generator →**
