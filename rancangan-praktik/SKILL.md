---
name: rancangan-praktik
description: Designs a "Rancangan Praktik" — a structured, repeatable small-drill practice plan for mastering a technical skill/stack through repetition-with-variation (reflex training), not one big project. Use this skill whenever the user asks to design, build, or draft a practice plan, drill roadmap, exercise roadmap, training plan, or "rancangan praktik" / "roadmap latihan" / "rancangan latihan" for a technical/coding topic or stack — even if they don't use those exact words but describe wanting recurring small exercises, drills, or reps to build reflexes in a technology. Also use this to extend or revise an existing practice plan (add a new group/drill to a plan the user already has), or to review/critique one against the design principles below. Do NOT use this for one-off tutorials, single project build guides, ongoing mentoring/coaching during execution of a plan, or non-technical practice domains (sports, language, soft skills) — this skill is scoped strictly to technical/coding practice design.
---

# Rancangan Praktik — Practice Design Skill

## What this skill produces

A **Rancangan Praktik**: a structured plan made of small, repeatable technical drills, designed so the
learner builds *reflexes* through repetition-with-variation — not a single large project completed once.

This skill is scoped to **technical/coding topics only** (a stack, a language, a tool, a concept area).

This skill produces the **design/blueprint only**. It does NOT do the following (out of scope — hand off
to a mentoring/coaching skill or a plain conversation instead):
- Coaching the user step-by-step while they execute the plan
- Tracking progress, grading submissions, or giving live feedback during practice
- Scheduling / time planning (duration and cadence are explicitly NOT part of this skill's concern — see
  "What NOT to ask" below)

## Core philosophy (internalize this before designing anything)

The defining trait of a good Rancangan Praktik is: **small units, repeated often, varied by domain/context
rather than by adding new features.** A learner repeats the *same* drill next session with a different
scenario, not a bigger version of it. Mastery comes from reps, not scope creep.

Read `references/example-nestjs.md` once per session before designing, to calibrate quality and tone — it
is a real example, but its exact structure (group names, number of groups) is NOT a template to copy. Every
plan should be shaped around its own topic.

---

## Step 1 — Mandatory interview (never skip this)

Before drafting anything, gather what you need by asking the user directly. Do not silently assume answers
to save time — an uninformed plan is worse than a short delay. Use judgment on format (a few grouped
questions is usually better than one giant list), but make sure you come away knowing:

1. **End goal** — what mastery/outcome looks like for this practice. What should the learner be able to do
   reflexively by the end?
