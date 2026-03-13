# Skill Index

Master reference for all available skills. Every skill has a standalone `.md` file — see the `**File:**` path on each entry.

---

## Planning & Methodology

### prd
**File:** `skills/planning/prd.md`
**Trigger:** "create a prd", "plan this feature", "write prd for"
**Instructions:**
1. Ask 3-5 clarifying questions with lettered options (A, B, C, D)
2. Wait for answers before proceeding
3. Generate structured PRD: Overview, Goals, Non-Goals, User Stories, Technical Considerations
4. Each user story must be completable in one session
5. Acceptance criteria must be specific and verifiable
6. Save to `/tasks/prd-[feature-name].md`

### progress-tracking
**File:** `skills/planning/progress-tracking.md`
**Trigger:** "initialize progress tracking", "update progress", "check progress"
**Instructions:**
1. Maintain `progress.txt` in project root
2. "Codebase Patterns" section at top - read this first each session
3. Session log entries: date, completed, files changed, learnings, decisions, next steps
4. Update after completing features, discovering patterns, or hitting gotchas
5. Focus on "why" not just "what" - capture context git doesn't

### compound-engineering
**File:** `skills/planning/compound-engineering.md`
**Trigger:** "compound engineering", "plan work review compound"
**Instructions:**
Follow the loop: Plan (40%) → Work (20%) → Review (20%) → Compound (20%)
- **Plan:** PRD for features, clarify scope for tasks, research existing patterns
- **Work:** Small incremental steps, continuous validation, stay focused
- **Review:** Run quality gates (design/code/security reviews)
- **Compound:** Update progress.txt, capture learnings in CLAUDE.md/AGENTS.md

---

## Document Processing

### pdf
**File:** `skills/documents/pdf.md`
**Trigger:** "use the pdf skill", working with PDF files
**Instructions:**
1. Use the Read tool to read PDF files directly (Claude Code supports this)
2. Extract text, tables, and structured data
3. For summaries: key points with page references
4. For data extraction: output as markdown tables or JSON
5. Note any images or charts that can't be extracted

### xlsx
**File:** `skills/documents/xlsx.md`
**Trigger:** "use the xlsx skill", working with spreadsheets
**Instructions:**
1. Read the spreadsheet file
2. Identify sheets, columns, and data types
3. For analysis: summarize patterns, outliers, totals
4. For manipulation: describe changes needed, output as CSV or new structure
5. Can generate formulas and explain their logic

### docx
**File:** `skills/documents/docx.md`
**Trigger:** "use the docx skill", working with Word documents
**Instructions:**
1. Read the document content
2. Preserve formatting context (headers, lists, tables)
3. For editing: show tracked changes style (old → new)
4. For analysis: summarize structure and key content

### pptx
**File:** `skills/documents/pptx.md`
**Trigger:** "use the pptx skill", working with presentations
**Instructions:**
1. Read slide content and structure
2. Identify flow: title → content → conclusion
3. For improvements: suggest slide restructuring, content tightening
4. For creation: outline slides with speaker notes

### markdown-to-epub
**File:** `skills/documents/markdown-to-epub.md`
**Trigger:** "convert to epub", "make an ebook"
**Instructions:**
1. Gather all markdown source files
2. Create logical chapter structure
3. Generate front matter (title, author, TOC)
4. Output as structured markdown ready for Pandoc or Calibre conversion

---

## Development & Code

### design-system-builder
**File:** `skills/development/design-system-builder.md`
**Trigger:** "design system", "design interview", "build a design system", "style this site", "pick a design style"
**Instructions:**
1. Interactive 10-dimension interview: vibe, colors, typography, layout, hero, components, animation, images, dark mode, extras
2. Present 4 genuinely different options per dimension with real examples and code previews
3. Track choices in a Design Token Sheet
4. Output: tailwind.config.mjs, global.css, design-tokens.json, component patterns
5. Quick-start presets available (Tech Startup, SaaS Premium, Agency Portfolio, Local Business)
6. Integrates with google-ai-image-gen skill for visual assets

