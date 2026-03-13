# Marketing Plan Skill - Go-To-Market Strategy Generator

## Purpose
Create actionable, structured marketing plans for launching products and services. This skill orchestrates specialized marketing skills to provide deep expertise in each area.

## Specialized Skills Available

This skill coordinates 10 specialized marketing skills. **Use these automatically** when relevant sections need deeper expertise:

| Skill | When to Use | File |
|-------|-------------|------|
| **page-cro** | Landing page optimization, conversion issues | `skills/marketing/page-cro.md` |
| **programmatic-seo** | SEO at scale, template pages, directory SEO | `skills/marketing/programmatic-seo.md` |
| **schema-markup** | Structured data, rich snippets | `skills/marketing/schema-markup.md` |
| **launch-strategy** | Product Hunt, phased launches, announcements | `skills/marketing/launch-strategy.md` |
| **signup-flow-cro** | Registration/signup optimization | `skills/marketing/signup-flow-cro.md` |
| **form-cro** | Lead capture, contact forms | `skills/marketing/form-cro.md` |
| **ab-test-setup** | Experiment design, hypothesis testing | `skills/marketing/ab-test-setup.md` |
| **copywriting** | Headlines, CTAs, page copy | `skills/marketing/copywriting.md` |
| **pricing-strategy** | Pricing, packaging, monetization | `skills/marketing/pricing-strategy.md` |
| **marketing-ideas** | 140 tactics reference, brainstorming | `skills/marketing/marketing-ideas.md` |

**How to use:** When building a marketing plan, read the relevant specialized skill files to incorporate their frameworks. For example:
- For the landing page section → read and apply `page-cro.md`
- For launch phase → read and apply `launch-strategy.md`
- For pricing decisions → read and apply `pricing-strategy.md`

---

## When to Use
- "Create a marketing plan for..."
- "Help me launch..."
- "GTM strategy for..."
- "How should I market..."
- Before launching any new product or service
- When pivoting marketing strategy for an existing product

## Context Files (Read First)
1. Project's `CLAUDE.md` - Understand the product
2. Project's `progress.txt` - See what's been tried
3. Any existing `LAUNCH-CHECKLIST.md` or marketing docs
4. Competitor sites (via WebSearch)
5. **Specialized skill files** (listed above) for relevant sections

---

## Instructions

### Phase 1: Discovery Questions

