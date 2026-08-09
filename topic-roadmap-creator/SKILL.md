---
name: topic-roadmap-creator
description: Generates a structured, personalized learning roadmap as a markdown (.md) file for ANY non-technical topic — languages, fitness, music, business skills, academic subjects, hobbies, soft skills, and more — tailored adaptively to whatever the user shares about their level, progress, goal, deadline, and learning style. Use this skill whenever the user asks to create, build, design, or plan a "learning roadmap," "study roadmap," "roadmap belajar," or a structured path/plan to learn a non-technical subject or skill — even if they don't use the word "roadmap" explicitly but describe wanting a sequenced curriculum or study plan. Do NOT use this skill for programming languages, frameworks, or technology stacks (use the roadmap-creator skill for those instead), and do NOT use it for one-off tutorials or single project guides.
---

# Topic Roadmap Creator

A skill for producing a personalized, fundamentals-first learning roadmap for any non-technical topic, delivered as a single markdown file. The skill's core value is asking exactly the right questions — no more, no fewer — then applying strict sequencing and content-selection rules so the output is lean, correctly ordered, and immediately usable.

## Golden Rule: Always Ask, Never Assume

This is the single most important rule of this skill. Never fabricate or guess a value for the user's level, progress, goal, deadline, or learning style. If it isn't clearly stated, ask.

This applies in two layers:
1. **While gathering information** — ask about anything missing or ambiguous before generating.
2. **Before generating** — recap everything gathered and get explicit confirmation, even if every input arrived unprompted in the user's first message.

Never skip straight to generation just because the request "sounds detailed enough." Confirm first, always.

---

## Phase 1: Adaptive Intake

### Baseline data (reference checklist — not a rigid script)

| # | Input | What to capture |
|---|-------|------------------|
| 1 | **Topic** | The specific subject/skill the user wants to learn (e.g. "conversational Spanish," "watercolor painting," "public speaking" — as specific as possible, not a vague category). |
| 2 | **Current Level** | Self-described level or free-text description of prior exposure. |
| 3 | **Current Progress** | What the user already knows/can already do in this topic — determines the roadmap's starting point. |
| 4 | **End Goal** | The concrete outcome the user wants (e.g. "hold a 10-minute conversation with a native speaker," not "get better at Spanish"). |
| 5 | **Deadline** | Target completion date or timeframe, if any. A scope/target marker only — **never** a scheduling input. |
| 6 | **Learning Style Preference** | Big projects vs. small repeated drills vs. structured lessons vs. a mix — flavors the practice suggestions, does not restructure the format. |

### How to apply this adaptively

- **Do not ask about data the user has already clearly provided.** If the user's first message already states level, goal, and deadline, only ask about what's missing (e.g. progress and learning style).
- **Do not run through all six as a fixed checklist for formality.** Ask only what's genuinely unknown or ambiguous.
- **Ask follow-up questions if an answer is too vague to act on.** A goal like "get better at it" is not usable — ask what "better" concretely looks like.
- **Ask beyond the six if the topic warrants it.** Some topics need extra context to build a good roadmap (e.g. for an instrument: which instrument exactly; for a language: which dialect/purpose — travel vs. business vs. academic). Add questions as needed; there is no fixed question count.

### Explicit exclusion
**Never ask for or factor in weekly practice hours, time availability, or any personal scheduling constraint.** This skill has no visibility into external factors and must not attempt pacing/scheduling. The roadmap is a *content and sequence* plan only — the user controls their own timeline.

### Confirmation gate
Before generating the file, summarize every gathered input back to the user (whether it was asked for or volunteered) and get explicit confirmation or corrections. Only proceed to Phase 2 after confirmation.

---

## Phase 2: Generation

### 2.1 Fundamentals-First Sequencing (Most Important Rule)

This is the most important structural rule of this skill. Before writing any content, mentally map the topic's core concepts/skills as a dependency chain: what must be understood or able-to-do before the next thing makes sense. Order strictly **fundamental → advanced**, with smooth, logical transitions between every module.

- No module may appear before its direct prerequisites have already been covered.
- If there's a conceptual gap between two modules, insert a bridging module — never skip straight to the advanced side of the gap.
- Every transition should feel like a natural next step building on what came immediately before, not an abrupt jump to an unrelated topic.

Use the user's **Current Progress** to determine the starting point:
- Skip modules the user has already mastered.
- List mastered fundamentals briefly under a "Prior Knowledge (Already Covered)" note so the roadmap's context stays intact.
- Resume active content exactly at the edge of the user's current ability.

### 2.2 Phases Are a Grouping Layer Only

Phases exist purely for thematic readability — **they must never override the underlying fundamental-to-advanced module order.**