### frontend-design
**File:** `skills/creative/frontend-design.md`
**Trigger:** "frontend design", "design this page", "make this look good", "anti-slop", "distinctive UI"
**Instructions:**
1. Before coding, establish aesthetic direction (purpose, tone, constraints, differentiation)
2. Pick distinctive typography — never Inter/Roboto/Arial as primary
3. Build dominant color + sharp accent palette with CSS variables
4. Create spatial composition with asymmetry, generous space, mobile-first
5. Add atmospheric backgrounds (gradients, grain, patterns) — never flat solid
6. Orchestrate one great entrance animation over many small ones
7. Run anti-slop checklist before shipping
8. Complements design-system-builder (systems) and astro-ui-patterns (snippets)
9. Adapted from Anthropic's official frontend-design plugin

### astro-ui-patterns
**File:** `skills/development/astro-ui-patterns.md`
**Trigger:** "add animations", "loading spinner", "add charts", "skeleton loader", "view transitions"
**Instructions:**
1. CSS animations (fade, slide, scale) with Tailwind config
2. View Transitions API for page transitions
3. Scroll-triggered animations with Intersection Observer
4. Loading states: spinners, skeletons, progress bars
5. Charts: Chart.js, Lightweight Charts, or CSS-only
6. Performance tips and reduced motion support

### test-driven-development
**File:** `skills/development/test-driven-development.md`
**Trigger:** "use TDD", "write tests first"
**Instructions:**
1. **Red:** Write a failing test for the feature/fix
2. **Green:** Write minimum code to pass the test
3. **Refactor:** Clean up while keeping tests green
4. Repeat for each requirement
5. Never write implementation before the test

### software-architecture
**File:** `skills/development/software-architecture.md`
**Trigger:** "architecture review", "design patterns"
**Instructions:**
1. Identify current architecture patterns in use
2. Apply SOLID principles analysis
3. Suggest improvements: separation of concerns, dependency injection
4. Consider: scalability, maintainability, testability
5. Document decisions with rationale

### flowy-flowchart
**File:** `skills/development/flowy-flowchart.md`
**Trigger:** "create a flowchart", "diagram this", "visualize the architecture", "flowy flowchart"
**Instructions:**
1. Create `.flowy/` directory in project root
2. Write JSON file with nodes (rect/circle/diamond) and edges (arrow/dashed/curved)
3. Include `viewer.html` on first use for in-browser rendering
4. Support Lucide icons, styling (fill, stroke, cornerRadius, shadows)
5. Verify all node IDs unique and edges reference valid nodes

### flowy-ui-mockup
**File:** `skills/development/flowy-ui-mockup.md`
**Trigger:** "mockup this screen", "UI mockup", "wireframe this", "flowy ui mockup", "mobile mockup"
**Instructions:**
1. Create `.flowy/` directory in project root
2. Write JSON file with screens and iOS-style components
3. Include `mockup-viewer.html` on first use for device-frame rendering
4. Support: text, buttons, inputs, cards, lists, nav bars, tab bars, toggles, progress bars
5. Renders as iPhone device frames in-browser

### claude-templates
**File:** `skills/development/claude-templates.md`
**Trigger:** "claude templates", "install a template", "claude code templates", "aitmpl"
**Instructions:**
1. Run `npx claude-code-templates@latest` for interactive menu
2. Categories: agents, commands, settings, hooks, MCPs, skills
3. Stack Builder for curated bundles: `npx claude-code-templates@latest stack-builder`
4. Diagnostics: `health`, `analytics`, `monitor` subcommands
5. Website: aitmpl.com

### changelog-generator
**File:** `skills/development/changelog-generator.md`
**Trigger:** "generate changelog", "release notes"
**Instructions:**
1. Run `git log --oneline` to see recent commits
2. Group by type: Features, Fixes, Breaking Changes, Other
3. Transform technical commits into user-friendly descriptions
4. Format as markdown with version header and date
5. Highlight breaking changes prominently

### code-review
**File:** `skills/development/code-review.md`
**Trigger:** "review this code", "code review"
**Instructions:**
1. Read code completely before commenting
2. Check: correctness, security, maintainability, performance
3. **Verify against SITE-FACTORY-PLAYBOOK.md standards**
4. Check for Supabase pagination (1000 row limit!)
5. Prioritize: critical → important → minor → nitpick
6. Suggest improvements, don't just criticize
7. Acknowledge good patterns

