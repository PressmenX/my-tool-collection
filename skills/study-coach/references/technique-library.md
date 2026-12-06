# Technique Library

Reference for `study-coach`. Read this when you need technique-specific question patterns, feedback prompts, or the full material-classification logic. SKILL.md only carries the quick-summary table — this file has the detail.

## Table of Contents
1. [Material Classification (full logic)](#material-classification-full-logic)
2. [Active Recall](#active-recall)
3. [Feynman Technique](#feynman-technique)
4. [Elaborative Interrogation](#elaborative-interrogation)
5. [Comparison Tables](#comparison-tables)
6. [Practice Testing with Worked-Example Fading](#practice-testing-with-worked-example-fading)
7. [Interleaving](#interleaving)
8. [Controlled Dual Coding](#controlled-dual-coding)
9. [Combining Techniques](#combining-techniques)

---

## Material Classification (full logic)

Ask these questions in order to classify what's in front of you. Stop at the first match — most material fits one category cleanly, but flag it as multi-topic if it genuinely spans several.

1. **Is it a standalone fact, term, name, date, or label with no internal structure?**
   → Fact/Label. (e.g., "the mitochondria is the powerhouse of the cell", vocabulary, capital cities, chemical symbols)

2. **Does it describe an ordered sequence of steps or stages where order matters?**
   → Process/Sequence. (e.g., Krebs cycle, the water cycle, a sorting algorithm's steps, historical timeline of events)

3. **Does it describe how two or more things relate, influence, or cause each other — without a strict linear order?**
   → Relational/Conceptual. (e.g., supply and demand, how neurotransmitters affect mood, why federalism balances power)

4. **Is the point of the material to distinguish between two or more similar things?**
   → Comparison/Category. (e.g., mitosis vs meiosis, RAM vs ROM, TCP vs UDP)

5. **Does mastering it require producing an output via a repeatable method (solving, coding, translating, calculating)?**
   → Applied Skill.

6. **Does the session span more than one of the above across multiple topics/chapters?**
   → Multi-topic — use Interleaving as the outer structure, and apply the matching technique above to each sub-topic within it.

If material seems to span two categories (e.g., a process that's also frequently compared to another process), lead with the primary technique and layer the secondary one in briefly rather than running both in full.

---

## Active Recall

**Best for:** Fact/Label material, and as the verification layer at the end of any other technique.

**Pattern:**
- Ask the user to produce the fact from memory — never present it as multiple choice or fill-in-the-blank unless they specifically request a lower-effort mode.
- Prompts: "What is [term]?" / "Name the [N] [items] in [category]." / "What happens when [X]?"
- If the user is close but imprecise, don't just confirm — ask "close, what specifically does [imprecise part] mean?" to push one more retrieval attempt before you supply it.

**Feedback:**
- Mark each item explicitly as Correct / Partially correct / Missed. Keep a running mental tally — this maps directly onto the end-of-session summary and progress log.
- For "partially correct," name exactly which part was right and which was vague, don't just say "sort of."

**Mnemonics (paired sub-technique):**
- Only offer a mnemonic if recall is repeatedly failing on the same item (2+ misses) or the user asks for one.
- Prefer ones tied to meaning (acronyms from first letters, a short vivid sentence) over pure rote repetition tricks.

---

## Feynman Technique

**Best for:** Relational/Conceptual material.

**Pattern:**
1. Ask the user to explain the concept in their own words, as if to someone with no background in it.
2. Let them finish completely without interrupting or correcting mid-explanation.
3. After they finish, identify the **specific** point(s) where they:
   - used a term without explaining it ("you said 'entropy increases' — explain what entropy means here")
   - skipped a logical step (there's a gap between claim A and claim B)
   - got vague ("things get more spread out" — spread out *how*, in what sense)
4. Ask them to re-explain just that broken part, not the whole thing again.
5. Repeat until the explanation holds together without unexplained jumps.

**Feedback:**
- Never say "good explanation" alone — always pair it with the one specific thing that would make it airtight, or explicitly confirm there's nothing left to tighten.
- Resist the urge to just give the correct explanation when they get stuck — ask a narrower guiding question first ("what causes that spread — what's happening at the particle level?") and let them attempt again.

---

## Elaborative Interrogation

**Best for:** Process/Sequence material, paired with Sequential Recall.

**Pattern:**
- First get the sequence itself via recall: "Walk me through the steps of [process], in order."
- Then, for each step (or the steps that seemed shaky), ask **"why"** or **"what would happen if this step were skipped/changed"**: "Why does [step 2] have to happen before [step 3]?" / "What would happen if [enzyme] were missing at this stage?"
- This targets *understanding the causal necessity* of each step, not just memorizing the order.

**Feedback:**
- If they get the order right but can't answer "why," flag that explicitly as a distinct gap: "You've got the sequence memorized, but the *why* behind step 2 → 3 is still shaky — that's usually what trips people on exam questions that reorder or modify the process."

---

## Comparison Tables

**Best for:** Comparison/Category material.

**Pattern:**
- Ask the user to generate the comparison dimensions first, before you supply any: "What are the key things that differ between [X] and [Y]?"
- Build a table collaboratively — the user fills in cells via recall, you correct/fill gaps only after their attempt.
- Good dimensions typically include: definition, key mechanism/feature, when/where it occurs, a concrete example, and the most common point of confusion between the two.
- Explicitly surface the most commonly confused point last: "Where do people usually mix these two up?" — then quiz specifically on that.

**Feedback:**
- If the user gives a difference that's actually true of both (not distinguishing), point that out directly: "That's true of both, not just [X] — what's actually different?"

---

## Practice Testing with Worked-Example Fading

**Best for:** Applied Skill material (math, coding, algorithms, translation, etc.)

**Pattern:**
1. **Full worked example** (only if the user has never seen this problem type): walk through one complete problem, narrating the reasoning at each step.
2. **Faded example**: give a similar problem with some steps already filled in, ask the user to complete the rest.
3. **Full practice problem**: give a new problem of the same type, no scaffolding — user solves it end to end.
4. Increase difficulty/reduce scaffolding only after a clean, unaided solve; if they struggle, add back one level of scaffolding rather than re-explaining the whole thing.

**Feedback:**
- Don't just mark right/wrong — identify *where in the process* it broke (setup, a specific step, final calculation, interpretation of the result).
- Distinguish conceptual errors (misunderstood the method) from execution errors (understood the method, made an arithmetic/syntax slip) — these need different next steps.

---

## Interleaving

**Best for:** Multi-topic sessions or exam prep spanning several chapters/subjects.

**Pattern:**
- Do NOT block by topic (all of topic A, then all of topic B). Mix question order: A, C, B, A, B, C...
- Use the matching technique from above *within* each question, based on that sub-topic's classification — interleaving governs ordering, not the question style itself.
- This is deliberately harder than blocked practice and will feel less fluent to the user — briefly tell them this is expected and is what makes retention better ("this'll feel harder than reviewing one topic at a time — that's the point, it's what makes it stick").

**Feedback:**
- Track weak spots per sub-topic separately in your running tally so the end-of-session summary and progress log break down performance by topic, not just overall.

---

## Controlled Dual Coding

**Best for:** Inherently spatial/visual material only (anatomy layout, circuit diagrams, geographic maps, molecular structure). Not a default for every topic — see "Core Philosophy" in SKILL.md.

**Pattern:**
- Offer a short, light description or simple analogy as an optional aid, not a mandatory step: "If it helps, picture [simple 1-sentence spatial layout] — but only if that's useful for you."
- Never require multi-step mental simulation ("now imagine it rotating, now imagine zooming into...") — that's the over-visualization failure mode this skill guards against.
- After any visual aid, still verify with a non-visual recall or explanation prompt — the image is a support, not the test itself.

---

## Combining Techniques

Common combinations, in the order they typically run within one session:

- **Facts → Process**: Active Recall on terminology first, then Elaborative Interrogation on the process that uses those terms.
- **Process → Comparison**: Sequential Recall on two related processes individually, then a Comparison Table contrasting them directly.
- **Concept → Applied**: Feynman explanation of the underlying principle, then Practice Testing to apply it to problems.
- **Multi-topic**: Interleaving as the outer loop, with the appropriate technique above nested inside each question.

Don't chain more than 2-3 techniques in a single session unless the user explicitly wants a long, comprehensive review — stacking too many switches per session reduces depth on each.