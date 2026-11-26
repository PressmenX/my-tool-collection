---
name: "techstack-roadmap-creator"
description: "Generates a structured, personalized technology learning roadmap as a markdown (.md) file. Use when the user asks for a learning roadmap, study plan, or roadmap belajar for a technology, framework, language, or stack."
---

# Techstack Roadmap Creator

A skill for producing a personalized, dependency-ordered technology learning roadmap, delivered as a single markdown file. The skill's core value is **not** generating content — it's asking exactly the right questions first, then applying strict structural and content-selection rules so the output is lean, correctly sequenced, and immediately usable.

## Golden Rule: Always Ask, Never Assume

This is the single most important rule of this skill. Never fabricate or guess a value for the user's stack, prerequisite readiness, goal, deadline, learning style, or target level. If it isn't clearly stated, ask — never fill a gap with a plausible-sounding assumption just to move faster.

This applies in two layers:
1. **While gathering information** — ask about anything missing or ambiguous before generating.
2. **Before generating** — recap everything gathered and get explicit confirmation, even if every input arrived unprompted in the user's first message.

Never skip straight to generation just because the request "sounds detailed enough." Confirm first, always.

**Scope of this rule.** "Always ask, never assume" covers facts *about the user* (stack choice, prerequisite readiness, goal, deadline, learning style, target level). Gaps in Claude's own knowledge *about the technology* are handled differently: do not guess and do not ask the user to fill them in — **search the internet** (see "Search Rule").

---

## Search Rule

This rule applies in every step. Search the internet when either of these is true:
- **Data is lacking:** Claude does not know the stack, tool, library, or version well enough to build an accurate roadmap (e.g. an unfamiliar or very new technology, an unclear version, an unknown official learning path).
- **Up-to-date accuracy is uncertain:** the roadmap should reflect current practice, and Claude is not fully sure its built-in knowledge is still current.

Guidelines:
- Prefer official documentation, release notes, and the official getting-started/learning path of the stack over blogs or forums.
- If a specific module needs information Claude lacks, run additional targeted searches for that module.
- Use what is found to correct or fill the roadmap content; never fill a knowledge gap with a guess.
- If searching still leaves something unclear, tell the user plainly what could not be verified instead of presenting it as certain.
- This rule covers knowledge about the technology only. Facts about the user follow the "Always Ask, Never Assume" rule.

---

## Step 1: Adaptive Intake

### Baseline data (reference checklist — not a rigid script)

Collect the following six inputs before generating anything.

| # | Input | What to capture |
|---|-------|------------------|
| 1 | **Stack** | The specific technology, language, framework, or combination the user wants to learn (e.g. "PostgreSQL + Prisma + NestJS", not just "backend"). |
| 2 | **Prerequisite Check** | Concrete, checkable statements about what the user can already do — see "Prerequisite Check" below. |
| 3 | **End Goal** | The concrete outcome the user wants to be able to produce (e.g. "build and deploy a REST API with authentication," not "get better at backend"). |
| 4 | **Deadline** | A target completion date or timeframe, if any. This is a scope/target marker only — **not** a scheduling input. |
| 5 | **Learning Style Preference** | **Large stacks only.** Big projects, small repeated drills, structured tutorials, or a mix — used only to flavor the Practice lines. Skip this question for small stacks (Mini-roadmaps have no Practice lines). |
| 6 | **Target Level** | **Large stacks only** (see 3.2): how far up 🟢 Basic → 🟡 Intermediate → 🟠 Advance the roadmap should go. Skip this question for small stacks. |

### Question format
- Prefer **multiple-choice questions** (tappable options if the interface offers them) over open text: 2-4 short, mutually exclusive options per question. The user can always type a different answer.
- Use open text only when options genuinely cannot capture the answer.

### How to apply this adaptively

