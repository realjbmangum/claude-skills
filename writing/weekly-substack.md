# Weekly Substack Article Skill

## Trigger Phrases
- "write this week's post"
- "weekly blog"
- "substack article"
- "blog post for this week"
- "write my Substack"

---

## Purpose

Synthesize one week of builder activity, journal entries, and personal moments into
a ready-to-publish Substack article in Brian's voice. The goal is a post that reads
like a builder talking to a friend — specific, honest, reflective, and slightly
uncomfortable in the best way.

---

## Step 1: Gather Source Material (Auto-Read These Files)

### 1a. Dashboard — Session Logs
Read: `context/00-Dashboard.md`
Extract: All `## Session Log` entries from the past 7 days.
These contain what was built, what shipped, and what decisions were made.

### 1b. Progress Files — All Active Projects

Read recent entries from each file below (skip entries older than 7 days).
Projects are tiered by priority. Tier 1 content gets more weight in the article.

**TIER 1 — Primary Focus (real money or ministry)**

- `site-ai-tech-co/progress.txt` — Ascend Systems (ascendsystems.ai)
- `AI/CC/progress.txt` — Crown and Compass (men's book club, Skool)

**TIER 2 — Learning Projects & Side Experiments**

*Apps:*
- `app-lovenotes/progress.txt`
- `app-heirloom/progress.txt`
- `app-x-growth/progress.txt`
- `app-polymarket/progress.txt`
- `app-plancompass/progress.txt`
- `app-nexus/progress.txt`
- `app-subscription-admin/progress.txt`
- `app-tacoma-tracker/progress.txt`
- `app-wrestling-game/progress.txt`

*Sites:*
- `site-scdmv-alerts/progress.txt`
- `site-txdps-alerts/progress.txt`
- `site-recordstore-directory/progress.txt`
- `site-nationalparks-directory/progress.txt`
- `site-waterfall-directory/progress.txt`
- `site-camping-native/progress.txt`
- `site-pet-health-decoder/progress.txt`
- `site-pottydirectory/progress.txt`
- `site-jbmangum/progress.txt`
- `site-directory-factory/progress.txt`
- `site-design-system/progress.txt`
- `site-pharmacy/progress.txt`

*Tools & Infrastructure:*
- `chud/progress.txt`
- `worker-jbmangum-deploy/progress.txt`
- `AI/100 Days/progress.txt`
- `AI/app-x-content/progress.txt`
- `AI/app-clarkstark/progress.txt`
- `AI/headbanger/progress.txt`
- `AI/homelab/progress.txt`
- `progress.txt` (root — monorepo-level work)

If a file has no entries from this week, skip it.

### 1c. Journal — Emotional Texture (REQUIRED — Not Optional)
Read: `AI/journal/[current month].md`
Extract: Entries from the past 7 days.

**Journal content MUST appear in the article.** This is the difference between a
builder recap and a piece of writing. The journal grounds the week in human life —
a sore body, a conversation with a friend, a moment with the kids, a late night.
If none of that shows up, the article will read like a changelog.

**What to look for and USE:**
The journal usually contains at least one of these each week. Find it and put it
in the article explicitly — not as mood, as a concrete moment:

| Journal Content | How to Use It |
|----------------|---------------|
| A conversation with a friend | Paraphrase the insight, keep the human texture ("A friend told me he struggles with failure...") |
| Physical moment (sore, rucked, slept rough) | One sentence. Grounds the reader in Brian's actual week. |
| Game night / book club / church / family | A brief scene or reference. Shows there's a life outside the code. |
| A prayer or moment of clarity | Use it the way the voice guide says: shown, not preached. |
| An idea that surfaced | If it's funny or interesting, say it. ("Book club but for men, like Fight Club but with books instead of fights.") |
| Emotional tone of the week | Translate this into the article's overall register — not declared, just felt. |

**NEVER USE (keep private):**
- Specific struggles with addiction or sin patterns
- Other people's names or personal situations
- Business relationship tensions or investment decisions
- Anything that would embarrass Brian or anyone he mentions
- Private medical or emotional details about family members

**The test:** After writing the draft, ask: "Could you remove every journal-sourced
sentence and still have the same article?" If yes, the journal isn't in there yet.
At least one scene or moment from the journal should be load-bearing in the piece.

---

## Step 2: Identify the Week's Story

From the gathered material, find the most compelling narrative thread.
One of these usually emerges naturally:

| Pattern | Example |
|---------|---------|
| **Big ship** | A major feature or product deployed this week |
| **The turn** | Something didn't work, then it did (or still doesn't) |
| **The realization** | A lesson surfaced through the work |
| **The contrast** | What I built vs. what actually matters |
| **The number** | An honest metric that tells the week's story |
| **The conversation** | Something said to a friend/family member that crystallized the week |

Pick one thread. The other details become supporting texture, not competing stories.

---

## Step 3: Write the Draft

### Format
- **Length:** 500-900 words. Long enough to breathe, short enough to finish.
- **Structure:** No headers. No bullet points. Flowing paragraphs.
- **Sections:** Usually 3-5 paragraphs. Natural breaks with `---` if needed.

### Voice Rules (from `site-jbmangum/voice-guide.md`)

**Non-negotiables:**

NO EM DASHES. Zero. None. Use a period, a comma, a colon, or restructure the sentence.

NO LITOTES. A litotes is any negative-first construction that softens a direct
statement. They slip in easily. Scan every sentence before delivering.

