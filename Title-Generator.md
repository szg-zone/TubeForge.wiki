# 🏷 Title Generator

The **Title Generator** transforms a raw idea into multiple optimized, clickable YouTube titles.

It is the second step in the TubeForge workflow, building directly on ideas generated in the previous stage.

---

## 🎯 Purpose

- Convert ideas into high-performing titles  
- Improve click-through rate (CTR)  
- Provide multiple variations for selection  

---

## ⚙️ How It Works

1. User provides:
   - Idea (or uses one from Idea Generator)
   - Niche (optional)
   - Audience (optional)

2. Frontend sends request to:
```
POST /api/title
```

3. Backend:
   - Builds structured prompt
   - Sends request to NVIDIA AI
   - Receives optimized titles

4. Titles are displayed as selectable options

---

## 📥 Input Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| idea | String | ✅ | Base idea for title generation |
| niche | String | ❌ | Content category |
| audience | String | ❌ | Target audience |
| tone | String | ❌ | Style (e.g., casual, professional) |
| hookStyle | String | ❌ | Hook type (question, bold claim, list) |
| targetLength | String | ❌ | Short / Medium / Long |
| email | String | ❌ | For tracking usage |

---

## 📤 Output

- 5–7 title variations  
- Titles are:
  - Engaging  
  - Optimized for clicks  
  - Structured with hooks  

---

## 🔄 Workflow Integration

Each title includes a **"Use This Title"** option.

```
Idea → Title → Script → Thumbnail
```

Selecting a title sends it directly to the Script Generator.

---

## 🧠 AI Behavior

The AI is prompted to:
- Use proven YouTube title patterns  
- Include hooks (questions, numbers, curiosity)  
- Avoid repetition  
- Keep titles concise and impactful  

---

## 🧪 Example

### Input:
```json
{
  "idea": "AI tools for students",
  "audience": "Students"
}
```

### Output:
- “10 AI Tools Every Student Should Use in 2026”
- “Are You Using the Right AI Tools for Studying?”
- “Top AI Tools That Will Save You Hours as a Student”

---

## ⚠️ Limitations

- Titles may vary across requests  
- Depends on AI quality and prompt tuning  
- No built-in SEO scoring (yet)  

---

## 🚀 Future Improvements

- SEO keyword optimization  
- Performance scoring (CTR prediction)  
- A/B testing suggestions  

---

## 🎯 Summary

The Title Generator bridges the gap between **idea and execution**, turning concepts into compelling, clickable content.

---

**Next: Script Generator →**
