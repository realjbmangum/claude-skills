# AI Image Generation (Google AI Studio)

> Generate images using Google's Imagen 3.0 via AI Studio API. Use for hero images, section backgrounds, OG cards, product mockups, illustrations, and any visual asset needed for sites and apps.

**Trigger:** "generate an image", "create an image", "AI image", "generate hero image", "make a background image"

---

## Setup

### API Key
Get a key from: https://aistudio.google.com/app/apikey

```bash
export GOOGLE_AI_STUDIO_KEY="your-key-here"
```

### Script Location
```
/Users/jbm/new-project/scripts/generate-image.cjs
```

---

## Quick Usage

### Single Image
```bash
node scripts/generate-image.cjs \
  --prompt "Abstract geometric shapes, electric blue on dark background, minimal, 4k" \
  --output public/images/hero.png
```

### With Options
```bash
node scripts/generate-image.cjs \
  --prompt "Your prompt here" \
  --output public/images/name.png \
  --aspect 16:9 \
  --negative "text, watermarks, blurry" \
  --count 1
```

### Batch Mode (from JSON file)
```bash
node scripts/generate-image.cjs --batch prompts.json --outdir public/images/
```

Where `prompts.json` is:
```json
[
  { "name": "hero", "prompt": "Abstract tech background...", "aspect": "16:9" },
  { "name": "about", "prompt": "Professional portrait...", "aspect": "1:1" },
  { "name": "og-card", "prompt": "Brand visual...", "aspect": "1200:630" }
]
```

---

## API Reference

### Endpoint
```
POST https://generativelanguage.googleapis.com/v1beta/models/imagen-3.0-generate-002:predict?key=API_KEY
```

### Request Body
```json
{
  "instances": [{ "prompt": "your prompt" }],
  "parameters": {
    "sampleCount": 1,
    "aspectRatio": "16:9",
    "negativePrompt": "text, watermarks, blurry, low quality"
  }
}
```

### Aspect Ratios
| Ratio | Use Case |
|-------|----------|
| `1:1` | Profile pics, avatars, social square |
| `16:9` | Hero images, OG cards, video thumbnails |
| `9:16` | Stories, mobile backgrounds |
| `4:3` | Blog images, product shots |
| `3:4` | Pinterest, portrait layouts |

### Rate Limits
- Free tier: ~50 images/day (check dashboard)
- Add 2-3 second delays between batch requests
- Retry on 429 with exponential backoff

---

## Prompt Engineering

### Structure
```
[Subject] + [Style/Medium] + [Color/Mood] + [Composition] + [Quality]
```

### Good Prompt Examples

**Tech/Modern:**
```
Abstract flowing gradient mesh, electric blue and violet on deep black background,
smooth curves, minimalist, digital art, ultra clean, 4k resolution
```

**Product Mockup:**
```
Smartphone displaying a mobile app dashboard on a minimal desk setup,
soft studio lighting, shallow depth of field, professional product photography
```

**Illustration:**
```
Isometric illustration of a small business storefront with warm lighting,
flat design, vector art style, vibrant colors, clean lines
```

**Abstract Background:**
```
Geometric pattern of interconnected nodes and lines, dark navy background
with glowing cyan accents, circuit board aesthetic, digital network visualization
```

**Lifestyle:**
```
Small business owner answering phone in a modern workshop, natural lighting,
warm tones, candid moment, professional photography style
```

### Negative Prompts (Common)
```
text, watermarks, logos, blurry, low quality, distorted, deformed,
ugly, duplicate, cropped, worst quality, jpeg artifacts
```

### Style Modifiers by Design Vibe

| Vibe | Style Keywords |
|------|---------------|
| Tech Minimal | "clean, minimal, geometric, monochrome, sharp lines, digital" |
| Dark Futuristic | "neon, cyberpunk, dark atmosphere, glowing, electric, sci-fi" |
| Bold & Graphic | "bold colors, flat design, editorial, vibrant, graphic art" |
| Warm Modern | "warm tones, soft lighting, organic shapes, friendly, cozy" |

---

## Integration with Design System Builder

When the Design System Builder skill identifies image needs, use this skill to generate them:

1. **Hero images** — Match the chosen vibe and color palette
2. **Section backgrounds** — Subtle textures or patterns
3. **OG/Social cards** — 1200x630 branded visuals
4. **Testimonial avatars** — Professional headshots
5. **Feature illustrations** — Icon-style or abstract visuals

### Workflow
1. Design System Builder determines the visual style
2. This skill generates prompts tuned to that style
3. Run the generation script
4. Place images in `public/images/generated/`
5. Reference in Astro components

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| `401 Unauthorized` | Check `GOOGLE_AI_STUDIO_KEY` is set and valid |
| `429 Too Many Requests` | Wait and retry. Free tier has daily limits. |
| `400 Bad Request` | Prompt may contain blocked content. Rephrase. |
| `Empty response` | Prompt may be too vague. Add more detail. |
| `ENOENT` on output | Create the output directory first |

---

*Last updated: February 2026*