### design-review
**File:** `skills/development/design-review.md`
**Trigger:** "design review", "review the design", "check the UI"
**Instructions:**
1. Identify changed UI component files (.astro, .svelte, .tsx)
2. Check Tailwind patterns: spacing, colors, responsive breakpoints
3. Reference `/Users/jbm/new-project/context/design-principles.md`
4. Verify mobile responsiveness (sm:, md:, lg: breakpoints)
5. Check accessibility: focus states, labels, contrast
6. If needed, ask for screenshot to verify visual design
7. Generate report with file:line references

### git-workflow
**File:** `skills/development/git-workflow.md`
**Trigger:** "commit this", "create PR", "git help"
**Instructions:**
1. Use conventional commits: type(scope): description
2. Types: feat, fix, docs, refactor, test, chore
3. PR template: Summary, Changes, Test Plan
4. Never force push to main
5. Always verify with `git status` before and after

### root-cause-tracing
**File:** `skills/development/root-cause-tracing.md`
**Trigger:** "trace this error", "find the root cause"
**Instructions:**
1. Start at the error message
2. Trace backwards through the call stack
3. Identify the first point where behavior diverged from expected
4. Check inputs, state, and external dependencies at that point
5. Document the chain: trigger → intermediate steps → failure

### test-fixing
**File:** `skills/development/test-fixing.md`
**Trigger:** "fix these tests", "tests are failing"
**Instructions:**
1. Run tests, capture full output
2. Categorize failures: logic errors, missing mocks, flaky tests, environment issues
3. Fix in order of dependency (foundational tests first)
4. Verify each fix before moving on
5. Don't just make tests pass - ensure they test the right thing

---

## Data & Analysis

### csv-summarizer
**File:** `skills/data-analysis/csv-summarizer.md`
**Trigger:** "analyze this CSV", "summarize this data"
**Instructions:**
1. Read the CSV file
2. Report: row count, columns, data types
3. For each numeric column: min, max, mean, median
4. For each categorical column: unique values, most common
5. Identify patterns, outliers, missing data
6. Suggest visualizations if helpful

### data-transformation
**File:** `skills/data-analysis/data-transformation.md`
**Trigger:** "transform this data", "restructure this"
**Instructions:**
1. Understand source format and target format
2. Map fields between source and target
3. Handle edge cases: nulls, type mismatches, duplicates
4. Output transformation logic or transformed data
5. Validate sample rows

---

## Content & Writing

### weekly-substack
**File:** `skills/writing/weekly-substack.md`
**Trigger:** "write this week's post", "weekly blog", "substack article", "write my Substack"
**Instructions:**
1. Auto-read: dashboard session logs (past 7 days), all active project progress.txt files,
   and `AI/journal/[current month].md` (entries from past 7 days)
2. Journal = emotional texture only. Never surface private struggles, names, or sensitive details.
3. Find the week's single best narrative thread
4. Write 500-900 word article in Brian's voice (no litotes, no em dashes, opens with moment/number)
5. Deliver: full article + suggested title + subtitle + Twitter thread version

### youtube-transcript
**File:** `skills/content/youtube-transcript.md`
**Trigger:** "transcribe this video", "get youtube transcript"
**Instructions:**
1. Use WebFetch on the YouTube URL
2. Extract or summarize the video content
3. If transcript available: format with timestamps
4. Create summary: key points, quotes, takeaways
5. Save to appropriate location if requested

### article-extractor
**File:** `skills/content/article-extractor.md`
**Trigger:** "extract this article", "get article content"
**Instructions:**
1. Use WebFetch on the article URL
2. Extract: title, author, date, main content
3. Strip ads, navigation, sidebars
4. Format as clean markdown
5. Note source URL for citation

### content-research
**File:** `skills/content/content-research.md`
**Trigger:** "research this topic", "find sources"
**Instructions:**
1. Use WebSearch for current information
2. Find 3-5 credible sources
3. Extract key facts, statistics, quotes
4. Note conflicting viewpoints
5. Output: facts, stats, perspectives, content angles, source list

### brainstorming
**File:** `skills/content/brainstorming.md`
**Trigger:** "brainstorm", "help me think through"
**Instructions:**
1. Ask clarifying questions first
2. Generate 5-10 diverse ideas without judgment
3. Group ideas by theme
4. Identify pros/cons of top options
5. Help narrow to 2-3 strongest candidates

