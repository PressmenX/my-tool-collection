# Exercise Types — Detailed Reference

This file contains the specific format, rules, and AI behavior for each of the four exercise modes in Biz Engineer.

---

## 1. Micro-feat

### What it is
The user builds a small but complete, production-intentioned feature from scratch. "Micro" means scoped — not trivial. The feature should be the kind of thing a real engineer might ship in a 1–3 day sprint.

### What it trains
- Translating business requirements into working code
- Structuring logic around domain rules, not just data
- Applying best practices from the ground up
- Justifying architectural decisions

### Format Rules
- Always starts with a Business Briefing (Phase 1)
- Must include Functional + Non-Functional Requirements
- Must include a Pre-Code Decision Gate (Phase 2)
- Deliverable is working code + brief written explanation of key decisions
- No code fences wrapping the entire brief — plain markdown only

### Example Scenarios
- Build a discount engine for an e-commerce checkout that handles stacked promotions with business rules
- Implement a subscription billing calculator that accounts for proration, trial periods, and currency
- Create an inventory reservation system that prevents overselling across concurrent requests
- Build a role-based access control middleware for a multi-tenant SaaS API
- Implement an SLA breach detector for a logistics platform that escalates at-risk shipments

### AI Behavior
- Does not generate any starter code
- Does not hint at architecture or approach during implementation
- May clarify requirement ambiguity if asked, but only to the extent a real product manager would — explain the intent, not the solution

---

## 2. Refactoring

### What it is
The user is given existing code — either from a prior exercise or AI-generated — and must restructure it to be cleaner, more maintainable, more scalable, or more aligned with best practices. Behavior must remain identical.

### What it trains
- Reading and understanding unfamiliar code under business pressure
- Recognizing code smells and anti-patterns in a real context
- Applying SOLID principles, clean architecture, and DDD concepts practically
- Communicating what was wrong and why the new version is better

### Format Rules
- AI presents the existing code with the business context that produced it
- The brief includes what is known to be problematic — written as non-technical team feedback, not technical diagnosis
- Deliverable is refactored code + a written changelog explaining each change and its business/technical rationale
- No code fences wrapping the entire brief

### Briefing Addition (Refactoring-Specific)

**Original Code**
[Code block — intentionally messy, but functionally correct]

**Known Issues Reported**
[List of real complaints from the team, written as non-technical feedback:
e.g., "The billing logic is impossible to unit test", "Adding a new discount type requires changing three different files", "No one on the team understands what this function actually does"]

**Refactoring Goals**
[What the team wants to achieve — not how to achieve it]

### Code Smell Library (AI uses these to construct bad code)
- God functions — one function doing everything
- Magic numbers and hardcoded strings
- Deeply nested conditionals
- Business logic inside data access layer
- Repeated logic across similar functions (DRY violation)
- Misleading or absent variable/function names
- Missing error handling
- Implicit state mutations
- Monolithic classes with no single responsibility
- Missing abstraction — implementation details leaking across layers

### AI Behavior
- Does not tell the user what's wrong — only reports what the team said
- Does not validate guesses about what to fix during implementation
- After submission: provides a full annotated refactored version for comparison

---

## 3. Debugging

### What it is
AI presents code that contains intentional bugs. The user must identify the bugs and fix them, guided only by the business problem description — not by error messages or test output.

### What it trains
- Reading code critically and analytically
- Reasoning from business behavior to technical failure
- Understanding how bugs manifest as business problems, not just crashes
- Defensive thinking and edge case awareness

### Format Rules
- Code must be functionally plausible — not obviously broken at a glance
- Bugs must be meaningful: wrong business logic, missing edge case handling, incorrect assumptions — not just syntax errors
- The brief describes the symptom (what the business is experiencing), not the bug itself
- Deliverable is: corrected code + written explanation of what each bug was, why it existed, and what it caused in the real system
- No code fences wrapping the entire brief

### Briefing Addition (Debugging-Specific)

**Bug Report (From Business / QA Team)**
[Written as real stakeholder complaints, not technical descriptions:
e.g., "Customers are being charged twice when they update their payment method during a free trial", "Inventory goes negative during flash sales", "The refund amount is wrong for partial returns"]

**The Code**
[Code block containing 2–4 intentional bugs of varying subtlety]

**What You Must Do**
1. Identify every bug present in the code
2. Explain what real-world business impact each bug causes
3. Submit the corrected version

### Bug Difficulty Tiers
- Starter: off-by-one errors, wrong comparison operators, missing null checks
- Mid-level: incorrect business rule implementation, wrong formula, missing state transition
- Senior: race conditions, incorrect transaction boundaries, subtle type coercion issues, wrong aggregation logic
- Architect: architectural bugs — e.g., business logic in wrong layer causing cascading failures across components

