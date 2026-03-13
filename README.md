# Claude Code Skills

80+ reusable skill files for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — Anthropic's CLI coding agent.

Skills are structured markdown files that give Claude Code domain-specific instructions, workflows, and checklists. When you say a trigger phrase (like "create a prd" or "design review"), Claude follows the skill's playbook instead of improvising.

## What's Inside

| Folder | Skills | What It Covers |
|--------|--------|---------------|
| `marketing/` | 25 | CRO, SEO, copywriting, pricing, ads, email sequences, launch strategy |
| `development/` | 13 | Code review, TDD, design systems, git workflow, flowcharts, UI mockups |
| `creative/` | 7 | Frontend design (anti-AI-slop), image generation, video, book editing |
| `content/` | 6 | Research, brainstorming, article extraction, meeting analysis, genealogy |
| `business/` | 5 | Marketing plans, competitive analysis, lead research, brand, domains |
| `documents/` | 5 | PDF, XLSX, DOCX, PPTX processing, markdown-to-EPUB |
| `productivity/` | 5 | File organization, invoices, session notes, prioritization, kaizen |
| `security/` | 4 | Security review, threat hunting, forensics, metadata extraction |
| `projects/` | 4 | Project-specific skills (examples — customize for your own projects) |
| `planning/` | 3 | PRDs, progress tracking, compound engineering methodology |
| `data-analysis/` | 2 | CSV analysis, data transformation |
| `writing/` | 1 | Weekly newsletter/blog generation |

**`SKILL-INDEX.md`** is the master lookup table — every skill listed with trigger phrases and file paths.

## How to Use

### 1. Copy skills into your project

```bash
# Clone this repo
git clone https://github.com/realjbmangum/claude-skills.git

# Copy the skills folder into your project
cp -r claude-skills/ your-project/skills/
```

### 2. Tell Claude Code about them

Add this to your project's `CLAUDE.md`:

```markdown
## Skills

Skills are reusable instruction sets in `skills/`.
See `skills/SKILL-INDEX.md` for the full catalog with trigger phrases.

When using any skill, announce: "**Using skill: [skill-name]**"
```

### 3. Use trigger phrases

```
> create a prd for user authentication
> design review
> optimize this page for conversions
> security review
> brainstorm marketing ideas
```

Claude reads the skill file and follows its structured instructions.

## Highlights

- **Marketing skills** — Adopted from [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (MIT). Covers the full growth stack: CRO, SEO, paid ads, email, pricing, launches.
- **Frontend design** — Anti-AI-slop design system adapted from [Anthropic's official frontend-design plugin](https://github.com/anthropics/claude-code/tree/main/plugins/frontend-design). Includes font pairings, color palettes, layout patterns, and a shipping checklist.
- **Compound engineering** — A methodology for making each unit of work compound into the next: Plan (40%) → Work (20%) → Review (20%) → Compound (20%).

## Customization

These skills are meant to be forked and adapted. Some tips:

- **Edit freely** — Each `.md` file is self-contained. Change instructions, add steps, remove what doesn't apply.
- **Add your own** — Create a new `.md` file in the appropriate folder and add an entry to `SKILL-INDEX.md`.
- **Project skills** — The `projects/` folder has examples of project-specific skills. Replace these with your own.
- **Stack-specific** — Some skills reference Astro + Tailwind + Cloudflare. Swap in your own stack.

## License

MIT