### meeting-analyzer
**File:** `skills/content/meeting-analyzer.md`
**Trigger:** "analyze this meeting", "meeting insights"
**Instructions:**
1. Read transcript or notes
2. Identify: decisions made, action items, owners
3. Note: speaking ratios, unresolved questions
4. Flag: conflicts, topics needing follow-up
5. Output structured summary with action items

### family-history-research
**File:** `skills/content/family-history-research.md`
**Trigger:** "genealogy help", "family research"
**Instructions:**
1. Clarify: who, what time period, what's known
2. Suggest sources: census, vital records, military, immigration
3. Recommend: Ancestry, FamilySearch, FindAGrave
4. Help organize findings: person → sources → facts
5. Identify gaps and next research steps

---

## Creative & Media

### google-ai-image-gen
**File:** `skills/creative/google-ai-image-gen.md`
**Trigger:** "generate an image", "create an image", "AI image", "generate hero image", "make a background image"
**Instructions:**
1. Uses Google AI Studio Imagen 3.0 API
2. Script: `scripts/generate-image.cjs` — single image or batch mode
3. Supports aspect ratios: 1:1, 16:9, 9:16, 4:3, 3:4
4. Includes prompt engineering guide by design vibe
5. Integrates with design-system-builder for matching visual assets
6. Requires `GOOGLE_AI_STUDIO_KEY` env var

### book-editor
**File:** `skills/creative/book-editor.md`
**Trigger:** "edit this chapter", "editorial review", "publisher review"
**Instructions:**
1. Read voice guide and chapter completely
2. Provide professional editorial report: developmental, line, and copy edit
3. Check forbidden elements: litotes, em dashes, anaphora, sermon drift
4. Verify sensory grounding (emotion + physical)
5. Score publisher-readiness (7+ in all categories = ready)
6. Prioritize top 3 fixes
7. Offer to help revise or let author take first pass

### image-enhancer
**File:** `skills/creative/image-enhancer.md`
**Trigger:** "enhance this image", "improve image quality"
**Instructions:**
1. Read the image file
2. Analyze: resolution, clarity, exposure, composition
3. Suggest improvements or describe enhanced version
4. For actual enhancement: recommend tools (ImageMagick, etc.)

### canvas-design
**File:** `skills/creative/canvas-design.md`
**Trigger:** "design this", "create a visual"
**Instructions:**
1. Clarify: purpose, audience, dimensions, style
2. Describe layout: hierarchy, spacing, focal points
3. Suggest: colors, fonts, imagery
4. Output as detailed design spec or HTML/CSS if appropriate

### video-downloader
**File:** `skills/creative/video-downloader.md`
**Trigger:** "download this video"
**Instructions:**
1. Recommend yt-dlp for YouTube/most sites
2. Provide command: `yt-dlp -f best [URL]`
3. For specific formats: `yt-dlp -f 'bestvideo[height<=1080]+bestaudio' [URL]`
4. Note: respect copyright and terms of service

### remotion
**File:** `skills/creative/remotion.md`
**Trigger:** "use remotion", "create video with code", "programmatic video"
**Instructions:**
1. **Setup:** `npx create-video@latest` or add to existing project with `npm i remotion @remotion/cli`
2. **Project structure:**
   - `src/Root.tsx` - Register compositions
   - `src/Composition.tsx` - Main video component
   - `remotion.config.ts` - Build/render config
3. **Key concepts:**
   - `useCurrentFrame()` - Get current frame number
   - `useVideoConfig()` - Get fps, width, height, durationInFrames
   - `<Sequence from={frame}>` - Time-based sequencing
   - `<AbsoluteFill>` - Full-frame positioning
   - `interpolate(frame, [start, end], [from, to])` - Animation helper
4. **Preview:** `npx remotion preview`
5. **Render:** `npx remotion render src/index.ts CompositionId out.mp4`
6. **Common patterns:**
   - Text animations: interpolate opacity/transform over frames
   - Image sequences: map data to `<Sequence>` components
   - Audio sync: `<Audio src={audio} />` with frame-based timing
7. **Best practices:**
   - Keep compositions pure (no side effects)
   - Use `staticFile()` for assets in /public
   - Calculate all positions from frame number
   - Test at different fps before final render