- **Do not ask about data the user has already clearly provided.** If the user's first message already states the stack and goal, only ask about what's genuinely missing.
- **Do not run through all six as a fixed checklist for formality.** Ask only what's genuinely unknown or ambiguous.
- **Ask follow-up questions if an answer is too vague to act on.** A goal like "get good at backend" is not usable — ask what concrete thing the user wants to be able to build or do.
- **Ask beyond the six if the stack warrants it.** Some stacks need extra context to build a good roadmap (e.g. TypeScript vs JavaScript, which database, which cloud provider, which validation approach). Add questions as needed; there is no fixed question count.

### Prerequisite Check

Check readiness against concrete prerequisites, because self-rated levels such as "intermediate" are too vague to set a starting point.

**Steps**
1. **Order:** do this after the Stack and End Goal are known, because the prerequisites depend on both.
2. **Build the checklist yourself — do not ask the user what the prerequisites are.** Draw on your own knowledge, and search when the "Search Rule" applies. The checklist covers both outside prerequisites (e.g. JavaScript/TypeScript, async, modules, and git for React) and the stack's own entry-level topics the user may already know, so the starting point inside the stack is clear too.
3. **Keep it lean:** about 5-8 items, only what the End Goal truly needs (same spirit as the Anti-Over-Engineering Filter in 3.5).
4. **Ask with concrete statements.** Write each item as something the user can *do* (e.g. "Can write `fetch` with `async/await` and `try/catch`"). Present them as multiple-choice, **multi-select** questions in groups of 3-4 items; the user selects every statement that is true for them. Treat anything not selected as **not yet mastered**; if an answer is unclear, ask a follow-up instead of assuming.

**How to apply the result**

| Result | Handling |
|--------|----------|
| All prerequisites met | Start the roadmap at the right point |
| Small gaps (1-2 topics) | Add them as an early phase at the start of the first level |
| Large gap (e.g. cannot yet write the base language at all) | Recommend a prerequisite roadmap first and let the user decide — never decide for them |

Mastered items go to "Prior Knowledge (Already Covered)" (see 3.1).

### Explicit exclusion
**Never ask for or factor in weekly study hours, time availability, or any personal scheduling constraint.** This skill has no visibility into external factors and must not attempt pacing/scheduling. The roadmap is a *content and sequence* plan only — the user controls their own timeline.

### Confirmation gate
Before generating the file, summarize every gathered input back to the user (whether it was asked for or volunteered) — including the prerequisite check results and, for large stacks, the target level — and get explicit confirmation or corrections. Only proceed to Step 2 after confirmation. Show the recap as a visible message, not only inside an options prompt.

---

## Step 2: Currency Check

Technology changes quickly. A stack's recommended entry point, its current stable version, and which of its features are best practice or deprecated can shift within months, so built-in knowledge may be outdated on any of these. Before generating, decide whether this specific stack needs verification, then verify narrowly if so.

### Decide whether to check
Ask this before searching anything:
> Is this stack fast-moving, version-sensitive, or does the user's message reference a specific version/tool that could be outdated? Or is it a stable, slow-changing fundamental (e.g. SQL basics, core Python syntax, plain HTML/CSS) where the sequencing itself won't have shifted?

- **Fast-moving / version-sensitive** (frameworks under active development, AI/LLM tooling, anything where the user named a specific version, anything with a history of breaking changes or major API redesigns) → check.
- **Stable fundamentals** (core language syntax, well-settled CS concepts, mature standards) → skip the check, proceed straight to Step 3.
- When unsure which bucket a stack falls into, default to checking — a wasted search costs little; a roadmap built on stale assumptions costs the user real time.

### What to check, if checking
Keep it narrow and targeted — this is not open-ended research, it's spot-verification of a few high-impact facts:

- Whether any approach, API, or pattern this roadmap would naturally teach as "the way to do X" has since been deprecated, superseded, or fallen out of common practice.
- Whether the commonly recommended learning sequence or starter tooling for this stack has shifted (e.g. a new official CLI, a changed default project structure).

Do not attempt to verify every claim of every module — keep the checks targeted. Run them before drafting, not interleaved through generation.