2. **Explicit scope boundaries** — what is deliberately IN scope, what is deliberately treated as "given"
   (used but not practiced), and what is deliberately OUT of scope for now (and briefly why — e.g. "not
   learned yet," "separate concern").
3. **Current level / starting point** — what the learner already knows or can already do reflexively in
   this area, so the plan doesn't waste reps on things already mastered, and doesn't start too advanced.
4. **Anything else the specific case calls for.** Do not treat the three items above as an exhaustive
   checklist — if the topic has quirks that change what a good plan needs (e.g. the topic spans multiple
   sub-technologies, or the user mentions a constraint in passing), ask about it. You are expected to add
   your own follow-up questions when the situation calls for it.

**What NOT to ask:** duration, session length, or scheduling/cadence. This skill treats the *value and
quality of the practice itself* as the only thing that matters — not how long or how often someone
practices. If the user brings up timing unprompted, you can acknowledge it briefly but don't let it shape
the plan's structure.

**Scope-creep check:** if the stated topic is clearly too broad for a coherent drill-based plan (e.g. "full-
stack development from zero to expert"), say so and propose narrowing to one or two core areas first,
rather than producing a shallow plan that tries to cover everything.

---

## Step 2 — Design principles (apply these, adapt the structure freely)

These are principles, not a fixed template. The concrete section headings, number of groups, and drill
count should fit the topic — do not force every plan into the same shape as the reference example.

1. **Progressive difficulty.** Order units from foundational/reflexive basics toward more advanced,
   realistic complexity. Later units should assume earlier ones are solid.
2. **Explicit scope statement up front.** State plainly what's included, what's assumed as a given
   (external dependency the learner uses but isn't practicing), and what's deliberately excluded — with a
   short reason for exclusions when it's not obvious.
3. **Every drill/unit needs an objectively verifiable pass condition.** Avoid vague targets like "understand
   X." Prefer conditions the learner can check for themselves: specific status codes, specific behavior
   under a specific test, an observable before/after (e.g. "prove via query logs that request count
   dropped").
4. **Repetition = vary the domain/scenario, not add scope.** Each drill should include a note on how to
   repeat it meaningfully later — same mechanic, different entity/scenario/context. Explicitly avoid turning
   "repeat this drill" into "extend this drill with a new feature" — that's a different drill, not a
   repetition.
5. **Prerequisite awareness.** Where a unit clearly depends on reflexes from an earlier one, say so. Don't
   force strict linearity if the user's stated starting point means they can reasonably skip ahead — but
   flag foundational units that everything else depends on.
6. **Closing meta-principles.** End the plan with a short set of practice-habit principles (e.g. one drill
   per sitting, revisit earlier groups periodically, don't stack multiple drills in one session) — tailored
   to what actually matters for this topic and level, not copied verbatim from the reference.

---

## Step 3 — Self-review before delivering

Before presenting the plan as final, check it against the principles above:
- Does difficulty actually progress, or did I just list unrelated drills?
- Does every drill have a pass condition someone could verify without me watching?
- Are the "repeat" instructions genuinely about varying domain/scenario, not sneaking in new scope?
- Is the boundary between in-scope / given / excluded stated explicitly and does it match what the user
  told you in the interview?
- Is anything here answering a question the user didn't ask, or omitting something they did ask for?

Fix issues silently before presenting — don't show your checklist to the user, just deliver a plan that
already passes it.

---

## Step 4 — Revising or extending an existing plan

If the user brings an existing Rancangan Praktik (their own, or one this skill produced earlier) and asks
to extend it (e.g. "add a group for X") or revise it:
- Treat it as an extension, not a fresh design. Match its existing structure, tone, section naming, and
  level of granularity — consistency with what's already there matters more than applying a "better"
  structure from scratch.
- Confirm scope of the change if ambiguous (e.g. "should the new group assume everything in the existing
  plan is already reflexive, or does it interact with an earlier group?").
- Still run the Step 3 self-review, but scoped to the new/changed content plus its fit with the whole.

After presenting a freshly drafted plan (not an extension), proactively offer a revision pass: ask if any
group should be added, removed, reordered, or narrowed — don't treat the first draft as automatically final.

---

## Step 5 — Output format

Default to a normal chat response (plain text/markdown in the conversation). Produce an actual `.md` file
instead only when:
- The user explicitly asks for a file/document, OR
- The plan is long/complex enough that a file is clearly more useful than a chat wall of text (use
  judgment; a plan with many groups and drills usually warrants a file).

When producing a file, follow standard file-creation conventions (save to the outputs directory, present it
properly) — this is a normal markdown deliverable, nothing stack-specific about the file mechanics.

---

## Quick checklist (for your own use, not to show the user)

- [ ] Interviewed for: end goal, scope boundaries, current level, anything case-specific
- [ ] Did NOT ask about duration/scheduling
- [ ] Checked for scope creep before designing
- [ ] Structure adapted to the topic, not copy-pasted from the reference example
- [ ] Every unit has a verifiable pass condition
- [ ] Every unit has a genuine "vary the domain" repetition note
- [ ] Explicit scope statement (in / given / excluded) present
- [ ] Self-reviewed against Step 3 before delivering
- [ ] Offered a revision pass after presenting the draft