---

## Productivity & Organization

### file-organizer
**File:** `skills/productivity/file-organizer.md`
**Trigger:** "organize these files", "clean up this folder"
**Instructions:**
1. List current files and structure
2. Identify patterns: by date, type, project, status
3. Propose new structure with rationale
4. Identify duplicates and candidates for deletion
5. Execute reorganization if approved

### invoice-organizer
**File:** `skills/productivity/invoice-organizer.md`
**Trigger:** "organize invoices", "prep for taxes"
**Instructions:**
1. Read invoice/receipt files
2. Extract: vendor, date, amount, category
3. Rename consistently: YYYY-MM-DD_Vendor_Amount
4. Group by category or month
5. Generate summary spreadsheet

### kaizen
**File:** `skills/productivity/kaizen.md`
**Trigger:** "continuous improvement", "kaizen"
**Instructions:**
1. Identify current process or problem
2. Ask: What's working? What's not? What's wasteful?
3. Apply 5 Whys to find root causes
4. Suggest small, incremental improvements
5. Plan: test → measure → adjust

### session-notes
**File:** `skills/productivity/session-notes.md`
**Trigger:** "capture session", "session notes"
**Instructions:**
1. Summarize: completed, in progress, blocked
2. Note: decisions made, things learned
3. List: next steps, priority order
4. Include: file paths, commands, URLs for reference
5. Save to SESSION-LOG.md or SESSION-SUMMARY-YYYY-MM-DD.md

### ship-learn-next
**File:** `skills/productivity/ship-learn-next.md`
**Trigger:** "what should I build next", "prioritize backlog"
**Instructions:**
1. List current options/backlog
2. For each: effort (S/M/L), impact (S/M/L), risk
3. Apply: quick wins first, then high-impact
4. Consider: dependencies, learning opportunities
5. Recommend top 1-3 priorities with rationale

---

## Business & Marketing

### marketing-plan
**File:** `skills/business/marketing-plan.md`
**Trigger:** "create a marketing plan", "GTM strategy", "help me launch", "how should I market"
**Instructions:**
1. Ask discovery questions (product, resources, competitors, goals)
2. Analyze market and positioning
3. Generate phased plan: Foundation → Launch → Growth → Paid (optional)
4. Include channel-specific playbooks (Reddit, Twitter, Facebook Groups, Product Hunt)
5. Define metrics, milestones, and quick wins
6. Save to `/tasks/marketing-plan-[product].md`

### brand-guidelines
**File:** `skills/business/brand-guidelines.md`
**Trigger:** "apply brand", "brand consistency"
**Instructions:**
1. Reference brand guide if available
2. Apply: colors, fonts, voice, logo usage
3. Check: consistency across materials
4. Flag: violations or inconsistencies
5. Suggest: improvements for brand alignment

### domain-brainstormer
**File:** `skills/business/domain-brainstormer.md`
**Trigger:** "domain ideas", "name this project"
**Instructions:**
1. Clarify: purpose, audience, tone
2. Generate 10-20 name ideas across styles
3. Check availability: .com, .io, .dev, .ai
4. Consider: memorability, spelling, length
5. Shortlist top 5 with pros/cons

### lead-research
**File:** `skills/business/lead-research.md`
**Trigger:** "research this company", "find leads"
**Instructions:**
1. WebSearch for company info
2. Find: size, industry, key people, recent news
3. Identify: pain points, buying signals
4. Suggest: outreach angle, personalization hooks
5. Output structured lead profile

### competitive-analysis
**File:** `skills/business/competitive-analysis.md`
**Trigger:** "analyze competitors", "competitive research"
**Instructions:**
1. Identify top 3-5 competitors
2. For each: positioning, pricing, features, messaging
3. Find: gaps, opportunities, threats
4. Compare: strengths/weaknesses matrix
5. Recommend: differentiation strategy

---

## Marketing & Growth (from marketingskills)

Skills adopted from [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) - MIT licensed.

### page-cro
**File:** `skills/marketing/page-cro.md`
**Trigger:** "optimize this page", "CRO", "conversion rate", "page isn't converting", "landing page help", "improve conversions"
**Instructions:**
1. Identify page type (homepage, landing, pricing, feature, blog)
2. Run 7-dimension CRO analysis (value prop, headline, CTA, hierarchy, trust, objections, friction)
3. Provide quick wins + high-impact changes + test ideas
4. Generate copy alternatives for key elements