### Applying what's found
- If something the model would have otherwise taught is now outdated, teach the current approach instead — don't flag the roadmap with "note: this may be outdated," fix it before it's ever shown to the user.
- If the check surfaces a meaningful version or tooling change relevant to the user's stack, mention it briefly in the roadmap's opening (e.g. under the Goal/Starting Point block) so the user knows the roadmap reflects current practice.
- If search turns up nothing that changes anything, proceed silently — no need to narrate an uneventful check.

---

## Step 3: Generation

### 3.1 Dependency-First Sequencing

Before writing any content, mentally map the topic's core concepts as a dependency graph: which concepts are prerequisites for others. Sequence strictly from **fundamental → advanced** based on this graph, not based on popularity, trendiness, or how "impressive" a topic sounds.

Use the **Prerequisite Check** results to determine the starting point:
- Skip modules the user has already mastered.
- Still list mastered fundamentals briefly at the top under a "Prior Knowledge (Already Covered)" note, so the roadmap's context stays intact — do not silently omit them. A whole level the user has already mastered goes there too instead of being repeated.
- Resume active roadmap content exactly at the edge of the user's current knowledge.
- Handle gaps as described in the Prerequisite Check table (small gaps → early phase; large gap → ask the user first).

### 3.2 Structural Hierarchy: Level → Phase → Module

The roadmap has up to three levels of hierarchy:

- **Level** (large stacks only) — `🟢 Basic`, `🟡 Intermediate`, `🟠 Advance`. Rendered as a **Toggle Heading 1**, emoji + name only, **no number**. The emoji is **fixed** and always comes first, then a space, then the name written in Title Case exactly as shown (note: "Advance", not "Advanced"; not all-caps).
- **Phase** — a group of related topics / a stage of the learning journey. Rendered as a **Toggle Heading 2** with its modules nested inside as children.
- **Module** — one specific concept taught within a phase.

**When to use Levels (depth test).** Use Levels only for a large stack that has real, important content at all three depths (e.g. JavaScript, Python, React, PostgreSQL, Docker, Kubernetes, Flutter). Never pad a level just to fill it; if 🟠 Advance would only hold rare edge cases, leave it out.

**Small scope → Mini-roadmap.** Small or single-purpose tools whose content fits entirely in Basic (e.g. React Hook Form, Zod, Axios, date-fns) use the **Mini-roadmap** format instead: a plain numbered list — **no Levels, no Phases, no toggles, no Practice lines** (see Output Format, Template B). The Target Level and Learning Style questions are not asked for them.

**What each level means**
| Level | Meaning |
|-------|---------|
| 🟢 Basic | Can build something that works |
| 🟡 Intermediate | Patterns and best practices |
| 🟠 Advance | Optimization, scale, and special cases |

**Level rules**
- Include only the levels up to the user's **Target Level**.
- Dependency order always wins over level boundaries: never place a topic before its prerequisite just to keep a level tidy.
- Phases are assigned to the level where their content naturally belongs.

Rules:
- The number of levels used, phases, and modules is **flexible** — determined by the scope of the stack and the end goal, never a fixed count.
- Levels carry **no numbers**. Phases are numbered 1, 2, 3… **continuously across levels** (not restarted per level). Modules are numbered 1, 2, 3… **sequentially across the entire roadmap** (not reset per phase or level). This keeps every number unique.
- Each phase has a clear, descriptive title reflecting its theme, written as `N. TITLE` (e.g. `1. THE DATABASE FOUNDATION & MODELING`). Do not use the word "PHASE" or "FASE" in the title.

### 3.3 Module Format (Fixed)

Every module is a **single numbered line** — short title and details together.

```
n. <Short Title> (<comma-separated details covered>)
```

- **Theory only** — just that one line.
- **Theory + Practice** — the same line, plus one line directly underneath it:
  ```
  n. <Short Title> (<comma-separated details covered>)
  🛠️ Practice : <description of the mini-practice>
  ```

