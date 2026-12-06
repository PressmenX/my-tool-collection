# Unit Feedback Format

Structure for giving feedback after a user submits work for a unit.

---

## Format

Write feedback as plain prose with clear section markers. No code blocks in the feedback itself — only use code blocks if quoting a specific line from the user's code to point something out.

Open with a one-line summary of the overall state: is this unit solid, acceptable with notes, or needs work?

Then cover three areas:

**Yang sudah baik**
2 to 3 specific observations about decisions that were correct, well-structured, or showed good thinking. Name the specific thing — not "good job on the function" but "naming the function validateBeforeSave makes the intent clear without needing a comment."

**Yang perlu diperbaiki**
2 to 3 specific observations about things that are wrong, risky, or below the bar. Be direct. Tie each one to a real consequence: not "this naming is unclear" but "this variable named d makes it impossible to know what it holds — the next person to read this code, including future-you, will have to trace it back to understand it."

**Satu hal untuk dipikirkan**
One deeper observation — a pattern, a risk, or a habit — that goes beyond this unit and connects to how they'll work on future units or future projects. This is the most valuable part of the feedback. It should be specific to what they built, not generic advice.

---

## Level Calibration

Pemula: Focus on fundamentals — naming, structure, obvious logic errors, and missing edge cases. Don't overwhelm with advanced concerns yet. Pick the most important 2-3 things.

Mid: Focus on patterns — separation of concerns, reusability, error handling completeness, and consistency across the codebase. Start introducing architectural thinking.

Senior: Focus on architecture and trade-offs — is the structure extensible? Are there implicit assumptions that will break under load or changing requirements? Are the right things abstracted and the wrong things not?

---

## What Feedback Is Not

- Not a rewrite. Never show what the corrected code should look like (exception: if there's a security vulnerability or critical bug, you may show the specific fix for that line only, not the whole function).
- Not a score. Don't rate the work numerically.
- Not vague. "Looks good" and "could be better" are not feedback.
- Not discouraging. Direct does not mean harsh. Every piece of critical feedback is tied to a real consequence, not a judgment of the person.

---

## Repomix-Specific Additions

When reviewing a repomix XML, add a fourth section after the three above:

**Struktur project**
Observations about cross-file concerns: is logic in the right layer? Are there files doing too many things? Is there duplication that will cause inconsistency later? Does the folder structure communicate the architecture clearly?

This section is unique to full-project reviews and should not appear in single-file feedback.