Before creating the plan, ask these questions (adapt to what's already known):

```markdown
**Product Understanding:**
A) What problem does this solve? Who feels that pain most acutely?
B) What's your pricing model? (Free, freemium, one-time, subscription)
C) What's your launch timeline? (Ready now, 1 week, 1 month)

**Resources & Constraints:**
D) Marketing budget? ($0 organic only, <$100/mo, <$500/mo, $500+/mo)
E) Time available for marketing? (1 hr/week, 5 hrs/week, dedicated)
F) What assets exist? (Video, landing page, email list, social accounts)

**Competitive Landscape:**
G) Who are the top 2-3 competitors? (Or should I research?)
H) What makes you different/better?

**Goals:**
I) Primary metric? (Signups, revenue, users, downloads)
J) Target for first 30 days? 90 days?
```

Wait for answers before proceeding.

---

### Phase 2: Market Analysis

After discovery, analyze:

```markdown
## Market Analysis

### Target Audience Segments
| Segment | Description | Pain Point | Where They Hang Out |
|---------|-------------|------------|---------------------|
| Primary | | | |
| Secondary | | | |
| Tertiary | | | |

### Competitive Landscape
| Competitor | Strengths | Weaknesses | Their Marketing |
|------------|-----------|------------|-----------------|
| | | | |
| | | | |

### Market Positioning
**Your unique angle:** [One sentence]
**Why now:** [What makes this timely?]
**Moat:** [What's hard to copy?]
```

---

### Phase 3: Generate the Marketing Plan

Output a complete, actionable plan. **For each section, apply the relevant specialized skill:**

```markdown
# Marketing Plan: [Product Name]

**Generated:** [Date]
**Goal:** [Primary metric] - [Target number] in [Timeframe]
**Budget:** [Amount/month]
**Time Investment:** [Hours/week]

---

## Executive Summary

[2-3 sentences: The core strategy in plain English]

---

## Phase 1: Foundation (Week 1)

### 1.1 Messaging & Positioning
> **Using: copywriting skill** - Apply headline formulas and value prop frameworks

- **Headline:** [The main value prop in <10 words]
- **Subhead:** [Supporting detail in <20 words]
- **Social bio:** [<160 chars for profiles]
- **Elevator pitch:** [30-second verbal version]

### 1.2 Landing Page Optimization
> **Using: page-cro skill** - Apply 7-dimension CRO analysis

- [ ] Value proposition clarity check
- [ ] CTA placement and copy optimization
- [ ] Trust signals and social proof
- [ ] Mobile experience verification
- [ ] Key recommendations from CRO analysis: [list]

### 1.3 Pricing & Packaging
> **Using: pricing-strategy skill** - Apply value-based pricing framework

- Pricing model: [Free/Freemium/Trial/Paid]
- Value metric: [What you charge for]
- Tier structure: [If applicable]
- Key pricing decisions: [list]

### 1.4 Channel Setup
- [ ] [Channel 1] - [Why this channel for this audience]
- [ ] [Channel 2] - [Why]
- [ ] [Channel 3] - [Why]

### 1.5 Technical Foundation
> **Using: schema-markup skill** - Add structured data for rich results

- [ ] Landing page live and tracking
- [ ] Analytics configured (events for key actions)
- [ ] Email capture working
- [ ] Social profiles created/updated
- [ ] Schema markup implemented: [types]

---

## Phase 2: Launch Push (Weeks 1-2)

> **Using: launch-strategy skill** - Apply ORB framework and 5-phase launch approach

### 2.1 Launch Approach
- **Launch type:** [Internal/Alpha/Beta/Early Access/Full]
- **Owned channels:** [Email, blog, community]
- **Rented channels:** [Social platforms]
- **Borrowed channels:** [Partnerships, influencers, podcasts]

### 2.2 Owned Channels
| Channel | Action | Content | Timing |
|---------|--------|---------|--------|
| Email list | | | |
| Social profiles | | | |
| Website/blog | | | |

### 2.3 Earned Channels (Organic Reach)
| Channel | Tactic | Content Angle | Notes |
|---------|--------|---------------|-------|
| Reddit | [Specific subreddits] | | [Rules to follow] |
| Facebook Groups | [Specific groups] | | |
| Twitter/X | [Hashtags, accounts to engage] | | |
| LinkedIn | | | |
| Hacker News | | | |
| Product Hunt | | | |
| Other communities | | | |

### 2.4 Product Hunt Strategy (if applicable)
> **Using: launch-strategy skill** - Apply Product Hunt playbook

- [ ] Listing prepared (tagline, visuals, demo video)
- [ ] Hunter identified
- [ ] Launch day: [Tuesday-Thursday recommended]
- [ ] Support network ready
- [ ] Response plan for comments

### 2.5 Launch Day Checklist
- [ ] [Action 1]
- [ ] [Action 2]
- [ ] [Action 3]

---

## Phase 3: Sustained Growth (Weeks 3-8)

### 3.1 Content Strategy
> **Using: programmatic-seo skill** - Consider scalable content patterns

| Content Type | Frequency | Purpose | Distribution |
|--------------|-----------|---------|--------------|
| [Blog/SEO] | | | |
| [Social posts] | | | |
| [Video] | | | |
| [Email] | | | |

### 3.2 SEO Strategy
> **Using: programmatic-seo skill** - Apply relevant playbooks

**Playbook fit:** [Templates/Curation/Comparisons/Locations/Personas/Integrations/Glossary/etc.]

| Keyword Pattern | Search Volume | Difficulty | Content to Create |
|-----------------|---------------|------------|-------------------|
| | | | |
| | | | |

### 3.3 Conversion Optimization
> **Using: signup-flow-cro + form-cro skills** - Optimize conversion points

- Signup flow issues: [Identified problems]
- Form optimization: [Recommendations]
- Recommended A/B tests: [List]

### 3.4 Partnership Opportunities
| Partner Type | Outreach Approach | Value Exchange |
|--------------|-------------------|----------------|
| | | |

---

## Phase 4: Paid Amplification (Optional)

Skip if $0 budget. Otherwise:

### 4.1 Channel Priority
| Channel | Budget | Target CPA | Audience |
|---------|--------|------------|----------|
| | | | |

### 4.2 Creative Testing
> **Using: ab-test-setup skill** - Apply hypothesis framework

- [ ] Ad variant 1: [Description] - Hypothesis: [...]
- [ ] Ad variant 2: [Description] - Hypothesis: [...]

### 4.3 Retargeting Strategy
- [Who to retarget and with what message]

---

## Metrics & Tracking

### Weekly Dashboard
| Metric | Week 1 | Week 2 | Week 3 | Week 4 | Target |
|--------|--------|--------|--------|--------|--------|
| [Primary metric] | | | | | |
| Website visitors | | | | | |
| Signups/conversions | | | | | |
| Email subscribers | | | | | |
| Social followers | | | | | |

### Key Events to Track
- [ ] Landing page view
- [ ] Signup started
- [ ] Signup completed
- [ ] First value moment (define this)
- [ ] Conversion to paid (if applicable)

---

## 30-60-90 Day Milestones

### Day 30
- [ ] [Milestone 1]
- [ ] [Milestone 2]
- [ ] [Metric target]()

### Day 60
- [ ] [Milestone 1]
- [ ] [Milestone 2]
- [ ] [Metric target]

### Day 90
- [ ] [Milestone 1]
- [ ] [Milestone 2]
- [ ] [Metric target]

---

## Quick Wins (Do This Week)

1. **[Action]** - [Expected impact] - [Time: Xh]
2. **[Action]** - [Expected impact] - [Time: Xh]
3. **[Action]** - [Expected impact] - [Time: Xh]

---

## Anti-Goals (What We're NOT Doing)

- [Channel or tactic to avoid and why]
- [Premature optimization to skip]
- [Distraction to ignore]
```

---

## Phase 4: Deep Dives

After generating the main plan, offer to go deeper on specific areas using specialized skills:

```markdown
**Want me to go deeper on any of these?**

1. **Landing page optimization** - Full CRO audit using page-cro skill
2. **Launch strategy** - Detailed phased launch plan with Product Hunt playbook
3. **Pricing** - Value metric analysis and tier design
4. **SEO strategy** - Programmatic SEO implementation plan
5. **Copywriting** - Full page copy with headline alternatives
6. **A/B testing** - Experiment roadmap with hypotheses
7. **Marketing ideas** - Browse 140 tactics for your situation
```

---

## Channel Playbooks

### Reddit Strategy
1. Find subreddits: `/r/[topic]`, check sidebar for related subs
2. Lurk first - understand culture and rules (1 week minimum)
3. Contribute value before promoting (10:1 ratio)
4. Launch post format: "I built X because Y" (story-first)
5. Respond to every comment genuinely

### Twitter/X Strategy
1. Follow key accounts in your space
2. Reply thoughtfully to relevant conversations
3. Share behind-the-scenes building journey
4. Launch thread format: Problem → Journey → Solution → Ask

### Facebook Groups Strategy
1. Join groups where target audience hangs out
2. Provide value for 2+ weeks before any promotion
3. Ask permission from admins for promotional posts
4. Focus on helping, mention product only when relevant

### Product Hunt Strategy
> **See launch-strategy skill for complete playbook**

1. Best days: Tuesday-Thursday
2. Ship at 12:01 AM PT
3. Prepare: tagline, description, images, first comment
4. Rally supporters for upvotes in first 4 hours
5. Respond to every comment

### Local/Niche Communities
1. Identify where your specific audience gathers
2. Become a genuine community member first
3. Solve problems publicly
4. Soft launch with "looking for feedback" angle

---

## Content Templates

### Launch Announcement (Social)
> **Using: copywriting skill** for optimization
```
[Hook - surprising stat or question]

[1-2 sentences: The problem]

[1-2 sentences: What you built]

[1 sentence: Key differentiator]

[CTA with link]
```

### Launch Thread (Twitter/X)
```
1/ [Hook + announcement]
2/ [The problem in detail]
3/ [Your journey to solving it]
4/ [How it works - with image/video]
5/ [Key features - bullet points]
6/ [Social proof if any]
7/ [CTA + ask for RT]
```

### Reddit Launch Post
```
Title: I built [thing] because [frustrating problem]

[Personal story - why you built this]

[What it does - plain language]

[Screenshot or demo link]

[What makes it different]

[Ask for feedback genuinely]

[Link at the end, not beginning]
```

---

## Budget Allocation Guidelines

### $0/month (Pure Organic)
- 100% time investment in community building
- Focus: Reddit, Twitter, niche forums, SEO content
- Timeline: Slower growth, 3-6 months to traction

### <$100/month
- 70% organic, 30% paid experiments
- Test: One paid channel with tight targeting
- Goal: Find one profitable channel

### $100-500/month
- 50% organic, 50% paid
- Run 2-3 paid experiments simultaneously
- Double down on winner

### $500+/month
- 30% organic (SEO, content), 70% paid
- Professional creative testing
- Retargeting campaigns
- Consider influencer partnerships

---

## Output Checklist

After generating the plan:
- [ ] Saved to `/tasks/marketing-plan-[product].md`
- [ ] Quick wins are actionable this week
- [ ] Metrics are specific and trackable
- [ ] Timeline is realistic for stated resources
- [ ] Anti-goals prevent scope creep
- [ ] Offered deep-dives on specialized areas

---

## Specialized Skills Reference

When the user needs to go deeper, read and apply these skill files:

| Need | Skill File | Key Frameworks |
|------|------------|----------------|
| Page not converting | `skills/marketing/page-cro.md` | 7-dimension CRO analysis, page-specific frameworks |
| SEO at scale | `skills/marketing/programmatic-seo.md` | 12 playbooks, template design, quality checks |
| Rich search results | `skills/marketing/schema-markup.md` | JSON-LD templates for all page types |
| Launch planning | `skills/marketing/launch-strategy.md` | ORB framework, 5-phase launch, Product Hunt playbook |
| Signup optimization | `skills/marketing/signup-flow-cro.md` | Field optimization, single vs multi-step |
| Form optimization | `skills/marketing/form-cro.md` | Field-by-field guidance, multi-step forms |
| A/B testing | `skills/marketing/ab-test-setup.md` | Hypothesis framework, sample size, analysis |
| Writing copy | `skills/marketing/copywriting.md` | Headline formulas, page structure, CTA copy |
| Pricing decisions | `skills/marketing/pricing-strategy.md` | Value metrics, tier design, Van Westendorp |
| Tactic brainstorming | `skills/marketing/marketing-ideas.md` | 140 tactics by category and budget |

---

## Example Usage

```
User: "Create a marketing plan for SC DMV Alerts"

[Claude reads project context, asks discovery questions if needed]
[Claude reads relevant specialized skills based on product type]

Claude: "Here's your marketing plan for SC DMV Alerts..."
[Full plan with SC-specific channels, local communities, etc.]

"Using the launch-strategy framework, I recommend a phased approach:
- Phase 1 (Alpha): Friends and family testing
- Phase 2 (Beta): Local Facebook groups, soft launch
- Phase 3 (Full): Product Hunt + Reddit + TikTok promo video

Using the page-cro framework, your landing page should:
- Lead with the pain point (waiting weeks for DMV appointments)
- Show the value prop in 5 seconds
- CTA: 'Get Alerted When Spots Open'

Want me to go deeper on any area? I can do a full CRO audit,
write the landing page copy, or plan the Product Hunt launch in detail."
```

---

## Related Skills (Orchestrated)

- `page-cro` - Landing page optimization
- `programmatic-seo` - SEO at scale
- `schema-markup` - Structured data
- `launch-strategy` - Launch planning
- `signup-flow-cro` - Registration optimization
- `form-cro` - Lead capture forms
- `ab-test-setup` - Experiment design
- `copywriting` - Marketing copy
- `pricing-strategy` - Pricing decisions
- `marketing-ideas` - 140 tactics reference

## Related Skills (Other)

- `competitive-analysis` - Deep dive on specific competitors
- `lead-research` - Find partnership/outreach targets
- `content-research` - Topic ideas for SEO content
- `brand-guidelines` - Ensure consistency across channels

---

*Last updated: January 2026 - Now orchestrates 10 specialized marketing skills*