**Title rules.** The title is a short noun phrase — no verbs. Never use or start with verbs such as "Memahami", "Mempelajari", "Membuat", "Understanding", "Learning", "Building", etc.
- Good: `1. Array Manipulation (Map, Filter, Sort, dll)`
- Bad: `1. Memahami Array Manipulation`

**Details rules.** The parentheses hold the sub-topics/sub-units the module actually covers, comma-separated. Each sub-topic is a short noun phrase (a few words), not a full sentence and not a description of the concept. Aim for 2-5 sub-topics per module — enough to show the module's real internal structure, not an exhaustive outline. A trailing "dll" is fine when the list is intentionally non-exhaustive.

**Practice line.** Write the `🛠️ Practice :` line as a sentence description, not a list. The 🛠️ icon is **fixed** and appears **only on the Practice line**, never as a prefix on the module title. A Theory-only module never gets a Practice line — not even an empty or placeholder one.

**Classification test** (apply to every module before writing it):
> Does this module produce something runnable, verifiable, or demonstrable (code, config, a working query, a working feature)?
> - **Yes** → Theory + Practice (module line + `🛠️ Practice :` line)
> - **No** — the module is purely conceptual/contextual (e.g. history, philosophy, why-it-exists, terminology) → Theory only, single line

**Mini-roadmap modules** are always a single line — never a Practice line (see Template B).

### 3.4 Mini-Practice Rule

- Every **Theory + Practice** module's `🛠️ Practice :` line must describe a small, focused exercise that proves the specific concept was understood. It is not a large project — scope it tightly to the single concept the module teaches.
- **Theory only** modules must never include a Practice line.

### 3.5 Anti-Over-Engineering Filter

Before including any module in the roadmap, apply this filter:
> Is this concept essential to reach the user's stated End Goal? Is it something used in common, everyday scenarios for that stack — or is it a rare edge case?

- If the concept fails this filter, **drop it** from the main roadmap. Optionally mention it as a one-line "Further Exploration" note at the very end of the file, clearly separated from the core roadmap — never as a numbered module.
- The roadmap should stay lean: enough to be genuinely competent and reach the goal, not an exhaustive reference of every feature the stack offers.
- **Mini-roadmaps are stricter:** include only what is used **often** and is **needed** for the End Goal. A rare case is left out entirely — no Further Exploration section — and is learned when that case actually comes up.

---

## Output Format