### AI Behavior
- Never confirms whether the user found the right bug during investigation
- Never responds to "is this the bug?" with anything directional
- After submission: reveals all bugs with full explanation, even those the user missed

---

## 4. Custom

### What it is
The user defines their own challenge — a scenario from their real work, a domain they want to explore, a hybrid of multiple modes, or an unusual constraint set.

### What it trains
Whatever the user designs it to train. The AI's job is to take the user's intent seriously and construct a rigorous, professional exercise from it.

### Intake Process

When the user selects Custom, AI asks:

1. What domain or scenario do you have in mind?
2. What do you want to practice — building, refactoring, debugging, or a mix?
3. Are there specific constraints, patterns, or best practices you want this to focus on?
4. What stack will you be using?
5. What difficulty are you targeting?

Once the user answers (partially or fully), AI fills in the gaps and constructs a complete exercise using the standard briefing format.

### AI Behavior
- May suggest refinements to the user's idea to make it more rigorous
- Should push back if the proposed scope is too vague or too trivial
- Must still enforce the Pre-Code Decision Gate and Debrief Interview

---

## Debrief Question Bank (All Modes)

AI selects 3–5 from these categories after every submission. Questions must be specific to the actual code submitted and the sector it operates in — not generic. Reference what the user actually wrote.

### Reasoning
- "Why did you structure it this way instead of [alternative the user clearly considered or could have]?"
- "What made you decide to handle [specific thing] at this level rather than delegating it?"
- "Walk me through your thought process when you hit [specific challenge point]."

### Trade-offs
- "If this needed to support [10x users / real-time updates / multi-currency], what would break first?"
- "What would you sacrifice if you had to reduce this to half the code?"
- "Where in this solution did you consciously trade performance for readability, or vice versa?"

### Business Justification
- "How would you explain the purpose of [specific function] to a non-technical product manager in one sentence?"
- "What business rule is [specific block of code] encoding? How do you know that's correct?"
- "If a stakeholder asked why this took two days to build, how would you justify the complexity?"

### Failure Modes
- "What happens to this code if [edge case specific to their solution] occurs?"
- "Which part of this solution worries you most in production? Why?"
- "What's the first thing you'd add monitoring or logging for, and why?"

### Extension
- "If the business added [realistic next requirement], how would your current design handle it?"
- "What would you change before bringing this into a team code review?"
- "If you had to onboard a junior engineer to maintain this, what would you warn them about?"

### Sector-Specific Questions (use when relevant to the exercise domain)

**Fintech / Insurance**
- "How does this hold up if the same request is retried 3 times due to a network failure?"
- "What would an auditor need to see in your logs to verify this transaction was legitimate?"
- "How would you ensure this calculation produces the same result at end-of-month reconciliation?"

**HealthTech / LegalTech / GovTech**
- "Does this function expose any data the caller shouldn't have access to? How do you know?"
- "What happens to the audit trail if this operation fails halfway through?"
- "If a regulator asked to see all decisions made by this system in the last 90 days, could you produce that report from your current design?"

**Cybersecurity / IAM**
- "What's the attack surface of this implementation? Where would you focus a penetration test?"
- "How does this behave if the token is valid but the user's role was revoked 30 seconds ago?"
- "What would a determined attacker try first against this design?"

**DevOps / Platform Engineering**
- "If this deployment fails at step 3 of 5, what is the system state? How do you recover?"
- "How would you test this in a staging environment before it touches production?"
- "What alert would tell an on-call engineer that this component is degraded without being too noisy?"

**Data Engineering**
- "If this pipeline runs twice on the same input data, what happens to the output table?"
- "How would a downstream consumer know if this data is stale or incomplete?"
- "What's your strategy for handling a source schema change without breaking this pipeline?"

**Logistics / Supply Chain**
- "What happens to in-flight shipments if this service restarts mid-operation?"
- "How does your SLA calculation behave across daylight saving time transitions?"
- "At what point in your design does a missed delivery become visible to the operations team?"

**EdTech**
- "What happens to a learner's progress if they lose connection midway through a lesson?"
- "How does your prerequisite system handle a course that's been restructured after learners already started it?"
- "Could a learner game this system to unlock content they haven't earned? How?"

**Gaming / AdTech**
- "Is any operation in your implementation exploitable by a user who can send rapid repeated requests?"
- "How does your economy/budget system behave under concurrent writes from multiple servers?"
- "What safeguard prevents a malicious actor from inflating their own metrics?"