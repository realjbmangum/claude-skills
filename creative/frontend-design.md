# Frontend Design

> Generate distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics. Adapted from [Anthropic's official frontend-design plugin](https://github.com/anthropics/claude-code/tree/main/plugins/frontend-design).

**Trigger:** "frontend design", "design this page", "make this look good", "anti-slop", "distinctive UI"

---

## When This Skill Activates

Use this skill when building or redesigning:
- Landing pages, homepages, hero sections
- Marketing pages (pricing, features, about)
- Dashboard UIs, admin panels
- Directory listing pages, detail pages
- Any user-facing component or page

**This skill complements (does not replace):**
- `design-system-builder` — Use that for full design system interviews. Use *this* for page-level execution.
- `astro-ui-patterns` — Use that for animation/loading snippets. Use *this* for overall design direction.

---

## The Core Problem

Claude defaults to safe, generic choices without explicit guidance:
- Inter/Roboto/Arial fonts
- Purple gradients on white backgrounds
- Predictable card grids with rounded corners
- Same spacing, same shadows, same everything

This skill forces intentional, distinctive design decisions on every build.

---

## Step 1: Design Thinking (Before Any Code)

Before writing a single line, answer these four questions:

1. **Purpose** — What problem does this interface solve? Who uses it?
2. **Tone** — Pick a clear aesthetic direction (see palette below). Commit fully.
3. **Constraints** — Astro + Tailwind. Mobile-first. Static-first. Fast.
4. **Differentiation** — What's the ONE thing someone will remember about this page?

### Aesthetic Directions (Pick One, Commit Fully)

Choose from these — or blend two. Never default to "clean and modern" without specifics.

| Direction | Feels Like | Reference Sites |
|-----------|-----------|-----------------|
| **Brutally Minimal** | Stripped to essentials, stark, confident | Craigslist, HN, motherfuckingwebsite |
| **Dark Futuristic** | Neon accents, glow, glassmorphism | Raycast, Linear, Vercel |
| **Bold Editorial** | Large type, color blocks, magazine layout | Pitch, The Pudding, Bloomberg |
| **Warm & Organic** | Soft colors, rounded, friendly | Mailchimp, Notion, Basecamp |
| **Luxury Refined** | Serif headings, generous space, restrained color | Stripe, Apple, Aesop |
| **Retro-Futuristic** | Monospace, terminal vibes, hacker aesthetic | Warp, Fig, Ghostty |
| **Playful & Toy-like** | Bright primaries, chunky shapes, personality | Duolingo, Figma |
| **Industrial Utilitarian** | Raw, functional, exposed structure | Cargo, Are.na |

---

## Step 2: Typography (Never Generic)

### Banned Fonts
Never use these as primary choices: Inter, Roboto, Arial, Open Sans, Lato, system-ui defaults.

### Distinctive Font Pairings (Google Fonts)

Pick a **display font** (headings) + **body font** (text). High contrast = interesting.

| Pairing | Display | Body | Vibe |
|---------|---------|------|------|
| **Techy Bold** | Syne (700-800) | DM Sans (400-500) | Startup energy, modern |
| **Editorial** | Fraunces (700-900) | Source Sans 3 (400) | Magazine, sophisticated |
| **Geometric** | Clash Display* or Space Grotesk (700) | Outfit (400-500) | Sharp, futuristic |
| **Luxury** | Playfair Display (700) | Crimson Pro (400) | Premium, refined |
| **Raw/Hacker** | JetBrains Mono (700) | IBM Plex Sans (400) | Developer, utilitarian |
| **Distinctive** | Bricolage Grotesque (700) | Newsreader (400) | Unique, editorial |
| **Warm Modern** | Cabinet Grotesk* or Satoshi* (700) | DM Sans (400) | Friendly, polished |

*\*Requires self-hosting or Fontshare — not on Google Fonts*

### Typography Rules

- **Size jumps of 3x+**, not 1.5x. Hero text should feel oversized.
- **Weight extremes**: 100-200 vs 800-900. Not 400 vs 600.
- Use `clamp()` for fluid type: `font-size: clamp(2rem, 5vw, 4rem)`
- One accent font max. Two fonts total is ideal.

### Astro Implementation

```astro
---
// BaseLayout.astro - add to <head>
---
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=DM+Sans:wght@400;500;600&display=swap" rel="stylesheet">
```

```js
// tailwind.config.mjs
export default {
  theme: {
    extend: {
      fontFamily: {
        display: ['Syne', 'sans-serif'],
        body: ['DM Sans', 'sans-serif'],
      },
    },
  },
}
```

---

## Step 3: Color & Theme

### Rules

- **Dominant color + sharp accent** outperforms evenly-distributed palettes.
- Use CSS variables for consistency (Tailwind `extend.colors` works).
- Commit to light OR dark. "Both" is a design-system-builder conversation.
- Draw from the aesthetic direction, not random preference.

### Palette Starters (Customize, Don't Copy)

**Midnight Electric** (Dark Futuristic)
```
Base: #0A0A0F | Surface: #14141F | Border: #1E1E2E
Text: #F0F0F5 | Muted: #8888AA
Accent: #00D4FF | Accent2: #FF3366
```

**Warm Earth** (Organic/Luxury)
```
Base: #FFFBF5 | Surface: #F5EDE0 | Border: #E0D5C5
Text: #2A2118 | Muted: #8B7355
Accent: #C2410C | Accent2: #166534
```

**Ink & Paper** (Editorial)
```
Base: #FAFAF8 | Surface: #F0EDE8 | Border: #D4CFC5
Text: #1A1A1A | Muted: #6B6B6B
Accent: #E63946 | Accent2: #1D3557
```

**Neon Terminal** (Retro-Futuristic)
```
Base: #0D1117 | Surface: #161B22 | Border: #21262D
Text: #C9D1D9 | Muted: #8B949E
Accent: #39D353 | Accent2: #F0883E
```

---

## Step 4: Spatial Composition & Layout

### Break the Grid

- **Asymmetry** — 40/60 or 30/70 splits instead of 50/50.
- **Overlap** — Elements that break their containers (negative margins, absolute positioning).
- **Generous negative space** — Let sections breathe. `py-20 md:py-32` minimum for major sections.
- **Diagonal flow** — Use `clip-path` or `transform: skewY()` for angled section dividers.
- **Full-bleed moments** — Some sections break the max-width container for impact.

### Mobile-First (Non-Negotiable)

Everything must work at 320px first. Use Tailwind's responsive prefixes to add complexity:
```
text-3xl md:text-5xl lg:text-7xl
grid-cols-1 md:grid-cols-2 lg:grid-cols-3
px-4 md:px-8 lg:px-16
```

---

## Step 5: Backgrounds & Atmosphere

**Never default to solid white or solid dark.** Create depth with:

### CSS Gradient Meshes
```css
background:
  radial-gradient(ellipse at 20% 50%, rgba(var(--accent-rgb), 0.15) 0%, transparent 50%),
  radial-gradient(ellipse at 80% 20%, rgba(var(--accent2-rgb), 0.1) 0%, transparent 50%),
  var(--base-color);
```

### Noise/Grain Texture
```css
/* Subtle grain overlay */
.grain::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none;
  z-index: 1;
}
```

### Geometric Patterns (Dot Grid)
```css
background-image: radial-gradient(circle, #00000008 1px, transparent 1px);
background-size: 24px 24px;
```

---

## Step 6: Motion & Micro-Interactions

### Priority: One Great Moment > Many Small Ones

Focus on **page load orchestration** — staggered reveals create more impact than scattered hover effects.

```css
/* Staggered entrance */
.reveal { opacity: 0; transform: translateY(20px); }
.reveal.visible {
  animation: revealUp 0.6s ease forwards;
}
.reveal.visible:nth-child(2) { animation-delay: 0.1s; }
.reveal.visible:nth-child(3) { animation-delay: 0.2s; }
.reveal.visible:nth-child(4) { animation-delay: 0.3s; }

@keyframes revealUp {
  to { opacity: 1; transform: translateY(0); }
}
```

### Scroll Triggers (Astro-Compatible)
```html
<script>
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) entry.target.classList.add('visible');
    });
  }, { threshold: 0.1 });
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
</script>
```

### Hover States That Surprise
```css
/* Card with border glow */
.card {
  transition: box-shadow 0.3s ease, transform 0.3s ease;
  border: 1px solid transparent;
}
.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 0 20px rgba(var(--accent-rgb), 0.15);
  border-color: rgba(var(--accent-rgb), 0.3);
}
```

### Reduced Motion (Required)
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Anti-Slop Checklist

Before shipping any page, verify:

- [ ] **Font** — Is it distinctive? Would someone notice the typography?
- [ ] **Color** — Is there a dominant + accent relationship? Not evenly spread?
- [ ] **Layout** — Is there at least one asymmetric or unexpected layout choice?
- [ ] **Background** — Is it more than a flat solid color?
- [ ] **Motion** — Is there at least one orchestrated entrance animation?
- [ ] **Spacing** — Do major sections have generous breathing room?
- [ ] **Mobile** — Does it look intentional at 375px, not just "stacked"?
- [ ] **Memorable** — Can you name the ONE thing that makes this page distinctive?

If any answer is "no," iterate before shipping.

---

## Quick Reference: Astro + Tailwind Patterns

### Hero Section (Bold)
```astro
<section class="relative min-h-[70vh] flex items-center overflow-hidden">
  <!-- Gradient background -->
  <div class="absolute inset-0 bg-gradient-to-br from-slate-950 via-slate-900 to-indigo-950"></div>
  <!-- Grain overlay -->
  <div class="absolute inset-0 grain"></div>
  <!-- Content -->
  <div class="relative z-10 max-w-5xl mx-auto px-4 md:px-8">
    <h1 class="font-display text-4xl md:text-6xl lg:text-8xl font-800 tracking-tight text-white">
      Headline That<br/>
      <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500">
        Commands Attention
      </span>
    </h1>
    <p class="mt-6 text-lg md:text-xl text-slate-400 max-w-2xl">
      Subtext that earns the click. Specific, benefit-driven, human.
    </p>
    <div class="mt-8 flex flex-col sm:flex-row gap-4">
      <a href="#" class="btn-primary">Primary CTA</a>
      <a href="#" class="btn-ghost">Secondary CTA</a>
    </div>
  </div>
</section>
```

### Feature Card (Elevated)
```astro
<div class="group relative p-6 md:p-8 rounded-2xl bg-white/5 border border-white/10 backdrop-blur-sm
            transition-all duration-300 hover:bg-white/10 hover:border-white/20 hover:-translate-y-1">
  <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-500 to-blue-600 flex items-center justify-center mb-4">
    <!-- Icon -->
  </div>
  <h3 class="font-display text-xl font-700 text-white mb-2">Feature Name</h3>
  <p class="text-slate-400 leading-relaxed">Description that's specific, not generic filler.</p>
</div>
```

---

## Integration with Other Skills

| When you need... | Use this skill + ... |
|------------------|---------------------|
| Full design system from scratch | `design-system-builder` first, then this for execution |
| Animation/loading snippets | `astro-ui-patterns` for copy-paste patterns |
| Hero/section images | `google-ai-image-gen` matched to your aesthetic direction |
| Page conversion optimization | `page-cro` after visual design is done |
| Marketing copy for the page | `copywriting` for the words, this for the wrapper |

---

*Adapted from [Anthropic's Frontend Design Plugin](https://github.com/anthropics/claude-code/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md) and [Frontend Aesthetics Cookbook](https://github.com/anthropics/claude-cookbooks/blob/main/coding/prompting_for_frontend_aesthetics.ipynb) for the Astro + Tailwind + Cloudflare stack.*

*Last updated: February 2026*
