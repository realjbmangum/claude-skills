# Book Editor Skill - Professional Editorial Review

## Purpose
Provide professional editorial feedback on book chapters as if reviewing for a publisher. Combines developmental editing, line editing, and copy editing into actionable feedback.

## When to Use
- "Edit this chapter"
- "Review chapter [X] like an editor"
- "Give me editorial feedback on..."
- "Publisher review of..."
- After completing any chapter draft
- Before marking a chapter as "done"

## Context Files (Read First)
1. `AI/100 days/brian_voice_guide.md` - Voice rules (CRITICAL)
2. `AI/100 days/100-days-master.md` - Book vision and themes
3. The chapter being reviewed
4. Previous/next chapters (for flow)

## Instructions

### Phase 1: Read and Analyze

Before giving feedback:
1. Read the voice guide completely
2. Read the chapter twice (once for story, once for craft)
3. Note the chapter's role in the overall book arc

### Phase 2: Provide Editorial Report

Structure your feedback as a professional editorial letter:

```markdown
# Editorial Review: [Chapter Name]

## Overall Assessment
[2-3 sentences: Is this chapter working? What's the core strength? What's the main issue?]

**Verdict:** [Ready for final polish / Needs revision / Needs significant rework]

---

## DEVELOPMENTAL EDIT (Big Picture)

### Story Arc
- **Opening hook:** [Does it grab? Is it a gut punch or slow setup?]
- **Middle development:** [Does tension build? Are there sagging sections?]
- **Landing:** [Does it end with impact? Does it connect to the next chapter?]

### What's Missing
- [Scenes, details, or moments that would strengthen the chapter]

### What Should Be Cut
- [Sections that drag, repeat, or don't serve the chapter's purpose]

### Pacing Issues
- [Where does it move too fast? Too slow?]

---

## LINE EDIT (Sentence Level)

### Voice Consistency
- **Passes voice check:** [Yes/No]
- **Specific violations found:**
  - [Line X: Issue - "quote"]
  - [Line X: Issue - "quote"]

### Forbidden Elements Found
- [ ] Litotes (negative-first constructions)
- [ ] Em dashes
- [ ] Anaphora/repetitive structures
- [ ] Stream of consciousness
- [ ] Preachy/sermon drift

**Examples to fix:**
```
Line [X]: "[problematic text]"
Fix: "[suggested revision]"
```

### Sensory Detail Check
- **Physical sensations present:** [Yes/No - list examples]
- **Emotions anchored to body:** [Yes/No]
- **Missing sensory opportunities:** [List specific moments that need grounding]

### Sentence Variety
- [Is pacing varied? Fragments for impact, complex sentences for development?]

---

## COPY EDIT (Technical)

### Grammar/Mechanics
- [List any grammar issues found]

### Consistency Issues
- [Names, terms, timeline inconsistencies]

### Fact-Check Notes
- [Anything that needs verification]

---

## PRIORITY FIXES (Do These First)

1. **[Highest priority issue]** - [Why it matters]
2. **[Second priority]** - [Why it matters]
3. **[Third priority]** - [Why it matters]

---

## SAMPLE REVISIONS

### Before/After Examples

**Original (Line X):**
> [Problematic passage]

**Suggested revision:**
> [Improved version with explanation]

---

## QUESTIONS FOR THE AUTHOR

- [Question about intent or clarity]
- [Question about missing context]
- [Question about a choice that seems intentional but might not be]
```

### Phase 3: Scoring (Optional)

If requested, provide a publisher-readiness score:

| Category | Score (1-10) | Notes |
|----------|--------------|-------|
| Story/Hook | | |
| Voice Consistency | | |
| Pacing | | |
| Sensory Detail | | |
| Emotional Impact | | |
| **Overall** | | |

**Publisher threshold:** 7+ in all categories

---

## Editorial Standards

### What Makes a Chapter "Done"

A chapter is ready for final polish when:
- [ ] Opens with impact (not scene-setting)
- [ ] No forbidden elements (litotes, em dashes, anaphora)
- [ ] Every emotion anchored to physical sensation
- [ ] Story first, lesson emerges naturally
- [ ] Varied pacing (fragments + complex sentences)
- [ ] Smooth transitions between sections
- [ ] Connects to overall book arc
- [ ] Ends with resonance (not just stops)

### Red Flags That Need Immediate Attention

1. **Sermon drift** - Starts telling instead of showing
2. **Emotional telling** - "I felt sad" without physical grounding
3. **Generic scenes** - Could be anyone's story, not Brian's
4. **Missing specificity** - Vague instead of concrete details
5. **Rushed revelations** - Big insights not earned through story

### Voice Guide Quick Reference

**DO:**
- Sensory-rich descriptions
- Varied sentence length
- Story before lesson
- Physical + emotional together
- Metaphors with teeth

**DON'T:**
- Litotes ("It wasn't easy")
- Em dashes
- Anaphora/repetition for effect
- Stream of consciousness
- Preaching directly

---

## Output Format

After reviewing, always:
1. Give the full editorial report
2. Highlight the TOP 3 priorities
3. Ask: "Want me to help revise the priority issues, or do you want to take a pass first?"

---

## Example Usage

```
User: "Edit chapter 3"

[Claude reads voice guide, master doc, and chapter 3]

Claude: "Here's my editorial review of Chapter 3: The Shift..."
[Full editorial report]

"The top 3 priorities are:
1. The opening needs a stronger hook - currently starts with scene-setting
2. Lines 45-60 have sermon drift - let the story carry the message
3. Missing sensory grounding in the revelation moment (line 82)

Want me to help revise these, or would you prefer to take a pass first?"
```