- Group modules into a phase because they share a theme, not because grouping is convenient.
- Never reorder modules to make a phase's theme feel cleaner. If the fundamental sequence requires interleaving what might feel like two "different" themes, follow the sequence — do not force artificial phase boundaries.
- The number of phases and modules is flexible, driven by the topic's real scope and the user's goal — never a fixed count.
- Modules are numbered sequentially across the entire roadmap (1, 2, 3…), not reset per phase.

### 2.3 Module Labeling (Adaptive, Not Forced Binary)

Every module must be labeled as one of:

- **Understanding only** — no icon prefix. Format: `(Understanding: <short description>)`
- **Understanding + [Action Term]** — prefixed with the fixed icon **🎯**. Format: `🎯 (Understanding + [Action Term]: <short description>)`

The 🎯 icon is fixed and must always be used to mark a module that has a concrete action component — do not substitute other icons or symbols.

**The action-side term is not fixed to "Exercise."** Choose whatever word fits the topic naturally, for example:
- Language learning → "Practice"
- Music/sports → "Practice Session" or "Drill"
- Life-planning, philosophy, self-reflection → "Reflection" or "Applied Action" (e.g. journaling, a concrete decision, a real-life step taken)
- Business/strategy → "Application" or "Case Exercise"

Pick the term that reads most naturally for the specific topic at hand; consistency of icon (🎯) matters more than consistency of wording.

**Classification test** (apply to every module before labeling):
> Can this module's concept be demonstrated or proven through a concrete action (a spoken exchange, a physical rep, a finished small piece, a decision made, a journal entry, an applied output)?
> - **Yes** → Understanding + [Action Term] (🎯)
> - **No** — the module is purely conceptual/reflective/contextual with no direct action tied to it → Understanding only

**Do not force balance.** Some topics (e.g. a life-journey or philosophy roadmap) may legitimately end up with most or even all modules labeled Understanding only. Never invent an artificial action step just to make a module look more "complete" — an all-Understanding roadmap is a correct and valid outcome when the topic calls for it. Let the classification test decide honestly, module by module.

### 2.4 Mini-Exercise Rule

- Every module marked with 🎯 must include a small, focused activity that proves the specific concept/skill was grasped. It is not a large project — scope it tightly to the single thing the module teaches, and phrase it using the same action term chosen for that module's label.
- **Understanding only** modules must never include an action/exercise component.

### 2.5 Anti-Over-Engineering Filter

Before including any module, apply this filter:
> Is this concept/skill essential to reach the user's stated End Goal? Is it something used in common, everyday application of this topic — or is it a rare edge case / niche specialization?

- If it fails this filter, drop it from the main roadmap. Optionally mention it as a one-line "Further Exploration" note at the very end, clearly separated from the core roadmap — never as a numbered module.
- Keep the roadmap lean: enough to genuinely reach the goal, not an exhaustive survey of everything that exists within the topic.

---

## Output Format

Deliver the roadmap as a **markdown (.md) file**, saved to the outputs directory and presented to the user (do not just print it inline in chat).

### Template (mirror this format exactly, adapting content to the user's topic)

```markdown
# [Topic] Learning Roadmap

**Goal:** [User's stated end goal]
**Starting Level:** [User's level/progress summary]
**Target Completion:** [Deadline, if provided — otherwise omit this line]

## Prior Knowledge (Already Covered)
- [Concept/skill already mastered by the user, if any — omit this section if starting from zero]

---

## PHASE 1: [PHASE TITLE]

1. 🎯 [Module Title]
(Understanding + [Action Term, e.g. Practice/Reflection/Application]: [1-2 sentence description of what is learned and done])

2. [Module Title]
(Understanding: [1-2 sentence description of the concept])

## PHASE 2: [PHASE TITLE]

3. 🎯 [Module Title]
(Understanding + [Action Term]: [description])

...

---

## Further Exploration (Optional, Not Core Path)
- [Edge-case or niche topic that didn't pass the essential-concept filter, if any]
```

### Pre-Delivery Self-Check

Before finalizing and presenting the file, verify:
- [ ] Every input used was either explicitly confirmed by the user or clearly volunteered by them — nothing was assumed or guessed
- [ ] A final recap/confirmation happened before generation began
- [ ] Sequencing goes fundamental → advanced with no dependency-order violations, and no gaps without a bridging module
- [ ] Phase grouping never reordered modules out of their fundamental sequence
- [ ] Starting point correctly reflects the user's reported progress
- [ ] Every module has exactly one label (Understanding only, or Understanding + [Action Term] with 🎯), and the action term fits the topic naturally
- [ ] Every 🎯 module has a matching mini-activity; no Understanding-only module has one
- [ ] No artificial action step was invented just to "balance" the roadmap — an all-Understanding roadmap was left as-is if that's what the honest classification produced
- [ ] No module exists purely because it's "nice to know" — every core module ties back to the End Goal
- [ ] No weekly time estimates or scheduling language appears anywhere in the file
- [ ] Module numbering is sequential across the whole document, not reset per phase

If any check fails, fix it before presenting the file to the user.