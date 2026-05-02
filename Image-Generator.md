# 🖼 Image Generator

The **Image Generator** creates actual visuals from text prompts using AI.

It is the final step in the TubeForge pipeline, turning ideas and thumbnail briefs into usable images.

---

## 🎯 Purpose

- Generate custom visuals instantly  
- Support thumbnail creation  
- Reduce dependency on external design tools  

---

## ⚙️ How It Works

1. User provides:
   - Prompt (description of image)
   - Optional dimensions

2. Frontend sends request to:
```
POST /api/image/generate
```

3. Backend / Frontend:
   - Sends request to Picsart API  
   - Waits for image generation  

4. Image URL is returned and displayed

---

## 📥 Input Fields

| Field | Type | Required | Description |
|------|------|----------|-------------|
| prompt | String | ✅ | Description of image |
| model | String | ❌ | Image model (default: flux) |
| width | Number | ❌ | Image width |
| height | Number | ❌ | Image height |

---

## 📤 Output

- Generated image  
- Downloadable / usable in UI  
- Based on input prompt  

---

## 🔄 Workflow Integration

```
Idea → Title → Script → Thumbnail → Image
```

- Takes input from Thumbnail Generator  
- Converts concept into actual visual  

---

## 🧠 AI Behavior

The AI is guided to:
- Follow prompt closely  
- Generate high-quality visuals  
- Maintain consistency with theme  

---

## 🧪 Example

### Input:
```json
{
  "prompt": "A futuristic AI student workspace with neon lights",
  "width": 1024,
  "height": 1024
}
```

### Output:
- Generated image matching the description  

---

## ⚠️ Limitations

- Depends on external API (Picsart)  
- May take a few seconds  
- Results may vary slightly  

---

## 🚀 Future Improvements

- Multiple image variations  
- Style presets  
- Direct thumbnail export  

---

## 🎯 Summary

The Image Generator turns concepts into **real visuals**, completing the TubeForge content creation pipeline.

---

**Next: Membership System →**
