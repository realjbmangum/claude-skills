# Design System Builder

> Interactive interview skill that builds a complete Astro + Tailwind design system from scratch. Presents genuinely different aesthetic options with real examples, then outputs a ready-to-use Tailwind config, CSS, and component patterns.

**Trigger:** "design system", "design interview", "build a design system", "style this site", "pick a design style"

---

## How This Skill Works

This is a **multi-step interview**. Walk through each dimension one at a time. For each dimension:

1. Present 4 options with descriptions and real-world examples
2. Show a brief code preview of what each option produces
3. Ask the user to pick one (or remix elements)
4. Track choices in a running "Design Token Sheet"

After all dimensions are complete, generate the full output files.

**IMPORTANT: Do NOT default to warm/corporate/traditional looks. Present genuinely diverse options. Brian's feedback: "everything you build looks the same."**

---

## Interview Dimensions (in order)

### 1. Overall Vibe

Present these 4 aesthetics. Describe each vividly.

**A. Tech Minimal**
- Clean, spacious, monochrome with one accent color
- Lots of whitespace, sharp lines, subtle shadows
- Think: Linear, Vercel, Stripe
- Feels: Premium, focused, no-nonsense
- Key traits: Single accent color, generous padding, thin borders, mono fonts for code

**B. Dark Futuristic**
- Dark backgrounds, neon/electric accents, glowing edges
- Gradient meshes, blur effects, animated particles
- Think: GitHub Universe, Figma Config, Raycast
- Feels: Cutting-edge, developer-friendly, bold
- Key traits: Dark base (#0A0A0B), neon accents, glassmorphism cards, glow effects

**C. Bold & Graphic**
- Strong color blocks, oversized typography, asymmetric layouts
- Visible grid, mixed media, editorial feel
- Think: Pitch, Notion, Framer
- Feels: Creative, confident, memorable
- Key traits: Large type scales, color blocking, mixed serif/sans, visible structure

**D. Warm Modern**
- Soft colors, rounded corners, friendly feel
- Subtle gradients, organic shapes, approachable
- Think: Slack, Mailchimp, Basecamp
- Feels: Human, trustworthy, approachable
- Key traits: Warm neutrals, rounded UI, friendly copy, illustration-heavy

---

### 2. Color Strategy

Present 4 palettes. Include exact hex values.

**A. Monochrome + Electric Accent**
```
Base:    #0A0A0B (near-black)
Surface: #18181B (zinc-900)
Border:  #27272A (zinc-800)
Text:    #FAFAFA (zinc-50)
Muted:   #A1A1AA (zinc-400)
Accent:  #3B82F6 (electric blue)
Accent2: #60A5FA (light blue)
Success: #22C55E
Error:   #EF4444
```

**B. Deep Navy + Vibrant Gradient**
```
Base:    #020617 (slate-950)
Surface: #0F172A (slate-900)
Border:  #1E293B (slate-800)
Text:    #F8FAFC (slate-50)
Muted:   #94A3B8 (slate-400)
Accent:  linear-gradient(135deg, #6366F1, #EC4899)
         (indigo → pink gradient for buttons/highlights)
Success: #34D399
Error:   #F87171
```

**C. Light + Bold Color Blocks**
```
Base:    #FFFFFF (white)
Surface: #F9FAFB (gray-50)
Border:  #E5E7EB (gray-200)
Text:    #111827 (gray-900)
Muted:   #6B7280 (gray-500)
Primary: #4F46E5 (indigo-600)
Accent:  #F59E0B (amber-500)
Pop:     #EC4899 (pink-500) — used sparingly for CTAs
Success: #10B981
Error:   #EF4444
```

**D. Earth Tones + Warm Accents**
```
Base:    #FFFBF5 (warm white)
Surface: #FEF3E2 (warm cream)
Border:  #E8DCC8 (warm tan)
Text:    #2D2417 (warm brown-black)
Muted:   #8B7355 (brown-gray)
Primary: #C2410C (burnt orange)
Accent:  #166534 (forest green)
Success: #22C55E
Error:   #DC2626
```

**Custom option:** "Pick a primary color and I'll generate a full palette around it."

---

### 3. Typography

Present 4 pairings. Include Google Fonts links.

**A. Modern Tech** — Inter + JetBrains Mono
```
Headings: Inter (700, 800) — clean geometric sans
Body:     Inter (400, 500) — highly legible
Code:     JetBrains Mono — developer feel
Scale:    text-sm=14, text-base=16, text-lg=18, text-xl=20,
          text-2xl=24, text-3xl=30, text-4xl=36, text-5xl=48
Vibe:     Clean, technical, Vercel-like
```

**B. Bold Editorial** — Space Grotesk + Cabinet Grotesk
```
Headings: Space Grotesk (700) — distinctive, geometric, techy
Body:     Cabinet Grotesk (400, 500) — modern, readable
Code:     Fira Code — ligatures for code blocks
Scale:    text-sm=14, text-base=16, text-lg=18, text-xl=22,
          text-2xl=28, text-3xl=36, text-4xl=48, text-5xl=64
Vibe:     Bold, startup-y, Pitch/Linear energy
```

**C. Sophisticated Mix** — Playfair Display + DM Sans
```
Headings: Playfair Display (700, 800) — elegant serif with personality
Body:     DM Sans (400, 500) — clean modern sans
Code:     IBM Plex Mono — refined monospace
Scale:    text-sm=14, text-base=16, text-lg=18, text-xl=20,
          text-2xl=26, text-3xl=34, text-4xl=44, text-5xl=56
Vibe:     Premium, magazine feel, high-end SaaS
```

**D. Geometric & Clean** — Sora + Outfit
```
Headings: Sora (600, 700) — futuristic geometric
Body:     Outfit (400, 500) — geometric but warm
Code:     Source Code Pro — clean monospace
Scale:    text-sm=14, text-base=16, text-lg=18, text-xl=20,
          text-2xl=24, text-3xl=30, text-4xl=40, text-5xl=52
Vibe:     Modern startup, friendly but sharp
```

---

### 4. Layout & Spacing

Present 4 layout philosophies.

**A. Breathing Room (Generous)**
- Max-width: 1200px
- Section padding: py-24 md:py-32
- Component gap: gap-8 md:gap-12
- Card padding: p-8 md:p-10
- Grid: 12-column with wide gutters
- Feels: Premium, spacious, editorial

**B. Tight & Dense (Information-Rich)**
- Max-width: 1400px
- Section padding: py-12 md:py-16
- Component gap: gap-4 md:gap-6
- Card padding: p-4 md:p-6
- Grid: 12-column with tight gutters
- Feels: Dashboard-like, data-dense, efficient

**C. Full-Width Cinematic**
- Max-width: none (full bleed sections, contained text)
- Section padding: py-20 md:py-28
- Text max-width: 680px (centered)
- Large images/videos: full viewport width
- Feels: Immersive, visual, Apple-like

**D. Asymmetric / Offset**
- Max-width: 1280px
- Content frequently off-center
- Mixed column widths (40/60, 30/70 splits)
- Section padding: py-16 md:py-24
- Feels: Creative, editorial, unexpected

---

### 5. Hero Section Style

Present 4 hero patterns.

**A. Centered Statement**
```
[                                                    ]
[                                                    ]
[              Large Headline (48-72px)               ]
[              Subtext (18-20px, muted)               ]
[          [ Primary CTA ]  [ Secondary CTA ]         ]
[                                                    ]
[                                                    ]
```
- Gradient or solid bg. No image. Typography does the work.
- Example: Linear, Vercel

**B. Split Screen (Text + Visual)**
```
[                    |                    ]
[   Headline         |    Product image   ]
[   Subtext          |    or mockup       ]
[   [CTA] [CTA]     |                    ]
[                    |                    ]
```
- Left text, right visual. Classic SaaS layout.
- Example: Stripe, Intercom

**C. Full-Screen Video/Image Background**
```
[████████████████████████████████████████]
[████████ Background Image/Video ████████]
[████████                        ████████]
[████████   Headline (overlay)   ████████]
[████████   [ CTA Button ]      ████████]
[████████████████████████████████████████]
```
- Dark overlay on media. Cinematic feel.
- Example: Apple, Tesla

**D. Animated / Interactive**
```
[                                        ]
[   Headline         [ 3D/Canvas/       ]
[   Subtext           Animated           ]
[   [CTA]             Element ]          ]
[                                        ]
```
- Includes animated SVG, Three.js scene, or CSS animation
- Example: Lottie, Spline, custom CSS
- Note: Heavier to implement but visually striking

---

### 6. Component Style (Cards, Buttons, Forms)

Present 4 component aesthetics.

**A. Flat & Minimal**
- Cards: No shadow, thin 1px border, subtle hover (border color change)
- Buttons: Solid fill, no shadow, slight scale on hover
- Inputs: Bottom border only, no background
- Radius: rounded-md (6px) or rounded-none (0)
- Example: Linear, Notion

**B. Elevated & Soft**
- Cards: Medium shadow, slight border, lift on hover
- Buttons: Shadow, rounded-lg, press effect on active
- Inputs: Rounded, light bg, focus ring
- Radius: rounded-xl (12px) to rounded-2xl (16px)
- Example: Stripe, Tailwind UI

**C. Glassmorphic**
- Cards: Semi-transparent bg (bg-white/10), backdrop-blur, subtle border
- Buttons: Frosted glass effect, glowing border on hover
- Inputs: Glass effect, subtle glow on focus
- Radius: rounded-xl (12px)
- Requires: Dark or gradient background to show through
- Example: Apple Vision Pro, macOS widgets

**D. Brutalist / Raw**
- Cards: Thick borders (2-4px), no border-radius, offset shadows
- Buttons: Solid bg, thick border, no transition, cursor changes
- Inputs: Thick border, monospace text
- Radius: rounded-none (0)
- Example: Craigslist-chic, indie web, some agency sites

---

### 7. Animation & Motion

Present 4 animation levels.

**A. Minimal / Subtle**
- Page transitions: None or simple crossfade
- Scroll: No scroll animations
- Hover: Color change only, maybe border highlight
- Loading: Simple spinner
- Performance: Fastest, lightest
- CSS only: `transition: color 0.15s ease`

**B. Smooth & Polished**
- Page transitions: Fade + slide via View Transitions API
- Scroll: Fade-up on intersect (IntersectionObserver)
- Hover: Lift + shadow on cards, scale on buttons
- Loading: Skeleton loaders
- CSS + minimal JS

**C. Cinematic & Rich**
- Page transitions: Smooth morph transitions (View Transitions)
- Scroll: Staggered reveals, parallax on images, counter animations
- Hover: Magnetic effect on buttons, tilt on cards
- Loading: Progress bar + skeleton
- Requires: More JS, careful performance testing

**D. Experimental / Dynamic**
- Cursor effects, 3D transforms, canvas backgrounds
- Mouse-following gradients, particle systems
- Scroll-linked animations with `scroll-timeline`
- Micro-interactions on every element
- Heavy: Requires optimization and `prefers-reduced-motion` fallbacks

---

### 8. Image & Media Strategy

Present 4 approaches. Integrate with the `google-ai-image-gen` skill.

**A. Photography-Heavy**
- Real photos as hero, section bg, testimonials
- Consistent filter/treatment (B&W, duotone, warm overlay)
- Generate with AI: Product mockups, lifestyle shots, team portraits
- CSS treatment: `object-fit: cover`, subtle overlay gradients

**B. Illustration / Abstract**
- Custom illustrations or abstract shapes as visuals
- AI-generated: Abstract patterns, geometric art, icon illustrations
- CSS shapes and gradients for decoration
- No real photography — all generated or designed

**C. Minimal / Text-First**
- Almost no images. Typography and whitespace do the work.
- Occasional icon or simple SVG
- AI-generated: Only for OG images and social cards
- Fastest loading, most accessible

**D. Mixed Media**
- Combine photos, illustrations, and video
- AI-generated: Hero images, section backgrounds, product mockups
- Video embeds or autoplay background clips
- Rich visual experience

---

### 9. Dark Mode

Present 3 options.

**A. Dark Only**
- Single dark theme. No toggle.
- All colors designed for dark backgrounds
- Simpler to build, bold statement

**B. Light Only**
- Single light theme. No toggle.
- Classic, accessible, print-friendly

**C. Both (with toggle)**
- CSS custom properties for theme switching
- `prefers-color-scheme` media query for auto-detection
- Toggle component in nav
- Requires: All colors defined as CSS variables
- More work but maximum flexibility

---

### 10. Special Effects & Extras

Present as a checklist — user picks 0 or more.

- [ ] **Gradient mesh backgrounds** — Animated color blobs behind sections
- [ ] **Noise/grain texture** — Subtle noise overlay for depth (`background-image: url(noise.svg)`)
- [ ] **Custom cursor** — Branded cursor on desktop
- [ ] **Scroll progress bar** — Thin bar at top showing scroll position
- [ ] **Animated gradient text** — Headings with shifting gradient fill
- [ ] **Blob shapes** — Organic SVG blobs as section dividers
- [ ] **Grid/dot pattern** — Subtle grid pattern as section background
- [ ] **Glow effects** — Neon glow on hover/focus states
- [ ] **Magnetic buttons** — Buttons that follow cursor slightly before click
- [ ] **Typewriter effect** — Hero text types out letter by letter

---

## Output: Design Token Sheet

After the interview, compile all choices into a summary:

```markdown
## Design Token Sheet — [Project Name]

**Vibe:** [choice]
**Colors:** [palette name + hex values]
**Typography:** [pairing name + fonts]
**Layout:** [philosophy name + values]
**Hero:** [style name]
**Components:** [style name]
**Animation:** [level name]
**Images:** [strategy name]
**Dark Mode:** [choice]
**Extras:** [list of selected effects]
```

---

## Output: Generated Files

Generate these files based on interview answers:

### 1. `tailwind.config.mjs`

Full Tailwind config with:
- `colors` — full palette from interview
- `fontFamily` — heading, body, mono from interview
- `fontSize` — scale from interview
- `borderRadius` — from component style
- `boxShadow` — from component style
- `animation` and `keyframes` — from animation level
- `spacing` extension if needed
- `maxWidth` — from layout philosophy

### 2. `src/styles/global.css`

CSS with:
- `@tailwind` directives
- Google Fonts `@import` or `<link>` instructions
- CSS custom properties for theming (if dark mode toggle)
- Base element styles (headings, body, links)
- Component utility classes (`.btn-primary`, `.btn-secondary`, `.card`, etc.)
- Animation classes (`.reveal`, `.fade-in`, etc.)
- Special effects CSS (noise, gradients, glows)
- `prefers-reduced-motion` fallbacks

### 3. `src/data/design-tokens.json`

Machine-readable design tokens:
```json
{
  "vibe": "dark-futuristic",
  "colors": { ... },
  "fonts": { ... },
  "spacing": { ... },
  "effects": [ ... ]
}
```

### 4. Component patterns

Provide code snippets for key components styled to match:
- Hero section (matching chosen hero style)
- Card component
- Button variants (primary, secondary, ghost)
- Form inputs
- Section wrapper with background treatment
- Nav bar
- Footer

---

## Image Generation Integration

For any dimension that involves visuals (hero images, section backgrounds, OG images), offer to generate images using the **google-ai-image-gen** skill:

1. Describe what image is needed based on design choices
2. Generate a detailed prompt optimized for the chosen aesthetic
3. Run the image generation script
4. Place generated images in `public/images/generated/`

Example prompts by vibe:
- **Tech Minimal:** "Abstract geometric composition, cool blue tones on dark background, minimal lines and shapes, clean and modern, 4k"
- **Dark Futuristic:** "Futuristic abstract landscape, neon purple and cyan lights, dark atmosphere, digital art, cyberpunk aesthetic, 4k"
- **Bold & Graphic:** "Bold color blocks in indigo and pink, geometric shapes overlapping, editorial illustration style, flat design, vibrant"
- **Warm Modern:** "Soft warm gradient, organic shapes in peach and sage green, friendly illustration style, cozy atmosphere"

---

## Quick Start

If the user wants to skip the full interview, offer these presets:

**"Tech Startup"** — Tech Minimal vibe + Monochrome accent + Inter/JetBrains + Breathing Room + Centered Hero + Flat Minimal + Smooth Animation + Text-First + Dark Only
**"SaaS Premium"** — Bold Graphic vibe + Navy Gradient + Space Grotesk + Breathing Room + Split Screen + Elevated Soft + Smooth Animation + Mixed Media + Both modes
**"Agency Portfolio"** — Dark Futuristic vibe + Monochrome accent + Sora/Outfit + Cinematic Layout + Full-Screen Hero + Glassmorphic + Cinematic Animation + Photography + Dark Only
**"Local Business"** — Warm Modern vibe + Earth Tones + Playfair/DM Sans + Breathing Room + Split Screen + Elevated Soft + Minimal Animation + Photography + Light Only

---

*Last updated: February 2026*