Common litotes patterns to catch and kill:

| Litotes (FORBIDDEN) | Direct replacement |
|--------------------|--------------------|
| "Not because they're bad" | Cut or restate positively: "The subscriber hasn't found it yet" |
| "I'm not looking for sympathy" | Cut entirely — just make the honest statement |
| "Not for a bigger number" | "For clarity" |
| "I'm not cutting [X]" | "[X] stays." |
| "It wasn't easy" | "It was hard." / "It took three tries." |
| "Not bad for a first attempt" | "Better than I expected." |
| "I'm not saying it's perfect" | "It has rough edges." |
| "There's nothing wrong with..." | "This works because..." |
| "I can't complain" | State what's actually true |
| "Not a small thing" | "A big thing." |

**Specific scan to run before delivering:** Search the draft for every instance of
"not", "never", "no", "can't", "won't", "isn't", "wasn't", "haven't", "don't".
Each one is a potential litotes. Ask: "Is this avoiding a direct statement?"
If yes, rewrite it.

- NO hustle bro energy ("10x", "crushing it", "passive income machine")
- NO generic blog intros ("In this post...", "Let's dive in")
- NO preaching (faith shows up naturally, never instructed)

**Must-haves:**
- Open with a moment or a number, never a thesis
- At least one honest number (revenue, users, hours, lines of code)
- At least one moment of reflection that connects the build to something bigger
- One place where Brian is slightly uncomfortable being this honest — that's the good stuff
- Faith shown through action or observation, never declared

**Sentence rhythm:**
- Short sentences for facts and wins
- Medium sentences for context
- Longer sentences when the thought earns it
- Fragments sparingly, for emphasis

### Opening Patterns That Work
> "I built X this week. Here's what it cost me."
> "There's a thing on my monitor. It says [quote]. I wrote it three weeks ago."
> "Something happened on [day] that I keep thinking about."
> "[Number]. That's the [metric] as of [day]."
> "My [person] asked me [question]. I had to think about it longer than I expected."

### Reflective Layer
The best paragraph in the post connects the week's build to something bigger.
Not a lesson to be declared — a realization Brian arrived at through doing the work.

Look for the moment in the journal or progress notes where Brian observed something
about himself, not just about the code. That's the reflective layer.

### Closing
Don't summarize. Don't put a bow on it. End where the story lands —
on an honest moment, a small admission, or a forward-facing observation.
The reader should feel like they caught Brian mid-journey, not reading a recap.

---

## Step 4: Quality Check Before Delivering

**Litotes scan (run this first):**
Search the draft for every "not", "never", "no", "can't", "won't", "isn't",
"wasn't", "haven't", "don't". Read each sentence containing one. Ask: is this
softening a direct statement? If yes, rewrite it before moving on.

**Em dash scan:**
Search for "—". If found, fix it. No exceptions.

**Full checklist:**

- [ ] Litotes scan complete — zero negative-first constructions remain
- [ ] Em dash scan complete — zero em dashes remain
- [ ] Opens with a moment or number, not a thesis
- [ ] Contains at least one honest number (revenue, users, commits, hours)
- [ ] Journal content is load-bearing — remove it and the article loses something real
- [ ] At least one concrete human moment from the week (conversation, physical, family, friend)
- [ ] Faith is shown, not preached (or absent — both fine)
- [ ] Reflective layer earned through story, not declared
- [ ] Nothing private from the journal surfaces
- [ ] Reads like Brian talking to a friend, not a blog post
- [ ] Sounds slightly uncomfortable in at least one place — that's the good stuff

---

## Step 5: Deliver the Draft

Output the full article, ready to copy-paste into Substack.

Then offer:
1. A suggested Substack subject line (the post title)
2. A suggested subtitle/preview text (1 sentence)
3. A Twitter/X thread version (3-6 tweets, same voice, tighter)

---

## Formatting Rules (Non-Negotiable)

- **Every project/site reference MUST be a hyperlink.** If it has a URL, link it. bestwaterfalls.com becomes [bestwaterfalls.com](https://bestwaterfalls.com). Every time.
- **Rich text formatting throughout.** Bold key numbers, stats, and project names. Italicize movie/book/game titles. The article should look polished when pasted into Substack, not like plain text.
- **Image prompts must be photorealistic and editorial.** No AI slop. Think 35mm film, documentary photography, editorial magazine style. Objects telling the story, no staged scenes. Abstract is fine. Overproduced is forbidden.

---

## Notes for Future Sessions

- The best posts come from weeks where something didn't go as planned
- Brian's journal tone is usually more raw than what ends up published — that's correct
- The "prayer → coffee → code" morning routine is an anchor detail that grounds the voice
- When in doubt, cut the lesson and keep the story
- Progress.txt files contain the specific details (commit hashes, user counts, dollar
  amounts) that make the article feel real
- Litotes slip in as "not X" constructions that feel natural to write — the scan step
  is mandatory, not optional. Common offenders caught in practice: "Not because they're
  bad", "I'm not looking for sympathy", "Not for a bigger number", "I'm not cutting X"
- Journal content must be LOAD-BEARING, not atmospheric. First drafts without this rule
  produce recaps. The journal is what makes a recap a piece of writing.
- The X growth seed content (`app-x-growth/db/seed-content-v2.sql`) shows the tweet
  voice and core pillars — useful for understanding what Brian has been putting out
  publicly and what themes should echo in the Substack post