### programmatic-seo
**File:** `skills/marketing/programmatic-seo.md`
**Trigger:** "programmatic SEO", "template pages", "SEO at scale", "directory SEO", "location pages", "pages at scale"
**Instructions:**
1. Assess keyword pattern opportunity
2. Choose from 12 playbooks (templates, curation, comparisons, locations, personas, integrations, glossary, etc.)
3. Design data schema and template structure
4. Plan internal linking architecture
5. Quality checks for unique value per page

### schema-markup
**File:** `skills/marketing/schema-markup.md`
**Trigger:** "schema", "JSON-LD", "structured data", "rich snippets", "FAQ schema", "product schema"
**Instructions:**
1. Identify page type and applicable schema types
2. Generate complete JSON-LD markup
3. Include all required and recommended properties
4. Provide placement instructions and validation checklist

### launch-strategy
**File:** `skills/marketing/launch-strategy.md`
**Trigger:** "launch", "Product Hunt", "go-to-market", "beta launch", "feature release", "early access", "waitlist"
**Instructions:**
1. Apply ORB framework (Owned/Rented/Borrowed channels)
2. Plan 5-phase launch (Internal → Alpha → Beta → Early Access → Full)
3. Product Hunt playbook if applicable
4. Post-launch momentum tactics
5. Generate launch checklist

### signup-flow-cro
**File:** `skills/marketing/signup-flow-cro.md`
**Trigger:** "signup conversions", "registration friction", "signup form", "trial signup", "account creation"
**Instructions:**
1. Audit current flow (fields, steps, drop-off points)
2. Apply field-by-field optimization
3. Recommend single-step vs. multi-step
4. Trust and friction reduction tactics
5. Mobile optimization checklist

### form-cro
**File:** `skills/marketing/form-cro.md`
**Trigger:** "form optimization", "lead form", "contact form", "demo request form", "form completion rate"
**Instructions:**
1. Identify form type (lead capture, contact, demo, quote)
2. Apply field-by-field optimization
3. Recommend layout, error handling, submit button copy
4. Multi-step form best practices if applicable
5. Trust and friction reduction tactics

### ab-test-setup
**File:** `skills/marketing/ab-test-setup.md`
**Trigger:** "A/B test", "split test", "experiment", "test this change", "hypothesis"
**Instructions:**
1. Develop hypothesis using framework (observation → change → outcome → metric)
2. Calculate sample size and test duration
3. Select primary, secondary, and guardrail metrics
4. Design control and variant(s)
5. Document test plan and analysis approach

### copywriting
**File:** `skills/marketing/copywriting.md`
**Trigger:** "write copy", "marketing copy", "headline help", "CTA copy", "rewrite this page"
**Instructions:**
1. Gather context (page purpose, audience, product, traffic source)
2. Apply copywriting principles (clarity > cleverness, benefits > features, specificity)
3. Structure page using framework (hero, social proof, problem, solution, how it works, CTA)
4. Provide headline formulas and CTA alternatives
5. Include annotations explaining choices

### pricing-strategy
**File:** `skills/marketing/pricing-strategy.md`
**Trigger:** "pricing", "pricing tiers", "freemium", "free trial", "packaging", "price increase", "monetization"
**Instructions:**
1. Assess business context and current pricing
2. Apply value-based pricing framework
3. Choose value metric (per user, usage, feature, etc.)
4. Design tier structure (Good-Better-Best)
5. Freemium vs. free trial decision
6. Price testing and increase strategies

### marketing-ideas
**File:** `skills/marketing/marketing-ideas.md`
**Trigger:** "marketing ideas", "growth ideas", "how to market", "marketing strategies", "ways to promote"
**Instructions:**
1. Ask about product, audience, stage, and resources
2. Suggest 3-5 most relevant ideas from 140 tactics library
3. Provide implementation steps for chosen ideas
4. Consider budget and timeline constraints
5. Categorized by: Content/SEO, Paid, Social, Email, Partnerships, Events, PLG, etc.

