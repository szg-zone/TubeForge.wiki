# 🖼 Thumbnail Generator

The **Thumbnail Generator** creates a detailed, actionable **thumbnail brief** from a video title or idea.

It helps creators (or designers) quickly understand **what to design** for maximum click-through rate (CTR).

---

## 🎯 Purpose

- Turn titles into visual concepts  
- Improve click-through rate (CTR)  
- Provide design-ready guidance  

---

## ⚙️ How It Works

1. User provides:
   - Title (or idea)
   - Topic (optional)

2. Frontend sends request to:
```
POST /api/thumbnail
```

3. Backend:
   - Builds a structured prompt  
   - Sends request to NVIDIA AI  
   - Receives thumbnail brief  

4. Output is displayed in sections

---

## 📥 Input Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| title | String | ❌ | Video title |
| idea | String | ❌ | Base idea |
| topic | String | ❌ | Content category |
| sourceType | String | ❌ | "title" or "idea" |
| email | String | ❌ | Usage tracking |

---

## 📤 Output Structure

The thumbnail brief includes:

- **Headline Text**  
- **Background Concept**  
- **Subject / Pose Suggestion**  
- **Color Palette (hex codes)**  
- **Style Direction**  
- **What to Avoid**

---

## 🔄 Workflow Integration

```
Idea → Title → Script → Thumbnail → Image
```

- Uses title or idea as input  
- Output can be used in design tools (Canva, Photoshop)

---

## 🧠 AI Behavior

The AI is guided to:
- Focus on high-CTR design patterns  
- Suggest bold and clear visuals  
- Avoid clutter  
- Provide actionable design instructions  

---

## 🧪 Example

### Input:
```json
{
  "title": "Best AI Tools for Students"
}
```

### Output (Simplified):

- **Text:** "BEST AI TOOLS"
- **Background:** Bright contrasting gradient  
- **Subject:** Student looking surprised  
- **Colors:** #FF2D2D, #FFFFFF, #000000  
- **Style:** Bold, high contrast  
- **Avoid:** Too much text  

---

## ⚠️ Limitations

- Does not generate actual images (use Image Generator)  
- Output depends on prompt quality  
- May require manual refinement  

---

## 🚀 Future Improvements

- Direct Canva export  
- Thumbnail templates  
- A/B testing suggestions  

---

## 🎯 Summary

The Thumbnail Generator bridges the gap between **script and visuals**, helping users design thumbnails that attract clicks.

---

**Next: Image Generator →**