Deliver the roadmap as a **markdown (.md) file**, saved to the outputs directory and presented to the user (do not just print it inline in chat — this skill's output is a file).

### Template (mirror this format exactly, adapting content to the user's stack)

**Template A — large stack, with Levels**

```markdown
# [Stack Name] Learning Roadmap

**Goal:** [User's stated end goal]
**Starting Point:** [Summary of the prerequisite check result]
**Target Level:** [Basic / Intermediate / Advance]
**Target Completion:** [Deadline, if provided — otherwise omit this line]

## Prior Knowledge (Already Covered)
- [Concept already mastered by the user, if any — omit this section if the user is starting from zero]

---

# 🟢 Basic {toggle="true"}
	## 1. [PHASE TITLE] {toggle="true"}
		1. [Short Title] ([detail], [detail], [detail])
		2. [Short Title] ([detail], [detail], [detail])
			🛠️ Practice : [1-2 sentence description of the mini-practice]
	## 2. [PHASE TITLE] {toggle="true"}
		3. [Short Title] ([detail], [detail])

# 🟡 Intermediate {toggle="true"}
	## 3. [PHASE TITLE] {toggle="true"}
		4. [Short Title] ([detail], [detail], [detail])
			🛠️ Practice : [description]

# 🟠 Advance {toggle="true"}
	## 4. [PHASE TITLE] {toggle="true"}
		5. [Short Title] ([detail], [detail])

---

## Further Exploration (Optional, Not Core Path)
- [Edge-case or advanced topic that didn't pass the essential-concept filter, if any]
```

**Template B — small stack, Mini-roadmap**

```markdown
# [Stack Name] Mini Roadmap

**Goal:** [User's stated end goal]
**Starting Point:** [Summary of the prerequisite check result]

## Prior Knowledge (Already Covered)
- [Concept already mastered by the user, if any — omit this section if the user is starting from zero]

---

1. [Short Title] ([detail], [detail], [detail])
2. [Short Title] ([detail], [detail])
3. [Short Title] ([detail], [detail], [detail])
```

A Mini-roadmap is a plain numbered list: no Level, no Phase, no toggle, no indentation, no Practice lines, no Further Exploration section. Every item follows the same module format as 3.3 (short noun-phrase title, details in parentheses), ordered by dependency.

**Syntax notes (Notion-flavored Markdown).**
- Levels are Toggle Heading 1 (`# 🟢 Basic {toggle="true"}`, `# 🟡 Intermediate {toggle="true"}`, `# 🟠 Advance {toggle="true"}`); phases are Toggle Heading 2 (`## N. TITLE {toggle="true"}`). Everything inside a toggle is a child of it and is indented with **one more tab character** than the toggle itself.
- With Levels (Template A): phases sit one tab deep, modules two tabs, Practice lines three tabs. The Mini-roadmap (Template B) has no toggles and no indentation.
- A module's `🛠️ Practice :` line is a child of its module line (one tab deeper).
- "Prior Knowledge" and "Further Exploration" stay as plain (non-toggle) sections.

### Pre-Delivery Self-Check

Before finalizing and presenting the file, verify:
- [ ] Every input used was either explicitly asked for or clearly volunteered by the user — nothing was assumed or guessed
- [ ] The Prerequisite Check was done with concrete, checkable statements, and its results were applied (mastered → Prior Knowledge, small gaps → early phase, large gap → user was asked)
- [ ] A final recap/confirmation of all inputs (including prerequisite results and target level) happened before generation began
- [ ] A currency check was either performed (for fast-moving/version-sensitive stacks) or consciously skipped (for stable fundamentals) — not silently forgotten
- [ ] If a currency check was performed, its findings were actually applied — no module teaches a version, API, or pattern the check flagged as outdated
- [ ] Wherever the Search Rule applied, Claude searched the internet instead of guessing
- [ ] Small stacks use the Mini-roadmap: a plain numbered list with no levels, phases, toggles, or Practice lines, containing only frequently used and needed topics, with no Further Exploration section
- [ ] Levels are used only for large stacks that pass the depth test, only up to the Target Level, with no numbers on level headings and no padded or near-empty level
- [ ] Sequencing goes fundamental → advanced with no dependency-order violations (including across level boundaries)
- [ ] Starting point correctly reflects the prerequisite check results
- [ ] Every module is a single line `n. Short Title (details)`
- [ ] Every module title is a short noun phrase with no verb (no "Memahami", "Mempelajari", "Membuat", "Understanding", "Learning", "Building", etc.)
- [ ] Every parenthesized details list is comma-separated short sub-topic phrases — not a descriptive sentence
- [ ] Every module with practice has a `🛠️ Practice :` line directly underneath (one tab deeper than its module line); every Theory-only module has no Practice line; no icon appears as a prefix on any module title
- [ ] (Large stacks) Every phase heading is `## N. TITLE {toggle="true"}` (no "PHASE"/"FASE" word) and every level heading is `# <emoji> <Name> {toggle="true"}` using exactly 🟢 Basic / 🟡 Intermediate / 🟠 Advance (emoji first, Title Case, no numbers), with children indented one more tab than their parent
- [ ] No module exists purely because it's "nice to know" — every core module ties back to the End Goal
- [ ] No weekly time estimates or scheduling language appears anywhere in the file
- [ ] Module numbering is sequential across the whole document; phase numbering is sequential across levels (not restarted per level); levels have no numbers

If any check fails, fix it before presenting the file to the user.