### product-marketing-context
**File:** `skills/marketing/product-marketing-context.md`
**Trigger:** "set up marketing context", "create product context", "initialize marketing"
**Instructions:**
1. Gather product, audience, positioning, and resources info
2. Create `.claude/product-marketing-context.md` in project root
3. All other marketing skills check this file before asking questions
4. Update as product evolves

### analytics-tracking
**File:** `skills/marketing/analytics-tracking.md`
**Trigger:** "analytics setup", "GA4", "Google Tag Manager", "event tracking", "conversion tracking"
**Instructions:**
1. Check product-marketing-context.md first
2. Assess tracking needs by business model
3. Set up GA4 + GTM configuration
4. Define custom events and conversions
5. Create tracking plan documentation

### competitor-alternatives
**File:** `skills/marketing/competitor-alternatives.md`
**Trigger:** "alternatives page", "competitor comparison", "vs page", "comparison page SEO"
**Instructions:**
1. Check product-marketing-context.md first
2. Identify comparison opportunities (vs, alternatives, compare)
3. Design page templates and content structure
4. Balance SEO value with brand integrity
5. Create competitor-specific pages

### content-strategy
**File:** `skills/marketing/content-strategy.md`
**Trigger:** "content strategy", "content plan", "editorial calendar", "topic clusters", "content pillars"
**Instructions:**
1. Check product-marketing-context.md first
2. Define content pillars aligned to business goals
3. Build topic clusters for SEO
4. Create editorial calendar
5. Plan content types and distribution

### copy-editing
**File:** `skills/marketing/copy-editing.md`
**Trigger:** "edit this copy", "polish copy", "copy editing", "proofread marketing"
**Instructions:**
1. Apply Seven Sweeps framework
2. Check for jargon, clichés, passive voice
3. Verify specificity and clarity
4. Final polish for rhythm and flow
5. Use after copywriting skill for drafts

### email-sequence
**File:** `skills/marketing/email-sequence.md`
**Trigger:** "email sequence", "drip campaign", "welcome email", "onboarding emails", "nurture sequence"
**Instructions:**
1. Check product-marketing-context.md first
2. Identify sequence type (welcome, trial, nurture, etc.)
3. Map emails to user journey and goals
4. Write subject lines and body copy
5. Define timing and triggers

### free-tool-strategy
**File:** `skills/marketing/free-tool-strategy.md`
**Trigger:** "free tool", "lead magnet tool", "engineering as marketing", "calculator", "interactive tool"
**Instructions:**
1. Check product-marketing-context.md first
2. Brainstorm tool ideas aligned to audience needs
3. Design lead capture integration
4. Plan SEO and distribution strategy
5. Define success metrics

### marketing-psychology
**File:** `skills/marketing/marketing-psychology.md`
**Trigger:** "marketing psychology", "persuasion", "cognitive biases", "mental models"
**Instructions:**
1. Reference library of 70+ mental models
2. Apply relevant principles to current task
3. Suggest implementations for copy, design, pricing
4. Ensure ethical application
5. Grouped by: trust, urgency, value, social, emotion

### onboarding-cro
**File:** `skills/marketing/onboarding-cro.md`
**Trigger:** "onboarding", "activation", "aha moment", "user activation", "post-signup"
**Instructions:**
1. Check product-marketing-context.md first
2. Define activation metric and aha moment
3. Map onboarding flow steps
4. Reduce time-to-value
5. Design empty states and progress indicators

### paid-ads
**File:** `skills/marketing/paid-ads.md`
**Trigger:** "paid ads", "Google Ads", "Facebook Ads", "Meta Ads", "LinkedIn Ads", "PPC"
**Instructions:**
1. Check product-marketing-context.md first
2. Assess platform fit for audience
3. Design campaign structure
4. Write ad copy and headlines
5. Plan testing and optimization approach

### paywall-upgrade-cro
**File:** `skills/marketing/paywall-upgrade-cro.md`
**Trigger:** "paywall", "upgrade screen", "upsell", "feature gate", "freemium conversion"
**Instructions:**
1. Check product-marketing-context.md first
2. Identify trigger points (feature gate, limit, trial end)
3. Design paywall components and copy
4. Respect user experience (easy dismiss)
5. A/B test timing and messaging

### popup-cro
**File:** `skills/marketing/popup-cro.md`
**Trigger:** "popup", "modal", "exit intent", "lead capture popup", "overlay"
**Instructions:**
1. Check product-marketing-context.md first
2. Choose trigger type (time, scroll, exit, click)
3. Design copy and CTA
4. Set frequency and targeting rules
5. Ensure compliance and accessibility

### referral-program
**File:** `skills/marketing/referral-program.md`
**Trigger:** "referral program", "affiliate", "word of mouth", "refer a friend", "viral loop"
**Instructions:**
1. Check product-marketing-context.md first
2. Choose program type (referral vs affiliate)
3. Design incentive structure (single/double-sided)
4. Plan referral loop (trigger → share → convert → reward)
5. Set up tracking and fraud prevention

### seo-audit
**File:** `skills/marketing/seo-audit.md`
**Trigger:** "SEO audit", "technical SEO", "why am I not ranking", "SEO issues", "on-page SEO"
**Instructions:**
1. Check product-marketing-context.md first
2. Audit crawlability and indexation
3. Check technical foundations (speed, mobile, HTTPS)
4. Review on-page optimization
5. Prioritize fixes by impact

### social-content
**File:** `skills/marketing/social-content.md`
**Trigger:** "social media content", "LinkedIn post", "Twitter thread", "content calendar", "social strategy"
**Instructions:**
1. Check product-marketing-context.md first
2. Define content pillars and platform mix
3. Create hook formulas and post templates
4. Plan content calendar and batching
5. Set engagement strategy

---

## Security & Forensics

### security-review
**File:** `skills/security/security-review.md`
**Trigger:** "security review", "check security", "scan for vulnerabilities"
**Instructions:**
1. Identify scope: files with auth, user input, or data handling
2. Check for hardcoded secrets (API keys, tokens, passwords)
3. Verify input validation: no SQL injection, XSS, command injection
4. Check RLS policies on new Supabase tables
5. Verify no sensitive data in logs or error messages
6. Only report findings with >= 80% confidence
7. Severity: CRITICAL > HIGH > MEDIUM > LOW

### metadata-extraction
**File:** `skills/security/metadata-extraction.md`
**Trigger:** "extract metadata", "file forensics"
**Instructions:**
1. Identify file type
2. Extract available metadata: created, modified, author, location, device
3. For images: EXIF data (camera, GPS, timestamp)
4. For documents: author, revision history, software
5. Report findings, note privacy implications

### computer-forensics
**File:** `skills/security/computer-forensics.md`
**Trigger:** "forensic analysis", "investigate this"
**Instructions:**
1. Preserve evidence: don't modify originals
2. Document chain of custody
3. Analyze: file system, logs, artifacts
4. Timeline: reconstruct sequence of events
5. Report: findings, methodology, limitations

### threat-hunting
**File:** `skills/security/threat-hunting.md`
**Trigger:** "hunt for threats", "security analysis"
**Instructions:**
1. Define scope: what systems, what timeframe
2. Identify indicators of compromise (IOCs)
3. Search logs for suspicious patterns
4. Correlate findings across sources
5. Document: findings, false positives, recommendations

---

## Project-Specific Skills

### homelab
**File:** `skills/projects/homelab.md`
**Trigger:** "use homelab skill", working on home automation
**Quick ref:** Read SUMMARY.md first. Plato=NAS, Phaedrus=HA, Docker LXC=containers.

### crown-compass (cc)
**File:** `skills/projects/crown-compass.md`
**Trigger:** "use cc skill", creating CC content
**Quick ref:** Read voice.md first. Contemplative pilgrim, not drill sergeant. 2-3 heralds/week.

### heirloom
**File:** `skills/projects/heirloom.md`
**Trigger:** "use heirloom skill", working on family app
**Quick ref:** Read NEXT-STEPS.md first. Supabase backend, Next.js frontend.

### 100-days
**File:** `skills/projects/100-days.md`
**Trigger:** "use 100-days skill", working on book
**Quick ref:** Interview → Draft → Review → Revise. Visceral, sensory, story-first.

---

## How to Use This Index

Say any of these:
- "use the [skill] skill"
- "help me with [trigger phrase]"
- Reference the skill by name

I'll follow the instructions for that skill automatically.

---

**Last Updated:** March 13, 2026 - Extracted all inline skills to standalone .md files. Every skill now has its own shareable file.
